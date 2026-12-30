# Quickstart: Validate Document Upload and Management

## Prerequisites

- .NET 11 SDK (the project targets `net11.0`)
- `dotnet --version` reports 11.x; if `dotnet` is not recognized in PowerShell, add `C:\Program Files\dotnet` to `PATH` and reopen the terminal
- Azure Functions Core Tools v4 for the isolated-worker function
- Azure SQL for hosted deployments; SQL Server LocalDB may be used when the web app and Function both run locally
- Azure Blob Storage and Azure Queue Storage for hosted validation, or Azurite Blob/Queue emulation for local development
- Repository dependencies restored
- A malware-scanner implementation configured for the Function worker

Document upload, scanning, preview, and download require storage, queue, scan worker, and shared database connectivity. The Function must return clean, threat-detected, and retryable-failure outcomes; files remain unavailable without a clean result. Use local settings or user secrets for development credentials; never commit secrets.

## Setup

```powershell
Set-Location C:\TrainingProjects\ContosoDashboard
dotnet restore .\ContosoDashboard\ContosoDashboard.csproj
dotnet build .\ContosoDashboard\ContosoDashboard.csproj
dotnet restore .\DocumentScan.Functions\DocumentScan.Functions.csproj
dotnet build .\DocumentScan.Functions\DocumentScan.Functions.csproj
dotnet test .\tests\ContosoDashboard.Tests\ContosoDashboard.Tests.csproj
dotnet test .\tests\DocumentScan.Functions.Tests\DocumentScan.Functions.Tests.csproj
```

Start Azurite in a separate terminal. In another terminal, start the Function host:

```powershell
Set-Location .\DocumentScan.Functions
func start
```

In a third terminal, run the web app:

```powershell
Set-Location C:\TrainingProjects\ContosoDashboard
dotnet run --project .\ContosoDashboard\ContosoDashboard.csproj
```

For local development, start Azurite for Blob and Queue Storage and configure the app and Function to use the same local SQL database. For hosted validation, configure Azure SQL, a private Blob container, the scan queue, and the Function app; configure the Function and web app with least-privilege managed identities. Open the app URL shown in launch settings and log in through the mock login page.

## Validation Scenarios

1. **Upload and collection**
   - Log in as Ni Kang.
   - Upload a permitted PDF under 25 MB with title and category.
   - Confirm the upload returns Pending Scan and is not downloadable.
   - Wait for the Queue-triggered Function to report a clean result; confirm the document appears under My Documents with uploader, size, type, and upload date.

2. **Validation**
   - Submit missing title/category, an unsupported file, and a file over 25 MB.
   - Confirm no document is made available and each error is clear.

3. **Scanning fail closed**
   - Simulate a threat verdict and confirm the candidate is rejected, never appears as available, and cannot be previewed or downloaded.
   - Simulate a transient scanner failure and confirm queue retry; exhaust retries and confirm the poison-queue handler marks the candidate Failed and notifies the uploader.
   - Stop Queue Storage temporarily and confirm the outbox retains the pending request for later dispatch.

4. **Discovery and authorization**
   - Exercise list/search/filter/sort as Employee, Team Lead, Project Manager, and Administrator.
   - Confirm only authorized documents are returned and direct/shared access does not expose project membership or other project documents.

5. **Preview/download**
   - Preview a PDF or image; download a permitted Office/text file.
   - Revoke or delete access and retry preview/download to confirm server-side reauthorization denies it.

6. **Management**
   - As owner, edit metadata and replace a file.
   - Confirm the previous clean file remains available while its replacement is scanned, and is replaced only after a clean verdict.
   - Confirm Team Lead and Project Manager deletion boundaries; confirm replacement/sharing remain owner-only; confirm Administrator access is read-only.

7. **Sharing and notifications**
   - Share a project document with a non-project member and with a team.
   - Confirm recipients receive in-app notifications and see it under Shared with Me without gaining project access.

8. **Task/project/dashboard**
   - Upload from task context and confirm project association.
   - Confirm project and task document lists and the dashboard's five most recent documents/count.

9. **Activity/reporting**
   - Perform upload, download, preview, delete, and share actions.
   - Confirm administrator-only reports summarize types, active uploaders, downloads, and previews; deny report access to non-administrators.

10. **Performance**
    - Validate 500-item list/search under 2 seconds, preview under 3 seconds, and a 25 MB upload under 30 seconds in the typical training environment.

11. **Trusted team sharing**
    - As an Administrator, create a team and add selected users.
    - Share a document with that team and confirm only current members gain document access.
    - Change a nonmember's profile department to match the team and confirm this does not grant access.
    - Remove a member and confirm team-share access is revoked while unrelated direct or project access is unchanged.

12. **Queue idempotency**
    - Deliver the same scan message more than once and deliver a message for a superseded upload generation.
    - Confirm the clean file is promoted at most once and stale results do not replace the current file.

See [data-model.md](../data-model.md) and [document-service-contract.md](contracts/document-service-contract.md) for entity and service boundaries.

