# Implementation Plan: Document Upload and Management

**Branch**: `001-document-upload-management` | **Date**: 2026-12-30 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-document-upload-management/spec.md`

## Summary

Add document upload, organization, discovery, sharing, management, reporting, trusted team membership, and dashboard integration to the existing ASP.NET Core/Blazor Server application. Files are stored in a private Azure Blob container; Azure SQL holds shared application metadata and scan state; an Azure Queue Storage trigger invokes an Azure Functions isolated-worker scanner asynchronously. The UI and serving services keep files unavailable until a clean scan result is persisted. Local development retains LocalDB and Azurite options; hosted app data uses Azure SQL, and document file operations additionally require the configured Azure Storage and Function services.

## Technical Context

**Language/Version**: C#; project currently targets `net11.0`, with ASP.NET Core and Entity Framework Core packages at version 8.0.0

**Primary Dependencies**: Blazor Server, Entity Framework Core 8.0, SQL Server, Azure SQL, Azure Blob Storage, Azure Queue Storage, Azure Functions .NET isolated worker, Bootstrap 5.3, ASP.NET Core authentication/authorization

**Storage**: Azure SQL for hosted application data, documents, team memberships, and scan outbox/state; private Azure Blob Storage for staged and clean files. LocalDB and Azurite may be used for local development with the Function running locally.

**Testing**: No dedicated test project currently exists; validate focused app and isolated-Function builds, queue/scan integration with Azurite or a test storage account, duplicate/retry/poison handling, and manual role/authorization scenarios

**Target Platform**: Web-only Blazor Server application plus a separately deployed C# Azure Functions isolated-worker app

**Project Type**: Blazor Server web application and an asynchronous Azure Functions worker

**Performance Goals**: Store and enqueue uploads up to 25 MB within 30 seconds; lists/search handle up to 500 documents within 2 seconds; eligible previews load within 3 seconds. Scan completion is asynchronous and has no separate SLA in the specification.

**Constraints**: Hosted application data uses Azure SQL; document upload and file access additionally require cloud connectivity; private Blob access; asynchronous fail-closed scanning; Azure SQL is shared by the app and Function; existing mock authentication remains training-only; service-level resource authorization is mandatory

**Scale/Scope**: Up to 500 documents for target list/search validation; four existing roles, existing project/task membership, administrator-managed document-sharing teams, and bounded Queue Storage scan work items

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Gate | Status | Evidence |
|---|---|---|
| Training purpose preserved | PASS | The feature retains the mock-auth and local-training context; no production-readiness claim is added |
| Explicit infrastructure dependencies | PASS | The cloud dependency is explicitly approved for document management; other existing training workflows remain local-first |
| Defense in depth | PASS | UI authorization and service/resource authorization are both planned; preview/download recheck access |
| Trusted team sharing | PASS | Team-share access uses administrator-managed membership, not user-editable profile departments |
| Simplicity/separation of concerns | PASS | Existing Models/Data/Services/Pages structure is retained; no speculative framework or microservice layer is introduced |
| Verified changes | PASS | The plan includes a focused build and role/authorization validation |
| Existing architecture preserved | PASS | Blazor Server, EF Core/SQL Server, DI, claims, and Razor pages remain in use; LocalDB remains available for local development |

No constitution gate is waived or violated.

### Post-design re-check

| Gate | Status | Result |
|---|---|---|
| Training purpose | PASS | Mock authorization and the configured scan service remain explicitly training-scoped |
| Explicit infrastructure dependencies | PASS | Blob, Queue, Functions, and Azure SQL dependencies are documented; document flows are not represented as offline-capable |
| Defense in depth | PASS | The design repeats authorization at UI and service/endpoint boundaries and makes preview/download server-checked |
| Simplicity | PASS | The design extends existing models/services/pages and adds only feature-required abstractions |
| Verified changes | PASS | Quickstart defines build/manual validation; no implementation changes were made in this planning workflow |
| Trusted team sharing | PASS | Team-share access uses administrator-managed membership, not user-editable profile departments |

## Project Structure

### Documentation (this feature)

```text
specs/001-document-upload-management/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── document-service-contract.md
└── checklists/
    └── requirements.md
```

### Source Code (repository root)

```text
├── ContosoDashboard/
│   ├── Data/
│   │   └── ApplicationDbContext.cs
│   ├── Models/
│   │   ├── Document.cs
│   │   ├── DocumentFile.cs
│   │   ├── DocumentShare.cs
│   │   ├── DocumentTag.cs
│   │   ├── DocumentActivity.cs
│   │   ├── Team.cs
│   │   ├── TeamMember.cs
│   │   └── ScanRequestOutbox.cs
│   ├── Services/
│   │   ├── IDocumentService.cs
│   │   ├── DocumentService.cs
│   │   ├── ITeamService.cs
│   │   ├── TeamService.cs
│   │   ├── IFileStorageService.cs
│   │   ├── AzureBlobFileStorageService.cs
│   │   ├── IScanQueue.cs
│   │   ├── AzureScanQueue.cs
│   │   └── ScanRequestOutboxDispatcher.cs
│   ├── Pages/
│   │   ├── Documents.razor
│   │   └── TeamManagement.razor
│   ├── Shared/
│   └── Program.cs
└── DocumentScan.Functions/
    ├── ScanUploadedDocumentFunction.cs
    ├── PoisonScanFunction.cs
    ├── IMalwareScanner.cs
    ├── DocumentScan.Functions.csproj
    ├── host.json
    └── Program.cs
```

**Structure Decision**: Keep the existing Blazor Server application and add a separate Azure Functions isolated-worker project for scanning. Uploads go to a private Blob container; Azure SQL stores the scan state and an outbox entry in the same transaction as the pending document; an app dispatcher publishes a small Queue Storage message containing document/blob/version references. The Queue-triggered Function scans that exact blob version and conditionally updates Azure SQL. Team sharing uses a canonical Team/TeamMember roster maintained by Administrators; the profile Department field is not an authorization source.

## Asynchronous Virus-Scan Flow

1. **Upload and stage**: The web app validates file type, size, metadata, project/task access, and owner permissions. It uploads bytes to a private quarantine Blob container and creates the Document, staged DocumentFile (`PendingScan`), and ScanRequestOutbox row in Azure SQL. If the database transaction fails, it removes the unreferenced staged blob. The uploader sees a pending-scan state; the staged blob is never served directly.
2. **Dispatch reliably**: An application background dispatcher reads undispatched outbox rows, sends a small JSON work item to the `document-scan` Queue Storage queue, then marks the outbox row dispatched. If queue publication fails, the outbox remains retryable. The queue item contains DocumentFileId, DocumentId, upload generation, Blob name, and ETag—not file bytes.
3. **Trigger and claim**: A C# Azure Functions isolated-worker Queue trigger reads the message, loads the candidate and document from Azure SQL, and claims the candidate only if it is pending or its prior scan lease expired and the generation/ETag match. The claim records a lease expiry so a retry can recover work abandoned by a crashed worker. Duplicate or stale messages are safe no-ops.
4. **Scan**: The Function reads the staged blob using its managed identity and invokes the scanner adapter. A clean verdict promotes the staged file to current `Available` state in Azure SQL. On replacement, the old clean file stays current until promotion succeeds; after promotion, the old blob is deleted. A malware detection rejects and removes the staged blob without affecting an existing clean file.
5. **Retry and terminal failure**: Transient storage/scanner errors fail the invocation so the Queue trigger can retry. Configure the dequeue limit and poison queue; a poison-queue handler marks the candidate `Failed`, leaves it inaccessible, and notifies the uploader. Terminal and threat verdicts are not retried as transient failures.
6. **Authorized serving**: Preview/download endpoints recheck document authorization and current-file status in Azure SQL, then stream the private blob through the application. No public container, direct permanent URL, or queue message grants access.

Use managed identity for the deployed web app and Function to access Azure SQL, Blob Storage, and Queue Storage. Local development uses local settings/credentials and Azurite where supported; never commit connection strings or secrets.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|-------------|-------------------------------------|
| None | No constitution violation identified | No complexity exception is required |
