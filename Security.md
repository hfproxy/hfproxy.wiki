# Security

This page describes the deployment controls around hfproxy. It is not a substitute for the security policy of your organization or a formal security review.

## Authentication and authorization

- Require authenticated users unless anonymous public reads are an intentional requirement.
- Anonymous access applies only to repositories explicitly registered with the `public` policy.
- Use `allowlist` for restricted repositories and grant only the required users/groups.
- Treat `admin` as a control-plane role. `operator` currently has the same permissions as `reader`.
- Issue one hfproxy token per client or workload, store it in a secret manager, set an expiry where useful, and revoke lost tokens.
- Use OIDC or LDAP only over HTTPS/LDAPS or LDAP with StartTLS. Keep auto-provisioning disabled unless reader-only account creation is acceptable.

## Credentials and storage

- Keep upstream Hub tokens server-side. Use the minimum Hugging Face permissions needed for the private/gated repositories in scope.
- Keep the S3 bucket private and restrict its credentials to the hfproxy bucket/prefix and required actions.
- Inject secrets with `HFPROXY_*_FILE` or the deployment platform's secret mechanism instead of storing them in the Compose file or shell history.
- Preserve the stable `HFPROXY_SESSION_SECRET`. It protects sessions and encrypts console-managed runtime credentials in PostgreSQL.
- Protect PostgreSQL backups and the S3 bucket as sensitive data. Back them up together.
- The built-in Compose `.env.example` uses development credentials and anonymous public reads; replace these before any shared deployment.

## Network boundaries

- Terminate TLS at a trusted reverse proxy and bind the application only to a private network.
- Set `HFPROXY_PUBLIC_URL` to the public HTTPS origin. Do not expose the development Compose HTTP port directly to an untrusted network.
- Restrict egress to Hugging Face and validated delivery hosts. The redirect allowlist prevents arbitrary upstream redirects.
- Configure the optional outbound proxy only when appropriate and protect credentials embedded in its URL.
- Use a private S3 endpoint or TLS endpoint. Do not expose Garage's development admin/API endpoints publicly.

## Cache behavior

Cached content remains subject to the same local authorization as an uncached file. Purging removes hfproxy's cached copy; it does not affect the upstream repository or grant/revoke Hugging Face permissions.

The cache may hold proprietary or gated artifacts. Treat S3 objects, PostgreSQL metadata, temporary download storage, backups, and logs according to the sensitivity of the repositories served.

## Incident response

For a compromised client token, revoke it in **Tokens** or with `hfproxy admin token revoke --id ...`. For a compromised admin password, reset it through the CLI and review audit events. Rotate upstream/S3 credentials at their source, then update hfproxy settings and verify connectivity. Preserve logs and database/audit records if incident investigation requires them.
