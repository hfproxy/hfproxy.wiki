# Configuration

All environment variables use the `HFPROXY_` prefix. The local development stack starts with `.env.example`; production deployments should inject settings through an orchestrator or secret manager.

The administration console can update runtime settings and applies them immediately. These settings are encrypted in PostgreSQL using AES-GCM with a key derived from `HFPROXY_SESSION_SECRET`. On startup, saved settings override the corresponding environment defaults. The database URL, listen address, migration mode, and session secret remain bootstrap settings and are not editable in the console.

**Keep `HFPROXY_SESSION_SECRET` stable.** Changing it without first migrating the encrypted settings makes saved credentials unreadable and prevents session validation. Back it up securely with PostgreSQL.

## Bootstrap and service settings

| Variable | Default | Notes |
| --- | --- | --- |
| `HFPROXY_LISTEN_ADDR` | `127.0.0.1:8080` | HTTP bind address. Container deployments normally use `0.0.0.0:8080` behind a network boundary. |
| `HFPROXY_PUBLIC_URL` | empty | Public base URL. Must use HTTPS outside loopback development. Used to form secure callback and cookie URLs. |
| `HFPROXY_LOG_LEVEL` | `info` | `debug`, `info`, `warn`, or `error`. |
| `HFPROXY_DATABASE_URL` | required | PostgreSQL connection URL. Supports `_FILE`. |
| `HFPROXY_AUTO_MIGRATE` | `false` | Apply schema migrations automatically on startup. Keep disabled in production and run `migrate up` as a deployment step. |
| `HFPROXY_SESSION_SECRET` | required | At least 32 bytes; supports `_FILE`. Signs session/token digests and encrypts saved runtime settings. |
| `HFPROXY_SESSION_IDLE_TTL` | `8h` | Session lifetime since last activity. |
| `HFPROXY_SESSION_ABSOLUTE_TTL` | `24h` | Maximum session lifetime; must be at least the idle TTL. |

## Hugging Face upstream

| Variable | Default | Notes |
| --- | --- | --- |
| `HFPROXY_HF_BASE_URL` | `https://huggingface.co` | Upstream Hub URL. HTTP is allowed only for loopback development. |
| `HFPROXY_HF_TOKEN` | empty | Optional upstream token. Needed for private or gated repositories; supports `_FILE`. Never sent to clients. |
| `HFPROXY_HF_PROXY_URL` | empty | Optional outbound proxy URL; supports `_FILE`. Accepted schemes: `http`, `https`, `socks4`, `socks4a`, `socks5`, `socks5h`. |
| `HFPROXY_HF_ALLOWED_REDIRECT_HOSTS` | `huggingface.co,hf.co,*.huggingface.co,*.hf.co,*.xethub.hf.co` | Comma-separated host allowlist for redirects and file delivery hosts. Add only hosts required by your Hub/CDN setup. |
| `HFPROXY_HF_TIMEOUT` | `2m` | Upstream request timeout as a Go duration, such as `90s` or `3m`. |

Proxy examples:

```text
http://proxy.example:8080
https://proxy.example:8443
socks4://proxy.example:1080
socks4a://proxy.example:1080
socks5://user:password@proxy.example:1080
socks5h://user:password@proxy.example:1080
```

HTTP(S) proxies and SOCKS5 support username/password. SOCKS4 supports a user ID only. Proxy URLs cannot contain a path, query, or fragment. Percent-encode reserved characters in credentials. The configured proxy is used for outbound Hugging Face traffic; it does not proxy client traffic.

## S3-compatible storage

| Variable | Default | Notes |
| --- | --- | --- |
| `HFPROXY_S3_ENDPOINT` | empty | Optional HTTP(S) endpoint override. Leave empty for AWS endpoint discovery. |
| `HFPROXY_S3_REGION` | `us-east-1` | S3 region or provider-specific region string. |
| `HFPROXY_S3_BUCKET` | empty | Required for readiness and normal use. The bucket must already exist and remain private. |
| `HFPROXY_S3_PREFIX` | `hfproxy` | Object key prefix; changing it does not move existing objects. |
| `HFPROXY_S3_FORCE_PATH_STYLE` | `true` | Use path-style addressing; commonly needed by Garage and local S3 services. |
| `HFPROXY_S3_ACCESS_KEY` | empty | Optional static access key; supports `_FILE`. Set with the secret key. |
| `HFPROXY_S3_SECRET_KEY` | empty | Optional static secret key; supports `_FILE`. Set with the access key. |
| `HFPROXY_S3_SERVER_SIDE_ENCRYPTION` | `true` | Sends the S3 AES256 server-side encryption request. Disable for providers such as the supplied Garage development setup that do not support it. |

The service identity needs permission to read, write, and delete objects. hfproxy streams artifacts through its server and does not issue presigned URLs. With Garage, use the configured private bucket, `S3_FORCE_PATH_STYLE=true`, and disable the AES256 request header. Garage's single-node Compose configuration is for development, not a redundant production storage cluster.

## Authentication providers

| Variable | Default | Notes |
| --- | --- | --- |
| `HFPROXY_AUTH_MODE` | `local` | `local` or `oidc`. LDAP can be enabled separately by configuring `LDAP_URL`. |
| `HFPROXY_ANONYMOUS_PUBLIC_READ` | `false` | Allow unauthenticated reads only for registered repositories with the `public` policy. Does not expose administration. |
| `HFPROXY_OIDC_ISSUER` | empty | OIDC discovery issuer. |
| `HFPROXY_OIDC_CLIENT_ID` | empty | OIDC client ID. |
| `HFPROXY_OIDC_CLIENT_SECRET` | empty | Required with OIDC; supports `_FILE`. |
| `HFPROXY_OIDC_REDIRECT_URL` | empty | Callback URL, typically `https://hfproxy.example.com/auth/callback`. |
| `HFPROXY_OIDC_AUTO_PROVISION` | `false` | Create reader accounts for unknown identities only when their email is verified. |
| `HFPROXY_LDAP_URL` | empty | `ldaps://...` or `ldap://...` with StartTLS. |
| `HFPROXY_LDAP_STARTTLS` | `true` | Use StartTLS for an `ldap://` connection. Plain LDAP without StartTLS is rejected. |
| `HFPROXY_LDAP_BIND_DN` | empty | Optional search bind account. |
| `HFPROXY_LDAP_BIND_PASSWORD` | empty | Required when a bind DN is configured; supports `_FILE`. |
| `HFPROXY_LDAP_BASE_DN` | empty | Search base. |
| `HFPROXY_LDAP_USER_FILTER` | `(uid={username})` | LDAP search filter; must include `{username}`. |
| `HFPROXY_LDAP_AUTO_PROVISION` | `false` | Create local reader accounts for successful LDAP logins not yet linked. |

## Cache settings

| Variable | Default | Notes |
| --- | --- | --- |
| `HFPROXY_CACHE_MAX_FILE_SIZE` | `107374182400` (100 GiB) | Maximum file size accepted for caching, in bytes. |
| `HFPROXY_CACHE_REF_TTL` | `1m` | How long mutable branch/tag references remain resolved before rechecking upstream. Immutable commit SHA references do not change. |
| `HFPROXY_CACHE_NEGATIVE_TTL` | `30s` | Reserved; negative-result caching is not implemented yet. |
| `HFPROXY_CACHE_GC_GRACE` | `24h` | Reserved; periodic orphan blob collection is not implemented yet. |

## Secret files and validation

Secret-valued variables support a matching `_FILE` variable, for example `HFPROXY_HF_TOKEN_FILE=/run/secrets/hf_token`. File contents are read at startup and trailing line endings are removed. If both forms are set, `_FILE` takes precedence.

Use `hfproxy config validate` to check the effective environment configuration without printing secret values. Invalid booleans, integers, or durations may fall back to defaults during environment parsing, so review the final configuration carefully. Console changes are validated before they are applied.

To configure S3 only through the console on a fresh install, leave `HFPROXY_S3_BUCKET` unset while still providing PostgreSQL and `HFPROXY_SESSION_SECRET`. Save valid storage settings in the console, then check `/readyz`.
