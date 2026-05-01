# ADR-003: Numbering Strategy and ETag

**Status:** Accepted  
**Date:** 2025-01-01

## Context

Two design decisions needed: how to generate human-readable IDs, and how to handle concurrency.

## Decision: Numbering

Use **managed numbering** (UUID as primary key) + a separate `TravelID` field populated via number range object `ZRAP_TRVL` in the `setInitialValues` determination.

**Why not early numbering?**  
Early numbering assigns the visible ID at create time, before activation. This is better UX but requires number range gaps to be acceptable (they are, in most business cases). We use late numbering (on activate) to avoid gaps on draft discard.

## Decision: ETag

Use `etag master ETAG_LAST_CHANGED` — a `UTCLONG` field updated on every change.

**Why not `total etag`?**  
`total etag` is a hash across all fields — more expensive to compute. For this reference, `master etag` is sufficient and more transparent.

## Consequences

- Discarded drafts do not consume number range entries.
- Concurrent edits are detected via ETag mismatch → client must refresh before retrying.
