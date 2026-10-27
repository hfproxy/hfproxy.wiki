# Installation and Deployment

## Published container

The project publishes a multi-platform image to GitHub Container Registry (GHCR):

```sh
docker pull ghcr.io/hfproxy/hfproxy:v0.0.1
docker run --rm ghcr.io/hfproxy/hfproxy:v0.0.1 version
```

The first package may be private. If a pull is denied, authenticate with an account that has package access or change the package visibility to public in the GitHub package settings. See [Releases](Releases) for tags and architecture details.

## Production prerequisites

- PostgreSQL reachable by the service.
- A private, pre-created S3-compatible bucket and service credentials with read, write, and delete access.
- A stable `HFPROXY_SESSION_SECRET` with at least 32 bytes.
- A TLS reverse proxy and an HTTPS `HFPROXY_PUBLIC_URL` when users connect over a network.
- Outbound access to Hugging Face and the allowed redirect/CDN hosts used in your environment.
- Enough temporary local disk space for the largest file hfproxy may download. Cache misses are staged locally before objects are written to S3.

The project includes `docker-compose.example.yml` as a production-oriented starting point. Replace its placeholder image with `ghcr.io/hfproxy/hfproxy:v0.0.1`, provide each secret through the deployment platform, and review all proxy, TLS, firewall, storage, and backup settings for your environment. This example assumes TLS is terminated by an external reverse proxy.

## Required bootstrap environment

At minimum, configure:

```text
HFPROXY_LISTEN_ADDR=0.0.0.0:8080
HFPROXY_PUBLIC_URL=https://hfproxy.example.com
HFPROXY_DATABASE_URL=<secret PostgreSQL URL>
HFPROXY_SESSION_SECRET=<stable secret of at least 32 bytes>
HFPROXY_S3_ENDPOINT=https://s3.example.com
HFPROXY_S3_REGION=<provider region>
HFPROXY_S3_BUCKET=<private bucket name>
HFPROXY_S3_ACCESS_KEY_FILE=/run/secrets/s3_access_key
HFPROXY_S3_SECRET_KEY_FILE=/run/secrets/s3_secret_key
HFPROXY_AUTO_MIGRATE=false
```

If the S3 provider uses AWS IAM or another ambient credential chain, omit both access-key variables. If no bucket is configured yet, the service can still start far enough to show sign-in/setup pages, but it will not become ready until valid S3 settings have been saved.

Use `HFPROXY_*_FILE` for supported secret variables so secrets do not appear in container environment listings. See [Configuration](Configuration) for the full list and defaults.

## Database migrations

The development Compose configuration sets `HFPROXY_AUTO_MIGRATE=true`. In production, leave it disabled and run migrations as a deployment step before starting the new application version:

```sh
docker run --rm \
  --env-file /secure/path/hfproxy.env \
  --mount type=bind,src=/secure/path/secrets,dst=/run/secrets,readonly \
  ghcr.io/hfproxy/hfproxy:v0.0.1 migrate status

docker run --rm \
  --env-file /secure/path/hfproxy.env \
  --mount type=bind,src=/secure/path/secrets,dst=/run/secrets,readonly \
  ghcr.io/hfproxy/hfproxy:v0.0.1 migrate up
```

Adapt the command to the orchestration platform and its network. Migration commands need database connectivity and the same bootstrap settings as the service. `migrate status` reports the schema version; the service is ready only when its required schema is present.

## Running from source

The Dockerfile builds Angular assets first, embeds them in the Go binary, then copies the binary into a small Alpine image. For the complete web console, building the Docker image is the recommended source deployment path:

```sh
docker build \
  --build-arg BUILD_VERSION=v0.0.1 \
  --build-arg BUILD_COMMIT="$(git rev-parse HEAD)" \
  -t hfproxy:local .
```

A plain `go build ./cmd/hfproxy` does not compile Angular. Without the frontend bundle copied into `internal/server/web/dist`, the binary serves a placeholder page. To work on the Angular source, use Node 24.22.1 (`.nvmrc`), run `npm ci && npm start` in `ui/`, and run the Go backend on port 8080; the Angular dev server proxies API requests to it.

## Container runtime

The final image runs as UID/GID `65532`, exposes port `8080`, and starts `hfproxy serve`. It includes CA certificates and no shell-based initialization step. Mount secret files read-only and ensure the process can access its temporary directory and any configured secret paths.

## Scaling note

Preload job progress and the two-slot preload scheduler are held in process memory. The database retains audit records used to reconstruct recent preload outcomes, but a running job is not a durable queue. Plan operationally around this behavior before running multiple replicas or restarting during a preload.
