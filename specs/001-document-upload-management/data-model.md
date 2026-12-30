# Data Model

## Document

Integer primary key.

| Field | Type | Notes |
|---|---|---|
| DocumentId | int | Generated key |
| Title | string(255) | Required |
| Description | string(2000)? | Optional |
| Category | string(100) | Required; one of the six finalized categories |
| UploadedByUserId | int | Required owner/uploader |
| ProjectId | int? | Optional project association |
| TaskId | int? | Optional task association; project must match task project |
| UploadedAtUtc | DateTime | Upload completion time |
| UpdatedAtUtc | DateTime | Metadata or file replacement update |

Relationships: uploader `User`, optional `Project`, optional `TaskItem`, current/staged `DocumentFile` records, tags, shares, and activities. Owner remains the original uploader even if an authorized Team Lead updates metadata or deletes the document.

## DocumentFile

Represents the current approved file or a staged replacement. The application retains at most one current file and one pending candidate per document; file version history is out of scope.

| Field | Type | Notes |
|---|---|---|
| DocumentFileId | int | Generated key |
| DocumentId | int | Required |
| BlobName | string(500) | Private Blob identifier; never a public URL |
| BlobETag | string(100) | Identifies the exact stored content version |
| OriginalFileName | string(255) | Display name only |
| FileSizeBytes | long | 0 to 25 MB |
| ContentType | string(255) | Validated content type |
| UploadGeneration | int | Incremented for each candidate; rejects stale queue results |
| ScanStatus | string | PendingScan, Scanning, Available, Rejected, or Failed |
| ScanLeaseExpiresAtUtc | DateTime? | Allows recovery if a worker crashes after claiming the candidate |
| IsCurrent | bool | Only the clean, promoted file is user-accessible |
| UploadedAtUtc | DateTime | Required |

The application retains at most one current and one staged candidate per document; enforce at most one current file with a unique filtered index. Access checks require `IsCurrent` and `ScanStatus = Available`. An initial upload has no current file until it passes scanning. During replacement, the previous clean file remains current until the candidate passes; a rejected candidate never replaces it.

## ScanRequestOutbox

Durable dispatch record written in the same Azure SQL transaction as the pending `DocumentFile`.

| Field | Type | Notes |
|---|---|---|
| ScanRequestOutboxId | long | Generated key |
| DocumentFileId | int | Required candidate file |
| UploadGeneration | int | Candidate generation |
| CreatedAtUtc | DateTime | Required |
| DispatchedAtUtc | DateTime? | Null until Queue Storage accepts the message |
| AttemptCount | int | Queue-send retry tracking |

The dispatcher sends a small message containing the file/document identifiers, Blob name, upload generation, and ETag. It never places file content in the queue. Duplicate sends are safe because the Function validates the generation and ETag before changing state.

## DocumentShare

One access grant for a document.

| Field | Type | Notes |
|---|---|---|
| DocumentShareId | int | Generated key |
| DocumentId | int | Required |
| RecipientUserId | int? | Direct recipient; mutually exclusive with team share |
| RecipientTeamId | int? | Canonical Team identifier; mutually exclusive with direct recipient |
| SharedByUserId | int | Owner |
| SharedAtUtc | DateTime | Required |
| Status | string | Pending/Active/Revoked; initial implementation creates Active |

Validation: exactly one recipient user or team must be present. A share grants access only to the document, not project membership. Team-share access follows current TeamMember records, so adding or removing a member changes access without granting any project access.

## Team

| Field | Type | Notes |
|---|---|---|
| TeamId | int | Generated key |
| Name | string(100) | Required; unique team name |
| CreatedAtUtc | DateTime | Required |

Teams are canonical sharing groups. The editable `User.Department` profile field is descriptive only and does not establish team membership or grant document access.

## TeamMember

| Field | Type | Notes |
|---|---|---|
| TeamMemberId | int | Generated key |
| TeamId | int | Required |
| UserId | int | Required |
| AddedAtUtc | DateTime | Required |

Unique pair: team and user. Only Administrators may create teams or change their membership. A Team Lead's document-management scope requires Team Lead role and membership in the applicable team; project-associated documents also require applicable project access.

## DocumentTag

| Field | Type | Notes |
|---|---|---|
| DocumentTagId | int | Generated key |
| DocumentId | int | Required |
| Name | string(100) | Required, normalized case-insensitively |

Unique pair: document and normalized tag name.

## DocumentActivity

Append-only audit record.

| Field | Type | Notes |
|---|---|---|
| DocumentActivityId | int | Generated key |
| DocumentId | int? | Optional for reports if a document has been deleted |
| Action | string | Upload, Download, Preview, Delete, Share |
| UserId | int | Acting user |
| OccurredAtUtc | DateTime | Required |
| Details | string(500)? | Optional non-sensitive detail |

Deletion should retain only the activity record and remove the document/file; no user-visible document record should remain.

## State Rules

- A new candidate is stored in a private Blob container as `PendingScan`; it is not user-accessible.
- The Queue-triggered Function claims a pending candidate as `Scanning`, verifies its ETag/generation, and scans it.
- A clean scan promotes the candidate to current `Available` state and clears/retires the previous current file.
- A detected threat marks the candidate `Rejected`; transient errors are retried, and poison-queue exhaustion marks it `Failed`. Rejected/failed candidates remain inaccessible.
- During replacement, the last clean current file remains available until the candidate is clean; a rejected or failed candidate does not replace it.
- Permanent deletion removes private blobs and document metadata after confirmation; activity remains for audit.
- Outbox dispatch retries prevent an uploaded pending candidate from being stranded if queue publication is temporarily unavailable.

