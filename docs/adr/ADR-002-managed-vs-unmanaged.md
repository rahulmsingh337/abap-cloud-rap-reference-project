# ADR-002: Managed vs Unmanaged RAP

**Status:** Accepted  
**Date:** 2025-01-01

## Context

RAP supports managed (framework handles CRUD + draft persistence) and unmanaged (developer handles all persistence) implementation types.

## Decision

Use **managed RAP** with `strict(2)` mode.

## Rationale

- Managed removes boilerplate CRUD code — lets the reference focus on meaningful patterns (validations, determinations, actions).
- `strict(2)` enforces discipline: no implicit conversions, explicit field specs required.
- Draft handling is significantly simpler with managed — framework writes to draft tables automatically.
- Unmanaged would be the right choice if: integrating with legacy function modules, non-transparent tables, or complex external persistence. None apply here.

## Consequences

- Cannot demonstrate legacy integration patterns (by design — out of scope).
- All persistence is via the framework; no custom `SAVE_MODIFIED` needed.
