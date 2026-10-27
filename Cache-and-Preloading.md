# Cache and Preloading

hfproxy checks local authorization on every Hub request, resolves the requested revision, downloads approved files, and stores file content in a private S3-compatible bucket. PostgreSQL keeps repository policies, artifact references, SHA-256 blob records, download state, and activity metadata.

## Deduplication and cache keys

Cached file blobs are content-addressed by SHA-256. Multiple artifact references to identical bytes can share a single stored blob. Authorization is still checked before a cache hit is served. Deleting an artifact removes the underlying blob only after its final reference is gone.

For a mutable branch or tag, the resolved revision is refreshed after `CACHE_REF_TTL` (one minute by default). A full commit SHA is immutable. On a miss, hfproxy may call the Hub metadata API to resolve the reference and verify the commit before downloading.

The default maximum file size is 100 GiB. Downloads are staged on local temporary storage before publication to S3; provide adequate temporary disk capacity for expected downloads.

## Preload

An administrator can preload the repository's current `main` revision from **Repositories** or `POST /api/v1/repos/{id}/preload`. The job enumerates the repository file tree, pins the run to the resolved commit, and downloads each file via the normal cache path.

- One active preload per repository and at most two simultaneous jobs per process.
- At most 10,000 files per run, enumerated in pages of 1,000.
- Statuses: `queued`, `running`, `completed`, `completed_with_errors`, `failed`.
- A repository is fully cached only if the run finishes with no failed files at that commit.
- Preload job execution is in memory. Restarting the service interrupts it; the UI can report the interrupted run and the admin can retry.

Preload requests use the server-side upstream Hugging Face credential, so that identity must be able to read private or gated content. A local public access policy does not change upstream permissions.

## Resuming large files

When the upstream supplies a known file size and supports byte ranges, hfproxy saves completed 64 MiB blocks in the S3-compatible store and records progress in PostgreSQL. Retrying the same file at the same repository commit resumes from the last completed block. The current block must be downloaded again if a failure occurs before that block is stored.

The resume state is reset if size or ETag changes. If the upstream ignores a range request or returns a full response, hfproxy safely restarts the transfer from the beginning. Partial checkpoints older than seven days are eligible for cleanup. A preload retry can therefore reuse completed blocks for large files while still re-enumerating the repository.

## Inspect and verify

List recent entries:

```sh
hfproxy cache inspect
hfproxy cache inspect --repo bert-base-uncased
hfproxy cache inspect --repo bert-base-uncased --path config
```

Check stored blobs against their recorded size and SHA-256:

```sh
hfproxy cache verify
```

Verification currently checks up to the first 500 blobs in creation order. It reads objects from S3 and may use significant bandwidth.

## Purge

Start with the dry run:

```sh
hfproxy cache purge --repo bert-base-uncased
```

Only pass both destructive confirmation flags after reviewing the impact:

```sh
hfproxy cache purge --repo bert-base-uncased --execute --yes
```

`--path` matches a substring of the file path. The admin console also allows purging entries. Purging removes hfproxy's cached copy; the file can be downloaded again on the next authorized request.

## Current lifecycle limitations

Negative-result caching and periodic orphan-blob garbage collection are not implemented. `CACHE_NEGATIVE_TTL` and `CACHE_GC_GRACE` are reserved and currently have no effect. There is no paginated bulk CLI purge yet. Plan cache capacity and cleanup operations accordingly.
