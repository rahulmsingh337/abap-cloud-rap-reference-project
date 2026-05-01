# ABAP Cloud RAP Reference Project

A **production-grade reference implementation** of SAP's RESTful Application Programming Model (RAP) on ABAP Cloud.  
Built to demonstrate lead-level patterns: draft handling, EML, authorization, field control, unit tests, ADRs, and full OData V4 test coverage.

---

## 📐 Business Object Model

```
Travel (Root, Draft-enabled)
└── Booking (Child, Composition)
```

**Actions on Travel:** `approve`, `reject`, `copyTravel`

---

## ✅ Feature Coverage

| Feature | Status |
|---|---|
| Managed RAP BO | ✅ |
| Behavior Definition + Implementation | ✅ |
| OData V4 UI Service Binding | ✅ |
| Draft Enabled | ✅ |
| Determinations (defaults, timestamps) | ✅ |
| Validations (dates, price, customer) | ✅ |
| Authorization Control | ✅ |
| Field Control (dynamic read-only/mandatory) | ✅ |
| EML Examples | ✅ |
| Error Handling (`reported` / `failed`) | ✅ |
| ETag / Concurrency | ✅ |
| ABAP Unit Tests | ✅ |
| Postman Collection (OData V4) | ✅ |
| Architecture Decision Records | ✅ |

---

## 🚀 How to Run

See [`docs/00-overview.md`](docs/00-overview.md) for full setup instructions.

**Quick start:**
1. Clone this repo into abapGit inside your BTP ABAP environment or on-prem S/4 system.
2. Activate all objects in package `ZRAP_TRAVEL`.
3. Publish the OData V4 service binding `ZRAP_UI_TRAVEL_O4`.
4. Import the Postman collection from `api/postman/`.

---

## 📁 Repository Structure

```
├── docs/          # All documentation and ADRs
├── src/           # ABAP source objects (via abapGit)
│   ├── zrap_travel/
│   └── zrap_common/
├── test/          # Unit tests + test data
├── api/           # Postman collection + HTTP samples
├── ci/            # Linting and link-check configs
└── assets/        # Screenshots and diagrams
```

---

## 📖 Documentation Index

| Doc | Description |
|---|---|
| [00-overview](docs/00-overview.md) | Setup, prerequisites, how to run |
| [01-architecture](docs/01-architecture.md) | High-level architecture |
| [02-data-model](docs/02-data-model.md) | CDS views, associations, table structure |
| [03-rap-design](docs/03-rap-design.md) | BO design, behavior definition walkthrough |
| [04-odata-v4-testing](docs/04-odata-v4-testing.md) | OData V4 test guide |
| [05-authorization](docs/05-authorization.md) | Auth objects and IAM concepts |
| [06-validation-determination](docs/06-validation-determination.md) | All validations and determinations explained |
| [07-field-control](docs/07-field-control.md) | Dynamic field control patterns |
| [08-eml-cheatsheet](docs/08-eml-cheatsheet.md) | EML quick reference |
| [09-troubleshooting](docs/09-troubleshooting.md) | Common issues and fixes |

---

## ⚖️ Architecture Decisions

- [ADR-001: Domain Choice](docs/adr/ADR-001-domain-choice.md)
- [ADR-002: Managed vs Unmanaged](docs/adr/ADR-002-managed-vs-unmanaged.md)
- [ADR-003: Numbering and ETag](docs/adr/ADR-003-numbering-and-etag.md)

---

## 🤝 Contributing

PRs welcome. Please read the ADRs before proposing architectural changes.
