# Administration

The Angular administration console is served by the same Go process at `/`. Sign in with a local account or an enabled external identity provider. The initial admin is created with the CLI; after that, use **Users** to manage accounts and roles.

## Roles

| Role | Repository reads | Administration |
| --- | --- | --- |
| `admin` | Can read every registered repository. | Can manage repositories, grants, users, groups, settings, preloads, cache purges, and audit data. |
| `operator` | Follows the same repository policy and grant checks as `reader`. | Does not have the admin-only control-plane permissions in the current implementation. |
| `reader` | Can read public-policy repositories and repositories granted to the user or one of their groups. | No administration permissions. |

The `operator` role is present in the role model but currently has no extra operational permissions compared with `reader`. Use `admin` only for trusted administrators. Roles do not override repository policies except for `admin`.

## Register a repository

From **Repositories**, choose a type (`models`, `datasets`, or `spaces`), the Hub repository ID, and one policy:

- `public`: accessible to authenticated users. Anonymous access is also allowed only when `HFPROXY_ANONYMOUS_PUBLIC_READ=true`.
- `allowlist`: accessible only to admins and users/groups with an explicit grant.
- `admin_only`: only admins can read it.

Repositories without a registered policy are denied. hfproxy does not automatically import every Hub repository into the local catalog.

CLI equivalent:

```sh
hfproxy admin repo add --type models --id organization/model --policy allowlist
```

## Grant access and groups

For an `allowlist` repository, open its grant controls and add a user or group with read access. Manage group membership in **Groups**. Grants are local hfproxy permissions; they do not create or change Hugging Face account permissions. The configured upstream HF token still needs access to private or gated content.

The admin API exposes grants at `/api/v1/repos/{id}/grants`. Group and user management is under `/api/v1/groups` and `/api/v1/users`.

## Create and revoke client tokens

Create a separate token for each client or workload. The full value is shown once; save it in the client's secret store. Tokens use the `hfpx_` prefix and authenticate Hub requests as their owning user.

```sh
hfproxy admin token create --username alice --name laptop --expires 720h
hfproxy admin token list
hfproxy admin token revoke --id TOKEN_ID
```

The expiration flag is optional; its value is a Go duration such as `720h`. The token list shows metadata and prefix, never the original secret. Revoke a token immediately if it is lost. The console has equivalent controls.

## Preload a repository

Use the **Preload** action in the console or `POST /api/v1/repos/{id}/preload`. Preload enumerates files on the repository's current `main` revision, then retrieves each through the same authorization, cache, and storage path as an ordinary read. Progress is visible in **Downloads**.

- One repository can have only one queued/running preload at a time.
- At most two preload jobs run concurrently in one process.
- A run is limited to 10,000 files.
- Statuses include `queued`, `running`, `completed`, `completed_with_errors`, and `failed`.
- A server restart stops an active in-memory job; retry it to continue. Large individual files can resume from completed download blocks (see [Cache and Preloading](Cache-and-Preloading)).

Preloading a private/gated repository requires a valid upstream Hugging Face token. Preload targets `main`; it does not accept a revision selector.

## Settings

Use **Settings** for the Hub base URL and token, optional outbound proxy, allowed redirect hosts, S3-compatible storage, cache limits, public URL, session lifetimes, OIDC, and LDAP. **Test Hub** and **Test S3** check connectivity before saving. Secret fields are write-only: the API returns whether a secret exists, not its value. To remove a stored credential, use its clear action.

Settings are applied immediately and stored encrypted in PostgreSQL. Changes to the bucket or prefix do not migrate old cache objects. Database URL, HTTP listen address, automatic migration mode, and the encryption/session secret remain environment-managed. See [Configuration](Configuration) before changing the session secret.

## Cache and audit

**Cache** lists cached artifacts and supports purging selected entries. **Audit** shows administrative and authentication events. Cache purge removes an artifact mapping and deletes the underlying deduplicated blob only when no other artifact references it.

The admin CLI also supports `cache inspect`, `cache purge`, and `cache verify`. CLI purge is a dry run unless both `--execute` and `--yes` are supplied.
