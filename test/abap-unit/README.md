# ABAP Unit Tests

Unit test classes are pulled via abapGit alongside the source objects.

## Test Classes

| Class | Tests |
|---|---|
| `ZRAP_TC_TRAVEL_VALIDATION` | Date, price, customer validations |
| `ZRAP_TC_TRAVEL_DETERMINATION` | Initial value determination |
| `ZRAP_TC_TRAVEL_ACTION` | Approve / reject / copy actions |

## Test Strategy

- Use `CL_ABAP_TESTDOUBLE` for mocking database reads.
- Use EML `IN LOCAL MODE` to bypass auth in unit tests.
- Keep unit tests focused on a single method — no end-to-end.

## Running Tests

In ADT: Right-click package `ZRAP_TRAVEL` → Run As → ABAP Unit Test.  
Or use `abapunit` CLI if available in your pipeline.
