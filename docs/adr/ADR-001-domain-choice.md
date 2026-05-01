# ADR-001: Domain Choice – Travel Management

**Status:** Accepted  
**Date:** 2025-01-01

## Context

We needed a domain that is well-understood, contains parent-child relationships, requires non-trivial validations, and maps clearly to real business processes.

## Decision

Use the **Travel/Booking** domain (derived from SAP's own RAP exercises, extended here with production-level patterns).

## Rationale

- Universally understood — no domain knowledge barrier for contributors.
- Natural 1:N composition (Travel → Booking).
- Supports realistic validations (date ranges, status transitions, price rules).
- Aligns with SAP Learning Hub examples, making it easier to cross-reference.

## Consequences

- Limited complexity compared to real enterprise domains.
- Future: could extend with `Supplement` as a second child or integrate with actual airline APIs.
