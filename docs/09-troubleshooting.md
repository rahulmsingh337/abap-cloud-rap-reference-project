# 09 – Troubleshooting

## Draft not visible in Fiori

**Cause:** Draft table not activated or service binding not republished.  
**Fix:** Activate `ZRAP_DTRAV`, `ZRAP_DBOOK`, then republish service binding.

## `COMMIT ENTITIES` fails silently

**Cause:** `FAILED` table has entries but no exception is raised.  
**Fix:** Always check `lt_failed IS NOT INITIAL` and inspect `lt_reported` for messages.

## Authorization check always fails

**Cause:** Auth object `ZRAP_TRAVEL` not assigned to your user's role.  
**Fix:** In PFCG, add the auth object and assign ACTVT 01/02/03/06.

## `etag` mismatch on PATCH

**Cause:** Client has stale `@odata.etag` value.  
**Fix:** Re-fetch the entity and retry PATCH with updated ETag in `If-Match` header.

## Number range not found for TravelID

**Cause:** Number range object `ZRAP_TRVL` not created.  
**Fix:** Use transaction `SNRO` to create number range object and assign interval.

## abapGit pull fails with object conflicts

**Cause:** Objects exist locally with different package assignment.  
**Fix:** Delete local objects or reassign to `ZRAP_TRAVEL` package before pulling.

## OData V4 returns 404

**Cause:** Service not published or wrong service URL.  
**Fix:** In ADT, right-click service binding → Publish Locally. Verify URL in service binding editor.
