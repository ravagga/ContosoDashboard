# Phase 0 Research: Document Upload and Management

## Decision: Keep the existing Blazor Server application and add a scan worker

**Rationale:** The web UI and document authorization fit the existing Blazor Server application. Scanning is long-running and must not hold an upload request open, so a separate Azure Functions isolated-worker project handles scan jobs asynchronously.

**Alternatives considered:** Run scanning synchronously in the web request or introduce a separate general-purpose API; rejected because scanning can be slow and the feature only needs an asynchronous worker.

## Decision: Use Azure Blob Storage for private document files

**Rationale:** The scan worker must read the uploaded bytes independently of the web process. Store files in a private Blob container, with staged files inaccessible to users until the scan result is clean. Serve approved content only after application authorization checks; do not make the container public.

**Alternatives considered:** Local filesystem paths; rejected because a deployed Azure Function cannot access the web host's local disk. Public blob URLs; rejected because they bypass resource-level authorization. Queueing file contents; rejected because Queue Storage messages are limited to 64 KB and messages should carry work references, not document bytes.

## Decision: Use Azure SQL for shared hosted application and scan state

**Rationale:** Both the web app and Function need durable, consistent access to document records and scan status. Hosted deployments use Azure SQL through the existing EF Core context. Local development may use LocalDB while the Function runs locally, but LocalDB is not used by the deployed worker.

**Alternatives considered:** A second document-only database or callback/result queue into LocalDB; rejected because they duplicate data access and introduce cross-database synchronization or a second message-consumer workflow.

## Decision: Use an outbox to enqueue scan requests reliably

**Rationale:** Blob Storage, Azure SQL, and Queue Storage do not share one transaction. After a successful blob upload, save the pending DocumentFile and a ScanRequestOutbox row in one Azure SQL transaction. A dispatcher publishes the queue message and marks the outbox entry delivered; retries and duplicate delivery are safe. This avoids silently losing a scan request if the web process stops between database commit and queue send.

**Alternatives considered:** Directly write the database row and queue message without recovery; rejected because a failure between the two writes can strand an uploaded file indefinitely in Pending status.

## Decision: Trigger scanning from Azure Queue Storage

**Rationale:** A small JSON message containing the DocumentFileId, upload generation, Blob name, and ETag tells the worker which exact blob version to scan. The C# worker uses the Azure Functions isolated-worker model and a Queue Storage trigger. It verifies the current file generation and ETag before processing, making duplicate and stale messages harmless.

Transient worker or scanner errors are retried by the queue trigger. Configure the retry count and handle the poison queue explicitly; after terminal failure, mark the candidate failed, keep it inaccessible, and notify the uploader. A malware detection is a terminal rejected verdict, not a transient retry.

**Alternatives considered:** Timer polling the database or synchronous scanning; rejected because queue-triggered work is event-driven and keeps scanning outside upload requests.

## Decision: Promote only clean files and preserve the prior approved file on replacement

**Rationale:** Initial uploads have no current file until a clean scan completes. For replacement uploads, keep the prior clean file as the current version while scanning a private staged candidate. On a clean verdict, atomically promote the candidate and then remove the prior file; on rejection or terminal failure, discard the candidate and leave the prior approved file unchanged. No user-accessible version history is retained.

## Decision: Enforce authorization in services and serving endpoints

**Rationale:** Resource access depends on owner, project membership, trusted team membership, explicit document shares, and administrator read-only status. Every list, search, preview, download, edit, replacement, share, deletion, and report operation must rederive access from current entities. A blob reference or queue message is never an authorization grant.

**Alternatives considered:** Page-only checks or role-only checks; rejected because they do not prevent direct resource calls or stale authorization.

## Decision: Use administrator-managed canonical teams

**Rationale:** The existing `User.Department` profile field is editable by users and is not a trusted authorization boundary. Team shares and Team Lead scope use persisted Team/TeamMember records maintained by Administrators.

## Decision: Use EF Core indexes and bounded queries

**Rationale:** Existing patterns include indexes for frequently filtered fields and async queries. Add indexes for uploader, project, category, upload time, scan status, current file, and activity/document lookups, and bound list and reporting queries.

**Alternatives considered:** A full-text search service or external search provider; rejected for the modest 500-document target scale.

## Decision: Activity logging includes previews

**Rationale:** The finalized specification explicitly includes preview in document activity, and reports need access patterns from downloads and previews. Upload, download, preview, delete, and share actions all write an append-only activity record.

## Microsoft Learn references

- [Azure Queue storage trigger for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger): queue-trigger behavior, retries, and poison-message handling.
- [Introduction to Azure Queue Storage](https://learn.microsoft.com/en-us/azure/storage/queues/storage-queues-introduction): queue messages are limited to 64 KB.
- [Azure Functions .NET isolated worker](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide): C# isolated-worker model and supported runtimes. The in-process model is no longer supported as of November 10, 2026; .NET 11 Functions require Azure.Functions.Sdk 1.0.1 or later and an explicit Microsoft.Azure.Functions.Worker reference.
- [Introduction to Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction): private object storage for distributed file access.
