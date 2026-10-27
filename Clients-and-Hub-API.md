# Client Setup and Hub API

hfproxy accepts selected Hugging Face Hub read routes. Configure a client to use the hfproxy base URL and an `hfpx_` token, then make sure the target repository has a local policy and the user has access.

## Python: `huggingface_hub`

```sh
export HF_ENDPOINT=https://hfproxy.example.com
export HF_TOKEN=hfpx_your_hfproxy_token
```

Then:

```python
from huggingface_hub import hf_hub_download

path = hf_hub_download("bert-base-uncased", "config.json")
print(path)
```

For a local Compose stack use `HF_ENDPOINT=http://localhost:8080`. Never put an upstream Hugging Face token in a client; clients should receive hfproxy tokens. The upstream token is configured server-side and is required when hfproxy fetches private or gated repositories.

## Direct HTTP request

For example, fetch a file from a registered model repository:

```sh
curl -fL \
  -H "Authorization: Bearer $HF_TOKEN" \
  "https://hfproxy.example.com/models/bert-base-uncased/resolve/main/config.json"
```

The equivalent datasets and Spaces route prefixes are `/datasets/` and `/spaces/`.

## Access and upstream requirements

Every repository must be registered in hfproxy. A client token is checked against the local user and the repository policy. The server then fetches from Hugging Face using its own configured upstream token, if one is set. A local `public` policy does not unlock a gated repository at Hugging Face, accept a license, or grant upstream access.

Anonymous requests work only when all of these are true: anonymous public reads are enabled, the repository is registered with policy `public`, and the requested upstream content itself is publicly accessible.

## Supported Hub reads

| Method | Route | Purpose |
| --- | --- | --- |
| `GET`, `HEAD` | `/{models\|datasets\|spaces}/{repo_id}/resolve/{revision}/{filepath}` | Resolve/download a file at a branch, tag, or commit. Nested file paths are supported. |
| `GET` | `/api/{models\|datasets\|spaces}/{repo_id}` | Repository metadata. |
| `GET` | `/api/{type}/{repo_id}/revision/{revision}` | Resolve a revision. |
| `GET` | `/api/{type}/{repo_id}/tree/{revision}[/{path}]` | List a repository tree path. |
| `GET` | `/api/{type}/{repo_id}/commits/{revision}` | Read commit metadata. |
| `GET` | `/api/whoami-v2` | Return the authenticated local hfproxy identity. This is not the upstream Hugging Face account identity. |
| `GET` | `/api/health` | Hub-style health route. |

The proxy supports ETag/304 responses and simple byte ranges for cached files. Multi-part range requests are rejected. There is no generic URL-forwarding endpoint. Native Xet/CAS, uploads, repository writes, inference, and Spaces execution are not supported.

## Management API

The authenticated operations API is under `/api/v1`. Responses use JSON; errors use `application/problem+json`. Browser mutations require CSRF validation. Bearer-token API calls are not subject to browser CSRF checks.

| Route | Methods | Purpose |
| --- | --- | --- |
| `/api/v1/auth/providers` | `GET` | Show enabled sign-in providers. |
| `/api/v1/me` | `GET` | Current principal. |
| `/api/v1/healthz` | `GET` | App-level health response. |
| `/api/v1/stats` | `GET` | Dashboard and cache statistics. |
| `/api/v1/downloads/active` | `GET` | Active downloads and preload snapshots visible to the principal. |
| `/api/v1/repos` | `GET`, `POST` | List visible repository policies or register/update a repository (admin). |
| `/api/v1/repos/{id}` | `GET`, `PATCH`, `DELETE` | Read/update policy or remove the registration (admin). |
| `/api/v1/repos/{id}/grants` | `GET`, `POST`, `DELETE` | Manage user/group grants (admin). |
| `/api/v1/repos/{id}/preload` | `POST` | Start or return the current preload job (admin). |
| `/api/v1/cache/entries` | `GET` | List visible cached artifacts. |
| `/api/v1/cache/entries/{id}/purge` | `POST` | Purge an artifact (admin). |
| `/api/v1/cache/purge` | `POST` | Bulk purge (admin). |
| `/api/v1/users` | `GET`, `POST` | List/create users (admin). |
| `/api/v1/users/{id}` | `PATCH` | Update user status or role (admin). |
| `/api/v1/groups` | `GET`, `POST` | List/create groups (admin). |
| `/api/v1/groups/{id}` | `GET`, `PATCH` | Read/update a group and its membership (admin). |
| `/api/v1/audit-events` | `GET` | Read audit events (admin). |
| `/api/v1/settings` | `GET`, `PUT` | Read/update runtime settings (admin). Secret values are never returned. |
| `/api/v1/settings/test-s3` | `POST` | Test object-storage settings (admin). |
| `/api/v1/settings/test-hub` | `POST` | Test Hugging Face connectivity/settings (admin). |

The API is versioned under `/api/v1`, but endpoint details can evolve with releases. Use the console for supported workflows and check the source matching your deployed version when automating administration.
