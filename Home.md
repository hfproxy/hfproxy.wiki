# hfproxy Wiki

hfproxy is a self-hosted Hugging Face Hub read proxy. It checks a local access policy for every request, fetches approved content from Hugging Face, and stores file blobs in a private S3-compatible bucket. PostgreSQL stores the catalog, users, policies, tokens, and audit records.

The service also includes an Angular 22 administration console for managing repositories, users, groups, cache entries, and runtime settings. Local username/password sign-in is enabled by default. OIDC single sign-on and LDAP are optional.

## Start here

- [Quickstart](Quickstart) — run the development stack and make your first request.
- [Installation and Deployment](Installation-and-Deployment) — deploy the image or build from source.
- [Configuration](Configuration) — environment variables and settings managed in the console.
- [Administration](Administration) — users, tokens, access policies, grants, and preload.
- [Authentication](Authentication) — local login, OIDC, and LDAP.
- [Client Setup and Hub API](Clients-and-Hub-API) — connect Hugging Face clients and see supported routes.
- [Cache and Preloading](Cache-and-Preloading) — cache behavior, resume, preload, inspect, and purge.
- [Operations](Operations) — migrations, health checks, backup, upgrades, and troubleshooting.
- [Security](Security) — deployment security and important trust boundaries.
- [Releases](Releases) — container tags and release process.

## Request flow

```text
Hugging Face client
       |
       v
hfproxy -- authenticate and check local repository policy
       |                                      |
       | cache hit                            | cache miss
       v                                      v
private S3-compatible bucket <--------- Hugging Face Hub
       ^
       |
PostgreSQL catalog, policies, users, tokens, and audit trail
```

Authorization is checked before serving a cached artifact. A cache hit does not grant access by itself. The Hugging Face credential, if configured, stays on the server and is sent only to the configured upstream Hub host.

## Current release

The latest documented release is `v0.0.1`, published as `ghcr.io/hfproxy/hfproxy:v0.0.1` for `linux/amd64` and `linux/arm64`. See [Releases](Releases) for pull instructions and package visibility notes.

## Scope and limitations

hfproxy is currently a read proxy. It does not support uploads, repository writes, inference, running Spaces, or native Xet/CAS transfers. The API supports a selected set of Hub read routes rather than acting as a general-purpose URL proxy. See [Client Setup and Hub API](Clients-and-Hub-API) for the route list and [Operations](Operations) for operational limitations.
