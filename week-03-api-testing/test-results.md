# Week 3 · API test results

Run against a Prism mock of `week-02-api-design/openapi.yaml` (v1.1.0) on _December 15, 2026_.
Test file: `api-tests.http` (VS Code REST Client).

| ID | Test | Expected | Actual status | Actual error code | Pass? | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Create an application | 201, status draft, tax ID masked | 201 | — | Yes | Tax ID shows as ***-**-6789 |
| TC-02 | Create without a token | 401 UNAUTHORIZED | 401 | UNAUTHORIZED | Yes | Mock rejected it from the spec; no Prefer header needed |
| TC-03 | Create with legal_name missing | 400 VALIDATION_FAILED | 422 | IDEMPOTENCY_CONFLICT | No | Got "Idempotency-Key was already used with a different request body", not a validation error |
| TC-04 | Duplicate tax ID | 409 DUPLICATE_APPLICATION | 409| DUPLICATE_APPLICATION| Yes| Forced with Prefer: code=409. Message: "An application already exists for this tax ID."|
| TC-05 | Get an application | 200, tax ID masked | 200 | — | Yes | Tax ID shows as ***-**-6789 |
| TC-06 | Get unknown application | 404 NOT_FOUND | 404 | NOT_FOUND | Yes | Forced with Prefer: code=404 |
| TC-07 | Upload a document | 202, status received | 202 | — | Yes | Body shows "status": "received" and a document id |
| TC-08 | Upload a file that's too large | 413 FILE_TOO_LARGE | 413 | FILE_TOO_LARGE | Yes | Forced with Prefer: code=413 (sample.pdf is tiny). Message cites a 10 MB limit that isn't defined as a rule anywhere in the spec |
| TC-09 | Submit the application | 202, status submitted | 202 | — | Yes | Status "submitted" with id and next_step. Bank-validation message comes from the spec example, not a defined rule |
| TC-10 | Submit with requirements outstanding | 422 REQUIREMENTS_INCOMPLETE | 422 | REQUIREMENTS_INCOMPLETE | Yes | Forced with Prefer: code=422. Reason DOCUMENT_NOT_UPLOADED for req_02 |
| TC-11 | List drafts, two per page | 200 with data[] | 200 | — | Yes | Returned 2 items, but one is "submitted" even though I asked for status=draft. The mock ignores filters |
| TC-12 | List with limit=500 | 400 VALIDATION_FAILED | 400 | VALIDATION_FAILED | Partial | Status and code correct, but details blame business.tax_id ("must be a 9-digit EIN"), a field that isn't even in a list request. The mock replayed the create-application 400 example |

## What I learned

- The mock replays examples word for word (TC-03, TC-12). For TC-12, Prism's own log flagged "limit must be <= 100" but still returned the tax_id example.
- Example text can sneak in decisions nobody made (the 10 MB limit, the 2-day message).
- A mock tests shape, not behaviour (the filter in TC-11).
- The UI prevents mistakes; the API enforces the rules (TC-10).
- A mock can prove that the format of an HTTP request complies with the API contract of the receiving API. 
## Local copy vs. GitHub copy
There are two copies of my repository: one on my laptop and one on GitHub. They only match when I sync them. **Commit** saves a snapshot on my laptop, **push** sends my snapshots up to GitHub, and **pull** brings down changes made on GitHub. Fetch checks for changes without applying them.