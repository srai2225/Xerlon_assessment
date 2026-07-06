# Part 1: Repository Analysis

## Task 1.1 — Python Repository Selection

### Language Classification

Language shares below are taken from GitHub's per-repository language breakdown (byte counts via the GitHub `/languages` API).

| Repository | Python share | Next-largest language | Strictly Python-primary? |
|---|---|---|---|
| [beetbox/beets](https://github.com/beetbox/beets) | ~96.4% | JavaScript ~3.1% | Yes |
| [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT) | ~97.5% | JavaScript ~1.0% |  Yes |
| [aio-libs/aiokafka](https://github.com/aio-libs/aiokafka) | ~93.3% | Cython ~4.9% |  Yes |
| [artefactual/archivematica](https://github.com/artefactual/archivematica) | ~83.4% | TypeScript ~8.4% |  Yes |
| [airbytehq/airbyte](https://github.com/airbytehq/airbyte) | ~48.7% | Kotlin ~42.2% |  No |

**Result:** Four repositories are Python primary : **beets, MetaGPT, aiokafka, archivematica**. **airbyte** is excluded: it is a polyglot monorepo in which Python is the plurality language but sits under 50% and is roughly co-equal with Kotlin (~42%), so it does not meet the "Python as the main language" criterion.


---

### Comparison Table — Python-Primary Repositories

| | **beets** | **aiokafka** | **archivematica** | **MetaGPT** |
|---|---|---|---|---|
| **Primary purpose / functionality** | Command-line music library manager and MusicBrainz auto-tagger. Imports audio, corrects and enriches metadata, and stores everything in a queryable local database. | `asyncio`-native client for Apache Kafka. Provides asynchronous producer and consumer APIs for publishing to and consuming from Kafka topics. | Digital-preservation system that ingests digital objects and processes them through a standards-based workflow to produce long-term-preservation archival packages. | Multi-agent LLM framework that assigns software-company roles (PM, architect, engineer, QA) to LLM agents and orchestrates them to turn a natural-language brief into project artifacts and code. |
| **Key dependencies** | `confuse` (config), `mediafile` (audio tag I/O), `jellyfish` (fuzzy string matching), `requests`, `unidecode`, `numpy`; SQLite (stdlib). Plugin extras: `pyacoustid`, `librosa`, `pylast`, `python3-discogs-client`, `Pillow`, `flask`. | `async-timeout`, `packaging`, `typing_extensions` (minimal runtime set); optional `cramjam` (lz4/snappy/zstd compression) and `gssapi` (Kerberos); Cython for compiled record parsing. | `Django` 5.2, `gunicorn`/`gevent` (serving), `gearman3` (task distribution), `elasticsearch` 8.x, `lxml` + `metsrw` (METS XML), `mysqlclient`, `bagit` (BagIt packaging), `clamav-client` (virus scan), LDAP/CAS/OIDC auth libs. | `pydantic` 2.x (typed models), LLM SDKs (`openai`, `anthropic`, `google-generativeai`, `zhipuai`), `tiktoken`, `tenacity` (retries), `fire`/`typer` (CLI), vector stores (`faiss`, `qdrant`, `lancedb`), `playwright` + `beautifulsoup4`, `nbclient`/`nbformat`. |
| **Main architecture patterns** | Plugin architecture with an event/hook system; custom lightweight ORM (`dbcore`) over SQLite; CLI subcommand pattern; library-first design (usable as an importable API). | Coroutine-based async client on `asyncio`; producer/consumer abstractions layered over a connection + wire-protocol layer; group-coordinator client for consumer rebalancing; Cython-optimized hot paths. | Django MVC; distributed microservice **pipeline** — an `MCPServer` orchestrator dispatches "micro-service" jobs to `MCPClient` workers via Gearman; workflow-driven processing with METS packaging; Elasticsearch-backed indexing. | Multi-agent orchestration; `Role` / `Action` abstractions with a shared message bus; Pydantic-typed messages; "SOP-as-code" workflow (`Code = SOP(Team)`); asynchronous agent execution. |
| **Target use case / domain** | Personal media management for music collectors; anyone wanting consistent, canonical, richly tagged audio libraries. Domain: consumer media / metadata. | Backend / data-engineering teams building event-driven and streaming systems in async Python. Domain: distributed messaging / streaming infrastructure. | Archives, libraries, museums, and other memory institutions preserving digital objects for the long term. Domain: digital preservation / GLAM. | Developers and researchers building autonomous AI software agents and multi-agent workflows. Domain: LLM agents / AI-assisted software engineering. |
| **License** | MIT | Apache-2.0 | AGPLv3 | MIT |
