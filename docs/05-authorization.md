# 05 – Authorization

## Authorization Object

| Object | Field | Value |
|---|---|---|
| `ZRAP_TRAVEL` | `ACTVT` | 01=Create, 02=Change, 03=Display, 06=Delete |
| `ZRAP_TRAVEL` | `ZTRAVEL_ST` | Travel status (O, A, X) |

## Global Authorization (Instance-Independent)

```abap
METHOD get_global_authorizations.
  IF requested_authorizations-%create = if_abap_behv=>mk-on.
    AUTHORITY-CHECK OBJECT 'ZRAP_TRAVEL' ID 'ACTVT' FIELD '01'.
    result-%create = COND #( WHEN sy-subrc = 0 THEN if_abap_behv=>auth-allowed
                             ELSE if_abap_behv=>auth-unauthorized ).
  ENDIF.
ENDMETHOD.
```

## Instance Authorization (Approve/Reject)

Approve and Reject actions use `features` to control availability based on `OverallStatus`:

- `approveTravel` only enabled when status = 'O' (Open)
- `rejectTravel` only enabled when status ≠ 'X' (not already cancelled)

## IAM

Assign the generated IAM app to a business catalog, then assign to business role.  
No custom IAM coding needed for managed RAP — the framework handles it.
