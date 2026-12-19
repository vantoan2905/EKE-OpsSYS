# EKE-Ops document and knowledge modules implementation plan

## 1. Objective and scope

Deliver an authenticated enterprise document workflow where users can upload,
classify, find, review, version, and ask questions about documents, then explore
the relationships between accessible documents and entities.

The five features belong to the existing [EKE-Ops architecture](../architecture.md)
and extend the [main implementation plan](../PLAN.md). The first release targets
the current development stack, with production identity integration included in
the release criteria.

| Module | User outcome |
| --- | --- |
| Access Management | Authorized administrators manage memberships and document access. Users see only permitted actions and data. |
| Document Library | Upload, browse, search, classify, review, and archive documents. |
| Document Versioning | Create and compare immutable revisions, open historical files, and restore an earlier revision. |
| Chat with PDF | Ask questions against a selected OCR-processed document version and open its cited source locations. |
| Knowledge Graph | Explore entities and evidence-backed relationships across documents the user may read. |

### Development implementation status

The five modules now have an integrated development implementation using the existing
FastAPI, PostgreSQL, OCR SDK and React application boundaries.

| Module | Implemented | Remaining release work |
| --- | --- | --- |
| Access Management | Signed account sessions, server-resolved memberships, capability flags, role/scope administration, restricted document grants, audit events | Production identity-provider integration and deployment-specific membership provisioning |
| Document Library | Durable uploads and OCR-run promotion, paginated title/text search, type/tag/workspace filters, review of Markdown and extracted fields, publication and archive | Date/status filters, automated business classification suggestions and production artifact-storage scaling |
| Document Versioning | Original file and OCR preservation, new file and editable draft revisions, version history, comparison, restoration, optimistic publication checks | Rich change highlighting and broader concurrent load verification |
| Chat with PDF | Version-scoped retrieval, extractive and configured local SLM modes, validated citations, PDF highlighting, general knowledge chat and version-aware MCP tools | Dense/hybrid retrieval, persistent authorized conversations and systematic evaluation |
| Knowledge Graph | Authorized graph search and evidence inspection, entities from extracted fields and metadata, optional Neo4j projection, evidence navigation | Durable asynchronous graph projection, richer reviewed relationship extraction, historical graph queries and GraphRAG |

The worker persists ingestion jobs in PostgreSQL and uses row locking, recovery
leases and `LISTEN/NOTIFY` with polling. This implements the durable job boundary
without adding a separate message broker to the development stack. The current
Neo4j adapter refreshes the requested authorized document facts during exploration.
The remaining implementation plan below retains the intended production milestones.

### Baseline before implementation

| Area | Available in the repository | Work needed |
| --- | --- | --- |
| Identity | JWT bearer sessions, account-to-user links, server-resolved `Principal`, RBAC/ABAC checks, audit records | Identity administration, production identity provider, write and resource-specific policies |
| Knowledge | Authorized `GET /documents`, `GET /documents/{document_id}`, PostgreSQL metadata and chunks | Library UI, upload, durable files, classification and version lifecycle |
| OCR | Core/SDK provider catalog, native Markdown output, authenticated extracted images, MinerU source rectangles | Persist complete processing results and associate them with document versions |
| SLM | Local Qwen extraction with verified Markdown evidence and UTF-16 offsets | Persist reviewed fields, generate classification suggestions and extract graph evidence |
| Chat | Keyword retriever and LangGraph extractive answers through `POST /chat/ask` | Version-scoped retrieval, configured generation, citations linked to PDF |
| Frontend | React/Vite bilingual UI, OCR review, PDF highlight, demo chat and document placeholder | Real feature screens connected to authenticated APIs |
| Graph | Planned Neo4j adapter | Provenance model, graph projection and authorized exploration |

## 2. Architecture and code quality

Preserve the modular monolith, Ports & Adapters, background worker and
centralized authorization boundaries. Use the existing FastAPI, Python 3.12,
Pydantic, SQLAlchemy, Alembic, React, TypeScript and Vite stack.

```mermaid
flowchart TD
    UI[EKE-UI] --> API[FastAPI controllers]
    MCP[EKE-MCP-Server] --> API
    API --> AUTH[Session guard and trusted principal]
    AUTH --> APP[Application services and policy]
    APP --> LIB[Knowledge library and versioning]
    APP --> CHAT[Chat service and LangGraph]
    APP --> GRAPH[Knowledge graph service]
    LIB --> JOB[Durable ingestion jobs]
    JOB --> WORKER[Background worker]
    WORKER --> SDK[EKE-Skd]
    SDK --> CORE[EKE-Core]
    CORE --> OCR[EKE-Lib-local / EKE-Lib-APIs]
    WORKER --> SLM[Local SLM extraction]
    WORKER --> PG[(PostgreSQL)]
    LIB --> PG
    CHAT --> RET[Retriever port]
    RET --> PG
    RET -. later dense and hybrid adapters .-> Q[(Qdrant)]
    GRAPH --> N[(Neo4j graph projection)]
    GRAPH --> PG
```

### Ownership by repository

| Repository | Responsibility |
| --- | --- |
| `EKE-UI` | Feature views, authenticated API clients, typed hooks, loading/error states and source navigation |
| `EKE-Server` | HTTP contracts, business rules, application services, repositories, policy enforcement and orchestration |
| `EKE-Infra` | PostgreSQL migrations, fixtures, Neo4j and worker infrastructure configuration |
| `EKE-Skd`, `EKE-Core` | Reusable OCR orchestration and provider mode discovery |
| `EKE-Lib-local`, `EKE-Lib-APIs` | Provider-specific OCR and structured recognition results |
| `EKE-MCP-Server` | Authenticated tools delegating to the same Server API and forwarding the caller's token |
| `EKE-Ops` | Compose integration, architecture documentation and consistent submodule pins |

### Implementation conventions

- Use cohesive OOP classes for application services, domain behavior, repositories
  and infrastructure adapters. Prefer constructor injection and composition.
  Small pure transformations can remain functions.
- Keep each class in a focused file. Organize larger features into packages such
  as `dto/`, `service/`, `ports/` and `adapters/` when those boundaries are needed.
- Controllers validate requests, resolve dependencies, call services and translate
  application errors into HTTP responses. Services own use cases and authorization.
  Repositories own database queries and persistence.
- Use typed Pydantic request/response DTOs and domain dataclasses. Use
  `Protocol` interfaces at persistence, inference and retrieval boundaries where
  implementations can be swapped or tested independently.
- Wire services through `api/dependencies.py` and register controllers through
  `api/v1/router.py`. Reuse `DocumentService`, `DocumentRepository`,
  `Retriever`, `OCRClient`, `OCRExtractionService`, and `RAGWorkflow`.
- Share the configured local inference client at the infrastructure boundary
  when multiple features need it. Keep OCR extraction, document classification,
  relationship extraction and RAG prompts in their owning modules.
- Keep HTTP, ORM, model-specific and Neo4j details in the corresponding adapters.
  Pass domain types and DTOs across module boundaries.
- Maintain readable names, explicit types, limited class responsibilities and
  predictable exceptions. Use the existing Ruff configuration and project test
  conventions. Write documentation and code comments in English.
- Keep the UI organized into feature components, API clients and hooks.
  Follow the current glass styling, EN/VI translations, dark-mode tokens,
  responsive navigation and keyboard-accessible controls.

### Proposed backend layout

The following is an incremental extension of the current packages. Existing
public imports and endpoints remain supported as their implementations evolve.

```text
EKE-Server/src/eke_ops/
  api/
    dependencies.py
    v1/router.py
  modules/
    authentication/                 # Session and identity-provider adapters
    users/                          # Membership administration
    identity/
      policy/                       # Principal, actions, resource rules
      audit.py
    knowledge/
      controller.py
      dto/
      service/
        document_service.py
        document_ingestion_service.py
        document_version_service.py
        document_access_service.py
      ports/                        # Document, artifact and job contracts
      repository/                   # PostgreSQL implementations
      graph/
        service/
        dto/
        ports/
        adapters/                    # Neo4j projection adapter
    ocr/                             # Existing OCR and SLM extraction
    retrieval/
      ports/
      adapters/
        postgres.py
        neo4j.py                     # Later graph retrieval adapter
    chatbot/
      controller.py
      service.py
      dto/
    agents/rag/                      # Authorized retrieval and generation
  infrastructure/
    auth/
    database/models/
    queue/
```

Move existing repository modules into packages as their responsibilities
grow and preserve import compatibility. The graph explorer uses a graph query
port. GraphRAG can later implement the shared `Retriever` contract.

## 3. Authentication and authorization

Access Management is the first implementation milestone and its checks apply
throughout the other modules.

### Authentication

- Require the existing FastAPI application-level `authenticate` dependency on
  every new feature route, including file downloads, image reads, search, jobs,
  graph exploration and chat.
- Resolve the document identity from the verified account through
  `IdentityService` and the stored account-to-user link. Self-registration
  creates an account. An authorized organization administrator assigns its
  membership. An unlinked account receives 403 for enterprise document routes.
- Use the current JWT session guard for development, including expiration,
  session revocation and account verification. Return 401 for invalid credentials.
- Before production release, implement the OIDC adapter planned in the main
  architecture. Use the identity provider's authorization code flow with PKCE
  and validate access-token signature, issuer, audience and expiry. Map identity
  to server-owned membership records using issuer and subject as stable identity
  keys. [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html),
  [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html),
  [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068.html).
- Add a trusted identity endpoint returning the current organization, role,
  membership information and effective capabilities for the UI. The existing
  browser demo role selector remains a presentation preference until replaced
  by those server capabilities.

### Authorization

- Extend `check_authorization` and `@authorize` in `modules/identity/policy/` as
  the shared policy boundary. Resolve all resource attributes from storage.
  Require the appropriate action and tenant/workspace/department/project and
  classification permissions on each protected resource.
- Extend the current RBAC and ABAC logic to write, ingestion, version creation,
  publication, restore, graph and access-management actions. The current policy
  applies classification and department/project checks specifically to reads.
  New mutations must enforce the applicable resource rules before changing data.
- Support organization-scoped membership administration and document access
  policies. Keep existing internal/confidential classifications and departments/
  projects. Provide a document-level restricted-access option with explicit user
  grants. Restricted documents require an active grant in addition to the
  existing role and resource rules. Access-policy managers may administer policy
  metadata according to their management permissions. Content reads require the
  full document-read decision.
- Use the current document policy for any current or historical artifact.
  Historical versions also retain their original classification and business
  scope. Resolve user grants against the current document policy. Restoring a
  sensitive version requires access to that version and an authorized publication
  scope. Revocation of current access is enforced for all versions.
- Use per-object permission checks before returning metadata, text, previews,
  streamed files, extracted fields, citations, graph paths, or counts.
  Filter lists based on authorized items and use the existing 404 behavior for
  missing or inaccessible resources. Return 403 for denied privileged actions
  where the resource is already known to the caller.
- Validate membership assignments and access changes against the acting
  administrator's organization and permitted scope. Record the actor, action,
  target and decision through `AuditRecorder`. Keep passwords, bearer tokens,
  document text and model prompts out of access-control audit records.
- Enforce authorization in the service boundary even when called through MCP,
  workers or other API handlers. UI action visibility is derived from server
  capabilities. Follow the object-level and request-level checks recommended by
  [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
  and [OWASP API1](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/).

Proposed action groups reuse the existing action naming convention.

| Action | Initial role eligibility |
| --- | --- |
| `document:read`, `document:search`, `document:chat` | Roles currently eligible for document reads, subject to resource access |
| `document:write`, `document:ingest`, `document:version`, `document:publish`, `document:archive` | Platform Admin, Organization Admin, Knowledge Manager within their authorized scope |
| `document:access:manage` | Authorized organization administrators and explicitly delegated knowledge managers |
| `identity:membership:manage` | Authorized organization and platform administrators within the principal's organization |
| `graph:read` | Document readers, with per-node and per-edge evidence checks |

The action matrix is proposed for this release. Define its precise rules in the
central policy and executable tests. Existing role names and the current
tenant-isolation behavior form the starting point for the matrix.

## 4. Data design and processing lifecycle

Extend `EKE-Infra/migrations/versions/` from the current `0008_ocr_images` head.
Use PostgreSQL as the canonical store and keep ORM mappings in
`EKE-Server/src/eke_ops/infrastructure/database/models/`.

| Record | Proposed responsibility |
| --- | --- |
| `documents` | Logical identity, organization, workspace, owner, title, document type, tags, classification, scope, archive state, current version reference |
| `document_versions` | Immutable revision number, document ID, author, timestamps, parent/source version, original artifact reference, processing model identifiers, access snapshot |
| `document_artifacts` | Private original files, raw OCR Markdown, reviewed Markdown, and generated images linked to a version or account-owned processing draft |
| `ocr_runs` | Account-owned processing draft, original file hash, OCR engine, Markdown, source locations and status |
| `document_chunks` | Version-scoped stable chunk IDs, text, Markdown range, optional PDF page/rectangle references |
| `document_fields` | Version-scoped SLM proposals and reviewed values, exact evidence offsets and review state |
| `document_access_grants` | Restricted document access assignments and revocation metadata |
| `document_jobs` | Durable ingestion or indexing job, owner, version, attempt, status and sanitized failure reason |
| `graph_entities`, `graph_evidence` | Tenant-scoped normalized entities and relationships backed by document-version/chunk references |
| `audit_events` | Existing allow/deny decisions, extended to membership, version and processing actions |

Exact column names and types are established by the migration for each milestone.
Use composite foreign keys or equivalent transaction-level checks for tenant
relationships. Preserve existing document IDs and legacy chunk IDs when
backfilling a first version from the current `documents.version` column. Existing
fixtures without source PDFs retain text citations and explicitly absent PDF
coordinates.

Initially store private document artifacts through a PostgreSQL-backed
`DocumentArtifactStore`, consistent with the existing extracted-image storage.
Keep binary objects out of metadata listings. The artifact port allows a later
object-storage adapter while maintaining the same authorization boundary.

### Ingestion lifecycle

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Processing
    Processing --> Review
    Processing --> Failed
    Failed --> Queued : retry
    Review --> Ready : publish
    Ready --> [*]
```

1. Authenticate, authorize the target workspace, validate metadata and file, and
   persist the original artifact, pending version and durable job.
2. The worker invokes the existing OCR SDK path, records Markdown and images,
   and attaches native source locations to the immutable OCR result.
3. Call the existing local SLM extraction service for structured fields when
   requested. Store grounded proposals. Automatic document type and tag
   suggestions remain reviewable business metadata.
4. Review the extraction, correct fields and Markdown, and generate deterministic
   chunks. Retain raw OCR and its exact offsets. Recompute or invalidate stale
   source mappings when reviewed text changes.
5. Publish a ready version in a transaction and schedule index/graph projection
   updates. Pending review content is editable with revision checking and
   published version content is immutable. A pending or failed revision leaves
   the previous published version available.

Persist job state in PostgreSQL and integrate Celery/Redis as the ingestion stage
introduces background work. After a committed job, dispatch reliably with an
outbox or reconciliation mechanism so worker failures can be recovered.
Use idempotency keys and unique version/chunk IDs to keep retries safe.
Validate authorization at job submission and again before sensitive worker
processing or publication. Apply the current policy when users query job status
and artifacts. Store provider identifiers and sanitized errors for troubleshooting.

## 5. Module delivery plan

### Milestone 1 — Access Management

**Backend**

- [x] Extend the principal and typed resource DTOs for membership state,
  document grants and version access.
- [x] Expand the role/action policy matrix, add the document grant migration,
  and enforce organization and workspace relationships transactionally.
- [x] Implement membership and document-access application services, repositories,
  and audit events. Reuse existing account, user and identity repositories.
- [x] Expose effective capabilities and scoped administration APIs.

**UI**

- [x] Add Access Management views for tenant-scoped user memberships, role,
  departments and projects.
- [x] Add a document permission drawer with classification, scope, restricted
  access user grants and effective access status.
- [x] Use authenticated API responses to determine which views and actions are
  available. Handle 401, 403 and inaccessible resources consistently.

**Acceptance.** The four Atlas fixture identities receive only permitted
documents. Unlinked or expired sessions receive a denial for reads and writes.
Authorized grants and revocations apply to document reads, old versions,
downloads, chat and graph queries as those features are added. Unauthorized
membership changes and cross-tenant resource assignments fail and are audited.

### Milestone 2 — Document Library and durable ingestion

**Backend**

- [x] Extend `DocumentService` and the document repository for metadata search,
  creation, update, filtering and archive operations.
- [x] Introduce document artifacts, pending versions, account-owned OCR runs,
  and ingestion jobs with a migration and compatibility backfill. Implement
  first-version review and publication within this milestone.
- [ ] Reuse upload validation, OCR mode discovery, the SDK and the SLM extraction
  service. Store filenames, content hashes, engine/model identifiers, Markdown,
  fields and PDF evidence.
- [ ] Support a new upload and a save-from-OCR workflow. For an OCR run that was
  persisted by the server, verify ownership, source hash and target access
  before promoting its artifacts. Existing transient results can be processed
  again from the original file when needed.
- [x] Add an opt-in persistent OCR request and return its account-owned run ID.
  Preserve the established transient Markdown endpoint behavior for existing callers.
- [ ] Implement authorized PostgreSQL metadata and text search with pagination
  and filters for workspace, business document type, tags, date and status.
  Derive counts and result snippets from accessible documents.

**UI**

- [x] Replace the Document Management placeholder with a library table,
  searchable list, filters, upload flow, status and empty/error states.
- [x] Add a document details view with metadata, PDF/image preview, Markdown,
  SLM fields and review actions. Reuse `OcrWorkspace` source mapping and the
  existing PDF.js viewer.
- [ ] Add business document type and tags, editable by authorized users.
  Present machine-generated classification suggestions separately from the
  security classification setting.
- [x] Add **Save to library** to the OCR workspace and show ingestion progress
  for queued, processing, review, ready and failed results.

**Acceptance.** An authenticated writer uploads a document or saves an existing
OCR run, reviews the exact evidence, and opens the finished document again
after reload. Search and filters return only authorized metadata and text.
Repeated or failed jobs leave consistent state and can be retried.

### Milestone 3 — Document Versioning

**Backend**

- [x] Complete the version service and immutable revision model introduced by the
  library milestone. Preserve original artifacts and raw OCR for each revision.
- [x] Create a new revision for a replacement file or approved content edit.
  Use a transaction and expected current version (optimistic concurrency) to
  prevent concurrent publication from silently overwriting another revision.
- [x] Implement history, version detail, side-by-side comparison data and
  restore. Restore creates a new revision derived from the selected revision,
  retaining its provenance and applying its required access scope.
- [x] Keep current-version compatibility fields on existing document responses.
  Add explicit version IDs to chunks, citations, fields and artifact reads.
  Update search so regular queries return the published version.

**UI**

- [x] Add a Version history panel with revision number, author, time, status and
  parent revision.
- [x] Add upload-new-version, compare and restore actions with the appropriate
  document permissions.
- [ ] Provide a two-column Markdown/field diff and open the original file for
  either selected version. Keep citation navigation pinned to its source version.
- [ ] Show publication conflicts and allow the user to reload the latest revision.

**Acceptance.** Uploading version 2 preserves all artifacts and citations from
version 1. Users can compare and restore an authorized older version. Concurrent
updates, failed processing and retries leave exactly one published current
revision. A revoked document permission blocks access to its historical versions.

### Milestone 4 — Chat with PDF

**Backend**

- [x] Extend `SearchRequest`, `SearchHit` and citation DTOs with an explicit
  document/version scope, stable chunk IDs and optional source coordinates.
- [x] Extend `PostgresKeywordRetriever` to apply the authorized version scope
  before selecting text. Preserve the general knowledge chat path over all
  documents the principal may read.
- [ ] Evaluate document-scoped query normalization against the existing fixture.
  Add dense and hybrid retrieval adapters through the shared port as the main
  retrieval plan progresses. Keep candidate filtering within the requested
  authorized version on every retrieval attempt.
- [x] Reuse `ChatService` and `RAGWorkflow`. Add an optional document/version
  scope to `POST /chat/ask`. PDF chat requires that scope. Validate permissions
  before retrieval and before returning evidence.
- [x] Connect the existing `chat_model_generator()` to a configured model
  adapter, initially the local SLM endpoint. Retain the existing extractive
  answer mode as the baseline.
- [x] Validate generated citation IDs against the actual authorized search hits.
  Return a grounded answer or an explicit insufficient-evidence response.
  Carry document ID, version ID, chunk ID, quoted text and available page/rectangle
  into the citation response. Treat the PDF text as model input data.
- [ ] Keep conversation context scoped to its document version and current
  authorization. Revalidate cited evidence on follow-up requests. Keep PDF chat
  history in request/session memory for the first release, cleared on logout or
  scope changes. Persistent conversations require account-owned backend storage
  with authorization checks on history retrieval.
- [x] Update the existing MCP API client and read/ask tools to support version
  scope and citation fields while retaining their authenticated general use cases.

**UI**

- [x] Add **Chat with PDF** from the library detail and the OCR workspace.
  If necessary, save the OCR result as an authorized document first.
- [x] Show a split view of the selected PDF version and the conversation, with
  source citations, ask progress, retry and insufficient-evidence states.
- [x] Open cited page and rectangle through the existing PDF viewer. For providers
  without source rectangles or legacy documents, link to the available text chunk.
- [x] Connect general knowledge chat to the same authenticated backend contract.
  Distinguish the answer mode in the response.

**Acceptance.** A question about a selected document version searches only that
version's authorized chunks. Clicking a citation opens the correct original
PDF page when source coordinates exist. Tests verify denial for inaccessible
versions and revoked permissions, and rejection of unsupported citations.

### Milestone 5 — Knowledge Graph

**Backend and infrastructure**

- [ ] Add graph domain DTOs, a graph query port, an ingestion/projection service
  and a Neo4j adapter under the knowledge module. Use the shared
  retrieval adapter boundary for a later GraphRAG retriever.
- [x] Introduce Neo4j in EKE-Infra when the graph milestone starts. Keep
  PostgreSQL as the canonical store for documents, source evidence and access.
- [ ] Derive entities and relationships from reviewed structured fields and
  document chunks. Begin with organizations, people, projects, products and
  documents. Extract candidate relationships with SLM and retain exact source
  evidence. Apply consistent entity normalization within each tenant.
- [ ] Model document and document-version nodes, entity nodes, mention edges
  and typed entity relationships. Each derived claim references its version
  and evidence chunk or field. Build and refresh the projection through durable,
  idempotent jobs.
- [ ] Validate relationship evidence against the stored version, and retain
  review state for ambiguous entity matches and proposed relationships.
- [ ] Determine the allowed version set using current PostgreSQL policy before
  graph traversal. Limit the graph query and returned nodes, edges, labels,
  aggregates and counts to authorized evidence. Recheck the referenced versions
  before returning results, including after permission or index changes.
  Default graph queries select active documents and their current published
  versions, with historical evidence available through an explicit authorized
  version scope.
- [ ] Implement entity search, bounded neighbor expansion, and evidence detail.
  Allow users to filter by entity type, relationship type and accessible document.
  Update graph projections when new versions are published or documents archived.

**UI**

- [ ] Add the Knowledge Graph workspace to the existing navigation. Use a
  React-compatible graph visualization library after evaluating its interaction
  and license requirements.
- [ ] Implement zoom/pan, entity search, relation filters, neighbor expansion and
  an evidence inspector. Include accessible list/detail alternatives.
- [x] Open the authorized source document/version and highlight its evidence.
  Display an explicit empty state for an authorized query with no visible graph.

**Acceptance.** Two related authorized documents produce a connected graph with
clickable evidence. A restricted document contributes no visible nodes,
relationship facts, labels or counts to an unauthorized user's graph.
Reprocessing or rebuilding the projection produces consistent relationships.

## 6. Proposed API contracts

All feature routes use the existing `/api/v1` router and bearer authentication.
Use the existing unversioned compatibility routes where the frontend currently
depends on them. Paths below are the implementation targets.

| Method and path | Purpose |
| --- | --- |
| `GET /identity/me` | Trusted document identity and effective capabilities |
| `GET /organizations/{id}/members` | Scoped membership list |
| `POST /organizations/{id}/members` | Authorized account-to-user membership assignment |
| `PATCH /organizations/{id}/members/{user_id}` | Update role or business scope |
| `GET /documents/{id}/access` | Document access settings and effective management capability |
| `PATCH /documents/{id}/access` | Change classification, scope and restricted user grants |
| `GET /documents` | Existing authorized document listing |
| `POST /documents/search` | Paginated library query and authorized filters |
| `POST /documents` | Create from file upload or a valid stored OCR run, return job or document reference |
| `POST /ocr/markdown?persist=true` | Opt-in OCR result storage, returning an account-owned run reference |
| `GET /documents/{id}` | Existing metadata and accessible published content |
| `PATCH /documents/{id}` | Update business metadata, including title, document type and tags |
| `POST /documents/{id}/archive` | Archive the logical document |
| `GET /documents/{id}/jobs/{job_id}` | Authorized durable ingestion status |
| `POST /documents/{id}/jobs/{job_id}/retry` | Retry a recoverable processing job |
| `GET /documents/{id}/versions` | Authorized revision history |
| `POST /documents/{id}/versions` | Create a pending revision |
| `GET /documents/{id}/versions/{version_id}` | Version details, Markdown, fields and source metadata |
| `PATCH /documents/{id}/versions/{version_id}/review` | Edit pending review content with revision checking |
| `POST /documents/{id}/versions/{version_id}/publish` | Validate, persist and publish a ready revision |
| `POST /documents/{id}/versions/{version_id}/restore` | Restore as a new revision |
| `GET /documents/{id}/versions/{version_id}/file` | Authenticated original file stream |
| `GET /documents/{id}/versions/{version_id}/artifacts/{artifact_id}` | Authenticated derived artifact stream |
| `POST /chat/ask` | Existing chat request with optional explicit document/version scope |
| `GET /graph/entities` | Search accessible entities by type or name |
| `GET /graph/entities/{id}/neighbors` | Bounded, authorized relationship expansion |
| `GET /graph/relationships/{id}/evidence` | Source references for visible relationship claims |

Use typed DTOs for each operation. For document creation, job dispatch and
publication, agree on idempotency keys and concurrency fields before coding the
endpoint. Use 202 for accepted background jobs, 409 for revision conflicts and
the existing sanitized request-validation and permission responses. Add the
versioned contracts to Swagger and keep existing clients working through
additive response fields.

## 7. Frontend organization

Add feature-specific folders in the existing React application while preserving
the navigation shell, shared authentication client and bilingual settings.

```text
EKE-UI/src/
  components/
    documents/
      DocumentLibrary.tsx
      DocumentDetails.tsx
      DocumentUpload.tsx
      DocumentVersionHistory.tsx
      DocumentVersionDiff.tsx
      DocumentAccessPanel.tsx
    document-chat/
      DocumentChatWorkspace.tsx
      CitationList.tsx
    knowledge-graph/
      KnowledgeGraphWorkspace.tsx
      GraphEvidencePanel.tsx
    access/
      AccessManagementWorkspace.tsx
      MemberPermissionsForm.tsx
  lib/
    documents/
    chat/
    graph/
    access/
    auth.ts
    i18n.ts
```

Use typed feature API clients, hooks for request lifecycle and state, and
components for presentation. Share the current authenticated OCR components
and PDF viewer across the document features. Store long-lived
document and policy data in the backend. Reset or refetch feature data when
the signed-in account or authorization scope changes.

## 8. Verification and implementation checkpoints

| Checkpoint | Deliverable | Completion evidence |
| --- | --- | --- |
| M1 | Membership and access management | Policy unit tests, authenticated API integration tests, cross-tenant and grant/revoke cases |
| M2 | Persistent document library | Real upload, OCR/SLM run, review, authorized search, reload persistence and job retry |
| M3 | Immutable document revisions | Migration backfill, old citation resolution, compare/restore, concurrent publication tests |
| M4 | Cited PDF chat | Scoped retrieval, local generation or extractive baseline, unsupported-evidence abstention and PDF citation navigation |
| M5 | Authorized graph exploration | Neo4j rebuild, provenance checks, permission filtering, graph UI and evidence navigation |
| Release | Integrated EKE-Ops workflow | Production identity integration, reproducible Compose startup, updated README/screenshots and verified root/submodule pins |

For each milestone:

- Run focused unit tests for DTO validation, policy, services and adapter contracts.
- Exercise the affected migrations and repository behavior against PostgreSQL,
  including upgrades from existing fixture data and rollback compatibility.
- Run authenticated integration tests for allowed and denied operations, including
  forged IDs, cross-tenant membership, stale permission changes, job ownership,
  historical access and direct MCP calls where relevant.
- Run the frontend TypeScript build and Vitest suite. Verify real UI flows in
  Chromium with the matching API and actual OCR/SLM runtime when applicable.
- Keep migrations, domain services, API contracts and UI work in logical commits
  across the affected repositories. Update the root gitlinks after committing and
  verifying the submodule changes.

The end-to-end demo uses the Atlas fixture identities and at least two related
documents with two revisions. A writer uploads and reviews a document, publishes
its revision, and queries it with PDF citations. An authorized user explores the
related entities, and an administrator revokes access. Verify that metadata,
binary downloads, chat evidence, graph results and historical versions are
removed from the revoked user's accessible results. Use the existing evaluation
cases to compare retrieval and citation behavior across identities.
