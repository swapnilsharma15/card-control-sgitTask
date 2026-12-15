# Partner Card Control API

A .NET 10 (ASP.NET Core) API that lets an external partner platform **lock and unlock** a bank's corporate credit cards.

The partner calls it with:

- an OAuth 2.0 client-credentials access token;
- the card number (PAN) encrypted as a compact JWE;
- the corporate the card belongs to;
- the ID of the person who started the action.

The API works through these steps:

1. Validates the token.
2. Decrypts the PAN.
3. Checks the partner is entitled to act for that corporate.
4. Exchanges the PAN for a card token.
5. Checks the card really belongs to that corporate.
6. Asks the card platform to lock or unlock it, passing the initiating user for the audit trail.

The exercise brief is in [candidate-brief.md](candidate-brief.md). The starter kit's original README is in [docs/starter-kit.md](docs/starter-kit.md). A step-by-step walkthrough of one request, with breakpoint locations, is in [docs/request-flow.md](docs/request-flow.md) and complete flow PPT is stored by name as Partner Card Control API – Demo Deck for easy visual breakdown.

## Contents

- [Repository layout](#repository-layout)
- [How to run it](#how-to-run-it)
- [Running the tests](#running-the-tests)
- [API contract](#api-contract)
- [How it works](#how-it-works)
- [Security decisions](#security-decisions)
- [Changes to the starter kit](#changes-to-the-starter-kit)
- [Assumptions](#assumptions)
- [Shortcuts and what I would do with more time](#shortcuts-and-what-i-would-do-with-more-time)
- [Time spent](#time-spent)
- [Use of AI tools](#use-of-ai-tools)

## Repository layout

```
├── src/CardControl.Api/          # the Card Control API (what I built)
│   ├── Auth/                     # JWT bearer validation, CardControl.Write policy, partner identity (azp)
│   ├── Cards/                    # endpoints, request handling, the lock/unlock orchestration service
│   ├── Downstream/               # typed HTTP clients for the tokenisation stub and the card platform stub
│   ├── Entitlements/             # which corporates each partner may act for
│   ├── Errors/                   # RFC 9457 problem details, error codes, security headers
│   ├── PanEncryption/            # JWE decryption, bank key ring, the redacting Pan type
│   └── CardControl.Api.http      # manual end-to-end requests for Visual Studio / Rider
├── tests/CardControl.Api.Tests/  # automated tests (133), hosting the real starter-kit services in memory
├── docs/
│   ├── request-flow.md           # one request traced through all four services
│   └── starter-kit.md            # the starter kit's original README
├── mock-identity-provider/       # starter kit (unchanged code; one launch profile added, see below)
├── tokenisation-stub/            # starter kit (unchanged)
├── card-platform-stub/           # starter kit (unchanged)
├── tools/jwe-tool.cs             # starter kit (unchanged)
└── CardControl.slnx
```

## How to run it

### Prerequisites

- **.NET 10 SDK**
- A **trusted ASP.NET Core HTTPS development certificate**. The API only fetches signing keys from the identity provider over HTTPS, so the dev certificate must be trusted:
  ```bash
  dotnet dev-certs https --trust
  ```
  On Linux, `--trust` isn't supported on every distribution. If every call returns 401 and the log shows the metadata download failing, export the certificate (`dotnet dev-certs https -ep dev.crt --format PEM`) and add it to the system trust store. Alternatively, point `SSL_CERT_FILE` at a bundle that includes it.
- `jq` for the Bash sample (or use the PowerShell sample).

### 1. Create the bank's dev key pair (once)

From the repository root:

```bash
dotnet run tools/jwe-tool.cs -- keygen
```

This writes `.dev-keys/bank-dev-1.private.pem` (used by the API) and `.dev-keys/bank-dev-1.public.pem` (used by the partner to encrypt). Both are git-ignored. **The API refuses to start if the private key is missing.**

### 2. Start the four services

Use one terminal each, all from the repository root:

```bash
# Identity provider, over HTTPS (note: 5091, not the starter kit's http://localhost:5090)
dotnet run --project mock-identity-provider --launch-profile https

# Tokenisation stub
dotnet run --project tokenisation-stub --urls http://localhost:5070

# Card platform stub
dotnet run --project card-platform-stub --urls http://localhost:5080

# Card Control API, on https://localhost:7180 (Development environment)
dotnet run --project src/CardControl.Api
```

The identity provider's `https` profile is the same as running:
`dotnet run --project mock-identity-provider --urls https://localhost:5091 --Issuer https://localhost:5091`.

In Visual Studio, use **multiple startup projects** with the identity provider on its `https` profile.

### 3. Make a sample call

**Bash**

```bash
TOKEN=$(curl -s -X POST https://localhost:5091/oauth2/token \
  -d grant_type=client_credentials \
  -d client_id=partner-app \
  -d client_secret=dev-only-partner-app-secret \
  -d scope=api://card-control/.default | jq -r .access_token)

PAN_JWE=$(dotnet run tools/jwe-tool.cs -- encrypt --key .dev-keys/bank-dev-1.public.pem 4111111111111111)

curl -X POST https://localhost:7180/v1/corporates/CORP-1001/cards/lock \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Initiating-User: jane.smith@acme.example" \
  -H "Content-Type: application/json" \
  -d "{\"encryptedPan\":\"$PAN_JWE\"}"
```

**PowerShell**

```powershell
$TOKEN = (Invoke-RestMethod -Method Post -Uri https://localhost:5091/oauth2/token -Body @{
  grant_type    = 'client_credentials'
  client_id     = 'partner-app'
  client_secret = 'dev-only-partner-app-secret'
  scope         = 'api://card-control/.default'
}).access_token

$PAN_JWE = dotnet run tools/jwe-tool.cs -- encrypt --key .dev-keys/bank-dev-1.public.pem 4111111111111111

Invoke-RestMethod -Method Post -Uri https://localhost:7180/v1/corporates/CORP-1001/cards/lock `
  -Headers @{ Authorization = "Bearer $TOKEN"; 'X-Initiating-User' = 'jane.smith@acme.example' } `
  -ContentType 'application/json' `
  -Body (@{ encryptedPan = $PAN_JWE } | ConvertTo-Json)
```

**Response (200)**

```json
{ "corporateId": "CORP-1001", "status": "Locked", "updatedAt": "2026-11-29T11:44:56.0432163+00:00" }
```

Use `/unlock` instead of `/lock` to unlock. To see who did what, ask the card platform for its audit trail:

```bash
curl http://localhost:5080/cards/ctok_8f3a1c2e9b7d4a01/audit
```

To start again from the seed data, run `curl -X POST http://localhost:5080/admin/reset`. Restarting the identity provider invalidates existing tokens because it generates a new signing key, so request a new token after a restart.

### More scenarios

[src/CardControl.Api/CardControl.Api.http](src/CardControl.Api/CardControl.Api.http) contains about 20 ready-made requests. They cover success, double lock, cancelled card, unentitled corporate, a card claimed for the wrong corporate, an unknown card, a Luhn failure, a bad JWE, a missing header, missing, read-only and expired tokens, and card-platform failures and slowness.

To use it:

1. Create `src/CardControl.Api/http-client.env.json.user` (git-ignored) with the two client secrets from `mock-identity-provider/appsettings.json`.
2. Add the PANs encrypted with your own `.dev-keys` public key.
3. Select the `dev` environment.

| Seed PAN | Corporate | Status | Expected result |
|---|---|---|---|
| 4111111111111111 | CORP-1001 | Active | lock 200 |
| 4242424242424242 | CORP-1001 | Locked | lock 409 `CardAlreadyLocked`, unlock 200 |
| 4012888888881881 | CORP-2002 | Active | lock 200 |
| 4000056655665556 | CORP-2002 | Cancelled | 422 `CardCancelled` |
| 4000002500003155 | CORP-3003 | Active | 403 under CORP-3003, 404 if claimed under CORP-1001 |
| 4000000000003220 | *(none)* | Active | 404 `CardNotFound` |
| 5555555555554444 | not seeded | | 404 `CardNotFound` |
| 4111111111111112 | fails Luhn | | 400 `InvalidPan` |

## Running the tests

```bash
dotnet test tests/CardControl.Api.Tests
```

The suite has **133 tests** and runs in about 5 seconds with no services to start. The test host runs the **real, unmodified starter-kit services in memory** (`WebApplicationFactory`, referenced through assembly aliases) and wires the API to them. Each run gets:

- its own random client secrets for the identity provider;
- a freshly generated 3072-bit bank key pair in a temp folder, deleted afterwards.

Integration tests reset the stubs before each test.

| Test class | What it shows |
|---|---|
| `LockUnlockTests` | Lock/unlock succeed for both enabled corporates. The initiating user and channel reach the audit trail. 409/422 attempts are still audited. The response contains only corporate, status and timestamp. |
| `AuthenticationTests` | 401 for missing, garbage, expired (including 1 minute ago, which the default 5-minute skew would allow), not-yet-valid, wrong-audience, `alg: none`, HS256 key-confusion and attacker-signed tokens. The issuer is pinned. 403 without the role. The fallback policy requires auth. |
| `EntitlementTests` | An unentitled corporate is refused before the PAN is decrypted or anything is sent downstream. Corporate IDs match exactly. Another corporate's card is indistinguishable from an unknown card. |
| `RequestValidationTests` | `X-Initiating-User` (missing, repeated, bad characters, 128-character limit), content type, body shape, size limits, non-PAN plaintext, Luhn failure. |
| `PanJweDecryptorTests` | Round trip with the partner's encryption. Rejects wrong algorithms, unknown or extra header parameters, tampering with any segment, wrong key, bad base64url. Every rejection looks identical. |
| `PanDecryptionKeyRingTests` | PKCS#8 and PKCS#1 keys load. Startup is refused for missing, public, too-small, garbage or duplicate keys. |
| `PanLeakageTests` | On every success and failure path, the PAN, the JWE and the access token never appear in any log entry, exception or response. The `Pan` type redacts itself. |
| `DownstreamFailureTests` | Card platform 503 gives 503 with `Retry-After`. A slow platform gives 504. An unreachable tokeniser gives 503. An unexpected response gives 502. An unsafe card token is never put in a URL. |
| `StartupValidationTests` | The API won't start with an HTTP authority, no audience, excessive clock skew, a missing key, a bad downstream URL or an invalid entitlement entry. |

## API contract

### Endpoints

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/v1/corporates/{corporateId}/cards/lock` | Lock the card |
| `POST` | `/v1/corporates/{corporateId}/cards/unlock` | Unlock the card |
| `GET` | `/healthz` | Liveness probe. Anonymous, returns no data |

The corporate is in the route because the card belongs to it, and it's checked before anything else happens. The action is in the route, so each operation has its own URL and can get its own policy, logs and metrics later.

### Request

| Part | Value |
|---|---|
| `Authorization` | `Bearer <JWT>` from the identity provider. Must carry the `CardControl.Write` role. |
| `X-Initiating-User` | Required, sent exactly once. 1–128 characters from `A-Z a-z 0-9 . _ @ + -` (for example an email address). |
| `Content-Type` | `application/json` |
| Body | `{ "encryptedPan": "<compact JWE>" }`. Exactly this one property; unknown or duplicate properties are rejected. At most 4 KB. |

### Success response

`200 OK`

```json
{ "corporateId": "CORP-1001", "status": "Locked", "updatedAt": "2026-11-29T11:44:56.0432163+00:00" }
```

The response deliberately contains no PAN, masked PAN, card token or cardholder name. The partner already knows which card it asked about. Every response carries `Cache-Control: no-store` and `X-Content-Type-Options: nosniff`.

### Errors

Every error, including the framework's own 401/403/404/405 and unhandled exceptions, is [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) `application/problem+json` with a machine-readable `code` and a `traceId`. Titles and details are fixed text and never echo request data or downstream error messages.

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.10",
  "title": "Card already locked",
  "status": 409,
  "detail": "The card is already locked.",
  "code": "CardAlreadyLocked",
  "traceId": "00-676fc78472c541bdc7f3a25f9f08adfb-1e3490da07123055-00"
}
```

| Status | `code` | When |
|---|---|---|
| 400 | `InvalidRequest` | Malformed `corporateId`, or a body that isn't `{ "encryptedPan": "..." }` |
| 400 | `InvalidInitiatingUser` | `X-Initiating-User` missing, repeated, too long or containing other characters |
| 400 | `InvalidEncryptedPan` | The JWE can't be parsed, uses another algorithm, names an unknown key or fails decryption (always the same response) |
| 400 | `InvalidPan` | The decrypted value isn't 12–19 digits, or the tokeniser rejects it (e.g. Luhn) |
| 401 | `Unauthorized` | Missing or invalid access token (`WWW-Authenticate: Bearer error="invalid_token"`, no reason given) |
| 403 | `Forbidden` | Valid token without the `CardControl.Write` role, or without a usable `azp` claim |
| 403 | `CorporateNotEntitled` | The partner isn't enabled for the corporate in the route |
| 404 | `CardNotFound` | Unknown card, **or a card that belongs to a different corporate (or none)** |
| 409 | `CardAlreadyLocked` | Lock requested on a locked card |
| 409 | `CardNotLocked` | Unlock requested on a card that isn't locked |
| 413 | `PayloadTooLarge` | Body over 4 KB |
| 415 | `UnsupportedMediaType` | Body isn't `application/json` |
| 422 | `CardCancelled` | Any change requested on a cancelled card |
| 502 | `UpstreamError` | A downstream service answered with something unexpected or malformed |
| 503 | `ServiceUnavailable` | A downstream service is unreachable or returned 503. Includes `Retry-After: 5` |
| 504 | `UpstreamTimeout` | A downstream service didn't answer within 5 s. The outcome is unknown; retrying is safe (see below) |

## How it works

```mermaid
sequenceDiagram
    participant P as Partner
    participant I as Identity provider
    participant A as Card Control API
    participant T as Tokenisation stub
    participant C as Card platform stub

    P->>I: POST /oauth2/token (client credentials)
    I-->>P: JWT (RS256, roles: CardControl.Write)
    P->>A: POST /v1/corporates/CORP-1001/cards/lock<br/>Bearer + X-Initiating-User + { encryptedPan }
    A->>I: discovery + JWKS (cached)
    Note over A: validate token and role<br/>validate input<br/>entitlement check 1: partner enabled for corporate?<br/>decrypt JWE into PAN
    A->>T: POST /tokens { pan }
    T-->>A: { cardToken }
    A->>C: GET /cards/{cardToken}
    C-->>A: card (corporateId, status)
    Note over A: entitlement check 2:<br/>card.corporateId == route corporateId?
    A->>C: POST /cards/{cardToken}/lock { initiatingUser, channel }
    C-->>A: updated card (attempt audited)
    A-->>P: 200 { corporateId, status, updatedAt }
```

Each step returns as soon as it fails, so nothing is sent downstream until authentication, input validation and the first entitlement check have all passed. [docs/request-flow.md](docs/request-flow.md) walks through every step in the code.

## Security decisions

### Access tokens

- **Standard validation** uses `Microsoft.AspNetCore.Authentication.JwtBearer` with OIDC discovery and JWKS. It checks the signature, issuer, audience (`api://card-control`), `exp`/`nbf` and requires signed tokens with an expiry.
- **Only RS256 is accepted.** This rules out `alg: none` and the RS256/HS256 key-confusion attack.
- **The issuer is pinned to configuration**, rather than trusted from whatever the discovery document says.
- **Clock skew is 30 seconds** instead of the framework's default 5 minutes, so a token that expired a minute ago is rejected.
- **The role check** comes from a `CardControlWrite` policy that requires `CardControl.Write` in the `roles` claim. Claim mapping is turned off (`MapInboundClaims = false`), so `roles` and `azp` are read exactly as issued.
- **Fallback policy:** any endpoint that isn't explicitly opened (only `/healthz` is) still requires an authenticated caller.
- **HTTPS only for metadata.** The API refuses to start with an `http://` authority, so signing keys are never fetched over plain HTTP.
- **Key rotation:** the mock provider generates a new signing key on every restart. A short `MetadataRefreshInterval` in Development picks up the new key quickly.
- **No reasons in 401s.** Validation failure reasons go to server logs, not to the caller (`IncludeErrorDetails = false`).

### PAN encryption

- **A narrow, allowlist-only reader** for compact JWE ([PanJweDecryptor.cs](src/CardControl.Api/PanEncryption/PanJweDecryptor.cs)), rather than a general JOSE library. All cryptography is done by .NET's own primitives: `RSA` with OAEP-SHA256, and `AesGcm`. The code only parses and checks the format around them.
- **Header:** only `alg: RSA-OAEP-256`, `enc: A256GCM` and a `kid` are accepted (`typ`/`cty` are ignored). Everything else is refused, including `zip`, `crit`, `jku`, `jwk` and `x5u`, as are duplicate parameters.
- **Strict format:** strict base64url, and exact segment lengths (RSA-size encrypted key, 12-byte IV, 16-byte tag, at most 64-byte ciphertext).
- **Tamper detection:** the protected header is the AES-GCM additional authenticated data, exactly as received (RFC 7516 §5.2), so any change to the header fails authentication.
- **One failure path:** if the RSA unwrap fails, decryption continues with a random key (RFC 7516 §11.5). A bad key and a tampered ciphertext then fail in the same place and look the same to the caller. The specific reason is only logged.
- **Cleanup:** content-key and plaintext buffers are zeroed after use.
- **Key ring:** keys are looked up by `kid` from a key ring loaded **once at startup**, so several keys can be configured to allow rotation. The API refuses to start with no key, a missing file, a public key, or a key under 2048 bits. Only key *paths* are in configuration, never key material.

### Keeping the PAN out of logs and responses

- **The `Pan` type redacts itself.** The decrypted PAN lives in a `Pan` type whose `ToString()`, debugger display and JSON serialisation only show `****1111`. The full digits are only available through `RevealDigits()`, which has exactly one caller: the tokenisation client.
- **Logs** carry partner, corporate, action, card token and outcome only, never the PAN, the JWE, the access token or the initiating user. The card platform's audit trail is the system of record for who did what.
- **No echoed input:** error responses use fixed text and never include parser messages, request data or downstream bodies.
- **No developer exception page:** problem-details error handling runs in every environment, so the page that shows request headers (including bearer tokens) never renders.
- **Downstream data:** `cardholderName` and `maskedPan` from the card platform are never read.
- `PanLeakageTests` check all of this on every success and failure path by capturing every log entry, structured value and exception.

### Entitlement

- **Two checks.** First, the partner (identified by the token's `azp`, never by anything in the request) must be enabled for the corporate in the route. Then the card platform's `corporateId` for the card must equal that corporate exactly.
- **Configured, not stored downstream.** The list is held by this API in configuration (`Entitlements:Partners`), validated at startup, and matched exactly and case-sensitively. A partner with the role but no entitlements gets nothing.
- **403 vs 404.** A corporate that isn't enabled gets **403** before the PAN is even decrypted. A card that belongs to another corporate, or none, gets **404**, identical to an unknown card, so the API can't be used to find out which cards exist outside the partner's corporates.

### Input and downstream hardening

- **Strict JSON:** case-sensitive, no unknown or duplicate properties. Body limit of 4 KB per endpoint and 16 KB at the Kestrel level.
- **Card tokens are untrusted input.** Card tokens returned by the tokeniser must match a strict pattern and are URL-escaped before being used in a path. The card platform's response must echo the same token and a known status.
- **Typed HTTP clients** with a 5-second timeout and a 64 KB response cap. Failures are classified into unavailable (503), timeout (504) and unexpected (502).
- **No retries.** There are deliberately **no automatic retries** on lock and unlock. The card platform audits every attempt, so a retry would add a duplicate audit entry, and a retry after a timeout would get 409. A 504 tells the partner the outcome is unknown and that retrying is safe: if the first attempt was applied, the retry returns 409.

## Changes to the starter kit

The services' code is unchanged. The changes are:

1. **`mock-identity-provider/Properties/launchSettings.json`:** added an `https` launch profile (`https://localhost:5091`, `Issuer=https://localhost:5091`). The API requires an HTTPS authority because treating the mock "as you would a real OIDC provider" means never fetching signing keys over plain HTTP. This is configuration only. The original `http://localhost:5090` profile is still there.
2. **The starter kit's `README.md` moved to [docs/starter-kit.md](docs/starter-kit.md)** so this README can be the repository's front page.
3. **`.gitignore`** also ignores `.dev-keys/`, `*.pem` and `TestResults/`, so the bank's private key can never be committed.
4. **A solution file (`CardControl.slnx`)** and `global.json` (Microsoft.Testing.Platform runner) were added at the root.

The tests reference the three starter services as projects and host them in memory. They configure them through normal configuration (issuer, client secrets, one extra client) and a `TimeProvider`, not code changes.

## Assumptions

- **Contract:** the corporate is a route segment, the action is part of the route (`/lock`, `/unlock`), and the encrypted PAN is the only body field. The brief leaves the shape open.
- **Partner identity:** the calling partner is the token's `azp` (client ID). Entitlements are keyed by it, so another partner with the same role would need its own entitlement entry.
- **Corporate list:** only `partner-app` is enabled, for `CORP-1001` and `CORP-2002`, as the brief states. Corporate IDs are matched exactly and case-sensitively.
- **Card without a corporate:** a card whose `corporateId` is `null` belongs to no corporate, so no partner can change it (404).
- **Initiating user:** treated as an opaque partner-side user ID, up to 128 characters (the card platform's limit), from a conservative character set that covers email addresses. Unicode names, spaces and other characters are rejected. It's passed through to the card platform but not logged by this API, because it is personal data.
- **Channel:** set to the partner's client ID from the token (e.g. `partner-app`), so the audit trail shows which system the request came through.
- **Already in that state:** requests for a card already in the requested state are still sent to the card platform (and return 409), so the attempt is audited as the card platform intends.
- **Denied attempts:** attempts refused by this API (bad token, bad input, unentitled corporate, card in another corporate) never reach the card platform, so they aren't in its audit trail. They're recorded in this API's logs, with partner, corporate and reason.
- **Response body:** a successful lock or unlock returns the card's new state, not the full card, because the partner doesn't need the cardholder name or card token.
- **Transport security:** the API's own TLS is the ASP.NET Core dev certificate locally and would be terminated by the AKS ingress in production. The stubs are plain HTTP because, per the starter kit, a service mesh provides mTLS in production.

## Shortcuts and what I would do with more time

- **Entitlements in configuration.** In production they'd live in an audited, access-controlled store with change history, cached in the API.
- **Bank private key as a PEM file.** In AKS it would come from Azure Key Vault (mounted through the Secrets Store CSI driver, using workload identity). Better still, the RSA unwrap would happen inside Key Vault or an HSM, so the private key never enters the process. Key rotation would also need a documented process with the partner.
- **The PAN is briefly a .NET `string`.** It can't be reliably wiped from memory. The byte buffers are zeroed and the object lives for one request. Keeping it in pinned byte buffers end to end would need a different tokenisation client.
- **No resilience pipeline.** I'd add a circuit breaker and safe retries for the `GET /cards` and tokenisation calls (both are idempotent). For lock and unlock I'd agree an idempotency key with the card platform so they could be retried safely too.
- **Own audit of refused attempts.** Refused requests are only logged today. I'd emit a structured security event (to a SIEM or the card platform) for denied attempts.
- **Check-then-act gap.** The card's corporate is read and then the card is locked in two calls. A card moving corporate in between is unlikely but not prevented. The card platform accepting an expected `corporateId` on lock and unlock would close it.
- **Operational readiness.** Still to add:
  - a Dockerfile and Helm/Kubernetes manifests;
  - a readiness probe that checks the downstream services and identity-provider metadata;
  - OpenTelemetry traces and metrics;
  - rate limiting per partner;
  - an OpenAPI document for the partner.
- **Local HTTPS setup.** The dev-certificate step is the main source of friction. A container-based local setup (`docker compose`) with a shared trusted certificate would make it one command.
- **Line-number links in `docs/request-flow.md`.** They will drift as the code changes and would need regenerating, or replacing with method names.
- **Test package versions.** `Microsoft.AspNetCore.Mvc.Testing` (10.0.0) and `JwtBearer` (10.0.11) should be aligned on the same patch version.

## Time spent

About **12–14 hours** in total, including reading the brief and starter kit, design, implementation, tests and documentation.

## Use of AI tools

I used **Gemini**, **Perplexity** and **Claude** during the exercise:

- to talk through design options (contract shape, 403 vs 404, retry behaviour);
- to review security edge cases (JWE header handling, token validation settings, PAN leakage paths);
- to help draft code, tests and documentation.

I reviewed every suggestion, adapted it where needed, and checked it by running the test suite and the end-to-end calls against the starter kit. The design decisions and trade-offs in this README are my own.
