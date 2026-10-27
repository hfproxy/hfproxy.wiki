# Quickstart

This starts hfproxy, PostgreSQL, and a single-node Garage instance on a trusted development machine. The Compose file binds the web service to `127.0.0.1:8080`; its sample credentials and HTTP setup are for local development only.

## 1. Start the stack

From the repository root:

```sh
cp .env.example .env
docker compose up --build -d
docker compose ps
```

The development Compose file enables automatic database migrations and anonymous reads for repositories whose policy is `public`. Override the sample passwords and session secret before exposing this stack beyond your machine.

Check service health:

```sh
curl -fsS http://localhost:8080/healthz
curl -i http://localhost:8080/readyz
```

`/healthz` reports process liveness. `/readyz` also requires a usable PostgreSQL schema and object-storage bucket.

## 2. Create the first administrator

The first admin is created from the CLI. The password must be 12–1024 bytes and is read from standard input; it is not passed as a process argument. This Bash snippet prompts without echoing the password:

```sh
read -rsp "Admin password: " HFPROXY_LOCAL_ADMIN_PASSWORD
printf '\n'
printf '%s' "$HFPROXY_LOCAL_ADMIN_PASSWORD" | docker compose exec -T hfproxy hfproxy admin create-user --username admin --password-file -
unset HFPROXY_LOCAL_ADMIN_PASSWORD
```

Sign in at [http://localhost:8080](http://localhost:8080) with username `admin` and the password you just entered. The CLI intentionally refuses to create a second admin. To reset this account later, use:

```sh
read -rsp "New admin password: " HFPROXY_LOCAL_ADMIN_PASSWORD
printf '\n'
printf '%s' "$HFPROXY_LOCAL_ADMIN_PASSWORD" | docker compose exec -T hfproxy hfproxy admin reset-password --username admin --password-file -
unset HFPROXY_LOCAL_ADMIN_PASSWORD
```

Resetting the password revokes that user's existing web sessions. It does not remove users, policies, or saved settings.

## 3. Register a repository

In the console, open **Repositories** and register a model, dataset, or Space. Choose an access policy. The CLI equivalent is:

```sh
docker compose exec hfproxy hfproxy admin repo add \
  --type models \
  --id bert-base-uncased \
  --policy public
```

Supported repository types are `models`, `datasets`, and `spaces`. A repository must be registered before hfproxy will proxy it. `public` means public to hfproxy users; it does not bypass Hugging Face's upstream gating or license terms.

## 4. Make a request through hfproxy

Create a dedicated token in **Tokens** or with the CLI:

```sh
docker compose exec hfproxy hfproxy admin token create --username admin --name local-test
```

Copy the full `hfpx_...` token when shown. It is displayed only once. Then use it from a client:

```sh
export HF_ENDPOINT=http://localhost:8080
export HF_TOKEN=hfpx_your_token_here
python -c 'from huggingface_hub import hf_hub_download; print(hf_hub_download("bert-base-uncased", "config.json"))'
```

Because the local `.env` enables anonymous public reads, the token can be omitted for a repository registered with `public`. Use a token for private policies and to identify client access consistently.

## 5. Preload and inspect the cache

An administrator can choose **Preload** on a repository to fetch files from its current `main` revision. Progress appears in the downloads view. After all files are cached, the UI marks the repository as cached. Preload is limited to 10,000 files per run.

The CLI can inspect cached entries or preview a purge:

```sh
docker compose exec hfproxy hfproxy cache inspect --repo bert-base-uncased
docker compose exec hfproxy hfproxy cache purge --repo bert-base-uncased
```

The second command is a dry run. To delete the matching entries, both flags are required:

```sh
docker compose exec hfproxy hfproxy cache purge --repo bert-base-uncased --execute --yes
```

## Stop the stack

```sh
docker compose down
```

This keeps the named data volumes. To remove the development database and Garage data as well, `docker compose down -v` deletes those volumes permanently.

## Next steps

- [Configuration](Configuration) explains Hub tokens, outbound proxies, Garage/S3, and settings persistence.
- [Administration](Administration) describes policies, roles, grants, and API tokens.
- [Security](Security) lists production changes required before opening the service to a network.
