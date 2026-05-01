# 07 – Field Control

## Dynamic Feature Control

Field control is implemented in `get_instance_features` of the behavior implementation.

### Travel Fields

| Field | Rule |
|---|---|
| `TravelID` | Always read-only (system-assigned) |
| `OverallStatus` | Read-only when status = 'A' (Approved) |
| `BeginDate`, `EndDate` | Read-only when status = 'X' (Cancelled) |

### Action Availability

| Action | Available When |
|---|---|
| `approveTravel` | `OverallStatus = 'O'` |
| `rejectTravel` | `OverallStatus ≠ 'X'` |
| `copyTravel` | Always |

### Implementation Pattern

```abap
METHOD get_instance_features.
  READ ENTITIES OF ZRAP_I_TRAVEL IN LOCAL MODE
    ENTITY Travel
    FIELDS ( OverallStatus )
    WITH CORRESPONDING #( keys )
    RESULT DATA(travels)
    FAILED failed.

  result = VALUE #( FOR travel IN travels
    ( %tky                   = travel-%tky
      %action-approveTravel  = COND #( WHEN travel-overall_status = 'O'
                                       THEN if_abap_behv=>fc-o-enabled
                                       ELSE if_abap_behv=>fc-o-disabled )
      %action-rejectTravel   = COND #( WHEN travel-overall_status <> 'X'
                                       THEN if_abap_behv=>fc-o-enabled
                                       ELSE if_abap_behv=>fc-o-disabled )
    ) ).
ENDMETHOD.
```
