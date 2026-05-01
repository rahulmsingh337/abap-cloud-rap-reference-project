# 01 – Architecture

## Layered Architecture

```
┌─────────────────────────────────────────┐
│           Fiori UI / Postman            │  ← Consumer
├─────────────────────────────────────────┤
│         OData V4 Service Binding        │  ← ZRAP_UI_TRAVEL_O4
├─────────────────────────────────────────┤
│      Projection (BO Projection View)    │  ← ZRAP_C_TRAVEL
├─────────────────────────────────────────┤
│      Interface (BO Interface View)      │  ← ZRAP_I_TRAVEL
├─────────────────────────────────────────┤
│   Behavior Definition + Implementation  │  ← BDEF + CLAS
├─────────────────────────────────────────┤
│          Database Tables                │  ← ZRAP_TRAVEL, ZRAP_BOOKING
└─────────────────────────────────────────┘
```

## Key Design Principles

- **Strict separation** between interface layer (I_) and projection layer (C_).
- **No business logic** in CDS views — all logic lives in behavior implementations.
- **Message class** `ZRAP_MSG_TRAVEL` centralizes all user-facing messages.
- **Authorization** enforced at projection BDEF level using `@MappingRole true`.

## Component Diagram

See `assets/diagrams/` for draw.io source files.
