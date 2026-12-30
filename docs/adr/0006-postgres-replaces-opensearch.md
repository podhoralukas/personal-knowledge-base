---
status: accepted
date: 2026-12-30
supersedes: ADR-0001
---
# Postgres with pgvector replaces OpenSearch as the system of record

The knowledge base moves off the Owner's computer to a small VPS, so that it is reachable from any device, phones included, and is no longer tied to one machine's files. OpenSearch is the obstacle: it uses about 1.35 GB of memory even when nearly empty, more than the 1 GB server has. A Postgres container with pgvector used about 45 MB in the same check. We chose Postgres with pgvector, run in our own container. It keeps the embeddings and the hybrid search; the only part we have to write ourselves is combining the keyword and vector scores, a min-max normalised average that the in-memory test storage already does.

SQLite would have been the lighter choice for one person's data, and was the recommendation. Postgres won on where this is going: a second person with their own notes and Thoughts, possibly other apps on the same database server, and the Owner's wish to practise running Postgres.

**Considered:** staying on OpenSearch (needs a server of about 4 GB, and most of its search features go unused); SQLite with FTS5 and exact vector search (no extra service and a backup is one file, but one writer at a time and no database server for other apps to share).
**Consequences:** there is a database service to run, upgrade and back up. Postgres's built-in text ranking is weaker than BM25, because it ignores how rare a word is, so BM25 comes from the `pg_textsearch` extension. That means our own small image on top of `pgvector`'s, rather than a stock one. What carries over from ADR-0001 is the model: `items` as the current view, `versions` as append-only history, and all database code behind the one storage seam. Until the move ships, the code still runs on OpenSearch.

**Owners are kept apart twice, from the first Postgres version on.** Every row carries its Owner, and the storage code is always opened for one Owner. Postgres enforces the same rule with row-level security: the app connects as a role that is neither a superuser nor the tables' owner, names the Owner in each transaction, and sees no rows at all without one. Tried on Postgres 18 with pgvector and `pg_textsearch`, keyword and vector searches still use their indexes and return only that Owner's rows. Doing this later was considered; it is cheaper while the schema is new, and a second Owner's data then never depends on the app alone.
