# 03 – RAP Design

## Behavior Definition (Interface) – `ZRAP_I_TRAVEL`

```abap
managed implementation in class ZRAP_BP_TRAVEL unique;
strict ( 2 );
with draft;

define behavior for ZRAP_I_TRAVEL alias Travel
persistent table ZRAP_TRAVEL
draft table ZRAP_DTRAV
etag master ETAG_LAST_CHANGED
lock master total etag LAST_CHANGED_AT
authorization master ( global )

{
  field ( readonly ) TravelUUID, TravelID, CreatedAt, CreatedBy, LastChangedAt, LastChangedBy;
  field ( numbering : managed ) TravelUUID;

  create;
  update;
  delete;

  action ( features : instance ) approveTravel result [1] $self;
  action ( features : instance ) rejectTravel  result [1] $self;
  action copyTravel result [1] $self;

  determination setInitialValues on modify { create; }
  determination setStatusOnChange  on modify { field OverallStatus; }

  validation validateDates       on save { create; update; }
  validation validatePrice       on save { create; update; }
  validation validateCustomer    on save { create; update; }

  draft action Edit;
  draft action Activate optimized;
  draft action Discard;
  draft action Resume;
  draft determine action Prepare
  {
    validation validateDates;
    validation validatePrice;
    validation validateCustomer;
  }

  association _Booking { create; with draft; }
}

define behavior for ZRAP_I_BOOKING alias Booking
persistent table ZRAP_BOOKING
draft table ZRAP_DBOOK
etag master ETAG_LAST_CHANGED
lock dependent by _Travel
authorization dependent by _Travel

{
  field ( readonly ) BookingUUID, TravelUUID, BookingID;
  field ( numbering : managed ) BookingUUID;

  update;
  delete;

  determination setBookingNumber on modify { create; }

  association _Travel { with draft; }
}
```

## Behavior Implementation Class – `ZRAP_BP_TRAVEL`

Key method groups:

| Method | Purpose |
|---|---|
| `CREATE` / `UPDATE` / `DELETE` | Framework-handled (managed) |
| `APPROVETRAVEL` | Sets `OverallStatus = 'A'` |
| `REJECTTRAVEL` | Sets `OverallStatus = 'X'` |
| `COPYTRAVEL` | Deep copies travel + bookings |
| `SETINITIALVALUES` | Sets currency, timestamps, created-by |
| `VALIDATEE_DATES` | Checks begin <= end |
| `VALIDATE_PRICE` | Checks BookingFee > 0 |
| `VALIDATE_CUSTOMER` | Checks customer exists |

## Draft Concept

Draft rows are written to `ZRAP_DTRAV` / `ZRAP_DBOOK` until `Activate` is called.  
Activation triggers all `on save` validations. Concurrency is controlled via `etag`.
