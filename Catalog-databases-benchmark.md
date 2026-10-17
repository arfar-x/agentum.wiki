# Knowledge base admin and data tools: benchmark

| | |
|---|---|
| **Status** | Research note. Not a spec: it changes no requirement in [`docs/spec/knowledge-base.md`](https://github.com/arfar-x/agentflow/blob/main/docs/spec/knowledge-base.md). |
| **Date** | 2026-10-17 |
| **Question** | Which existing tool, if any, covers the kb admin panel, integrated custom data for non-engineers, and a future semantic search path, without reinventing what already exists? |
| **Source snapshots** | OpenMetadata `dcca972` (2026-10-01), Baserow `663dcc9` (2026-10-01), agentflow `main` at `fccd19f` |

## Summary

| Option | Licence (how checked) | Role here | Covers Confluence / Jira / GitLab | Custom data for non-engineers | Semantic search | Verdict |
|---|---|---|---|---|---|---|
| **kb** (current) | this repo | the catalog and the agent-facing read path | yes, three adapters | no | not yet (spec C1) | keep as the engine |
| **Baserow** | core MIT; `premium/` and `enterprise/` under their own licences (LICENSE files read) | admin and custom-data front end | Jira, GitLab, GitHub *issue* sync, but in paid `enterprise/` code; no Confluence | yes, strongest of the options | not checked | **pilot** as the front end |
| **OpenMetadata** | Apache 2.0 (LICENSE read) | a second catalog for data assets | no Confluence, Jira or GitLab source families | document entity types exist in the OSS schemas; UI behaviour not verified | claimed in release notes; not verified | **not now**; revisit only for data assets |
| **NocoDB** | changed to a Sustainable Use License in January 2026 (secondary sources only) | same role as Baserow | not checked | yes | not checked | **not recommended** |
| **Graphiti** | Apache 2.0 (LICENSE read) | graph memory and relationship queries | ingests text through an LLM | n/a | hybrid retrieval, including embeddings (secondary sources) | **not now**; a separate tool later |

## What kb needs

Taken from the spec, not from the agent definitions:

- **Sources:** Confluence, Jira and GitLab are built. An HTTP API and local files are deferred (FR-SRC-04, FR-SRC-05). Adding a source means one adapter and one config entry (FR-SRC-06).
- **Human corrections:** overrides that survive every sync (FR-OVR-06), `exclude` without touching the source (FR-OVR-04), and discovery that proposes sources disabled for review (FR-CFG-06, AS-07).
- **Operations:** a gap log of searches that found nothing (FR-SRCH-07), a record of every sync run with its counts and error (FR-SCH-04), and a `check` command that names the dependency that is not ready (FR-CLI-05).
- **Constraints:** the query path is read-only and least-privilege (FR-MCP-01, NFR-DEP-05). `domain/` and `application/` do no I/O (NFR-ARC-01). Restricted material is never catalogued (C4). Source documents and model output are data, never instructions (C5).

What an admin panel would need to do with that: edit the source list, record and clear overrides, review the gap log and sync history, and trigger a sync. None of that requires the admin tool to write to `kb-db` directly.

## Baserow

**Licence.** The core is MIT. The `premium/` and `enterprise/` directories each carry their own licence, and the repository's top-level LICENSE says so (checked at `663dcc9`).

**What is in the free core** (under `backend/src/baserow/`):

- PostgreSQL data sync, in `contrib/database/data_sync/postgresql_data_sync_type.py` (changelog 1.29.0). A sync can be triggered manually through the data-sync API's `{data_sync_id}/sync/async/` endpoint.
- Webhooks, in `api/webhooks/`.
- An MCP server, in `api/mcp/` and `contrib/database/mcp/`.

**What is paid** (under `enterprise/`):

- Jira, GitLab, GitHub and HubSpot data sync (`enterprise/backend/src/baserow_enterprise/data_sync/`).
- Periodic (scheduled) data sync. Its API docstring says "This is an **enterprise** feature."
- SSO, audit log and role management.

**Gaps and risks:**

- No Confluence source exists in any tier that was checked.
- `BASEROW_PREVENT_POSTGRESQL_DATA_SYNC_CONNECTION_TO_DATABASE` defaults to `true` (`backend/src/baserow/config/settings/base.py`). It blocks syncs into Baserow's own database. `kb-db` is a separate instance, so it is not affected, but confirm this on the deployment.
- The PostgreSQL sync mirrors rows one way, from the database into a Baserow table. Overrides written in Baserow therefore need a designed path back into kb (see Recommendation). Nothing in the sync writes back.
- Without the enterprise tier there is no scheduled sync. kb's scheduler can trigger the manual sync endpoint after each run instead.
- The free tier has no SSO, roles or audit log. Each Baserow user needs their own login.

**Not verified:** self-hosted premium pricing. The pricing page was unreachable from this environment, and the figures in the earlier discussion came from search summaries.

## OpenMetadata

**Licence.** Apache 2.0 (LICENSE read at `main`).

**Deployment footprint.** The quickstart is `docker/docker-compose-quickstart/docker-compose-postgres.yml` at `dcca972`:

- The OpenMetadata server, `docker.getcollate.io/openmetadata/server:2.0.0-SNAPSHOT`, with a 1 GB heap (`OPENMETADATA_HEAP_OPTS`).
- Elasticsearch `9.3.0`, with a 1 GB heap (`ES_JAVA_OPTS`).
- Its own PostgreSQL, `docker.getcollate.io/openmetadata/postgresql:2.0.0-SNAPSHOT`.
- An ingestion container, `docker.getcollate.io/openmetadata/ingestion:2.0.0-SNAPSHOT`.

Two points to check before any adoption. The quickstart pins `SNAPSHOT` images rather than a release tag. And the images come from Collate's registry, not from the open-source project's own registry.

**Connectors.** The source families under `ingestion/src/metadata/ingestion/source/` are databases, dashboards, pipelines, messaging, drives (Google Drive and SFTP), APIs, ML models, storage, and an MCP connector. There is no Confluence, Jira or GitLab family.

**Document-like entities.** The OSS schemas under `openmetadata-spec/src/main/resources/json/schema/entity/` include `data/article.json`, `data/page.json`, `data/contextFile.json`, `context/contextMemory.json` and `docStore/document.json`. So the knowledge side exists in the open-source schema. Whether the UI and its workflows are usable without Collate was not verified.

**Claims from secondary sources, not verified against the repository:**

- The MCP server is enabled by default.
- Semantic search uses embeddings through OpenSearch, with Bedrock, OpenAI, Azure OpenAI, Google and Anthropic providers.
- The docs site was unreachable, so these come from the GitHub release page and third-party summaries.

**Conflicting sources on Knowledge Center.** A 2024 Collate post calls Knowledge Center Collate-only. A later release summary says Context Center replaced it in 2.0.0. This was not resolved.

**Why not as kb's replacement.** OpenMetadata catalogues data assets: tables, pipelines, dashboards and models. kb catalogues documents that are read live from their source. Adopting OpenMetadata means rebuilding the three adapters inside its ingestion framework, losing kb's text normalization for Persian and Arabic (FR-TXT-01), and running a Java server plus Elasticsearch next to kb's small Python services.

## NocoDB

**Licence.** Changed from AGPL-3.0 to a Sustainable Use License on 2026-01-09, according to secondary sources only (search summaries and a community forum). The repository was unreachable, so the exact terms were not read. Check them before any adoption.

**Why not.** Its headline feature is two-way editing of an external PostgreSQL database. Used against `kb-db`, that would let a write skip kb's validation and leave `entry_search` stale. The spec's rule that derived data is rebuilt from `entry` and `entry_override` (migration 001) would be broken.

## Graphiti

**Licence.** Apache 2.0 (LICENSE read at `main`).

**Fit.** Graphiti builds a temporal knowledge graph by running an LLM over each piece of ingested text, and stores the extracted facts in a graph database (Neo4j, FalkorDB, Kuzu or Neptune, per secondary sources). kb does the opposite on purpose: it stores pointers, and agents read the live document with the user's own credentials (G2, C3). Graphiti would also copy permissioned content into a shared graph, which conflicts with C4.

Graphiti becomes relevant when relationship questions appear ("what depends on this service?"). Spec §11 already expects a graph source, and that would be a separate tool beside kb.

## Semantic search, as a kb change

**What already exists.**

- Postgres `kb-db` runs `pgvector/pgvector:0.8.0-pg15-trixie`, so the extension is available on the current image.
- Ranking already fuses several result lists (`kb/src/kb/domain/ranking.py`), and the spec already reserves a place for hybrid retrieval behind the store port (Q2).
- `.env.example` already requires `RAG_EMBEDDINGS_MODEL` for `rag_api`. Whether the endpoint serves a multilingual embeddings model is not known.

**What would change in the spec first.** C1 ("no embeddings model"), G4, FR-SRCH-09 ("search MUST NOT call a model"), and NFR-PRF-02 ("no waiting on any external system other than the catalog database"). Search would call an embeddings endpoint, never a generative model, and would fall back to text-only search on timeout.

**Gate.** The spec's §12 evaluation: about 30 real questions, counting how many return the right entry in the top three. Build embeddings only if that shows text search missing cross-language matches that embeddings would catch.

**Overlap to check first.** `specs/001-kb-raw-content/` on `main` is an open Spec Kit change to the kb module. Check its scope before writing a semantic-search spec, to avoid two changes touching the same store port.

## Recommendation

1. **Keep kb** as the catalog and the only agent-facing surface. Keep the read-only MCP tools.
2. **Pilot Baserow as the admin and custom-data front end.** Baserow tables would hold custom data and overrides. kb would read them through its own API, and never write to `kb-db` directly. This needs a spec change first, since it adds a source kind and an override path.
3. **Semantic search:** write the spec change, then run the 30-question evaluation, then decide.
4. **Do not adopt OpenMetadata or NocoDB now.** Revisit OpenMetadata only when data assets need cataloguing.
5. **Graphiti: not now.** Revisit with a concrete relationship question.

## Open decisions

1. Do non-engineers need to write custom data soon? If yes, pilot Baserow.
2. Are separate Baserow logins acceptable without paying for SSO?
3. Is `RAG_EMBEDDINGS_MODEL` a real multilingual model on the deployed endpoint?
4. Do data assets (databases, pipelines, dashboards) need cataloguing? Only that makes OpenMetadata relevant.

## Not verified

- OpenMetadata's semantic search and MCP claims, and the status of Context Center without Collate.
- NocoDB's licence terms, from the repository.
- Baserow's self-hosted premium pricing.
- Graphiti's backend requirements, from secondary sources.
- Whether the vLLM endpoint serves any embeddings model.

## Sources

- OpenMetadata repository, `dcca972`: [docker-compose quickstart](https://github.com/open-metadata/OpenMetadata/blob/dcca972/docker/docker-compose-quickstart/docker-compose-postgres.yml), [ingestion sources](https://github.com/open-metadata/OpenMetadata/tree/dcca972/ingestion/src/metadata/ingestion/source), [entity schemas](https://github.com/open-metadata/OpenMetadata/tree/dcca972/openmetadata-spec/src/main/resources/json/schema/entity), [LICENSE](https://github.com/open-metadata/OpenMetadata/blob/main/LICENSE)
- OpenMetadata release page: [github.com/open-metadata/OpenMetadata/releases](https://github.com/open-metadata/OpenMetadata/releases)
- Baserow repository, `663dcc9`: [enterprise/LICENSE](https://github.com/baserow/baserow/blob/663dcc9/enterprise/LICENSE), [enterprise data sync](https://github.com/baserow/baserow/tree/663dcc9/enterprise/backend/src/baserow_enterprise/data_sync), [core data sync](https://github.com/baserow/baserow/tree/663dcc9/backend/src/baserow/contrib/database/data_sync), [settings](https://github.com/baserow/baserow/blob/663dcc9/backend/src/baserow/config/settings/base.py)
- Graphiti: [LICENSE](https://github.com/getzep/graphiti/blob/main/LICENSE), [MCP server README](https://github.com/getzep/graphiti/blob/main/mcp_server/README.md)
- NocoDB licence, secondary: [nocodb.com/docs/self-hosting/license](https://nocodb.com/docs/self-hosting/license), [Cloudron forum](https://forum.cloudron.io/topic/14918/heads-up-nocodb-is-no-longer-open-source.)
- This repository: [`docs/spec/knowledge-base.md`](https://github.com/arfar-x/agentflow/blob/main/docs/spec/knowledge-base.md), [`kb/migrations/001_initial.sql`](https://github.com/arfar-x/agentflow/blob/main/kb/migrations/001_initial.sql), [`docker-compose.yml`](https://github.com/arfar-x/agentflow/blob/main/docker-compose.yml), [`specs/001-kb-raw-content/`](https://github.com/arfar-x/agentflow/tree/main/specs/001-kb-raw-content)