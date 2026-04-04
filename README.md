# Team 1 - EightyTenTen

## Project Summary

We are building a secure OAuth 2.0 authorization platform for Savi Finance. The project has two connected parts:

- First-party OAuth (1P): secure login for Savi's own iOS/Android/Web apps using Authorization Code + PKCE.
- Third-party OAuth (3P): developer app registration, user consent, scoped access, token issuance, and revocation for external integrations.

This gives Savi users better control over connected apps and gives external developers a standard OAuth integration path without exposing user credentials.

## Final Handoff Documentation

For final project handoff and maintenance documentation, see:

- `deliverables/D5/D5_README.md`

## Current MVP Snapshot

The current repository snapshot includes the following completed or integrated work:

- First-party OAuth backend routes and handlers
- Token lifecycle endpoints such as `/oauth/introspect` and `/oauth/revoke`
- OAuth-related dashboard frontend work for app registration and management
- Automated test and CI coverage for the relevant backend paths

## Partner and Codebase Links

- Partner: Savi Finance
- Primary codebase (partner repo): https://github.com/cheapreats/ce
- Course submission repo: https://github.com/csc301-2026-s/1-Savi-Finance

Notes:

- Core implementation and CI/CD pipeline is developed in the partner CE repository.
- This course repository includes deliverable docs and a synchronized snapshot under `Savi/` for grading transparency.

## Deployed Product Access

Current deployment used for review:

- `https://sf11p-oauth-production.up.railway.app`
- OAuth login page:
  - `https://sf11p-oauth-production.up.railway.app/oauth/authorize?response_type=code&client_id=savi-ios&redirect_uri=savi%3A%2F%2Fauth%2Fcallback&state=demo-state&code_challenge=demo-challenge&code_challenge_method=S256`

Known deployment limitation:

- Google login and email OTP login may not complete successfully on the deployed environment.
- Reason: production deployment/configuration is partner-managed at Savi, and required runtime configuration (Google OAuth credentials/redirect setup and email delivery provider settings) was not fully deployed in the shared environment during testing.

## Demo Login Fallback (for demos)

Why we need this:

- Real Google/OTP sign-in depends on partner-managed production secrets and provider setup.
- When those external configs are incomplete or temporarily broken, normal auth can fail even if our OAuth backend flow code is correct.
- Demo login provides a controlled fallback path so we can still demonstrate the authorization and redirect flow end-to-end.

How it works:

- Demo login for D5 uses the `developer-dashboard` login page (not the raw `/oauth/authorize` page).
- In partner branch `mock-login`, the dashboard shows a **Continue with Demo Account** button when demo mode is enabled.
- Current implementation lives in partner repo branch: `https://github.com/cheapreats/ce/tree/mock-login`

Local run instructions (developer-dashboard demo mode):

```bash
# Terminal 1: start mock RPC backend
cd <path-to-ce>/sf1/developer-dashboard
npm install
node mock-rpc-server.cjs
```

```bash
# Terminal 2: start developer dashboard (demo login enabled)
cd <path-to-ce>/sf1/developer-dashboard
VITE_FAKE_LOGIN_USER_ID=team1-demo \
VITE_ENABLE_FAKE_LOGIN=true \
VITE_API_BASE_URL=http://127.0.0.1:8080 \
VITE_RPC_URL=http://127.0.0.1:8080/rpc \
npm run dev -- --host 127.0.0.1 --port 5173
```

Open:

```text
http://127.0.0.1:5173/login
```

Then click **Continue with Demo Account**.

If `mock-rpc-server.cjs` is not running, dashboard "Backend ping status" will show unavailable/404.

Representative tested endpoint:

- `POST /auth/send-login-code`

Runtime endpoints available in the 1P OAuth server include:

- `POST /oauth/introspect`
- `POST /oauth/revoke`

## Key Use Cases

The current repository and deployed environment support the following validated use cases:

1. 1P OAuth server deployment and routing

- Server boots with MongoDB connection and index setup.
- Health endpoint and auth route are reachable.

2. Send login code endpoint validation

- `POST /auth/send-login-code` accepts valid payloads and returns expected response.

3. CI and test coverage for the current server paths

- Tests cover server method routing and handler-level behavior.

4. Token lifecycle management endpoints integrated

- Added `POST /oauth/introspect` for active/inactive token checks.
- Added `POST /oauth/revoke` for token invalidation behavior.

5. OAuth flow integration improvements

- Wired OAuth authorization page route (`GET /oauth/authorize`) and related handlers.
- Integrated Google OAuth callback/account-linking path and verify-login-code-for-oauth flow updates.

6. Stronger handler-level validation and tests

- Added request validation and non-happy-path tests for revoke/introspect handlers.

## OAuth Feature Status

Feature: Unified 1P + 3P OAuth platform

Current implemented and integrated work includes:

- 1P OAuth service scaffold and deployable server binary.
- Core models/config/index definitions for 1P and 3P OAuth data.
- PKCE utility implementation and related tests.
- Initial OAuth service/manager interfaces and package structure.
- Deployed endpoint validation for `POST /auth/send-login-code`.
- Integrated and wired `POST /oauth/introspect` and `POST /oauth/revoke`.
- Added revoke/introspect unit tests for method validation, invalid request handling, and success/error edge cases.
- Integrated OAuth login verification updates and Google OAuth callback/account-linking support.

![Deployed OAuth service](deployed.png)

The deployed OAuth service is reachable on Railway for API-level testing.

Known areas for future extension include:

- End-to-end app login flow (app redirect, OTP completion, sign-in verification).
- Full 3P authorization flow (client registration approval, consent UI, code/token exchange).
- Connected-app management UX and revoke-all-token behavior validation.
- Broader integration and acceptance tests across full OAuth workflows.

## Visuals

- D1 prototype and flow: `deliverables/D1/D1 Mockup.md`
- Figma prototype: https://www.figma.com/design/TWyLjy09gOfE8ZDWhqIStZ/CSC301-D1-Prototype?node-id=0-1

## TA Test Guide (Fast Copy/Paste)

Time needed: ~5 minutes.  
Tool needed: terminal with `curl`.

Set base URL once:

```bash
BASE="https://sf11p-oauth-production.up.railway.app"
```

1. Service health

```bash
curl -i "$BASE/healthz"
```

PASS if:

- status line shows `200`
- response body contains `ok`

2. Login-code endpoint (valid request)

```bash
curl -i -X POST "$BASE/auth/send-login-code" \
  -H "Content-Type: application/json" \
  --data '{"email":"ta-demo@example.com","code_type":"SHORT_LIVED"}'
```

PASS if:

- status line shows `200`
- JSON contains `"message":"ok"` and `"expires_in"`

3. Login-code endpoint (method guard)

```bash
curl -i -X GET "$BASE/auth/send-login-code"
```

PASS if:

- status line shows `405`
- header includes `Allow: POST`
- JSON includes `"error":"method_not_allowed"`

4. Token introspection (`/oauth/introspect`)

```bash
curl -i -X POST "$BASE/oauth/introspect" \
  -H "Content-Type: application/json" \
  --data '{"token":"missing-token-demo"}'
```

PASS if:

- status line shows `200`
- JSON equals or includes `"active":false`

5. Token revocation (`/oauth/revoke`)

```bash
curl -i -X POST "$BASE/oauth/revoke" \
  -H "Content-Type: application/json" \
  --data '{"token":"missing-token-demo"}'
```

PASS if:

- status line shows `200`
- JSON equals or includes `"status":"ok"`

## Local Automated Tests (Optional for TA)

Run from repository root.  
Note: this uses a Bazel cache path without spaces to avoid macOS path issues.

```bash
cd <path-to-ce>/sf1
BAZEL_OUT="/tmp/bazel-${USER}-no-space"
mkdir -p "$BAZEL_OUT"
bazel --output_user_root="$BAZEL_OUT" test //1p-oauth/handlers/introspect_token:introspect_token_test
bazel --output_user_root="$BAZEL_OUT" test //1p-oauth/handlers/revoke_token:revoke_token_test
bazel --output_user_root="$BAZEL_OUT" test //1p-oauth/handlers/send_login_code:send_login_code_test
bazel --output_user_root="$BAZEL_OUT" test //oauth:oauth_test
```

PASS if each command ends with `PASSED`.

If you do not have partner environment access:

- Review the prototype walkthrough in `deliverables/D1/D1 Mockup.md`.
- Review D2 process/product report in `deliverables/D2/iteration-02-review.md`.
- Review D3 process/product report in `deliverables/D3/product-evolution.md`.

## Developer Setup (Local)

The implementation snapshot is in `Savi/`.
For reproducible local run/build commands, use the partner source-of-truth repo (`ce`).

Prerequisites:

- Node.js 20+
- npm 10+
- Bazelisk/Bazel
- MongoDB access URI (for `sf1/api` runtime)

Setup:

```bash
# from your local CE clone
cd <path-to-ce>
# example: cd ~/Documents/GitHub/ce
npm ci
```

Build/run sf1 API server:

```bash
cd <path-to-ce>/sf1
BAZEL_OUT="/tmp/bazel-${USER}-no-space"
mkdir -p "$BAZEL_OUT"
bazel --output_user_root="$BAZEL_OUT" build //api/cmd/server:server

MONGO_URI="mongodb://localhost:27017/sf1" \
PORT=8080 \
bazel --output_user_root="$BAZEL_OUT" run //api/cmd/server:server
```

Useful checks:

```bash
# sf1 formatting check pattern used by CI
cd <path-to-ce>/sf1
BAZEL_OUT="/tmp/bazel-${USER}-no-space"
mkdir -p "$BAZEL_OUT"
find . -type f -name '*.go' -not -path './bazel-*/*' -not -path './vendor/*' -print0 | xargs -0 gofmt -s -l

# Example targeted tests
bazel --output_user_root="$BAZEL_OUT" test //oauth:oauth_test
bazel --output_user_root="$BAZEL_OUT" test //1p-oauth/handlers/introspect_token:introspect_token_test
```

## Continuous Integration (CI)

The CI pipeline was already configured by our partner before our team began working on the project. See https://github.com/cheapreats/ce/actions. Our team relied on the existing pipeline to run automated checks and builds during development, and we ensured that our changes remained compatible with the established CI workflow.

### CI ownership constraint (partner-managed)

The CI workflows that run production PR checks are maintained in the partner repository (CE) and were already in place before our team started D3 work. We do not have ownership to redesign those workflow files globally (including timeout policy changes) in partner infrastructure. Our D3 process contribution was to keep all OAuth changes compatible with the existing required CE checks and to triage/fix failures quickly before merge.

### AI-assisted CI check support (D3)

During D3, we used AI assistance to triage failing CI checks and suggest likely root causes (for example formatting failures, missing test updates, and Bazel dependency/target mismatches). Suggested fixes were always verified against CI logs, repository rules, and local test/build results before code was merged.

## Non-Functional Requirements (D3 Evidence in CE)

Security and input validation evidence:

- PKCE validation (`S256` enforcement): https://github.com/cheapreats/ce/blob/main/sf1/1p-oauth/pkce/pkce.go
- Token revoke handler (safe revoke behavior, validation): https://github.com/cheapreats/ce/blob/main/sf1/1p-oauth/handlers/revoke_token/handler.go
- Token introspection handler (active/inactive checks, expiry handling): https://github.com/cheapreats/ce/blob/main/sf1/1p-oauth/handlers/introspect_token/handler.go
- OAuth server routing integration: https://github.com/cheapreats/ce/blob/main/sf1/1p-oauth/cmd/server/main.go

Error handling and reliability evidence:

- Revoke endpoint tests (invalid method/body, missing token, success cases): https://github.com/cheapreats/ce/blob/main/sf1/1p-oauth/handlers/revoke_token/handler_test.go
- Introspect endpoint tests (invalid input, inactive/expired/active cases): https://github.com/cheapreats/ce/blob/main/sf1/1p-oauth/handlers/introspect_token/handler_test.go
- PKCE utility tests: https://github.com/cheapreats/ce/blob/main/sf1/1p-oauth/pkce/pkce_test.go

CI and PR process evidence:

- CE Actions (CI runs and checks): https://github.com/cheapreats/ce/actions

## Git/GitHub Workflow

We use a PR-based workflow with CI gating:

1. Ticket creation and assignment in Jira.
2. Implement ticket-scoped changes and test locally.
3. Open a PR to partner CE repo (earlier milestones sometimes used larger batch merges after local validation).
4. CI must pass (`sf_metadata_pr_check`, `sf1-ci`, formatting, tests, Bazel build).
5. Peer/lead review before merge.
6. Merge to partner main.
7. Mirror submission snapshot into course repo `Savi/` for deliverable traceability.

Why this workflow:

- Keeps production-facing work in partner repo.
- Enforces quality via CI before merge.
- Keeps course submission auditable even when primary development is in private infra.
- Planned process improvement: split changes into smaller, more frequent PRs to reduce debugging time when CI fails.

## Deployment Process

1. Code is merged to partner CE main after CI passes.
2. Partner GitHub workflows in `.github/workflows/` build and deploy relevant services.
3. Team verifies deployed behavior against main user workflows.
4. Deliverable snapshot is tagged and documented for grading.

## Coding Standards and Guidelines

- We follow existing repository standards: Go formatting (`gofmt -s`), Bazel target correctness, and package-level conventions in `sf1/`.
- PRs are required to include tests for new logic and satisfy metadata checks (for example model-sync and test-update rules).
- We prefer small, reviewable PRs with explicit ownership and clear rollback paths.

## License

This project is `UNLICENSED` (proprietary) in partner infrastructure.
Reason: this is a partner-sponsored fintech codebase with private operational/security constraints and controlled external access.
