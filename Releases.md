# Releases

## Published image

The current release documented by the repository is `v0.0.1`:

```sh
docker pull ghcr.io/hfproxy/hfproxy:v0.0.1
docker run --rm ghcr.io/hfproxy/hfproxy:v0.0.1 version
```

The image targets `linux/amd64` and `linux/arm64`, embeds the application version and source commit, includes the Angular administration UI, and runs as non-root UID `65532`. GHCR may mark the package private initially; grant access or change its package visibility to Public in GitHub package settings if public pulls are desired.

Pin an explicit version for deployments. `latest` follows the newest stable release and can change when a new stable tag is published.

## Publishing a version

The GitHub Actions workflow `.github/workflows/publish-image.yml` publishes on pushed tags matching `v*`. Use semantic version tags such as `v0.0.2`:

```sh
git tag v0.0.2
git push origin v0.0.2
```

The workflow builds the multi-platform image and pushes the version tag; stable releases also update `latest`. Check the Actions run and the GHCR package page before updating deployment references.

## Upgrade procedure

1. Read the release notes and inspect configuration/schema changes.
2. Back up PostgreSQL, the S3 bucket, and the current session secret.
3. Pull the pinned image and run `hfproxy migrate status`.
4. Run `hfproxy migrate up` as a deployment step when required.
5. Start the new image with the existing persistent database, bucket, and bootstrap secrets.
6. Check `/healthz`, `/readyz`, sign-in, a known allowed repository, and a cache hit.
7. Keep the previous image tag available for rollback. Confirm migration compatibility before rolling back a schema change.

The example `docker-compose.example.yml` contains a placeholder image name; replace it with `ghcr.io/hfproxy/hfproxy:<version>` before use.
