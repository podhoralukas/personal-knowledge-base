# Plan: Postgres, then hosting

Accepted by the Owner on 2026-12-30; nothing here is built yet. The reasons are in [ADR-0005](adr/0005-summary-files-are-the-record-for-sessions.md), [ADR-0006](adr/0006-postgres-replaces-opensearch.md) and [ADR-0007](adr/0007-hosted-behind-cloudflare-access.md); the terms are in [CONTEXT.md](../CONTEXT.md).

## Stage 1: Postgres, still on the Owner's computer

1. Delete the old `/ui` pages (`kb/ui.py`, `kb/templates`, their static files and tests). The React app already covers everything they do. `/` and `/open/items/{id}` fall back to `/ui` today and need another answer when `web/dist` is not built.
2. Our own Postgres 18 image with pgvector and `pg_textsearch`, every version pinned.
3. The schema, with Alembic. Every row carries its Owner, ids are unique per Owner, and each Owner has their own Taxonomy and Taxonomy version counter. The storage code is opened for one Owner, and row-level security enforces the same in Postgres. Tests use two Owners.
4. The Postgres storage behind the existing storage seam, replacing OpenSearch's. Hybrid ranking stays an even split between keyword (BM25) and vector scores, min-max normalised.
5. A Note field in the add dialog's "Capture a URL" tab; `POST /capture` already accepts `note`. Writing a Thought there already works.
6. A migration command from OpenSearch to Postgres for one Owner: Items, Versions, Taxonomy, Annotations and the stored embeddings, with a count comparison at the end. No LLM calls. The Owner runs it.
7. Mock data for development and for the server trial.
8. OpenSearch is removed completely, once the Owner has checked the migrated data.

Crawl4AI, the Summary Files and `projects.yaml` stay as they are.

## Stage 2: hosting, for the Owner only

1. First, check that Access's signed header reaches the app on service token requests, and which claims it has. If it doesn't, the sign-in for programs is reopened.
2. Sign-in as in ADR-0007. The extension and the MCP configuration send the service token's headers. Access answers CORS preflight requests with 403 unless configured, which the extension runs into.
3. A deploy script of this repo's own: build the server's image on the Owner's computer, try it there with mock data, send the same image to prod. No server addresses or secrets in the repo. Only the Owner runs it.
4. Memory limits: about 350 MB for the app and 200 MB for Postgres to start with, adjusted after measuring.
5. Backups: a database dump every 6 hours, kept for 30 days; the Owner's computer fetches the dumps and the Summary Files hourly into a synced folder; an outside check emails the Owner when backups stop.
6. A trial with mock data, one test restore included. Everything on the server is disposable until the switch.
7. The switch: the Owner recovers missing Summary Files (any still missing are written from the database), deletes what should not be on a server, and moves everything in one go. After that the server holds the only real copy.

Postgres is upgraded only on purpose: small updates with a normal deploy, a new major version by dump and restore, tried locally first.

## Stage 3: a second Owner

Their own login and an empty knowledge base, nothing shared. The administrator pays for their LLM calls, under a spending limit set at the provider, and tells them that an administrator can technically read their data.

## Not now

The phone's Share menu; chat apps such as claude.ai as clients (Access's Managed OAuth could do it); sharing between Owners; staging on the server.

## Found while trying it out

Tried in throwaway containers with Postgres 18, pgvector 1.0.0 and `pg_textsearch` 1.7.0, on made-up rows:

- `pg_textsearch` needs `shared_preload_libraries=pg_textsearch`. Its `memory_limit` defaults to 2 GB; 32 MB worked.
- A text search configuration of `unaccent` plus `simple` makes "clanek" match "Článek". Name it with its schema in the index.
- Scoring several fields with `bm25_query` fails when Postgres doesn't use the index, as on small tables. One generated column, with the title twice, and a single-field index worked.
- Its word statistics cover all Owners' rows, which affects ranking only slightly.
- Row-level security with `FORCE`, and a policy on a setting made per transaction with `SET LOCAL`, works with both index types: only the Owner's rows come back, none without an Owner, and writing another Owner's row is refused. The app must not connect as a superuser, which bypasses it.
- The Owner filter runs after the index has picked its rows. An approximate vector index can therefore return too few rows for an Owner with a small share of the table; that case was not tried.
