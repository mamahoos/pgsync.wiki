# pgsync Wiki

**One-shot PostgreSQL logical sync** — copy one database to another with `pg_dump | psql`.

| Distribution | Link |
|--------------|------|
| GitHub Action (Marketplace) | [postgres-logical-sync](https://github.com/marketplace/actions/postgres-logical-sync) |
| Repository | [mamahoos/pgsync](https://github.com/mamahoos/pgsync) |
| Docker (GHCR) | [ghcr.io/mamahoos/pgsync](https://github.com/mamahoos/pgsync/pkgs/container/pgsync) |

## Wiki pages

- **[GitHub Action](GitHub-Action)** — full reference: inputs, secrets, workflows, security, troubleshooting
- **[CLI & Docker](https://github.com/mamahoos/pgsync#readme)** — install, flags, and local usage (README)

## What pgsync is (and is not)

**Is:**
- A single logical dump streamed from source to target (`pg_dump | psql`)
- Opinionated defaults: `--no-owner`, `--no-privileges`, `--clean --if-exists` (unless disabled)
- Available as CLI, Docker image, and composite GitHub Action

**Is not:**
- Incremental replication, CDC, or bidirectional sync
- A replacement for managed backup/DR products
- Suitable for very large databases without planning (full dump over the network every run)

## Quick Action example

```yaml
- uses: mamahoos/pgsync@v2
  with:
    source: ${{ secrets.PGSYNC_SOURCE_URI }}
    target: ${{ secrets.PGSYNC_TARGET_URI }}
```

See **[GitHub Action](GitHub-Action)** for the complete guide.
