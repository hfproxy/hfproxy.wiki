# Authentication

hfproxy has local user accounts, optional browser sign-in through OIDC, optional LDAP password validation, and personal hfproxy access tokens for Hub-compatible clients. These credentials serve different purposes: a browser login manages the console; an `hfpx_` token authenticates client requests.

## Local accounts

Local username/password sign-in is enabled by default (`HFPROXY_AUTH_MODE=local`). Create the first administrator using the CLI; passwords are 12–1024 bytes and are hashed using Argon2id. For example:

```sh
read -rsp "Admin password: " ADMIN_PASSWORD
printf '\n'
printf '%s' "$ADMIN_PASSWORD" | hfproxy admin create-user --username admin --password-file -
unset ADMIN_PASSWORD
```

The command also needs database configuration in its environment. For a running Compose service, execute it inside the container as shown in [Quickstart](Quickstart). Only the initial admin can be created with `create-user`; reset an existing admin password with `hfproxy admin reset-password --username admin --password-file -`.

The initial username must be 1–64 ASCII letters, digits, `.`, `_`, or `-`. Passwords are never accepted as a command-line argument. User accounts and roles can be managed in the console after the first admin exists.

## Browser sessions and API tokens

Browser sessions use secure, HTTP-only cookies when `HFPROXY_PUBLIC_URL` is HTTPS. Idle and absolute lifetimes are configurable. Mutating browser API calls require CSRF validation.

Hub clients authenticate with a personal access token created by an administrator. A token belongs to a local user, so that user's role, repository grants, and group memberships determine the resulting access. The full token is returned only at creation. See [Administration](Administration) for create/list/revoke commands.

## OIDC single sign-on

OIDC is optional. Configure the issuer, client ID, client secret, and callback URL in Settings or with environment variables. The callback must exactly match the provider registration; for a public deployment it should normally be `https://<host>/auth/callback`.

The sign-in flow uses Authorization Code with PKCE S256, state, nonce, and ID-token verification. By default, an external identity must be linked to an existing local user by an admin:

```sh
hfproxy admin identity link \
  --provider oidc \
  --username admin \
  --issuer https://idp.example.com/ \
  --subject SUBJECT_FROM_ID_TOKEN
```

Use the exact issuer and stable subject (`sub`) emitted by the identity provider. With `OIDC_AUTO_PROVISION=true`, a new account can be created only when the ID token contains a verified email; the new account receives the `reader` role. OIDC group claims are not synchronized to local groups.

## LDAP

LDAP is optional and can coexist with local or OIDC sign-in. Use `ldaps://` or `ldap://` with StartTLS. Plain, unencrypted LDAP is rejected. Configure a search base and a filter containing `{username}`, such as `(uid={username})`; hfproxy escapes the supplied username before searching.

The server searches for one matching user and validates the password with a user bind. An optional bind DN/password can be used for directory searches. The user's password is not retained. With `LDAP_AUTO_PROVISION=true`, successful unknown users are created locally with the `reader` role.

LDAP does not synchronize Active Directory groups. Map external users to local users/groups through the current account workflow and manage grants in hfproxy.

## Roles are local

OIDC and LDAP provide identity verification; hfproxy roles remain local (`admin`, `operator`, `reader`). At present, `operator` and `reader` have the same permissions. Only admins can configure the system and manage policies. See [Administration](Administration) for repository policy behavior.
