# curl Examples – RAP Travel OData V4

Replace `BASE`, `USER`, `PASS`, and `UUID` before running.

```bash
BASE="https://YOUR-HOST.abap.eu10.hana.ondemand.com"
SVC="/sap/opu/odata4/sap/zrap_ui_travel_o4/srvd/sap/zrap_ui_travel_o4/0001"
AUTH="-u USER:PASS"
UUID="YOUR-TRAVEL-UUID"
```

## List Travels
```bash
curl $AUTH "$BASE$SVC/Travel" -H "Accept: application/json" | jq .
```

## Create Travel
```bash
curl $AUTH -X POST "$BASE$SVC/Travel" \
  -H "Content-Type: application/json" \
  -d '{
    "CustomerID": "000001",
    "BeginDate": "2025-03-01",
    "EndDate": "2025-03-15",
    "BookingFee": "1500.00",
    "CurrencyCode": "EUR",
    "Description": "curl test"
  }' | jq .
```

## Approve Travel
```bash
curl $AUTH -X POST "$BASE$SVC/Travel($UUID)/approveTravel" \
  -H "Content-Type: application/json" \
  -d '{}' | jq .
```

## Delete Travel (with ETag wildcard)
```bash
curl $AUTH -X DELETE "$BASE$SVC/Travel($UUID)" \
  -H "If-Match: *"
```
