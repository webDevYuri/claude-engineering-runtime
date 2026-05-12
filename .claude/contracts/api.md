# API Contract

_Canonical surface of HTTP / RPC endpoints. Maintained by the `backend` worker — updated in the same change that updates server code._

> Workers must read this before implementing or consuming an endpoint. Drift between this file and code is a QA failure.

---

## Conventions

- **Base URL:** <set when defined>
- **Auth:** <e.g. Bearer JWT, session cookie>
- **Errors:** <standard error envelope>
- **Pagination:** <standard pagination scheme>
- **Versioning:** <e.g. `/v1/...`>

## Endpoints

_None defined yet._

<!--
Per endpoint:

### `POST /v1/<resource>`

- **Purpose:** …
- **Auth:** required | optional | none
- **Request:**
  ```json
  { "field": "type" }
  ```
- **Response 200:**
  ```json
  { "id": "uuid", "createdAt": "iso-8601" }
  ```
- **Response 4xx/5xx:** standard error envelope.
- **Notes:** rate limits, idempotency, validation rules.

-->
