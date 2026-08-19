# GitHub Action — postgres-logical-sync

Composite Action that wraps [`pgsync.sh`](https://github.com/mamahoos/pgsync/blob/main/pgsync.sh). No duplicated sync logic — the Action only installs the PostgreSQL client if needed and forwards inputs to the CLI.

- **Marketplace:** [postgres-logical-sync](https://github.com/marketplace/actions/postgres-logical-sync)
- **Source:** [`action.yml`](https://github.com/mamahoos/pgsync/blob/main/action.yml)
- **Example workflow:** [`examples/github-action-sync.yml`](https://github.com/mamahoos/pgsync/blob/main/examples/github-action-sync.yml)

---

## Basic usage

```yaml
name: Sync PostgreSQL

on:
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Sync source to target
        uses: mamahoos/pgsync@v2
        with:
          source: ${{ secrets.PGSYNC_SOURCE_URI }}
          target: ${{ secrets.PGSYNC_TARGET_URI }}
```

### Pinning versions

| Pin style | Example | When to use |
|-----------|---------|-------------|
| Major (floating) | `mamahoos/pgsync@v2` | Convenience; receives compatible minor/patch updates on the `v2` tag |
| Semver tag | `mamahoos/pgsync@v2.1.2` | Production — explicit version |
| Commit SHA | `mamahoos/pgsync@2cab555` | Maximum immutability |

**Do not use `@main` in production.** Tag releases are tested and published to GHCR on version tags.

---

## Required secrets

Create repository (or environment) secrets:

| Secret | Description |
|--------|-------------|
| `PGSYNC_SOURCE_URI` | Source PostgreSQL connection URI |
| `PGSYNC_TARGET_URI` | Target PostgreSQL connection URI |

### URI format

Standard libpq / PostgreSQL URI:

```
postgresql://USER:PASSWORD@HOST:PORT/DATABASE
```

Examples:

```
postgresql://app:secret@db.example.com:5432/myapp
postgres://readonly@staging.internal:5432/analytics
```

You can also rely on libpq environment variables where supported (`PGPASSWORD`, `PGSSLMODE`, `PGSSLROOTCERT`, etc.) if your URI omits the password — but storing the full URI in GitHub Secrets is the usual CI pattern.

### Network access

The runner must reach **both** source and target PostgreSQL hosts on the configured port (default `5432`). For private databases:

- Use a self-hosted runner inside your VPC, or
- Allow GitHub-hosted runner IP ranges (often impractical), or
- Expose databases via VPN/SSH tunnel outside this Action's scope

---

## Inputs (full reference)

All optional inputs are strings `"true"` or `"false"` (GitHub Actions composite inputs are always strings).

| Input | Required | Default | CLI equivalent | Description |
|-------|----------|---------|----------------|-------------|
| `source` | **yes** | — | `-s`, `--source` | Source PostgreSQL connection URI |
| `target` | **yes** | — | `-t`, `--target` | Target PostgreSQL connection URI |
| `dry-run` | no | `false` | `-n`, `--dry-run` | Print the pipeline; do not run `pg_dump` or `psql` |
| `delete` | no | `false` | `--delete` | `DROP SCHEMA public CASCADE` + `CREATE SCHEMA public` on target before restore |
| `schema-only` | no | `false` | `--schema-only` | Dump schema only (no data) |
| `data-only` | no | `false` | `--data-only` | Dump data only (tables must already exist on target) |
| `no-clean` | no | `false` | `--no-clean` | Omit `pg_dump --clean --if-exists` from the dump |
| `single-transaction` | no | `false` | `--single-transaction` | Restore wrapped in one transaction (`psql -1`) |
| `quiet` | no | `false` | `-q`, `--quiet` | Suppress the final `pgsync: ok` line |
| `verbose` | no | `false` | `-v`, `--verbose` | Print pipeline and `psql` output |

### Input rules

- **`schema-only` and `data-only` are mutually exclusive** — the Action fails if both are `true`.
- **`data-only` + default clean behavior:** default dump includes `--clean --if-exists`, which drops objects before reload. For data-only sync into existing tables, set `no-clean: "true"`.
- **Boolean inputs:** use `"true"` / `"false"` exactly (case-insensitive in the Action).

---

## What the Action runs on the runner

1. **Ensure PostgreSQL client** — if `pg_dump` / `psql` are missing, runs `apt-get install postgresql-client` (Ubuntu runners).
2. **Invoke `pgsync.sh`** from the checked-out Action path with mapped flags.

Default pipeline (no extra flags):

```bash
pg_dump --no-owner --no-privileges --clean --if-exists "$SOURCE" \
  | psql -v ON_ERROR_STOP=1 "$TARGET"
```

With `--delete`, before the pipeline:

```sql
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
```

---

## Example workflows

### Manual sync (workflow_dispatch)

```yaml
name: Sync PostgreSQL

on:
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: mamahoos/pgsync@v2.1.2
        with:
          source: ${{ secrets.PGSYNC_SOURCE_URI }}
          target: ${{ secrets.PGSYNC_TARGET_URI }}
          quiet: "true"
```

### Dry-run (validate connectivity and command)

```yaml
      - uses: mamahoos/pgsync@v2
        with:
          source: ${{ secrets.PGSYNC_SOURCE_URI }}
          target: ${{ secrets.PGSYNC_TARGET_URI }}
          dry-run: "true"
          verbose: "true"
```

Passwords in URIs are **redacted** in dry-run/verbose pipeline output.

### Scheduled refresh (e.g. nightly staging copy)

```yaml
name: Nightly staging sync

on:
  schedule:
    - cron: "0 3 * * *"
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    environment: staging-sync   # optional: environment-scoped secrets
    steps:
      - uses: mamahoos/pgsync@v2.1.2
        with:
          source: ${{ secrets.PGSYNC_SOURCE_URI }}
          target: ${{ secrets.PGSYNC_TARGET_URI }}
          delete: "true"
          single-transaction: "true"
          quiet: "true"
```

### Schema-only migration

```yaml
      - uses: mamahoos/pgsync@v2
        with:
          source: ${{ secrets.PGSYNC_SOURCE_URI }}
          target: ${{ secrets.PGSYNC_TARGET_URI }}
          schema-only: "true"
```

### Data-only into existing schema

```yaml
      - uses: mamahoos/pgsync@v2
        with:
          source: ${{ secrets.PGSYNC_SOURCE_URI }}
          target: ${{ secrets.PGSYNC_TARGET_URI }}
          data-only: "true"
          no-clean: "true"
```

### Using environment secrets

```yaml
jobs:
  sync:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: mamahoos/pgsync@v2.1.2
        with:
          source: ${{ secrets.PGSYNC_SOURCE_URI }}
          target: ${{ secrets.PGSYNC_TARGET_URI }}
```

Define `PGSYNC_SOURCE_URI` / `PGSYNC_TARGET_URI` on the environment instead of the repository.

---

## Security

### Credential handling

- Pass URIs via **`secrets.*`** — never commit passwords to the workflow file.
- **Redaction:** dry-run and verbose modes print the pipeline to stderr with passwords replaced by `***` (`user:***@host`).
- **Logs:** progress and errors go to **stderr**; stdout is reserved for the dump pipe and is not used for user messaging in normal mode.

### Permissions

Minimal workflow permissions example:

```yaml
permissions:
  contents: read

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: mamahoos/pgsync@v2
        with:
          source: ${{ secrets.PGSYNC_SOURCE_URI }}
          target: ${{ secrets.PGSYNC_TARGET_URI }}
```

The Action does not need `contents: write` unless your workflow does other git operations.

### Target destruction

- Default `pg_dump --clean --if-exists` drops objects on the target as part of restore.
- `delete: "true"` additionally drops the entire **`public`** schema before restore.

Use separate secrets/environments for production targets and require manual approval on destructive workflows.

---

## Runners and PostgreSQL versions

| Topic | Detail |
|-------|--------|
| Default runner | `ubuntu-latest` (recommended) |
| Client install | Action installs `postgresql-client` via `apt` if binaries missing |
| Server version | `pg_dump` should be **same major or newer** than source server when possible |
| Extensions / roles | Dump uses `--no-owner --no-privileges`; role/extension setup may need manual steps |

For version-sensitive workloads, pin a runner image or pre-install a matching client major in a prior step.

---

## Outputs and logging

This composite Action defines **no GitHub outputs**. Success is implicit when the step completes.

| Mode | What you see |
|------|----------------|
| Default | Errors on stderr; success line `pgsync: ok (Ns)` unless `quiet: "true"` |
| `quiet: "true"` | Errors only |
| `verbose: "true"` | Pipeline command + `psql` output |
| `dry-run: "true"` | Pipeline that would run; exit 0 without connecting for dump |

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `pg_dump not found` | Non-Ubuntu runner without client | Use `ubuntu-latest` or install `postgresql-client` before the step |
| Connection timeout | Runner cannot reach DB | VPC / firewall / self-hosted runner |
| `password authentication failed` | Wrong secret or user | Verify secrets; test URI locally with `psql` |
| `schema-only` + `data-only` error | Both inputs true | Set only one |
| Data-only fails on missing tables | Target schema empty | Run schema-only first, or full sync without `data-only` |
| `DROP must be owner of schema` | Insufficient target privileges | Use superuser or owner role on target |
| Version mismatch warnings | Old `pg_dump` vs new server | Upgrade client or use matching major |

### Debug checklist

1. Run with `dry-run: "true"` and `verbose: "true"` — confirm pipeline and redacted URIs.
2. From the same network as the runner, test: `psql "$TARGET_URI" -c 'SELECT 1'`.
3. Pin an explicit tag (`@v2.1.2`) to rule out tag drift.
4. Check target disk space and `max_connections`.

---

## Action metadata (Marketplace)

| Field | Value |
|-------|-------|
| Name | `postgres-logical-sync` |
| Description | One-shot PostgreSQL logical sync (pg_dump \| psql) with sensible defaults |
| Icon | `database` |
| Color | `blue` |
| Category | Deployment |

Marketplace name differs from the repo name (`pgsync`) because GitHub requires a unique Marketplace slug. **Workflow `uses` remains `mamahoos/pgsync@<tag>`.**

---

## Related

- [Repository README](https://github.com/mamahoos/pgsync#readme) — CLI, Docker, tests
- [Docker image on GHCR](https://github.com/mamahoos/pgsync/pkgs/container/pgsync)
- [Releases & tags](https://github.com/mamahoos/pgsync/releases)
