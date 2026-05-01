# 00 – Overview & Setup

## Prerequisites

| Requirement | Version |
|---|---|
| SAP BTP ABAP Environment | 2302+ |
| abapGit (Eclipse plugin) | Latest |
| ABAP Development Tools (ADT) | 3.x |
| Postman | Any |

## Steps to Import

1. Open ADT → abapGit Repositories view.
2. Click **New Online Repository**.
3. Enter this repo URL and set package to `ZRAP_TRAVEL`.
4. Pull objects and activate.
5. Publish service binding `ZRAP_UI_TRAVEL_O4` via **Publish Locally**.

## Package Structure

| Package | Contents |
|---|---|
| `ZRAP_TRAVEL` | All Travel/Booking RAP objects |
| `ZRAP_COMMON` | Shared types, message class, helper |

## Running the App

After publishing the service binding, open the Fiori preview URL shown in ADT.  
Use the Postman collection (`api/postman/`) for raw OData V4 calls.
