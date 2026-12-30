---

description: "Dependency-ordered implementation tasks for document upload and management"
---

# Tasks: Document Upload and Management

**Input**: Design documents from `specs/001-document-upload-management/`

**Prerequisites**: `plan.md`, `spec.md`; also `data-model.md`, `contracts/document-service-contract.md`, `research.md`, and `quickstart.md`.

**Validation**: Focused automated and acceptance checks are included for the new upload, scan, authorization, and reporting behavior. No test project currently exists.

**Organization**: Tasks are grouped by the five prioritized user stories. Complete shared setup and foundations first; each story has an independently verifiable outcome.

**Cloud dependency**: Hosted document operations require the configured Azure SQL, private Azure Blob Storage, Azure Queue Storage, and Azure Functions scan worker. Local development may use LocalDB, Azurite, and a locally running Function; this is service emulation, not offline operation. Never treat missing cloud dependencies or a missing clean scan verdict as permission to serve a file.

## Phase 1: Setup

**Purpose**: Establish the separate isolated-worker project and focused test projects without implementing feature behavior.

- [ ] T001 Create the `DocumentScan.Functions/DocumentScan.Functions.csproj` isolated-worker project and its initial `Program.cs` and `host.json` structure, using the .NET 11 isolated-worker requirements in `research.md`.
- [ ] T002 [P] Create `tests/ContosoDashboard.Tests/ContosoDashboard.Tests.csproj` referencing `ContosoDashboard/ContosoDashboard.csproj` for focused application-service and authorization tests.
- [ ] T003 Create `tests/DocumentScan.Functions.Tests/DocumentScan.Functions.Tests.csproj` referencing `DocumentScan.Functions/DocumentScan.Functions.csproj` after T001 creates the worker project.
- [ ] T004 [P] Add non-secret setup guidance to `README.md` for hosted Azure SQL, private Blob, Queue, Function deployment, and least-privilege managed-identity role assignments; document LocalDB/Azurite plus a locally running Function for development and explicitly state hosted document upload/access does not work offline.

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Establish shared persistence, cloud clients, authenticated actor context, test configuration, and failure handling required before story implementation.

- [ ] T005 Configure the existing shared EF Core context and SQL Server registration in `ContosoDashboard/Data/ApplicationDbContext.cs` and `ContosoDashboard/Program.cs` to support the document, team, scan-state, outbox, and activity tables in Azure SQL hosted deployments and LocalDB development.
- [ ] T006 Add validated, secret-free storage and scan configuration binding in `ContosoDashboard/Program.cs` and `ContosoDashboard/appsettings.json` for the private Blob container, scan Queue, SQL, and worker-facing settings; fail closed when required document services are missing.
- [ ] T007 Register Azure Blob and Queue client abstractions and the document-service dependency graph in `ContosoDashboard/Program.cs` and `ContosoDashboard/Services/`; use managed identity for deployed access and local credentials/settings only for local development.
- [ ] T008 Add application-wide document error/result types and safe logging boundaries in `ContosoDashboard/Services/DocumentOperationResult.cs` and `ContosoDashboard/Services/DocumentServiceException.cs`; do not expose blob names, credentials, queue payloads, or scanner internals to users.
- [ ] T009 Establish the EF Core migration workflow and verify SQL Server provider configuration for Azure SQL hosted deployment and LocalDB development in `ContosoDashboard/Data/` and `ContosoDashboard/Program.cs`; leave feature tables/indexes to the story migrations in T021, T046, and T065.
- [ ] T010 Create shared test fixtures and configuration validation in `tests/ContosoDashboard.Tests/DocumentTestFixture.cs` and `tests/DocumentScan.Functions.Tests/ScanFunctionTestFixture.cs`; allow controlled SQL/storage availability and scanner outcomes without claiming offline cloud operation.
- [ ] T011 Add foundational tests in `tests/ContosoDashboard.Tests/ConfigurationTests.cs` and `tests/ContosoDashboard.Tests/ApplicationDbContextTests.cs` for missing required service settings, connection-provider selection, and SQL connectivity configuration without assuming feature entities already exist.
- [ ] T012 Add a worker-project build validation task in `tests/DocumentScan.Functions.Tests/WorkerStartupTests.cs` that confirms isolated-worker startup/configuration and shared SQL connectivity requirements without embedding secrets.

**Checkpoint**: Shared persistence, configured cloud clients, isolated worker project, and focused validation harness are ready. User stories must not bypass these foundations.

## Phase 3: User Story 1 - Upload and organize documents (Priority: P1, MVP)

**Goal**: Accept valid single or multiple uploads with required metadata, store each file privately, persist a pending candidate and transactional scan outbox, and keep it inaccessible until the asynchronous worker records a clean scan.

**Independent Test**: With SQL, Blob, Queue, and a running Function available (Azurite/local services are acceptable for local development), upload a permitted file and verify pending then clean/available state; verify invalid, threat-detected, transient, terminal/poison, duplicate, stale-generation, and unavailable-service cases never expose an unsafe file. Covers spec US1 acceptance scenarios and `quickstart.md` scenarios 1–3 and 12.

### Focused validation and acceptance coverage

- [ ] T013 [P] [US1] Add upload validation tests in `tests/ContosoDashboard.Tests/UploadValidationTests.cs` for the supported extension/content-type allowlist, required title/category, per-file 25 MB maximum, optional description/project/task/tags, multi-file per-item outcomes, and retryable failed uploads.
- [ ] T014 [P] [US1] Add transactional upload/outbox tests in `tests/ContosoDashboard.Tests/DocumentUploadTransactionTests.cs` proving each stored candidate and its outbox row commit together and failed database persistence cleans up the unreferenced staged blob.
- [ ] T015 [P] [US1] Add isolated-worker scan tests in `tests/DocumentScan.Functions.Tests/ScanUploadedDocumentFunctionTests.cs` for clean, threat, transient error, duplicate message, stale generation/ETag, expired lease recovery, and conditional promotion.
- [ ] T016 [P] [US1] Add poison and dispatch-retry tests in `tests/DocumentScan.Functions.Tests/PoisonScanFunctionTests.cs` and `tests/ContosoDashboard.Tests/ScanRequestOutboxDispatcherTests.cs` for retryable queue-send failures, dequeue exhaustion, failed/inaccessible status, and uploader notification.

### Implementation

- [ ] T017 [P] [US1] Create the `Document` entity in `ContosoDashboard/Models/Document.cs`; implement `Document.Title` (required, max 255; `data-model.md` — `Document.Title`), `Document.Description` (optional, max 2000; `data-model.md` — `Document.Description`), `Document.Category` (required and one of the six finalized categories; `data-model.md` — `Document.Category`), required uploader and optional project/task references with matching task/project association (`data-model.md` — `Document.UploadedByUserId`, `Document.ProjectId`, `Document.TaskId`), and required upload/update timestamps (`data-model.md` — `Document.UploadedAtUtc`, `Document.UpdatedAtUtc`).
- [ ] T018 [P] [US1] Create `DocumentFile` in `ContosoDashboard/Models/DocumentFile.cs`; implement required document/blob identity and ETag, display-only filename, validated type, 0–25 MB file size, generation, scan states, optional lease expiry, current flag, and upload time using the canonical definitions `data-model.md` — `DocumentFile.DocumentId`, `DocumentFile.BlobName`, `DocumentFile.BlobETag`, `DocumentFile.OriginalFileName`, `DocumentFile.FileSizeBytes`, `DocumentFile.ContentType`, `DocumentFile.UploadGeneration`, `DocumentFile.ScanStatus`, `DocumentFile.ScanLeaseExpiresAtUtc`, `DocumentFile.IsCurrent`, and `DocumentFile.UploadedAtUtc`.
- [ ] T019 [P] [US1] Create `ScanRequestOutbox` in `ContosoDashboard/Models/ScanRequestOutbox.cs` with generated ID, required candidate/generation/creation time, nullable dispatch time, and retry count as defined by `data-model.md` — `ScanRequestOutbox.ScanRequestOutboxId`, `ScanRequestOutbox.DocumentFileId`, `ScanRequestOutbox.UploadGeneration`, `ScanRequestOutbox.CreatedAtUtc`, `ScanRequestOutbox.DispatchedAtUtc`, and `ScanRequestOutbox.AttemptCount`.
- [ ] T020 [P] [US1] Create document tags in `ContosoDashboard/Models/DocumentTag.cs`; implement required document/name, case-insensitive normalized tag name, and unique document/normalized-name pair as defined by `data-model.md` — `DocumentTag.DocumentId` and `DocumentTag.Name`.
- [ ] T021 [US1] Register document/file/outbox/tag relationships and indexes in `ContosoDashboard/Data/ApplicationDbContext.cs` and add the corresponding migration under `ContosoDashboard/Data/Migrations/`, including at most one current file per document and the candidate/outbox constraints from `data-model.md`.
- [ ] T022 [US1] Define upload request/result and status contracts in `ContosoDashboard/Services/IDocumentService.cs` for per-file progress, pending, available, rejected, and failed outcomes, enforcing the internal contract in `contracts/document-service-contract.md`.
- [ ] T023 [US1] Implement private staged-blob upload and cleanup in `ContosoDashboard/Services/IFileStorageService.cs` and `ContosoDashboard/Services/AzureBlobFileStorageService.cs`; persist no public URL and make no staged content user-readable.
- [ ] T024 [US1] Implement `UploadAsync` and `GetScanStatusAsync` in `ContosoDashboard/Services/DocumentService.cs` to validate metadata/file/associations, authorize employee and Project Manager uploads against applicable project/task access, store privately, and commit pending document/file/outbox state in one Azure SQL transaction; return pending only after durable persistence.
- [ ] T025 [US1] Implement the queue message contract and `IScanQueue`/`AzureScanQueue` in `ContosoDashboard/Services/IScanQueue.cs` and `ContosoDashboard/Services/AzureScanQueue.cs`; publish only document/file identifiers, generation, blob name, and ETag, never file bytes.
- [ ] T026 [US1] Implement retryable outbox dispatch in `ContosoDashboard/Services/ScanRequestOutboxDispatcher.cs` and register its hosted dispatcher in `ContosoDashboard/Program.cs`; mark rows dispatched only after Queue acceptance and tolerate duplicate sends.
- [ ] T027 [US1] Select and integrate a malware-scanner engine supported by the deployed Function runtime, then implement the queue-triggered isolated-worker flow in `DocumentScan.Functions/ScanUploadedDocumentFunction.cs` and `DocumentScan.Functions/IMalwareScanner.cs`; document the engine's deployment/configuration, claim only matching pending/expired-lease candidates, scan the exact ETag/generation, persist clean promotion conditionally, reject threats, and rethrow transient failures for configured Queue retry.
- [ ] T028 [US1] Configure Queue retry/dequeue and poison-queue handling in `DocumentScan.Functions/host.json` and `DocumentScan.Functions/PoisonScanFunction.cs`; terminal candidates become Failed, remain inaccessible, and notify their uploader without retrying a threat verdict as transient.
- [ ] T029 [US1] Implement safe upload status/progress and per-file outcomes in `ContosoDashboard/Pages/Documents.razor`; keep actions within the three-primary-action target and display cloud-service or scan failure clearly without offering offline upload/access.
- [ ] T030 [US1] Add the focused upload/scan acceptance suite in `tests/ContosoDashboard.Tests/DocumentUploadAcceptanceTests.cs` covering supported and rejected files, required metadata, 25 MB boundary, pending invisibility, clean availability, threat rejection, transient retry, poison failure, outbox retry, and unavailable dependencies.

**Checkpoint**: US1 is independently usable only when the file is private, status/outbox are durable, and a clean asynchronous result is required before availability.

## Phase 4: User Story 2 - Find and use permitted documents (Priority: P1)

**Goal**: Provide authorized document collections, search/filter/sort, project access, previews, and downloads with a fresh service-level authorization and current-clean-file check.

**Independent Test**: Seed clean document records and verify an owner's collection, project-member access, explicit shared-access integration once US3 is complete, filters/sorts/search, supported preview/download, role isolation, reauthorization after revocation, and cloud outage handling. Covers spec US2 acceptance scenarios and `quickstart.md` scenarios 4–5 and 10.

### Focused validation and acceptance coverage

- [ ] T031 [P] [US2] Add list/search authorization tests in `tests/ContosoDashboard.Tests/DocumentQueryAuthorizationTests.cs` for owner, project member, nonmember, role, and current-file visibility, including exclusion of pending/rejected/failed candidates.
- [ ] T032 [P] [US2] Add query behavior tests in `tests/ContosoDashboard.Tests/DocumentSearchTests.cs` for title/description/tag/uploader/project search, category/project/date filters, all four sort options, empty results, and bounded results; measure the 500-document performance target in T073 rather than a timing-sensitive unit test.
- [ ] T033 [P] [US2] Add authorized file-access tests in `tests/ContosoDashboard.Tests/DocumentFileAccessTests.cs` for fresh authorization, PDF/image preview, supported-format download, access revocation, and service outage fail-closed behavior.

### Implementation

- [ ] T034 [US2] Implement `CanAccessAsync`, accessible collection/search, and role/resource policy evaluation in `ContosoDashboard/Services/DocumentService.cs`; derive access from ownership, project membership, current canonical team membership, active explicit shares, and Administrator read-only access—not profile Department.
- [ ] T035 [US2] Implement bounded list/filter/sort/search queries and indexes in `ContosoDashboard/Services/DocumentService.cs` and `ContosoDashboard/Data/ApplicationDbContext.cs` for up to 500 displayed documents and the documented search fields.
- [ ] T036 [US2] Implement authorization-checked streaming preview/download in `ContosoDashboard/Services/DocumentService.cs` and `ContosoDashboard/Services/AzureBlobFileStorageService.cs`; read only a current `Available` file, permit preview only for PDF/images, recheck access on each request, and never expose permanent Blob URLs.
- [ ] T037 [US2] Implement collection, search, filters, sorting, empty state, and file actions in `ContosoDashboard/Pages/Documents.razor` with title/category/date/size/project metadata and pending/failed separation from available results.
- [ ] T038 [US2] Add project document access entry points in `ContosoDashboard/Pages/ProjectDetails.razor` and `ContosoDashboard/Services/ProjectService.cs`, preserving project membership checks in the service and preventing document access from granting broader project access.
- [ ] T039 [US2] Add collection, search, access-revocation, and file-service failure acceptance coverage in `tests/ContosoDashboard.Tests/DocumentDiscoveryAcceptanceTests.cs`; validate the 500-item/list-search and eligible preview targets from `quickstart.md` using configured SQL and storage services.

**Checkpoint**: US2 must deny every file open that fails a fresh authorization or current-clean-file check, including when cloud services are unavailable.

## Phase 5: User Story 3 - Manage and share documents (Priority: P2)

**Goal**: Let owners manage metadata, stage safe replacements, delete after confirmation, and share to individuals or trusted admin-managed teams; enforce Team Lead, Project Manager, and Administrator boundaries.

**Independent Test**: As an owner, edit metadata, replace a file while retaining the approved current file until clean promotion, share directly and to a team, and delete a separate document after confirmation. Verify nonowners, nonmembers, profile-department matches, Team Lead scope, Project Manager deletion, and Administrator read-only behavior. Covers spec US3 acceptance scenarios and `quickstart.md` scenarios 6, 7, and 11.

### Focused validation and acceptance coverage

- [ ] T040 [P] [US3] Add management authorization tests in `tests/ContosoDashboard.Tests/DocumentManagementAuthorizationTests.cs` for owner, in-scope/out-of-scope Team Lead, Project Manager project deletion, and Administrator read-only permissions.
- [ ] T041 [P] [US3] Add replacement/deletion tests in `tests/ContosoDashboard.Tests/DocumentReplacementAndDeletionTests.cs` for pending replacement retaining the old clean file, clean promotion, rejected/failed replacement preservation, confirmation cancellation, and permanent deletion cleanup.
- [ ] T042 [P] [US3] Add trusted-team and sharing tests in `tests/ContosoDashboard.Tests/DocumentSharingTests.cs` for direct/team grants, current-roster access changes, department spoof resistance, project non-escalation, notifications, and Shared with Me.

### Implementation

- [ ] T043 [P] [US3] Create canonical `Team` in `ContosoDashboard/Models/Team.cs`; implement required name (max 100), unique team name, and required creation timestamp as defined by `data-model.md` — `Team.Name` and `Team.CreatedAtUtc`.
- [ ] T044 [P] [US3] Create `TeamMember` in `ContosoDashboard/Models/TeamMember.cs`; implement required team/user references, added timestamp, and unique team/user pair as defined by `data-model.md` — `TeamMember.TeamId`, `TeamMember.UserId`, and `TeamMember.AddedAtUtc`.
- [ ] T045 [P] [US3] Create `DocumentShare` in `ContosoDashboard/Models/DocumentShare.cs`; implement required document/sharer/time, mutually exclusive user-or-team recipient, owner-only creation, and Pending/Active/Revoked status as defined by `data-model.md` — `DocumentShare.DocumentId`, `DocumentShare.RecipientUserId`, `DocumentShare.RecipientTeamId`, `DocumentShare.SharedByUserId`, `DocumentShare.SharedAtUtc`, and `DocumentShare.Status`.
- [ ] T046 [US3] Register team/member/share relationships and uniqueness/recipient constraints in `ContosoDashboard/Data/ApplicationDbContext.cs` and add the corresponding migration under `ContosoDashboard/Data/Migrations/`; keep `User.Department` outside authorization.
- [ ] T047 [US3] Implement Administrator-only team create/add/remove operations in `ContosoDashboard/Services/ITeamService.cs` and `ContosoDashboard/Services/TeamService.cs`, with membership changes immediately reflected in team-share authorization.
- [ ] T048 [US3] Implement metadata update, owner-only replacement/share, and owner/Project Manager/in-scope Team Lead delete authorization in `ContosoDashboard/Services/IDocumentService.cs` and `ContosoDashboard/Services/DocumentService.cs`; keep Administrator operations read-only and replacement queued through the transactional outbox.
- [ ] T049 [US3] Implement replacement cleanup and atomic clean promotion in `ContosoDashboard/Services/DocumentService.cs` and `DocumentScan.Functions/ScanUploadedDocumentFunction.cs`; retain old clean file until new scan is clean and remove rejected/failed staged blobs without replacing it.
- [ ] T050 [US3] Implement direct/team sharing and recipient notifications in `ContosoDashboard/Services/DocumentService.cs` and `ContosoDashboard/Services/NotificationService.cs`; a share grants only document access and resolves team access through current TeamMember rows.
- [ ] T051 [US3] Implement owner management, replacement status, confirmed delete, share recipients, and “Shared with Me” views in `ContosoDashboard/Pages/Documents.razor`; expose Administrator read/preview/download without mutation controls.
- [ ] T052 [US3] Implement Administrator team roster management in `ContosoDashboard/Pages/TeamManagement.razor` with service-side role enforcement and no Department-based roster derivation.
- [ ] T053 [US3] Add management/sharing acceptance coverage in `tests/ContosoDashboard.Tests/DocumentManagementAcceptanceTests.cs` for every role boundary, file replacement lifecycle, confirmation, direct/team access, roster change, notification, and project-isolation behavior.

**Checkpoint**: Team shares must follow the current administrator-managed roster; neither profile Department nor a document share grants project membership.

## Phase 6: User Story 4 - Use project, task, and dashboard document entry points (Priority: P2)

**Goal**: Connect authorized documents to project/task workflows and show the current user's recent uploads and document count on the dashboard.

**Independent Test**: Upload from task context and confirm project/task association and project-member notification; verify authorized task/project document lists, five latest personal uploads, and dashboard count. Covers spec US4 acceptance scenarios and `quickstart.md` scenario 8.

### Focused validation and acceptance coverage

- [ ] T054 [P] [US4] Add task/project association tests in `tests/ContosoDashboard.Tests/TaskDocumentAssociationTests.cs` for task-to-project consistency, task-context upload authorization, and denial of unauthorized project/task IDs.
- [ ] T055 [P] [US4] Add dashboard query tests in `tests/ContosoDashboard.Tests/DocumentDashboardTests.cs` for current-user-only five most recent uploads, accurate document count, and authorized project/task document lists.

### Implementation

- [ ] T056 [US4] Implement authorized task-document retrieval and upload context in `ContosoDashboard/Services/TaskService.cs` and `ContosoDashboard/Services/DocumentService.cs`, automatically associating task uploads with the task's project and rejecting mismatched or unauthorized associations.
- [ ] T057 [US4] Add task-related document list and upload entry points in `ContosoDashboard/Pages/Tasks.razor` and `ContosoDashboard/Pages/ProjectDetails.razor` with service-level access enforcement.
- [ ] T058 [US4] Implement current-user recent document and count queries in `ContosoDashboard/Services/DashboardService.cs`; return no more than five personal recent uploads and avoid leaking another user's documents.
- [ ] T059 [US4] Add the recent-document widget and document count to `ContosoDashboard/Pages/Index.razor`, preserving existing dashboard behavior and making cloud dependency failures explicit for document-specific content.
- [ ] T060 [US4] Implement project-member in-app notifications for newly added project documents in `ContosoDashboard/Services/DocumentService.cs` and `ContosoDashboard/Services/NotificationService.cs`, only after the clean scan result is committed as required by the service contract.
- [ ] T061 [US4] Add task/project/dashboard acceptance tests in `tests/ContosoDashboard.Tests/DocumentContextAcceptanceTests.cs` covering associations, authorization, project notifications, recent five, and count.

**Checkpoint**: Task/document context follows existing project membership rules; dashboard summaries remain scoped to the current user where specified.

## Phase 7: User Story 5 - Review document activity (Priority: P3)

**Goal**: Persist append-only records for relevant document actions and provide Administrator-only activity summaries for types, uploaders, downloads, previews, shares, uploads, and deletions.

**Independent Test**: Perform uploads, previews, downloads, shares, and deletions; verify actor/document/time audit data and report aggregates, then verify every non-Administrator report request is denied. Covers spec US5 acceptance scenarios and `quickstart.md` scenario 9.

### Focused validation and acceptance coverage

- [ ] T062 [P] [US5] Add append-only activity tests in `tests/ContosoDashboard.Tests/DocumentActivityTests.cs` for upload, download, preview, share, and delete actor/document/time data and nullable document retention after deletion.
- [ ] T063 [P] [US5] Add reporting authorization and aggregate tests in `tests/ContosoDashboard.Tests/DocumentActivityReportTests.cs` for Administrator-only access, date ranges, document types, active uploaders, downloads, previews, shares, uploads, and deletions.

### Implementation

- [ ] T064 [P] [US5] Create `DocumentActivity` in `ContosoDashboard/Models/DocumentActivity.cs`; implement optional document reference, required action/user/time, optional non-sensitive details (max 500), and action values Upload/Download/Preview/Delete/Share as defined by `data-model.md` — `DocumentActivity.DocumentId`, `DocumentActivity.Action`, `DocumentActivity.UserId`, `DocumentActivity.OccurredAtUtc`, and `DocumentActivity.Details`.
- [ ] T065 [US5] Register append-only activity relationships and reporting indexes in `ContosoDashboard/Data/ApplicationDbContext.cs` and create the migration under `ContosoDashboard/Data/Migrations/`; retain activity after document deletion without retaining user-visible document data.
- [ ] T066 [US5] Record authorized upload, preview, download, share, and delete actions in `ContosoDashboard/Services/DocumentService.cs` only after authorization succeeds, with deletion audit retained when document metadata is removed.
- [ ] T067 [US5] Implement bounded Administrator-only activity aggregation in `ContosoDashboard/Services/DocumentService.cs` and expose `GetActivityReportAsync` through `ContosoDashboard/Services/IDocumentService.cs`, including supported date range and required action/type/uploader/access summaries.
- [ ] T068 [US5] Add an Administrator-only activity/report view in `ContosoDashboard/Pages/DocumentActivityReport.razor` and its navigation entry in `ContosoDashboard/Shared/NavMenu.razor`; enforce authorization again in the service.
- [ ] T069 [US5] Add end-to-end activity/report acceptance coverage in `tests/ContosoDashboard.Tests/DocumentActivityReportAcceptanceTests.cs`, including retained deletion activity and denied non-Administrator access.

**Checkpoint**: Reports aggregate persisted activity and cannot be accessed by non-Administrators; activity details contain no secrets or file content.

## Phase 8: Polish & Cross-Cutting Validation

**Purpose**: Verify the full implementation against service contracts, resolved clarifications, performance bounds, and the quickstart without overstating deployment or offline capability.

- [ ] T070 [P] Complete contract-to-implementation traceability in `specs/001-document-upload-management/contracts/document-service-contract.md` and `specs/001-document-upload-management/quickstart.md` after implementation; update only if an implemented behavior or setup step differs from the accepted contract.
- [ ] T071 Run the documented application restore/build and focused tests from `specs/001-document-upload-management/quickstart.md` against configured SQL and Blob/Queue services, then build `DocumentScan.Functions/DocumentScan.Functions.csproj`; record actual results without claiming cloud-dependent flows work offline.
- [ ] T072 Run the role/resource authorization, trusted-team roster, fail-closed scanning, retry/poison, replacement preservation, and duplicate/stale-message scenarios in `specs/001-document-upload-management/quickstart.md`; capture any failures in the relevant focused test files under `tests/`.
- [ ] T073 Validate the 25 MB/30-second upload, 500-document/2-second list and search, and 3-second eligible-preview targets using configured SQL, Blob, Queue, and Function services; document measured results and service configuration in `specs/001-document-upload-management/quickstart.md`.
- [ ] T074 Review user-visible errors and configuration documentation in `ContosoDashboard/Pages/Documents.razor`, `ContosoDashboard/Pages/TeamManagement.razor`, `README.md`, and `specs/001-document-upload-management/quickstart.md` for safe failure messaging, secret-free examples, and explicit cloud-service requirements.

## Dependencies & Execution Order

### Phase dependencies

- **Setup (Phase 1)**: T001–T004; independent project/test scaffolding may proceed in parallel where marked.
- **Foundational (Phase 2)**: T005–T012; requires project structure and blocks all user-story implementation.
- **US1 (Phase 3)**: Depends on the foundation; establishes documents, candidate scans, and durable queue dispatch. MVP scope is US1 plus its required foundations.
- **US2 (Phase 4)**: Depends on the foundation and US1 entities/file-state rules. It can be developed against clean seeded records, but cross-story share cases are validated after US3.
- **US3 (Phase 5)**: Depends on the foundation and US1 scan lifecycle for replacement; it builds on US2 access semantics for collection and preview/share validation.
- **US4 (Phase 6)**: Depends on US1 document persistence and US2 access checks; notification and contextual acceptance also exercise US3 sharing behavior where applicable.
- **US5 (Phase 7)**: Depends on US1–US3 action-producing flows so audit/report acceptance covers uploads, file access, sharing, and deletion.
- **Polish (Phase 8)**: Depends on all desired stories being integrated and their focused checks passing.

### Story completion order

1. US1 (P1) — upload, transactional outbox, isolated-worker scan, pending-to-clean/failed lifecycle.
2. US2 (P1) — authorized discovery, preview, download, and cloud dependency failure behavior.
3. US3 (P2) — trusted team management, owner management/sharing, role boundaries, replacement/deletion.
4. US4 (P2) — project/task/dashboard contextual integration and notifications.
5. US5 (P3) — activity and administrator reporting.

US2 can be implemented independently after the foundational phase using clean seeded data, but its explicit team-share authorization cases require US3's canonical team membership implementation. US3 replacement requires US1's scan/outbox path. US4 requires document access services; US5's complete report acceptance requires action logging from earlier stories.

### Within each story

- Complete focused validation tasks before the corresponding implementation tasks; tests should fail for missing behavior and pass once the story is complete.
- Implement entities before EF mappings/migrations and services; persist outbox rows in the same SQL transaction as pending candidates.
- Implement the service authorization and file-state checks before exposing page actions.
- Exercise all acceptance cases against configured database/storage/worker services or controlled test fixtures; do not describe cloud-dependent document operations as offline-capable.

### Parallel opportunities

- Setup: T002 and T004 may proceed independently of T001. T003 follows T001 because it references the Function project.
- Foundation: configuration and test-fixture work can be parallelized after setup, while context/migration work is coordinated with the shared `ApplicationDbContext`.
- US1: T013–T016 are independent test files; entity tasks T017–T020 are independent model files. Worker tests and web-service tests may be authored separately.
- US2: T031–T033 are independent test files; query, access, and UI work can proceed in parallel after the service contract is agreed.
- US3: T040–T042 are independent test files; T043–T045 are separate entity files. Coordinate any shared DbContext, document service, and page edits.
- US4: T054–T055 are independent test files; dashboard work can proceed separately from task context work.
- US5: T062–T064 can proceed in parallel in distinct test/model files; coordinate shared activity wiring and reporting UI.

## Parallel Examples

### User Story 1

```text
T013 tests/ContosoDashboard.Tests/UploadValidationTests.cs
T014 tests/ContosoDashboard.Tests/DocumentUploadTransactionTests.cs
T015 tests/DocumentScan.Functions.Tests/ScanUploadedDocumentFunctionTests.cs
T016 tests/DocumentScan.Functions.Tests/PoisonScanFunctionTests.cs and tests/ContosoDashboard.Tests/ScanRequestOutboxDispatcherTests.cs
T017 ContosoDashboard/Models/Document.cs
T018 ContosoDashboard/Models/DocumentFile.cs
T019 ContosoDashboard/Models/ScanRequestOutbox.cs
T020 ContosoDashboard/Models/DocumentTag.cs
```

### User Story 3

```text
T040 tests/ContosoDashboard.Tests/DocumentManagementAuthorizationTests.cs
T041 tests/ContosoDashboard.Tests/DocumentReplacementAndDeletionTests.cs
T042 tests/ContosoDashboard.Tests/DocumentSharingTests.cs
T043 ContosoDashboard/Models/Team.cs
T044 ContosoDashboard/Models/TeamMember.cs
T045 ContosoDashboard/Models/DocumentShare.cs
```

## Implementation Strategy

### MVP first

1. Complete Phase 1 and Phase 2.
2. Complete US1 including focused validation and a configured SQL + Blob + Queue + Function scan flow.
3. Stop and validate US1: pending files remain private, clean results alone become available, and threat/transient/poison/unavailable-service cases fail closed.
4. Demonstrate only with the configured hosted services or explicitly running local emulators and Function; do not claim offline cloud operation.

### Incremental delivery

1. Setup and foundation → shared persistence/configuration ready.
2. US1 → upload and asynchronous safe scan MVP.
3. US2 → permitted discovery, preview, and download.
4. US3 → management, trusted team sharing, and permission boundaries.
5. US4 → contextual project/task and dashboard integration.
6. US5 → retained activity and administrator reporting.
7. Polish → focused builds, acceptance scenarios, and measured performance targets.

## Notes

- Every task uses the required checkbox, sequential ID, optional parallel marker, story label only within user-story phases, and an explicit repository path.
- Data-model field constraints are cited at their implementing entity tasks using exact `Entity.field` names; the model document remains canonical.
- Automated and acceptance validation is included at the user's request. The current repository has no dedicated test project.
- Queue messages carry references only. The transactional SQL outbox, generation/ETag validation, idempotent scan claims, retry behavior, and poison handling are required; do not substitute a direct non-durable queue send.
- Document access is service- and resource-authorized on every list/open operation. Team shares use only Administrator-managed Team/TeamMember records.
- Never serve staged, pending, scanning, rejected, or failed files; never treat an unavailable scan/cloud dependency as a clean result.
