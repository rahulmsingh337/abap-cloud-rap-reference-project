# 04 – OData V4 Testing

## Service URL Pattern

```
https://<host>/sap/opu/odata4/sap/zrap_ui_travel_o4/srvd/sap/zrap_ui_travel_o4/0001/
```

## Key Endpoints

| Operation | Method | URL |
|---|---|---|
| List travels | GET | `/Travel` |
| Single travel | GET | `/Travel(<uuid>)` |
| Create travel | POST | `/Travel` |
| Update travel | PATCH | `/Travel(<uuid>)` |
| Delete travel | DELETE | `/Travel(<uuid>)` |
| Approve | POST | `/Travel(<uuid>)/approveTravel` |
| Reject | POST | `/Travel(<uuid>)/rejectTravel` |
| Copy | POST | `/Travel(<uuid>)/copyTravel` |
| List bookings | GET | `/Travel(<uuid>)/_Booking` |
| Draft edit | POST | `/Travel(<uuid>)/Edit` |
| Draft activate | POST | `/Travel(IsActiveEntity=false,...)/Activate` |

## Auth

Use basic auth or OAuth2 client credentials depending on your system configuration.  
See the Postman environment file for variable placeholders.

## Postman Collection

Import `api/postman/RAP_Travel_ODataV4.postman_collection.json`.  
Set variables in `RAP_Travel.postman_environment.json`:

| Variable | Example |
|---|---|
| `base_url` | `https://your-host.example.com` |
| `username` | `DEVELOPER` |
| `password` | `****` |
