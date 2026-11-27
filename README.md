# d-migrate MCP (HTTP)

**English** | [Deutsch](README.de.md)

## What is d-migrate MCP (HTTP)?

A local Docker Compose setup that runs the
[d-migrate](https://github.com/pt9912/d-migrate) MCP server (HTTP
transport) against real Postgres, SQL Server, MySQL, Oracle and SQLite/SpatiaLite
test databases — d-migrate's five supported dialects — and registers it
project-scoped in Claude Code (`.mcp.json`). For anyone who wants to call
d-migrate's schema/data tools as MCP tools from a Claude Code session
without building/installing d-migrate by hand or wiring up connections and
state manually.

## What can I do today?

- `make up` starts the test databases and the MCP server; it's then
  reachable at `http://127.0.0.1:8787/mcp`.
- Once you approve the project-scoped `.mcp.json` server in Claude Code,
  24 tools are available (`schema_validate`, `schema_reverse_start`,
  `data_profile_start`, `job_status_get`, …).
- `schema_reverse_start` against any of the five wired-up connections
  (`local_pg`, `local_mssql`, `local_mysql`, `local_sqlite`,
  `local_oracle`) returns
  `SUCCEEDED` with an artifact — verified via live tool calls against all
  five.
- A running job survives `docker compose restart d-migrate-mcp` —
  server-state lives in Postgres, not in-memory; verified (job created
  before a restart, `job_status_get` returns the same status afterwards).
- `policy-rules.yaml` lets read-only/planning `*_start` tools through;
  write tools stay blocked without an approval (`policy:no-rule` with no
  rule, `challenge` with one) — both checked against live tool calls.

## Why d-migrate MCP (HTTP)?

The MCP server on its own (no connection config, no policy file, no
server-state) starts in seconds, but can then only work against schema
files — any tool that touches a real database either has nothing to
resolve (no registered connection) or gets rejected by the fail-closed
policy. The alternative would be wiring that up by hand every time. This
repo bundles the minimum needed once, locally, without the full auth
infrastructure (`jwt-jwks`) that's only needed for non-loopback operation.

## Core idea

As little configuration as possible, but enough to make real DB tools
usable: every extra file or service (`.d-migrate.yaml`,
`policy-rules.yaml`, the Postgres/SQL Server/MySQL/Oracle containers) exists
only because some concrete tool would otherwise fail to run — not
speculatively.

## What makes it trustworthy?

- **Auth boundary:** `--auth-mode disabled` is strictly loopback-only on
  the server side (boot validation rejects a non-loopback bind, no silent
  fallback) — [Administrationshandbuch §9.1](https://github.com/pt9912/d-migrate/blob/main/docs/user/administrationshandbuch.md#9-sicherheit).
- **Policy:** without a matching rule in `policy-rules.yaml`, every
  `*_start` job is `Deny` by default (`policy:no-rule`), fail-closed —
  [Administrationshandbuch §6.7](https://github.com/pt9912/d-migrate/blob/main/docs/user/administrationshandbuch.md#67-policy-gesteuerte-datenoperationen).
- **Persistence:** server-state lives in the Postgres schema
  `dmigrate_state` (Flyway-migrated), not in-memory — verified by a job
  surviving a container restart, not just claimed.
- **Canonical sources:** [Anwenderhandbuch](https://github.com/pt9912/d-migrate/blob/main/docs/user/anwenderhandbuch.md),
  [Administrationshandbuch](https://github.com/pt9912/d-migrate/blob/main/docs/user/administrationshandbuch.md),
  [MCP server spec](https://github.com/pt9912/d-migrate/blob/main/spec/mcp-server.md)
  in the d-migrate repo — this README points to them, it doesn't
  duplicate them.

---

- **Host prerequisites:** `docker` (with Compose v2), `jq`, `curl` and
  **bash ≥ 4** (the scripts use associative arrays; all three scripts check this
  and abort with a clear message on bash 3, e.g. macOS's default `/bin/bash`).
  Everything else runs *inside images* — the DB clients and `sqlite3` in the
  Compose containers and in `tools/harness-tools`, the matrix's Python check in
  the `py` stage of the same Dockerfile. No host python, no host DB client, and
  nothing is written outside the repo.

## Setup (after cloning)

1. **Docker + Docker Compose v2 and bash ≥ 4** required (bash 3 — macOS's
   `/bin/bash` — fails on the scripts' associative arrays; use Homebrew's
   `bash`). `network_mode: host` (used so
   the container can bind loopback yet stay reachable from the host) is
   **Linux-only** — this setup does not work as-is on macOS/Windows Docker
   Desktop.
2. Ports must be free on the host: `8787` (MCP), `5433` (Postgres, see
   `PG_PORT`), `1433` (SQL Server, see `MSSQL_PORT`), `3306` (MySQL, see
   `MYSQL_PORT`) and `1521` (Oracle, see `ORACLE_PORT`) in `.env` — pick
   others if they collide with something else you have running. SQLite
   has no port; it's a file under `./sqlite-data`.
3. `cp .env.example .env` and set real passwords — `POSTGRES_PASSWORD`,
   `MSSQL_SA_PASSWORD`, `MYSQL_ROOT_PASSWORD` and `ORACLE_PASSWORD` each
   have to stay in sync with the password embedded in the matching
   `D_MIGRATE_LOCAL_*_URL` (same file, two places each; there's no
   variable substitution across them). `MSSQL_SA_PASSWORD` must meet SQL
   Server's complexity rule (8+ chars, 3 of 4 categories); all four DB
   passwords should avoid URL-reserved characters (`@ : / ? # %`) so they
   don't need percent-encoding in the URL. `.env` is gitignored, never
   committed.
4. `make up` — pulls `ghcr.io/pt9912/d-migrate:1.16.0-native`,
   `postgis/postgis:18-3.6` (PostgreSQL 18 + PostGIS 3.6),
   `mcr.microsoft.com/mssql/server:2022-latest`,
   `mysql:8.4` and `gvenzl/oracle-free:23-faststart` (all four DB images
   digest-pinned), starts them,
   waits for them to be healthy, runs a one-shot `mssql-init` step that
   creates the `dmigrate` database (SQL Server's default `master`
   database is deliberately not used as the target; MySQL creates its
   `dmigrate` database itself via `MYSQL_DATABASE`; Oracle's `dmigrate`
   app user is created on first boot of the `oracle` service), then
   starts the MCP server (registers `local_pg`, `local_mssql`,
   `local_mysql`, `local_sqlite`, `local_oracle`, migrates the
   `dmigrate_state` schema). The first Oracle boot takes a few minutes.
5. Open this project in Claude Code. `.mcp.json` is checked in but
   **untrusted by default** — Claude Code shows the `d-migrate` server as
   "⏸ Pending approval" until you approve it once (`claude mcp list` /
   the `/mcp` prompt). New tools only show up in a *fresh* Claude Code
   session started after approval.
6. `./state` (file-backed MCP artifacts), `./sqlite-data` (the SQLite
   file, created on first use) and the Docker volumes (`pg-data`,
   `mssql-data`, `mysql-data`, `oracle-data`) are created on first run,
   gitignored, and local to your machine — a fresh clone starts with
   empty state.

## How it's wired

- **Auth**: `--auth-mode disabled` — strictly loopback-only (`127.0.0.1`).
- **MCP state dir**: `./state`, bind-mounted into the container and owned
  by the host user (`.env` sets `UID`/`GID`) — holds file-backed upload
  segments and artifact content.
- **Container environment**: the MCP container gets only the five
  `D_MIGRATE_LOCAL_*_URL` values plus the Postgres user/password for the
  server-state block — not the whole `.env` (no SA/root/Oracle passwords).
- **DB connections** (all `.d-migrate.yaml`, tenant `default`): local
  Postgres (`postgis/postgis:18-3.6`, `127.0.0.1:${PG_PORT:-5433}`) as
  `local_pg`; local SQL Server
  (`mcr.microsoft.com/mssql/server:2022-latest`,
  `127.0.0.1:${MSSQL_PORT:-1433}`, database `dmigrate`) as `local_mssql`;
  local MySQL (`mysql:8.4`, `127.0.0.1:${MYSQL_PORT:-3306}`, database
  `dmigrate`) as `local_mysql`; a SQLite file at `./sqlite-data/local.db`
  (created on demand, `?spatialite=true` loads `mod_spatialite`, already
  bundled in the d-migrate runtime image) as `local_sqlite`; local Oracle
  (`gvenzl/oracle-free:23-faststart`, `127.0.0.1:${ORACLE_PORT:-1521}`,
  FREEPDB1, app user `dmigrate`) as `local_oracle` (first boot creates the
  user and takes a few minutes; readiness is polled via the image's
  `healthcheck.sh`).
- **Server-state**: jobs, quotas, idempotency, schema/artifact stores are
  JDBC-backed in the same Postgres, schema `dmigrate_state`
  (`server.state` in `.d-migrate.yaml`, `migrations.auto: true`).
- **Policy**: `policy-rules.yaml` allows read-only/planning `*_start`
  tools for tenant `default`; write tools (`data_import_start`,
  `data_transfer_start`, `testdata_execute`,
  `procedure_transform_execute`) require an approval
  (`mcp approval-grant issue`).

## Usage

```bash
make up        # start (test databases, then d-migrate-mcp)
make down      # stop
make down-v    # stop and drop ALL db volumes (pg/mssql/mysql/oracle)
make smoke     # round-trip smoke test (see below)
make logs      # tail logs
make restart   # restart d-migrate-mcp — pick up .d-migrate.yaml / policy-rules.yaml edits
```

## Round-trip smoke test

`make smoke` drives a full cross-dialect round trip against the running
stack (see `scripts/roundtrip-smoke.sh`): it seeds `local_pg` from a fixed
repro schema (CHECK constraints, computed column, UNIQUE on unbounded TEXT,
FKs with RESTRICT/NO ACTION, enum type, view, a type table with
json/jsonb, interval, uuid, xml, bytea, char, smallint, real and arrays,
plus nullable PostGIS geometry), reverses all five
connections, generates DDL into all five dialects, applies it with the
native clients (sqlcmd/mysql/sqlite3/sqlplus — the MCP tools have no
"apply" path), re-reverses and compares everything back. It asserts the
version-bound expectation matrix in `scripts/roundtrip-expectations.env`
(`GEN_*` = `schema_generate` status/skippedCount, `COMPARE_*` = finding
counts vs. the PG reverse) plus the version-independent rule that no
unchanged FK may surface as a compare finding.

The SQLite leg runs in the small helper image `tools/harness-tools`
(`make harness-tools`; sqlite3 + mod_spatialite); the matrix's Python type
check uses the `py` stage of the same file
(`make harness-tools` builds both) — the host has no
SpatiaLite extension and the d-migrate runtime image ships no sqlite3 CLI.
The smoke builds it automatically if it is missing.

When a new d-migrate version legitimately changes the numbers (e.g. the
upstream fix for Oracle's skipped-object undercount raises `GEN_ORACLE_SKIPPED`
from 3 to 5), review the diff deliberately and re-pin with
`make smoke UPDATE=--update-expectations` — after review, not blind.

```bash
make smoke                          # run, compare against expectations
make smoke UPDATE=--update-expectations   # re-pin after reviewed changes
```

## Type matrix

`make type-matrix` is a separate, wider probe: each dialect gets a seed with
its *native* types (`scripts/types/*.sql` — including dialect quirks such as
`sql_variant`, `rowversion`, `money`, `year`/`set`/`enum`, `XMLTYPE`,
`ROWID`, `SDO_GEOMETRY`, SpatiaLite geometries), that schema is reversed and
generated into all four other dialects, applied there, re-reversed and
compared. The output is a 5×5 finding matrix plus the finding codes per
cell — the systematic counterpart to the smoke's fixed repro.

It empties all five test databases while it runs — the four containers and
the SQLite file (a reverse carries the
whole schema surface, so leftovers would collide on apply) and leaves them
empty; the next `make smoke` rebuilds everything. The SQLite legs run in the
same helper image as the smoke.

```bash
make type-matrix          # 5x5 run, cleans up afterwards
make type-matrix KEEP=--keep   # leave the applied tables in place
```

A latency benchmark against the MCP server lives in
`scripts/mcp-bench.sh` (`--restart` also measures cold start; useful when
comparing the JVM and native images).

## Docs

- [Anwenderhandbuch](https://github.com/pt9912/d-migrate/blob/main/docs/user/anwenderhandbuch.md)
- [Administrationshandbuch](https://github.com/pt9912/d-migrate/blob/main/docs/user/administrationshandbuch.md)
- [MCP server spec](https://github.com/pt9912/d-migrate/blob/main/spec/mcp-server.md)

## Upgrading an existing checkout

Two stack changes are **not** drop-in for an existing `pg-data` volume:

- The Postgres image moved from `postgres:17.10-trixie` to
  `postgis/postgis:18-3.6` (a **major** version bump). PostgreSQL refuses to
  start on a data directory from an older major version, so the container
  restart-loops and `make up` never becomes healthy. Recreate the volume
  first: `make down-v` (this drops **all four** DB volumes — `pg-data`,
  `mssql-data`, `mysql-data`, `oracle-data`; the test databases are rebuilt
  from the seeds on the next run).
- PG 18 expects the volume at `/var/lib/postgresql` (without `/data`); the
  compose file already mounts it there.

If you already have a running volume: `make down-v && make up`. The PostGIS
extension and the `search_path` entry are created by
`postgres-init/01-postgis.sh`, which the postgres entrypoint only runs on a
**fresh** volume — with a pre-existing volume, create them by hand or
recreate the volume (the smoke and the type matrix now assert the geometry
metadata is readable and fail loudly if it is not).

## Upgrading

Bump the image tag in `docker-compose.yml` (pinned to `1.16.0-native`; the
same tag without `-native` is the JVM image, needed e.g. for DEBUG logging),
then `make up`. The four DB images are pinned by digest as well: re-pin them
deliberately (the compare numbers in the expectation matrix depend on what
the servers return on reverse), then run `make smoke` and review the diff.

For production/multi-host use, switch `--auth-mode` to `jwt-jwks` (see
spec §6.2) instead of binding non-loopback with auth disabled.
