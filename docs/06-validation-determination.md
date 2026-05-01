# 06 – Validations & Determinations

## Validations

### `validateDates`
**Trigger:** on save (create, update)  
**Rule:** `BeginDate` must be ≤ `EndDate`

```abap
IF travel-begin_date > travel-end_date.
  APPEND VALUE #( %tky = travel-%tky ) TO failed-travel.
  APPEND VALUE #( %tky = travel-%tky
                  %msg = new_message_with_text(
                    severity = if_abap_behv_message=>severity-error
                    text     = 'Begin date must not be after end date' )
                  %element-begin_date = if_abap_behv=>mk-on
                  %element-end_date   = if_abap_behv=>mk-on )
    TO reported-travel.
ENDIF.
```

### `validatePrice`
**Rule:** `BookingFee` > 0

### `validateCustomer`
**Rule:** Customer ID must exist in customer master table

---

## Determinations

### `setInitialValues`
**Trigger:** on modify (create)  
**Sets:**
- `CurrencyCode` → `'EUR'`
- `OverallStatus` → `'O'`
- `CreatedAt`, `CreatedBy`
- `LastChangedAt`, `LastChangedBy`

### `setStatusOnChange`
**Trigger:** on modify (field OverallStatus)  
**Purpose:** Cascades status changes to child bookings (optional)

### `setBookingNumber`
**Trigger:** on modify (create) — on Booking entity  
**Sets:** `BookingID` via internal counter
