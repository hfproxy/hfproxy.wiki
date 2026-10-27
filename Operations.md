# Operations

## Health checks

- `GET /healthz` is a liveness check; it confirms the process is responding.
- `GET /readyz` checks PostgreSQL, the required schema version (at least version 3), and object-storage connectivity/bucket readiness.
- `GET /api/v1/stats` reports authenticated dashboard statistics.

Use `/readyz` for service routing and deployment readiness. A live process can return not-ready when PostgreSQL or S3 is unavailable.

## Migrations

For development, Compose automatically migrates the database. In production, set `HFPROXY_AUTO_MIGRATE=false` and run `hfproxy migrate status` and `hfproxy migrate up` as a controlled deployment step. Keep database backups before schema upgrades.

## Logs

The service emits structured JSON logs. Request logs include request ID, route, duration, status, and bytes, while excluding query strings, bearer tokens, and signed URLs. Set `HFPROXY_LOG_LEVEL=debug` temporarily when investigating a problem; avoid logging or sharing secrets.

## Backups and restore

Back up PostgreSQL and the S3 bucket together. The database maps artifact records to content-addressed objects; restoring only one side can leave missing references or untracked bytes. Also retain the exact `HFPROXY_SESSION_SECRET` used to encrypt saved settings and authenticate sessions.

For a consistent recovery point, quiesce writes or take coordinated snapshots of PostgreSQL and object storage. Restore both to a matching point, restore the same session secret, then verify `/readyz` and run `hfproxy cache verify` as appropriate.

Changing `S3_BUCKET` or `S3_PREFIX` does not move objects. If relocating storage, copy objects and preserve the database catalog or use an explicit migration plan.

## Storage and network

- Keep the bucket private and grant the service identity only the required object permissions.
- Allow outbound connections to the configured Hub and redirect/CDN hosts.
- The default upstream redirect allowlist includes `huggingface.co`, `hf.co`, their subdomains, and `*.xethub.hf.co`. Add only observed delivery hosts when needed.
- Allow inbound traffic only from the TLS reverse proxy. Set the public URL to HTTPS and register the matching OIDC callback.
- Size local temporary storage for the largest allowed in-flight artifact (`CACHE_MAX_FILE_SIZE` defaults to 100 GiB).

## Common troubleshooting

### `/readyz` is not ready

Check PostgreSQL connectivity, migrations, the S3 endpoint, bucket name, region, credentials, and required bucket permissions. If S3 is configured only through the UI, save and test settings first. The bucket must already exist.

### Browser login works but model access returns 401/403

Check that the client uses an hfproxy `hfpx_` token (not an upstream `hf_` token), that the token is active, the repository is registered, and the user's role/grants satisfy its policy. Anonymous requests require `ANONYMOUS_PUBLIC_READ=true` and a `public` policy.

### Public model works but private/gated content fails

Set a valid read-capable Hugging Face token in **Settings** or `HFPROXY_HF_TOKEN_FILE`. Verify that the upstream account itself has access and accepted any required terms. The client token only authenticates to hfproxy.

### Hub redirect/download returns a gateway error

Check outbound proxy connectivity and the redirect-host allowlist. Hugging Face can redirect file downloads to CDN hosts; add the exact required host pattern to `HF_ALLOWED_REDIRECT_HOSTS` and retry. Avoid broad allowlists.

### Garage rejects an S3 request

For the supplied Garage development stack, use path-style addressing and disable the AES256 server-side-encryption request header (`S3_FORCE_PATH_STYLE=true`, `S3_SERVER_SIDE_ENCRYPTION=false`). Do not treat the single-node development volume as redundant production storage.

### Saved settings fail to decrypt after restart

The `HFPROXY_SESSION_SECRET` differs from the secret that encrypted them. Restore the original secret from the deployment secret manager/backup. Do not rotate it independently of saved settings.

### CSS or the admin UI is missing

Use the Docker image or build the Angular application and embed its output in the Go binary. A plain Go build without `ui/dist/hfproxy/browser` copied to `internal/server/web/dist` embeds the placeholder page. See [Installation and Deployment](Installation-and-Deployment).

### Preload stopped after a restart

Preload jobs are not a durable queue. Start the preload again. Completed file artifacts remain cached, and supported large-file checkpoints can resume from their last complete block.

## Operational limits

The current release does not include native Xet/CAS, upload/write operations, inference, Spaces execution, multi-part ranges, Prometheus metrics, distributed rate limits, periodic orphan-blob collection, or paginated cache purge. The `operator` role currently has no extra permissions over `reader`. Review [Releases](Releases) for the version you deploy and do not assume full compatibility with every Hub client/model type.
