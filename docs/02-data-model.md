# 02 – Data Model

## Database Tables

### `ZRAP_TRAVEL`
| Field | Type | Description |
|---|---|---|
| `TRAVEL_UUID` | `SYSUUID_X16` | Primary key (UUID) |
| `TRAVEL_ID` | `NUMC10` | Human-readable ID (number range) |
| `CUSTOMER_ID` | `CHAR10` | Customer reference |
| `BEGIN_DATE` | `DATS` | Travel start date |
| `END_DATE` | `DATS` | Travel end date |
| `BOOKING_FEE` | `CURR13_2` | Fee amount |
| `CURRENCY_CODE` | `WAERS` | ISO currency |
| `OVERALL_STATUS` | `CHAR1` | O=Open, A=Accepted, X=Cancelled |
| `DESCRIPTION` | `CHAR256` | Free text |
| `ETAG_LAST_CHANGED` | `UTCLONG` | Optimistic lock field |
| `CREATED_BY` | `SYUNAME` | Created by |
| `CREATED_AT` | `UTCLONG` | Created timestamp |
| `LAST_CHANGED_BY` | `SYUNAME` | Last changed by |
| `LAST_CHANGED_AT` | `UTCLONG` | Last changed timestamp |

### `ZRAP_BOOKING`
| Field | Type | Description |
|---|---|---|
| `BOOKING_UUID` | `SYSUUID_X16` | Primary key (UUID) |
| `TRAVEL_UUID` | `SYSUUID_X16` | FK → ZRAP_TRAVEL |
| `BOOKING_ID` | `NUMC10` | Human-readable booking ID |
| `BOOKING_DATE` | `DATS` | Date of booking |
| `CARRIER_ID` | `CHAR3` | Airline carrier |
| `CONNECTION_ID` | `NUMC4` | Flight connection |
| `FLIGHT_DATE` | `DATS` | Flight date |
| `FLIGHT_PRICE` | `CURR16_2` | Price |
| `CURRENCY_CODE` | `WAERS` | ISO currency |
| `BOOKING_STATUS` | `CHAR1` | N=New, B=Booked, X=Cancelled |
| `ETAG_LAST_CHANGED` | `UTCLONG` | Optimistic lock field |

## CDS View Hierarchy

```
ZRAP_I_TRAVEL      (interface view, root)
  └── ZRAP_I_BOOKING   (interface view, child)

ZRAP_C_TRAVEL      (projection view, root)
  └── ZRAP_C_BOOKING   (projection view, child)
```
