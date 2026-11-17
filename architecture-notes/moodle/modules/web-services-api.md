# Web Services / External API Architecture

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21
> Audience: full-stack developer new to LMS internals and to Moodle.

## 1. Purpose — what LMS problem does this solve?

An LMS isn't only used through its web pages. It has to be callable by:

- the **official mobile app**,
- **third-party integrations** (student information systems, dashboards),
- and its **own web frontend's JavaScript** (every AJAX interaction).

The naive approach — a separate API controller per client — leads to duplicated
logic and, worse, duplicated (and inconsistent) security checks. Moodle's answer
is one of its best architectural ideas: **a single registry of self-describing,
strongly-typed functions, reused across every transport (REST, SOAP, the web
UI's AJAX, the mobile app), all sharing the same access-control model.** Write a
function once; it's callable everywhere, validated the same way, secured the same
way.

## 2. The core idea: an external function with a typed contract

Every web-service function is a **static method on a class**, written once with a
**three-part contract** (verified in `external_api::external_function_info`,
`lib/external/classes/external_api.php`). For a method `foo` you provide:

1. `foo()` — the implementation.
2. `foo_parameters()` — returns a schema describing the **inputs**.
3. `foo_returns()` — returns a schema describing the **outputs**.

Example: `core_auth_external::confirm_user` + `confirm_user_parameters()` +
`confirm_user_returns()` (we met `core_auth_external` back in the Graphify
evaluation — this is why it has all those `_parameters`/`_returns` methods).

The schema is built from a small, composable **type system** (`lib/external/classes/`):

| Class | Represents |
|-------|-----------|
| `external_value` | a scalar leaf (a `PARAM_*` type, required flag, default) |
| `external_single_structure` | an object: named keys → nested descriptions |
| `external_multiple_structure` | a list: each element is a nested description |
| `external_function_parameters` | the top-level params container |

These nest recursively into an arbitrarily deep, **machine-readable schema**.
That one schema does triple duty: it validates inputs, validates outputs, and
serves as documentation (it generates the WS docs, SOAP WSDL, and the mobile
app's function catalogue). This is the payoff of being self-describing.

### Validation at the boundary

- **Inputs:** `external_api::validate_parameters($schema, $raw)` recursively
  cleans and coerces incoming params against `foo_parameters()`, fills defaults,
  reorders to the declared order, and **rejects any unexpected key**. Each
  function implementation calls this as its first line.
- **Outputs:** `external_api::clean_returnvalue($schema, $result)` does the
  symmetric pass against `foo_returns()` — but with a deliberate asymmetry:
  **unknown output attributes are silently dropped** (so the server can evolve
  return shapes) while **unknown inputs are rejected** (strict contract in).

Strong typing at the boundary is enforced in *one* place for *all* transports —
a big reliability and security win.

### Shared access control (the link to the access-control note)

A WS function doesn't invent its own permissions. Inside the function body it
calls `external_api::validate_context($context)`, which:
1. enforces any **context restriction** the token was scoped to,
2. resets page/output, and
3. calls the **normal `require_login()`**.

After that, the function uses ordinary `require_capability()` / `has_capability()`
— exactly the access-control chain from the access-control note. So a mobile-app
call to view a quiz passes through the *same* enrolment + capability checks as a
browser hitting the quiz page. **Access control is not duplicated.**

## 3. Registration — how functions and services are declared

Each component declares its web services in **`db/services.php`** (the
declarative-`db/` pattern again; 67 files ship), with two arrays:

- **`$functions`** — maps a WS name → `classname`, `methodname`, `type`
  (read/write), `capabilities`, `ajax` (callable from the web UI?),
  `loginrequired`, and optional `services` membership.
- **`$services`** — named **bundles** of functions, with `shortname`, `enabled`,
  `restrictedusers`, `downloadfiles`/`uploadfiles`.

At install/upgrade, `external_update_descriptions()` (`lib/upgradelib.php`) syncs
these into the registry tables (schemas verified from `install.xml`):

| Table | Role |
|-------|------|
| `external_functions` | the function registry (name → classname/methodname, capabilities) |
| `external_services` | named service bundles (shortname, enabled, restrictedusers) |
| `external_services_functions` | which functions belong to which service (join) |
| `external_tokens` | issued auth tokens (→ user + service + context) |
| `external_services_users` | which users may use a restricted service |

The built-in **`MOODLE_OFFICIAL_MOBILE_SERVICE`** (`moodle_mobile_app`) is the
service the mobile app authenticates against; functions opt in by listing it in
their `services` array (wired up by `external_update_services()`).

**Verified live:** the running site has **759** registered external functions,
**437** service-function memberships, and the mobile service present (disabled by
default) — confirming the `db/services.php` → registry loading works.

## 4. Request flow — tracing a REST call

A client calls:
`webservice/rest/server.php?wstoken=…&wsfunction=…&moodlewsrestformat=json`.

The server class hierarchy: `webservice_server` → `webservice_base_server` →
`webservice_rest_server` (`webservice/lib.php`, `webservice/rest/locallib.php`).
The base class's `run()` is a **template method** executing a fixed pipeline
(all verified):

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (app / integration)
    participant S as rest server.php
    participant B as webservice_base_server::run()
    participant TOK as external_tokens
    participant REG as external_functions/services
    participant FN as the function (class::method)

    C->>S: GET ?wstoken=..&wsfunction=..&params
    S->>B: new rest_server(PERMANENT_TOKEN)->run()
    B->>B: parse_request() (token, wsfunction, params, format)
    B->>TOK: authenticate_by_token() — validate token
    TOK-->>B: user + restricted_context + restricted_serviceid
    B->>B: has_capability('webservice/rest:use')  (protocol gate)
    B->>REG: load_function_info() — resolve fn + service access (SQL)
    REG-->>B: function is in an allowed, enabled service for this user
    B->>FN: execute(): validate_parameters() then call class::method
    FN->>FN: validate_context() + require_capability()  (fine-grained)
    FN-->>B: raw result
    B->>B: clean_returnvalue() against _returns()
    B-->>C: JSON (or XML) response
```

Access control happens at **three levels** (verified):
1. **Protocol gate** — the user must have `webservice/rest:use`.
2. **Service gate** — `load_function_info()` runs a UNION query over
   `external_services` / `external_services_functions` / `external_services_users`:
   the function must belong to at least one *enabled* service the user may use
   (respecting `restrictedusers`, `requiredcapability`, IP/time restrictions, and
   the token's `restricted_serviceid`). If none pass, the well-known 7-reason
   "access not allowed" error is thrown.
3. **Function-level** — inside the function, `validate_context()` +
   `require_capability()` enforce the normal fine-grained permissions.

## 5. Authentication — tokens

External clients authenticate with a **token** (`external_tokens` table), not a
session:

- **Issuance:** `login/token.php` exchanges `username`+`password`+`service` for a
  token (this is the mobile-app login flow). The token maps to a **user + service
  + context**, with optional `iprestriction` and `validuntil`.
- **Two token types** (verified): `PERMANENT` — a long-lived app/integration
  token; `EMBEDDED` — bound to a live Moodle session (`sid`), dying with it.
- **Validation** (`authenticate_by_token`): look up the token, check expiry/IP/
  session, then `set_user()` to establish identity for the request, scoping all
  subsequent `validate_context()` calls to the token's context.

## 6. The reuse masterstroke: AJAX uses the same functions

Here's the elegant part. The Moodle web UI's JavaScript calls the **same external
functions** — but over the **session cookie, not a token** — via
`lib/ajax/service.php`. It batches `{methodname, args}` requests and calls
`external_api::call_external_function($methodname, $args, $ajaxonly=true)`
(verified). Differences from REST:

- **Auth:** the existing session cookie + a **`sesskey`** (CSRF protection),
  instead of a token.
- **Gate:** the function must declare `'ajax' => true` in `db/services.php` to be
  callable from the browser.
- **Same everything else:** `validate_parameters` → dispatch → `clean_returnvalue`,
  and the same capability checks.

So the practical consequence: **adding one `db/services.php` entry exposes a
function to the web UI (`ajax=>true`) and/or the mobile app
(`services=>[MOODLE_OFFICIAL_MOBILE_SERVICE]`) at once**, with identical typing
and security. The frontend and the mobile app are, architecturally, just two
clients of the same API.

```mermaid
flowchart TD
    subgraph Clients
        APP["Mobile app"]
        INT["3rd-party integration"]
        JS["Web UI JavaScript"]
    end
    APP -->|token| REST["webservice/rest/server.php"]
    INT -->|token| REST
    INT -->|token| SOAP["webservice/soap"]
    JS -->|session cookie + sesskey| AJAX["lib/ajax/service.php"]

    REST --> CORE["external_api\nvalidate_parameters -> class::method -> clean_returnvalue\n+ validate_context/require_capability"]
    SOAP --> CORE
    AJAX --> CORE
    CORE --> REG["one registry:\nexternal_functions / external_services"]
```

## Verified findings

- Each WS function is a static method with a three-part contract
  (`_parameters`/`method`/`_returns`); the type system (`external_value`,
  `single`/`multiple_structure`) is self-describing and validates both inputs and
  outputs. **[verified: `lib/external/classes/*`, `external_api.php`]**
- Input validation rejects unknown keys; output cleaning silently drops them
  (deliberate asymmetry). **[verified: `validate_parameters` / `clean_returnvalue`]**
- WS functions reuse normal access control via `validate_context()` →
  `require_login()` → `require_capability()`. **[verified: `external_api.php`]**
- Functions/services are declared in `db/services.php` and loaded into
  `external_functions`/`external_services`/`external_services_functions` at
  install/upgrade. **[verified: `lib/upgradelib.php` + live counts: 759 functions,
  437 memberships, mobile service present]**
- REST request flow: parse → token auth → `webservice/rest:use` →
  service-level access SQL → validate params → dispatch → clean returns → JSON/XML.
  **[verified: `webservice/lib.php`, `webservice/rest/*`]**
- Tokens (`external_tokens`) scope user+service+context with IP/time limits; two
  types (permanent vs session-embedded); issued by `login/token.php`.
  **[verified]**
- The web UI's AJAX (`lib/ajax/service.php`) reuses the *same* functions over the
  session + sesskey, gated by `ajax=>true`. **[verified]**

## Architectural observations & interpretations

- **One registry, many transports, one security model** is the standout idea —
  it eliminates the usual "the API and the web app drifted apart" problem by
  construction. Strongly worth emulating. *(interpretation)*
- **The self-describing schema as validator + docs** is excellent: a single
  source of truth for what a function accepts/returns, enforced and documented
  together. *(interpretation)*
- **Three-layer access control** (protocol / service / function) is thorough but
  complex — the 7-reason error message is itself evidence that "why was I denied?"
  is hard to answer. Expressive but a debugging burden. *(interp./trade-off)*
- **Token model is pragmatic** (DB rows, per-service/context scoping, IP/time
  limits) but it's bearer-token-over-the-registry, not OAuth2 — fine for the
  mobile app and server integrations, less so for delegated third-party auth. A
  modern LMS would likely add OAuth2. *(interp./trade-off)*
- **XML support exists but JSON is the real path** — the XML serializer is legacy
  SOAP-era weight. *(interp.)*

## Open questions / not yet investigated

- The SOAP server internals (`webservice/soap/*`) — confirmed only via the shared
  base class and WSDL generation (`init_service_class`). *(open)*
- `core_external\util` token helpers (`generate_token_for_current_user`, etc.)
  were inferred from call sites, not read. *(open)*
- The file download/upload WS endpoints (`webservice/pluginfile.php`,
  `upload.php`) — noted but not traced; ties to the file-storage subsystem. *(open)*
- The mobile app launch/SSO flow (`admin/tool/mobile`) beyond basic token
  issuance. *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Build one typed API layer reused by every client.** This is the biggest
   lesson: define each operation once, and let the web frontend, mobile, and
   integrations all call it. In TypeScript this is natural — shared typed
   contracts (e.g. tRPC, or an OpenAPI-generated client) give us Moodle's
   "self-describing schema" with *compile-time* typing end to end.
2. **Validate inputs and outputs against one schema.** Moodle validates both
   sides from the same definition; we'd use a schema library (Zod/io-ts) that is
   simultaneously the validator and the TypeScript type and the OpenAPI doc.
3. **Never duplicate authorization per transport.** Run the same capability/
   context checks inside the operation, regardless of whether the caller is the
   web UI or a token client. Moodle's `validate_context` discipline is the model.
4. **Separate authentication mechanism from the operation.** Session+CSRF for the
   first-party web app, tokens for external/mobile — but both hit the same
   operation. Design the auth as middleware, the operation as transport-agnostic.
5. **Consider OAuth2 for third-party/delegated access** rather than Moodle's
   bearer tokens — adopt the "scoped per service/context + IP/time limits" ideas,
   but with a standard delegated-auth protocol.
6. **Treat the first-party frontend as just another API client.** Moodle's
   web-UI-over-the-same-functions model prevents API/app drift — a strong default
   for a new LMS with a separate frontend.
