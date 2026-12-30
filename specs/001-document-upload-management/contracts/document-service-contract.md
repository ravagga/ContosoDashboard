# Document Service Contract

This is an internal application-service contract for Blazor Server. It is not a public HTTP API.

## Upload

`UploadAsync(userId, uploadRequest, fileStream)`

- Requires title and category.
- Validates extension/MIME allowlist and 25 MB maximum.
- Requires authorization for optional project/task associations.
- Stores the file in a private Azure Blob quarantine container and records a staged `PendingScan` DocumentFile.
- Writes the pending document/file and ScanRequestOutbox row in one Azure SQL transaction.
- Returns a pending-scan result; it MUST NOT return a public blob URL or make the staged file downloadable.
- The outbox dispatcher sends a small queue message containing IDs, blob name, ETag, and upload generation; it does not send file bytes.
- Records the document as available and sends success notifications only after the Function commits a clean scan result.

`GetScanStatusAsync(userId, documentId)`

- Returns the current pending, scanning, available, rejected, or failed result to the authorized uploader.
- Does not reveal blob names, queue messages, or scanner internals.

## Collections and Search

`GetMyDocumentsAsync(userId, filters, sort)`

`SearchAccessibleDocumentsAsync(userId, searchRequest)`

- Return only documents the caller owns, can access through project membership, or can access through an active direct/team share; resolve team shares using current canonical TeamMember membership.
- List/search only the current clean file for a document; pending or rejected initial uploads are not available to preview/download.
- Administrators may read all documents but not mutate them.
- Filter/sort options: category, project, date range, title, upload date, category, and file size.
- The editable profile Department field does not grant document access.

## Access

`CanAccessAsync(userId, documentId)`

`OpenPreviewAsync(userId, documentId)`

`DownloadAsync(userId, documentId)`

- Recheck current authorization at the time of access.
- Read only the current `Available` DocumentFile from private Blob Storage through the application.
- Preview is available only for PDF and images.
- Download is available for every allowed document format.
- Preview/download write DocumentActivity records only after authorization passes.

## Management

`UpdateMetadataAsync(userId, documentId, metadata)`

- Allowed for the owner or a Team Lead within applicable team/project boundaries.

`ReplaceFileAsync(ownerUserId, documentId, fileStream)`

- Restricted to owner.
- Upload replacement as a staged candidate and enqueue it through the same outbox flow.
- Keep the prior clean file current until the candidate passes; atomically promote the new candidate after a clean verdict.
- Discard rejected candidates without changing the prior approved file.

`ShareAsync(ownerUserId, documentId, recipients)`

- Restricted to owner.
- Create direct user or canonical Team grants, notify recipients, and record sharing activity.
- A Team grant follows current TeamMember membership and grants access only to the shared document.

`DeleteAsync(userId, documentId)`

- Allowed for owner, Project Manager for project documents, or Team Lead within applicable team/project boundaries.
- Requires confirmation at UI level.
- Permanently delete file and document metadata after authorization and confirmation.

## Team Management

`CreateTeamAsync(adminUserId, name)`

`AddTeamMemberAsync(adminUserId, teamId, userId)`

`RemoveTeamMemberAsync(adminUserId, teamId, userId)`

- Administrator-only operations.
- Membership changes immediately affect document access through Team shares.
- `User.Department` is descriptive profile data and is not used to authorize team-share access.

## Scan Queue and Function

`ScanRequestOutboxDispatcher`

- Publishes undispatched outbox entries to the Azure Queue Storage scan queue and retries transient send failures.
- Treats duplicate publication as expected; the Function must be idempotent.

`ScanUploadedDocumentFunction` (Queue Storage trigger; C# isolated worker)

- Loads the candidate from Azure SQL and verifies its upload generation and Blob ETag.
- Reads the private blob using its managed identity, invokes the malware-scanner adapter, and conditionally persists the verdict.
- Promotes clean candidates; rejects detected malware; rethrows transient errors for queue retry.
- The poison-queue handler marks exhausted candidates failed, notifies the uploader, and leaves them inaccessible.

The queue message contains references and version identifiers only; the file stream stays in Blob Storage.

## Reporting

`GetActivityReportAsync(adminUserId, dateRange)`

- Administrator-only.
- Summarizes document types, active uploaders, downloads, previews, shares, uploads, and deletions.
