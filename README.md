# EKE Ops

**Enterprise Knowledge EvalOps** is a platform under development for building, securing and evaluating AI assistants over enterprise documents. It compares retrieval and agent approaches while enforcing access rules wherever knowledge is read or exposed.

> **Status:** Phases 2–5 (retrieval, evaluation, agent, background runs, traces and the evaluation dashboard) are implemented; production authentication from Phase 1 remains. The API supports demo identity, permission-aware document reads, keyword search with cited extractive answers, image OCR and audit records. An MCP server exposes these as tools that act for the signed-in user. The OCR workspace converts PDFs and images through the Markdown API. The GPU Compose override enables local MinerU inference. Retrieval experiments run the demo dataset with `uv run eke-ops-eval` and report Recall@K, MRR, nDCG, citation quality and access violations. Search supports keyword, dense (Qdrant with local fastembed embeddings) and hybrid retrieval, and every dense candidate is rechecked against the access policy. A bounded knowledge agent (`/agent/ask`, MCP `ask_agent`) answers multi-part questions and may cite only evidence its tools returned for the user. Experiment runs can be queued for the worker. Every search, chat and agent request leaves an access-aware trace, and an evaluation dashboard compares runs per case. An ERP modelled on ERPNext covers the selling, buying, stock and accounting cycle: submittable documents, double-entry and stock ledgers, and financial reports (see [the backend README](EKE-Server/README.md#erp)). Production authentication is planned. See [PLAN.md](PLAN.md) and [architecture.md](architecture.md).

## Contents

- [UI preview](#ui-preview)
- [Architecture](#architecture)
- [Repositories](#repositories)
- [Get started](#get-started)
  - [Run the UI on its own](#run-the-ui-on-its-own)
  - [Document and knowledge workflows](#document-and-knowledge-workflows)
- [Chat load test](#chat-load-test)
- [OCR libraries](#ocr-libraries)
- [Demo authentication and document access](#demo-authentication-and-document-access)
- [Mock data](#mock-data)
- [Work with the repositories](#work-with-the-repositories)
- [Design](#design)

## UI preview

| Sign in | Knowledge assistant |
| --- | --- |
| ![Sign-in form beside the reading room background](docs/images/ui-login.png) | ![Authenticated conversation with document citations](docs/images/ui-chat.png) |
| **Workspace overview** | **Cited document** |
| ![Authorized document metrics](docs/images/ui-dashboard.png) | ![Document revision opened from an answer](docs/images/ui-chat-source.png) |
| **ERP** | **Evaluation** |
| ![Submitted sales order with its next documents](docs/images/ui-erp.png) | ![Two retrieval runs compared metric by metric](docs/images/ui-evaluation.png) |

These screenshots show the UI connected to FastAPI and an isolated PostgreSQL database containing synthetic documents and demo ERP records. The workspace navigation sits in a vertical sidebar on the right. See the [PDF OCR example](docs/images/ui-ocr.png), [PDF citation example](docs/images/ui-pdf-chat.png) and [full interface gallery](https://github.com/vantoan2905/EKE-UI/blob/dev/README.md#interface-preview).

## Architecture

The diagrams below show what exists today and, where marked, what is planned. Solid boxes and arrows are implemented; dashed ones are planned. More flows (RBAC/ABAC decisions, background jobs, the agent loop) are in [architecture.md](architecture.md).

### Components

How the eight repositories fit together.

```mermaid
flowchart LR
    Browser([Browser])
    Agent([MCP client / AI agent])

    subgraph Product
        UI[EKE-UI<br/>React workspace]
        API[EKE-Server<br/>FastAPI]
        DB[(EKE-Infra<br/>PostgreSQL)]
    end

    subgraph OCR
        SDK[EKE-Skd<br/>OCR SDK]
        LOCAL[EKE-Lib-local<br/>Tesseract, PaddleOCR, Marker]
        APIS[EKE-Lib-APIs<br/>remote OCR APIs]
        CORE[EKE-Core<br/>OCR processing core]
    end

    MCP[EKE-MCP-Server<br/>authorized tools]

    Browser --> UI -->|"/api"| API --> DB
    SDK --> CORE --> LOCAL
    CORE -.-> APIS
    Agent -->|Bearer token| MCP
    MCP -->|same token| API
    API -->|OCR| SDK
    API -.->|ingestion| SDK

    classDef planned stroke-dasharray: 5 5
    class APIS planned
```

### Deployment with Docker Compose

Services and networks started by `docker compose up` in this repository. Ports are the defaults and bind to `127.0.0.1`.

```mermaid
flowchart LR
    Browser([Browser])

    subgraph EN["eke-network"]
        FE["frontend<br/>static UI, proxies /api<br/>:5173 → 80"]
        API["api<br/>FastAPI<br/>:8000"]
    end

    subgraph DN["database-network"]
        PG[("postgres 17<br/>:5433 → 5432")]
        INIT["db-init<br/>creates or copies database"]
        MIG["migrate<br/>Alembic migrations"]
    end

    VOL[("volume<br/>eke-ops_postgres_data")]

    Browser -->|"http://127.0.0.1:5173"| FE
    Browser -->|"http://127.0.0.1:8000/docs"| API
    FE -->|"API_UPSTREAM api:8000"| API
    API -->|COMPOSE_DATABASE_URL| PG
    PG --- VOL
    INIT -->|after postgres is healthy| PG
    MIG -->|after db-init completes| PG
    MIG -. api starts after migrate succeeds .-> API
```

### Backend layers

Each request passes the JWT guard, then a controller, a service that applies the authorization policy, and a repository.

```mermaid
flowchart TB
    REQ([HTTP request]) --> ROUTES["api/<br/>routes: /api/v1 and unversioned"]
    ROUTES --> GUARD["infrastructure/auth/guard<br/>JWT check, @public routes skip it"]
    GUARD --> CTRL["modules/*/controller<br/>resolves the principal via modules/user"]
    CTRL --> SVC["modules/*/service<br/>use cases"]
    SVC --> POLICY["modules/identity/policy<br/>@authorize(action): RBAC + ABAC"]
    SVC --> AUDIT["modules/identity/audit<br/>record_decision"]
    SVC --> REPO["modules/*/repository"]
    REPO --> ORM["infrastructure/db<br/>SQLAlchemy models, session"]
    AUDIT --> ORM
    ORM --> PG[("PostgreSQL<br/>eke_dev schema")]

    subgraph MOD["modules"]
        CTRL
        SVC
        REPO
    end
```

Modules today: `authentication` (register, login, sessions, password reset), `user`, `knowledge` (documents) and `identity` (principal, policy, audit).

### Reading a document

Authorization runs before any document text is loaded, and every decision is audited. A document the user may not read is reported as not found, so its existence is not revealed.

```mermaid
sequenceDiagram
    actor U as User
    participant API as EKE-Server
    participant G as JWT guard
    participant I as user module
    participant K as knowledge service
    participant P as identity policy
    participant DB as PostgreSQL

    U->>API: GET /api/v1/documents/{id}<br/>Authorization: Bearer token
    API->>G: verify token and session
    G->>DB: session
    opt missing, invalid or expired token
        G-->>U: 401
    end
    API->>I: resolve principal from account
    I->>DB: linked user: organization, role,<br/>departments, projects
    opt account not linked to a user
        I-->>U: 403
    end
    API->>K: read_document(id, principal)
    K->>DB: document metadata
    K->>P: authorize document:read<br/>role, tenant, workspace, classification,<br/>department, project
    alt allowed
        K->>DB: chunks
        K->>DB: audit event: allowed
        K-->>U: 200 document with chunks
    else denied
        K->>DB: audit event: denied with reason
        K-->>U: 404 not found
    end
```

### OCR SDK

```mermaid
sequenceDiagram
    participant App as Application
    participant SDK as EKE-Skd
    participant Core as EKE-Core
    participant Lib as EKE-Lib-local

    alt Direct Python integration
        App->>Core: recognize(path)
    else SDK integration
        App->>SDK: recognize(path) or recognize_async(path)
        SDK->>Core: recognize(path) or recognize_async(path)
    end
    alt PDF
        Core->>Lib: PDFPasser(path).extract_text()
    else Image
        Core->>Lib: Tesseract or PaddleOCR recognize(path)
    end
    Lib-->>Core: OCRResult with md and json
    alt Direct Python integration
        Core-->>App: Same OCRResult
    else SDK integration
        Core-->>SDK: Same OCRResult
        SDK-->>App: Same OCRResult
    end
```

### Planned platform

```mermaid
flowchart LR
    U[User or agent] --> API[Authenticated API / MCP server]
    API --> P[Authorization policy]
    P --> R[Authorized retrieval]
    R --> K[(Documents and indexes)]
    R --> A[Answer with citations]
    API --> E[Evaluation and traces]
    P --> L[Audit events]
```

The planned stack is a Python modular monolith with Qdrant for vector search, BM25 for keyword search and optionally Neo4j for graph retrieval. An MCP server will expose authorized tools, and an agent will plan tool use and write cited answers. These choices may change; details and decisions are in [architecture.md](architecture.md).

## Repositories

This repository coordinates eight Git submodules. Each has its own source, history, branches and GitHub repository; this repository records which commit of each belongs together.

| Directory | Role | Status |
| --- | --- | --- |
| [`EKE-UI`](https://github.com/vantoan2905/EKE-UI) | Frontend | React workspace for OCR, document review, cited chat, knowledge graphs and access management, and an authenticated workspace overview |
| [`EKE-Server`](https://github.com/vantoan2905/EKE-Server) | Backend | FastAPI services for demo authentication, document authorization, cited answers (`/chat/ask`), OCR and structured extraction |
| [`EKE-Infra`](https://github.com/vantoan2905/EKE-Infra) | Database | PostgreSQL service, migrations and mock data |
| [`EKE-Lib-local`](https://github.com/vantoan2905/EKE-Lib-local) | Local OCR library | Tesseract, PaddleOCR and Marker with Markdown and JSON output |
| [`EKE-Skd`](https://github.com/vantoan2905/EKE-Skd) | OCR SDK | Python access to EKE-Core, named cores, fallback, health checks and CLI |
| [`EKE-Core`](https://github.com/vantoan2905/EKE-Core) | OCR core | Standalone Python module for local OCR and third-party providers |
| [`EKE-Lib-APIs`](https://github.com/vantoan2905/EKE-Lib-APIs) | OCR API library | Not implemented |
| [`EKE-MCP-Server`](https://github.com/vantoan2905/EKE-MCP-Server) | MCP server | Read-only MCP tools over the API, acting with each caller's own token |

## Get started

### Clone

```bash
git clone --recurse-submodules https://github.com/vantoan2905/EKE-OpsSYS.git
cd EKE-OpsSYS
```

In an existing checkout, run `./repo.sh clone all` or `git submodule update --init --recursive`. Submodules are checked out at the recorded commits in detached HEAD state; switch to a branch inside a submodule before committing there (see [Branch workflow](#branch-workflow)).

### Run the full stack with Docker Compose

Requires Docker Compose 2.24.4 or newer. Each service has its own Compose file and `.env`; the root Compose file includes EKE-Infra, the API and the UI.

```bash
cp EKE-Infra/.env.example EKE-Infra/.env
cp EKE-Server/.env.example EKE-Server/.env
cp EKE-UI/.env.example EKE-UI/.env
docker compose up --build -d
```

For existing installations, keep your local files and add missing keys from each updated `.env.example`. With the example addresses, open the following services.

- UI: <http://127.0.0.1:5173>
- API documentation (Swagger): <http://127.0.0.1:8000/docs>
- PostgreSQL: `localhost:5433`

**Configuration that must match:**

- Database credentials, database name and `DATABASE_NETWORK_NAME` in `EKE-Infra/.env` and `EKE-Server/.env`. `DATABASE_MIGRATION_URL` must use the same credentials.
- `COMPOSE_DATABASE_URL` must be reachable from the API container.
- `EKE_NETWORK_NAME` in the API, frontend and MCP server.
- Match `API_UPSTREAM` and `MCP_CONTAINER_API_URL` to `API_CONTAINER_PORT` for container traffic. Local clients use the published `API_PORT`.
- Match the database port in `DATABASE_MIGRATION_URL` and `COMPOSE_DATABASE_URL` to `POSTGRES_CONTAINER_PORT`. Local clients use `POSTGRES_PORT`.

Existing PostgreSQL volumes keep their original credentials. EKE-Infra keeps the existing `eke-ops_postgres_data` volume and applies its Alembic migrations after the database initializes. When the target database does not exist, initialization copies the legacy `eke_ops` database if one is available. Stop writers during the copy and back up important data first; the legacy database is kept but not synchronized. See [EKE-Infra](EKE-Infra/README.md).

To start services separately, run `docker compose up -d` in `EKE-Infra/`, wait for `migrate` to finish successfully, then start the backend and frontend. Stop one stack before starting the same services through another Compose project.

### Run the UI on its own

Requires Node.js 20.19+ or 22.12+ and npm.

```bash
cd EKE-UI
cp .env.example .env
npm install
npm run dev
```

Open <http://127.0.0.1:5173> or the address Vite prints. Start the API for registration and sign-in. Vite forwards `/api` to `VITE_API_PROXY_TARGET` in `EKE-UI/.env`. Accounts from the earlier browser-only demo must be registered again.

Use **Knowledge assistant** to ask questions about authorized documents and open their citations. Search or export the current session transcript. The workspace overview reads account membership and document counts from the server. A newly registered account needs an organization membership for document access. Open a published revision in **Chat with PDF** for revision-scoped questions.

The header lets you switch between English and Vietnamese, change the theme and pause visual effects. The browser remembers these preferences.

The **OCR workspace** shows a document preview next to editable Markdown. It accepts local PDF, PNG, JPEG and WebP files up to 25 MB, and the text can be copied or exported. Selecting a file previews it locally. Run OCR uploads the file to the authenticated backend. Both PDFs and images use the Markdown API. The **OCR model** dropdown lists the engines registered in Core through the SDK and API. To enable real OCR with MinerU on an NVIDIA GPU, start the stack with the GPU override.

```bash
docker compose -f compose.yaml -f EKE-Server/compose.gpu.yaml up -d --build
```

The result footer shows `mineru` and the page count. The default Compose setup uses the mock Markdown engine and labels its output **Sample result**.

Open **Structured data** after OCR to extract business fields using a local
SLM. The service returns JSON values with their original Markdown evidence.
Fields with PDF source coordinates can be selected to highlight their source
on the document. Enable the optional Qwen3-1.7B CPU service alongside MinerU:

```bash
docker compose -f compose.yaml -f EKE-Server/compose.gpu.yaml -f EKE-Server/compose.slm.yaml up -d --build
```

See the [backend extraction setup](EKE-Server/README.md#local-slm-information-extraction) for model configuration and the extraction API.

### Document and knowledge workflows

To verify an invoice total, run OCR and select the amount in **Markdown** or **Structured data**. When coordinates are available, the viewer highlights the original line. Save the result to the library, review and publish the revision, then open **Chat with PDF**. Ask “What is the total due?” and select the citation to check the answer against the same revision.

- **Document Library** — upload a file or save an existing OCR result, search published content, filter by type, tag and workspace, review Markdown and extracted fields, and archive documents.
- **Document Versioning** — retain original files and OCR results, publish uploaded or edited revisions, compare Markdown and fields, and restore earlier published revisions.
- **Chat with PDF** — ask about a selected published revision using extractive retrieval, the configured local SLM or OpenAI. Open a cited source rectangle on the PDF when OCR coordinates are available.
- **Knowledge Graph** — explore relationships derived from authorized document metadata and evidence-backed extraction fields. Search entities and open supporting documents.
- **Access Management** — assign registered accounts to an organization, manage membership roles and scopes, and restrict documents to selected users. All knowledge requests use server-resolved access policies.

The root Compose stack starts the ingestion worker after migrations complete. Existing local demo accounts require an organization membership. Follow the [backend membership setup](EKE-Server/README.md#development-memberships) to link the first fixture administrator, then use Access Management.

To enable the optional Neo4j projection, set `NEO4J_PASSWORD` in the shell environment and add the graph override to the stack:

```bash
docker compose -f compose.yaml -f EKE-Server/compose.gpu.yaml -f EKE-Server/compose.slm.yaml -f EKE-Infra/compose.graph.yaml up -d --build
```

See the [document and knowledge modules plan](docs/document-knowledge-modules-plan.md) for the implementation status, architecture and outstanding release work.

### Run the API on its own

Start PostgreSQL with the root Compose setup or use an existing server, then:

```bash
cd EKE-Server
cp .env.example .env
uv sync
uv run --env-file .env uvicorn eke_ops.main:app --reload
```

Run `uv run python -m eke_ops.worker` from `EKE-Server` in another terminal to process document ingestion jobs using the same `.env` configuration.

`DATABASE_URL` uses SQLAlchemy's `postgresql+psycopg://` form and must be reachable from the backend process. Health is at <http://127.0.0.1:8000/health> and Swagger at <http://127.0.0.1:8000/docs>. For cross-origin browser access set `CORS_ALLOWED_ORIGINS`, or route `/api` through a same-origin proxy. See the [backend README](https://github.com/vantoan2905/EKE-Server/blob/dev/README.md) for container deployment.

### Connect an MCP client

[EKE-MCP-Server](EKE-MCP-Server/README.md) exposes `whoami`, `list_documents`, `read_document`, `ask` and `recognize_image`. It calls the API with the user's own token, so results are limited to what that user may read and every access is audited. Log in to get a token, then run it over stdio for one user:

```bash
cd EKE-MCP-Server
cp -n .env.example .env
# Set EKE_API_URL and EKE_API_TOKEN in .env.
uv sync --locked
uv run eke-mcp-server
```

Or serve several users over streamable HTTP at `http://127.0.0.1:8100/mcp`, each sending `Authorization: Bearer <token>`: set `EKE_MCP_TRANSPORT=streamable-http`, or run `docker compose up -d` in `EKE-MCP-Server/` next to the stack. See its README for client setup.

## Chat load test

On December 26, 2026, the client sent authenticated requests to `POST /api/v1/chat/ask` over loopback on an Intel Core i7-13620H running WSL2. EKE-Server ran one Uvicorn worker with PostgreSQL 16.16. The local SLM used Qwen3-1.7B Q8_0 with four CPU threads and one inference slot.

The client repeated the Atlas budget question using one account, keyword retrieval and the demo dataset of 12 documents and 20 chunks. Each client sent its next request as soon as its previous request finished. A valid response returned HTTP 200 with the requested answer mode and cited the expected budget chunk. For the SLM, the answer also had to contain the correct amount.

**One-minute runs.** Each mode repeated its fastest error-free concurrency level from the shorter trials. Elapsed time includes the wait for outstanding replies. Throughput counts valid replies per elapsed second. The p95 column gives the 95th percentile of end-to-end latency for valid replies.

| Mode | Concurrent requests | Elapsed (s) | Valid / sent | Valid msg/s | p95 (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Extractive | 4 | 60.04 | 1,932/1,932 | 32.18 | 0.15 |
| Local SLM | 4 | 64.80 | 50/50 | 0.77 | 5.42 |

**Concurrency trials**

| Mode | Concurrent requests | Elapsed (s) | Valid / sent | Valid msg/s | p95 (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Extractive | 1 | 12.01 | 392/392 | 32.64 | 0.03 |
| Extractive | 4 | 12.04 | 416/416 | 34.54 | 0.12 |
| Extractive | 8 | 12.20 | 360/360 | 29.50 | 0.32 |
| Extractive | 16 | 12.38 | 366/366 | 29.56 | 0.72 |
| Extractive | 32 | 12.83 | 361/361 | 28.14 | 1.64 |
| Local SLM | 1 | 18.91 | 15/15 | 0.79 | 1.33 |
| Local SLM | 2 | 19.75 | 16/16 | 0.81 | 2.65 |
| Local SLM | 4 | 22.08 | 18/18 | 0.82 | 5.41 |
| Local SLM | 8 | 27.32 | 21/21 | 0.77 | 10.57 |

These figures apply to a repeated question on a small dataset with a warmed model. OpenAI capacity remains unmeasured. Its single probe returned HTTP 503 from EKE-Server after the provider returned HTTP 429 with `credit_balance_exhausted`.

Download the per-request timings, status codes and run summaries for the [local SLM](docs/benchmarks/chat-slm-2026-12-26.zip) and [extractive and OpenAI tests](docs/benchmarks/chat-load-2026-12-26.zip).

## OCR libraries

Applications can import [EKE-Core](EKE-Core/README.md) directly or use
[EKE-Skd](EKE-Skd/README.md). Core routes images and PDFs to
[EKE-Lib-local](EKE-Lib-local/README.md) and supports installed third-party
providers. Read `result.md` and `result.json` after one recognition call.

```bash
python -m pip install ./EKE-Lib-local ./EKE-Core
```

```python
from eke_ocr_core import recognize

result = recognize("page.png")
print(result.md)
print(result.json)
```

For multiple providers, the SDK's `CoreManager` reads named configurations
from TOML and supports fallback, health checks and usage statistics. See the
[SDK examples](EKE-Skd/README.md#manage-several-cores) for the Python and CLI workflows.

The API's `POST /api/v1/ocr/recognize` accepts images and keeps its existing
flat JSON response. Python applications can process PDFs through Core or the SDK.

Install Tesseract and its language data separately; install PaddleOCR with the `eke-ocr-local[paddle]` extra. Known limitations, from tests with real models:

- PaddlePaddle 3.x fails on CPU unless the core sets `enable_mkldnn = false`.
- PaddleOCR's recognition models lack Vietnamese letters with two diacritics, such as ễ, ổ and ộ, and drop them while still reporting high confidence. Use Tesseract with `vie` for Vietnamese text.

The SDK does not check who may read a document. Its caller must authenticate the request and pass only trusted files; the API does this for uploaded images. See the [EKE-Skd README](EKE-Skd/README.md) and [EKE-Lib-local README](EKE-Lib-local/README.md).

## Demo authentication and document access

The versioned API is under `/api/v1`, for example `POST /api/v1/auth/login` and `GET /api/v1/documents`; Swagger documents these routes. The unversioned endpoints remain for the current frontend and older clients.

The authenticated `POST /api/v1/chat/ask` endpoint uses LangGraph to retrieve authorized excerpts and return them with citations. **Knowledge assistant** and **Chat with PDF** call the unversioned `POST /chat/ask` route through the configured API base. Each answer uses the selected server model and authorized document evidence.

To enable ChatGPT for chat, set `CHAT_DEFAULT_MODE=openai`,
`OPENAI_API_KEY` and `OPENAI_MODEL` in `EKE-Server/.env`.
The UI's automatic mode uses the configured provider. See the
[OpenAI chat setup](EKE-Server/README.md#chatgpt-via-openai).

### Accounts and tokens

With demo authentication enabled:

- `POST /auth/register` accepts `email`, `password` (at least eight characters) and `display_name`.
- `POST /auth/login` returns an eight-hour signed JWT bearer token.
- `GET /auth/me` returns the current account; `POST /auth/logout` revokes the token.

Emails are normalized, passwords are stored as salted PBKDF2 hashes, and session identifiers are stored as hashes in PostgreSQL. Opaque tokens from earlier versions are no longer accepted.

Compose enables demo authentication; elsewhere set `ENABLE_DEMO_AUTH=true`. Set `JWT_SECRET_KEY` to at least 32 bytes and keep it private; the Compose default is for local development only. There is no email verification or production identity provider, so do not use real credentials.

Endpoints require a valid JWT by default. Registration, login and health are public. To make another route public, put `@public` below the FastAPI route decorator:

```python
from eke_ops.infrastructure.auth.guard import public

@app.get("/example")
@public
def example():
    return {"message": "public"}
```

### Password reset

The **Forgot password?** page requests a reset link. The API does not send email: the link appears in `docker compose logs api`. It expires after 15 minutes, works once, and ends existing sessions after the password changes. The response is the same whether or not the email is registered.

Compose enables this with `ENABLE_DEMO_PASSWORD_RESET=true`; it is off by default elsewhere. `DEMO_RESET_URL` sets the URL in the link. The link is a credential written to the logs, so use it only with local demo accounts and do not expose the logs.

### Document access (Phase 1)

Accounts live in `eke_dev.accounts` and sessions in `eke_dev.account_sessions`. `accounts.user_id` links an account to a row in `eke_dev.users`, which holds the organization, role, departments and projects used for document authorization. Self-registration cannot choose that identity; an operator links it. For example, after [loading the mock data](#mock-data):

```sql
UPDATE eke_dev.accounts SET user_id = 'user-fin' WHERE email = 'demo@example.com';
```

Log in as that account and send `Authorization: Bearer <token>` to `/documents`. The server resolves the linked user and applies document policy; an account without a linked identity receives 403. Each read decision is recorded in `eke_dev.audit_events`. The old `X-Demo-User` header is ignored. Production OIDC authentication is not implemented.

## Mock data

[`EKE-Infra/mock_data/demo.json`](EKE-Infra/mock_data/demo.json) contains synthetic organizations, users, access-scoped document chunks, evaluation cases and an example experiment run. It covers two tenants and three projects, with Engineering, Finance, Operations and Security records. Four cases ask the same Atlas question as an Engineering user, a Finance user, a cross-functional user and a user from another tenant; the other cases cover project- and department-specific questions. Each case lists only the evidence that user may read. All names and contents are invented, and the application does not load them automatically.

Load it into the migrated database. Seeding updates rows with the same fixture IDs.

```bash
# With Docker Compose
docker compose run --rm --no-deps migrate python mock_data/seed.py \
  | docker compose exec -T postgres psql -X -v ON_ERROR_STOP=1 -U eke_ops -d eke_ops_dev

# With a local psql (libpq URL, not the SQLAlchemy form)
export PSQL_DATABASE_URL=postgresql://eke_ops:eke_ops@localhost:5433/eke_ops_dev
docker compose run --rm migrate
python EKE-Infra/mock_data/seed.py | psql -X -v ON_ERROR_STOP=1 "$PSQL_DATABASE_URL"
psql -X "$PSQL_DATABASE_URL" -c 'SELECT count(*) FROM eke_dev.document_chunks;'
```

The tables live in the `eke_dev` schema. For example, the chunks the Engineering user can read:

```sql
SELECT chunk_id, text FROM eke_dev.authorized_chunks WHERE user_id = 'user-eng';
```

The view shows tenant, project and department filtering. It does not enforce classification or role permissions and does not replace application authorization. The migration creates the same tables as `mock_data/schema.sql`; use `docker compose run --rm migrate` for application setup and keep `schema.sql` as a standalone fixture helper.

### Large generated data

[`EKE-Infra/mock_data/generate.py`](EKE-Infra/mock_data/generate.py) builds larger synthetic datasets with the same tables, for load tests and tests with many users. It uses only the standard library, produces the same output for the same `--seed`, and fails if any expected evidence breaks the access rule used by `authorized_chunks`.

```bash
python EKE-Infra/mock_data/generate.py --scale large        # small | medium | large | xlarge
docker compose run --rm migrate
psql -X -v ON_ERROR_STOP=1 "$PSQL_DATABASE_URL" -f EKE-Infra/mock_data/generated/large/load.sql
```

| Scale | Orgs | Users | Documents | Eval cases | Experiment results |
| --- | --- | --- | --- | --- | --- |
| small | 2 | 50 | 160 | 80 | 320 |
| medium | 5 | 1,000 | 3,000 | 1,500 | 6,000 |
| large | 10 | 10,000 | 25,000 (~52k chunks) | 10,000 | 80,000 |
| xlarge | 20 | 100,000 | 100,000 | 40,000 | 320,000 |

Override sizes with `--orgs`, `--users-per-org`, `--docs-per-org`, `--cases-per-org` or `--runs-per-config`. Output goes to `EKE-Infra/mock_data/generated/<scale>/`, which Git ignores:

- `fixture.json` has the same records as `demo.json`, except that `evaluation_datasets` and `experiments` are lists and each experiment has a `runs` list. Each case also has `case_type` (`authorized`, `denied`, `cross_tenant` or `compound`) and `target_chunk_ids`, the chunks that answer the question whether or not the user may read them.
- `load.sql` uses `COPY` and replaces every row whose ID starts with `gen-`, so it can be loaded next to the demo fixture and reloaded safely.

Project codenames repeat across tenants on purpose. Each experiment includes a `dense-unfiltered` configuration that ignores access rules and so retrieves forbidden chunks, giving leak-detection tests known positives.

## Work with the repositories

### Branch workflow

Every repository uses `master` as the stable, default branch and `dev` for integration. Create feature branches from `dev`, merge finished work into `dev` for testing, then merge tested changes from `dev` into `master`. The older `main` branches remain until consumers migrate; do not delete them yet. Branch protection is configured on GitHub.

After a submodule changes, commit its new pointer in this repository so others get the same version:

```bash
git add EKE-Skd
git commit -m "Update EKE-Skd"
```

### repo.sh

`repo.sh` runs Git commands across the eight submodules (not this repository). Use a directory name or an alias such as `frontend`, `backend`, `db`, `core`, `local`, `sdk`, `api-lib` or `mcp`; `./repo.sh --help` lists them all.

```bash
./repo.sh clone all        # initialize missing submodules at the recorded commits
./repo.sh status all
./repo.sh fetch all
./repo.sh update frontend  # git pull --ff-only on the current branch
./repo.sh push backend     # push the current branch and set its upstream
```

- `clone` leaves existing repositories untouched. It checks out `dev` when the recorded commit matches `origin/dev`; otherwise it leaves the submodule at the recorded commit.
- `update` will not overwrite local work or merge diverged history.
- `push` never commits or force-pushes.
- With `all`, the script tries every repository and then reports failures.

Configure GitHub authentication before fetching or pushing private repositories.

## Design

### Security model

Security applies to retrieval, tool execution and evaluation:

1. **Tenant isolation:** resolve the tenant from the authenticated identity, never from an untrusted tool argument.
2. **RBAC:** check whether a user may perform an action, such as `document:read` or `experiment:run`.
3. **ABAC:** check whether that user may access a particular document, based on classification, department, project and other attributes.
4. **Filter before generation:** only authorized evidence may enter retrieval results, graph paths, citations or model context.
5. **Audit and trace access:** apply the same rules to prompts, retrieved chunks, evaluation datasets and traces, because they can contain sensitive text.

The initial roles are Platform Admin, Organization Admin, Knowledge Manager, AI Engineer, Evaluator and Employee. Roles are scoped to an organization, and resource policies narrow access further. Exact permissions will be defined and tested during implementation.

### Roadmap

Ordered by dependency. **P0** is required for the first complete demonstration; **P1** extends it.

| Phase | Priority | Capabilities | Done when |
| --- | --- | --- | --- |
| Identity and access | P0 | Organizations, workspaces, authentication, RBAC, ABAC, audit logs | Cross-tenant and unauthorized requests are denied and audited. |
| Knowledge ingestion | P0 | Upload, parsing and OCR, chunking, metadata, versioning, indexing | Re-ingestion updates an index without duplicate chunks. |
| Retrieval | P0 | Permission-aware dense search, BM25, hybrid fusion, reranking | Ranked results have stable source IDs and only authorized evidence. |
| Evaluation data | P0 | Versioned question sets, references, expected evidence | A dataset version can be reused unchanged across runs. |
| Agent and tools | P0 | MCP knowledge server, agent tool selection, cited answers | Direct MCP calls enforce policy; insufficient evidence gives a safe response. |
| Experiments | P0 | Repeatable runs, retrieval and answer metrics, traces | Runs keep their configuration and evaluator versions. |
| Dashboard | P0 | Compare quality, latency, cost and failures | Results can be filtered by pipeline, dataset and question type. |
| Hardening | P0 | Tenant isolation tests, prompt injection tests, deployment docs | A reviewer can start the system and reproduce the demo. |
| Extensions | P1 | GraphRAG, MCP tool registry, CI regression thresholds | Graph evidence respects policy and CI flags a degraded configuration. |

The original feature IDs map to these phases:

| IDs | Features |
| --- | --- |
| F01–F05 | Multi-tenancy, authentication, RBAC, ABAC, audit logs |
| F06–F10 | Sources, ingestion, dense retrieval, hybrid retrieval, GraphRAG |
| F11–F13 | MCP server, knowledge agent, tool registry and permissions |
| F14–F19 | Datasets, experiment runner, metrics, observability, dashboard, regression tests |
| F20–F21 | Security tests, deployment, documentation |

### Evaluation

Experiments run different retrieval and agent configurations against the same versioned dataset. Retrieval metrics (Recall@K, MRR, nDCG) and citation precision and recall are implemented; see [the backend README](EKE-Server/README.md#evaluation-and-experiments). Answer correctness, key facts and faithfulness are checked lexically. Each run keeps its configuration, dataset version, evaluator version, latency, token usage and cost estimate.

For access-controlled retrieval, Recall@K is measured against the **authorized relevant evidence** for that user, so a system does not lose credit for excluding documents the user may not see.

### Target demo

Ask the same cross-functional question as an Engineering user, a Finance user and a user authorized for both. Compare the evidence each can access, the cited answers, and the audit and evaluation records. This shows both answer quality and the effect of access rules on retrieval.

From a fresh checkout:

1. Start the stack with Qdrant: copy the three `.env.example` files as in [Run the full stack](#run-the-full-stack-with-docker-compose), then run `docker compose -f compose.yaml -f EKE-Infra/compose.qdrant.yaml up --build -d`.
2. Load the Atlas fixture as described in [Mock data](#mock-data).
3. Build the vector index: `docker compose exec api eke-ops-index`.
4. Sign in as each demo user (see [Accounts and tokens](#accounts-and-tokens)) and ask *"When is the Atlas pilot release, and what is its approved budget?"* through `POST /api/v1/agent/ask`. `user-eng` (Engineering) gets the release date, 15 March 2027, and is told the budget is not available. `user-fin` (Finance) gets the reverse. `user-cross` (both departments) gets both answers, each with its own citation. `user-other` (another project) gets an abstention.
5. As an Evaluator or Organization Admin, compare configurations: `docker compose exec api eke-ops-eval` prints the table and exits non-zero on any access violation. Alternatively, start runs with `"background": true` and let the worker execute them.
6. Compare two runs per case in the evaluation dashboard (`EvaluationDashboard` in EKE-UI), and inspect allowed and denied requests with `GET /api/v1/traces` and `GET /api/v1/observability/summary`.

## Contributing

Start with identity, tenant isolation and authorization tests before adding retrieval or agent features. Follow the [branch workflow](#branch-workflow), and keep this README in line with what is implemented.
