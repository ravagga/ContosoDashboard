# ContosoDashboard Constitution

## Core Principles

### I. Training Purpose
ContosoDashboard is an educational training application, not production software. Changes must preserve that context, avoid implying production readiness, and keep training-specific limitations explicit where relevant.

### II. Explicit Infrastructure Dependencies
Preserve an offline-capable local development path for training workflows by default. A feature may require cloud services only when that dependency is explicit in its approved specification; document the required services, data flow, failure behavior, and local development path. The document-management feature is an approved cloud-dependent hosted feature with local service emulation for development.

### III. Defense in Depth
Changes to authentication, authorization, or data access must preserve least privilege and resource-level isolation across applicable UI, middleware, and service boundaries. Mock authentication is for training only and must not be presented as production-ready.

### IV. Simplicity and Separation of Concerns
Prefer the simplest maintainable solution that fits the existing architecture. Keep UI, business services, and persistence responsibilities appropriately separated; avoid speculative abstractions and unrelated scope.

### V. Verified Changes
Run the smallest relevant build, test, or validation checks for a change and report failures or unavailable checks accurately. Add or update focused tests for behavior introduced or corrected when a suitable test structure exists. Update directly related documentation when behavior or setup changes.

## Technical and Product Constraints

- Preserve local-first behavior for existing features; the document-management feature explicitly requires cloud storage, asynchronous scan processing, and shared metadata services.
- Follow the existing .NET, Blazor Server, and Entity Framework Core architecture unless a change explicitly calls for revising it.
- Treat the mock authentication system and other training shortcuts as unsuitable for production; do not make production-readiness claims without implementing and validating the necessary controls.

## Development Workflow

- Keep changes focused on the requested behavior and preserve existing behavior outside that scope.
- Validate affected behavior with the relevant available checks; do not claim a check passed if it was not run.
- When a change affects setup, user-visible behavior, security boundaries, or documented limitations, update the relevant documentation.

## Governance

This constitution guides feature specifications, implementation plans, code changes, and reviews. If a proposal conflicts with a principle, resolve the conflict explicitly in the proposal rather than silently bypassing the principle. Amendments must state their rationale, be reviewed by a repository maintainer, and update any directly affected guidance. No named approval role or additional ratification process is assumed beyond maintainer review.

**Version**: 2.0.0 | **Ratified**: 2026-12-30 | **Last Amended**: 2026-12-30
