# 08 – EML Cheat Sheet

## Read

```abap
READ ENTITIES OF ZRAP_I_TRAVEL IN LOCAL MODE
  ENTITY Travel
  FIELDS ( TravelID OverallStatus BeginDate EndDate )
  WITH VALUE #( ( %key-TravelUUID = lv_uuid ) )
  RESULT DATA(lt_travels)
  FAILED DATA(lt_failed)
  REPORTED DATA(lt_reported).
```

## Create

```abap
MODIFY ENTITIES OF ZRAP_I_TRAVEL IN LOCAL MODE
  ENTITY Travel
  CREATE FIELDS ( CustomerID BeginDate EndDate BookingFee CurrencyCode Description )
  WITH VALUE #( (
    %cid         = 'TRAVEL_01'
    CustomerID   = '000001'
    BeginDate    = '20250101'
    EndDate      = '20250115'
    BookingFee   = '1500.00'
    CurrencyCode = 'EUR'
    Description  = 'Summer trip'
  ) )
  MAPPED   DATA(lt_mapped)
  FAILED   DATA(lt_failed)
  REPORTED DATA(lt_reported).

COMMIT ENTITIES.
```

## Update

```abap
MODIFY ENTITIES OF ZRAP_I_TRAVEL IN LOCAL MODE
  ENTITY Travel
  UPDATE FIELDS ( OverallStatus )
  WITH VALUE #( (
    %key-TravelUUID = lv_uuid
    OverallStatus   = 'A'
  ) )
  FAILED   DATA(lt_failed)
  REPORTED DATA(lt_reported).
```

## Execute Action

```abap
MODIFY ENTITIES OF ZRAP_I_TRAVEL IN LOCAL MODE
  ENTITY Travel
  EXECUTE approveTravel
  FROM VALUE #( ( %key-TravelUUID = lv_uuid ) )
  RESULT   DATA(lt_result)
  FAILED   DATA(lt_failed)
  REPORTED DATA(lt_reported).
```

## Delete

```abap
MODIFY ENTITIES OF ZRAP_I_TRAVEL IN LOCAL MODE
  ENTITY Travel
  DELETE
  FROM VALUE #( ( %key-TravelUUID = lv_uuid ) )
  FAILED   DATA(lt_failed)
  REPORTED DATA(lt_reported).
```

## Deep Create (Travel + Booking)

```abap
MODIFY ENTITIES OF ZRAP_I_TRAVEL IN LOCAL MODE
  ENTITY Travel
  CREATE FIELDS ( CustomerID BeginDate EndDate CurrencyCode )
  WITH VALUE #( (
    %cid       = 'T1'
    CustomerID = '000001'
    BeginDate  = '20250201'
    EndDate    = '20250210'
    CurrencyCode = 'USD'
  ) )
  CREATE BY \_Booking
    FIELDS ( CarrierID ConnectionID FlightDate FlightPrice CurrencyCode )
    WITH VALUE #( (
      %cid_ref     = 'T1'
      %cid         = 'B1'
      CarrierID    = 'LH'
      ConnectionID = '0400'
      FlightDate   = '20250205'
      FlightPrice  = '800.00'
      CurrencyCode = 'USD'
    ) )
  MAPPED   DATA(mapped)
  FAILED   DATA(failed)
  REPORTED DATA(reported).
```

## Error Handling Pattern

```abap
IF lt_failed IS NOT INITIAL.
  " Collect messages for caller
  LOOP AT lt_reported INTO DATA(ls_msg).
    " ls_msg-%msg contains the message object
    MESSAGE ls_msg-%msg TYPE 'E'.
  ENDLOOP.
ENDIF.
```
