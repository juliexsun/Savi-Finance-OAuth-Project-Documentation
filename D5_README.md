# Deliverable 5 - Final Documentation and Handoff

This document is the Part 2 documentation package for D5. It is designed for:

- partner reviewers and users who need to access and use the MVP
- future contributors who need to run, debug, and extend the codebase

Primary repositories:

- Course repository: `https://github.com/csc301-2026-s/1-Savi-Finance`
- Partner repository (source of truth for active production development): `https://github.com/cheapreats/ce`

Code snapshot location in this repository:

- `Savi/`

## Accessing and Using the Application

### What Is Deployed

Current public OAuth deployment used for review:

- Base URL: `https://sf11p-oauth-production.up.railway.app`

Representative OAuth authorization URL:

- `https://sf11p-oauth-production.up.railway.app/oauth/authorize?response_type=code&client_id=savi-ios&redirect_uri=savi%3A%2F%2Fauth%2Fcallback&state=demo-state&code_challenge=demo-challenge&code_challenge_method=S256`

### User/Reviewer Quick Checks

Set base URL:

```bash
BASE="https://sf11p-oauth-production.up.railway.app"
```

1. Health endpoint:

```bash
curl -i "$BASE/healthz"
```

Expected:

- HTTP 200
- Body includes `ok`

2. Send login code:

```bash
curl -i -X POST "$BASE/auth/send-login-code" \
  -H "Content-Type: application/json" \
  --data '{"email":"ta-demo@example.com","code_type":"SHORT_LIVED"}'
```

Expected:

- HTTP 200
- JSON includes `message` and `expires_in`

3. Token introspection:

```bash
curl -i -X POST "$BASE/oauth/introspect" \
  -H "Content-Type: application/json" \
  --data '{"token":"missing-token-demo"}'
```

Expected:

- HTTP 200
- JSON includes `active:false`

4. Token revocation:

```bash
curl -i -X POST "$BASE/oauth/revoke" \
  -H "Content-Type: application/json" \
  --data '{"token":"missing-token-demo"}'
```

Expected:

- HTTP 200
- JSON includes `status:"ok"`

### Developer Dashboard Usage Path (3P OAuth)

Dashboard code is in `Savi/sf1/developer-dashboard/` and includes a multi-step app registration flow at route `/apps/new`.

Important note:

- Partner-managed dashboard hosts may require partner VPN/network access.
- If inaccessible, use local run instructions in the developer section below.

### Known Runtime Limitations

- Some auth flows can fail if partner-managed deployment secrets are incomplete (Google OAuth setup, email provider settings, callback configuration).
- These are deployment configuration limitations, not necessarily local code defects.

### Demo Login Fallback (for review demos)

Why this exists:

- Our OAuth flow depends on external provider configuration (Google OAuth credentials/redirects and email delivery setup) managed by partner deployment.
- During outages or incomplete deployment config, real Google/OTP login can fail even when server-side OAuth logic is implemented.
- To keep demos/test reviews unblocked, we added a developer-dashboard demo-login path in partner repo branch `mock-login`.

Implementation reference:

- `https://github.com/cheapreats/ce/tree/mock-login`

How to run locally (developer-dashboard demo mode):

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

Login URL to open in browser:

```text
http://127.0.0.1:5173/login
```

On that page, click **Continue with Demo Account** to bypass provider dependency during demo.

If `mock-rpc-server.cjs` is not running, dashboard "Backend ping status" will show unavailable/404.

## Developing the Application and Technical Documentation

### Directory Map for New Contributors

Top-level handoff-relevant paths:

- `README.md` - project summary and D5 pointer
- `deliverables/D5/D5_README.md` - this document
- `Savi/` - synchronized code snapshot from partner ecosystem

Core implementation areas:

- `Savi/sf1/1p-oauth/` - 1P OAuth handlers/routes/services
- `Savi/sf1/oauth/` - OAuth package and shared flow logic
- `Savi/sf1/api/` - Go JSON-RPC backend used by dashboard workflows
- `Savi/sf1/developer-dashboard/` - React frontend for OAuth developer dashboard

Reference documentation:

- `Savi/README.md`
- `Savi/sf1/README.md`
- `Savi/sf1/GOLANG_DEV_GUIDE.md`
- `Savi/docs/developer_onboarding/`
- `Savi/docs/config_values_and_secrets.md`

### Prerequisites

- Node.js 20+
- npm 10+
- Bazelisk/Bazel
- Go toolchain compatible with `Savi/sf1/go.mod`
- MongoDB connection for backend components that require it

Hardware/OS guidance (see `Savi/docs/developer_onboarding/000_os_and_hardware_requirements.md`):

- 16 GB RAM minimum, 32 GB recommended
- 100 GB SSD minimum
- Linux/macOS or Windows 11 + WSL2

### Local Setup

Note: `Savi/` in this course repo is a synchronized snapshot for grading context.  
For reliable local run/build/test commands, use your local clone of partner repo `ce`.

Install workspace dependencies:

```bash
# from your local CE clone
cd <path-to-ce>
# example: cd ~/Documents/GitHub/ce
npm ci
```

Build/test Go services with Bazel:

```bash
cd <path-to-ce>/sf1
BAZEL_OUT="/tmp/bazel-${USER}-no-space"
mkdir -p "$BAZEL_OUT"
bazel --output_user_root="$BAZEL_OUT" build //...
bazel --output_user_root="$BAZEL_OUT" test //...
```

Run core API server example:

```bash
cd <path-to-ce>/sf1
BAZEL_OUT="/tmp/bazel-${USER}-no-space"
mkdir -p "$BAZEL_OUT"
bazel --output_user_root="$BAZEL_OUT" run //api/cmd/server:server
```

Run backend example for dashboard RPC handlers:

```bash
cd <path-to-ce>/sf1
BAZEL_OUT="/tmp/bazel-${USER}-no-space"
mkdir -p "$BAZEL_OUT"
bazel --output_user_root="$BAZEL_OUT" run //api/cmd/server:server
```

Run Developer Dashboard frontend:

```bash
cd <path-to-ce>/sf1/developer-dashboard
npm ci
```

macOS/Linux start:

```bash
npm run dev
```

Windows PowerShell start:

```powershell
$env:PORT=3000; npm run dev -- --host 0.0.0.0 --port 3000
```

### OAuth-Focused Test Commands

```bash
cd <path-to-ce>/sf1
BAZEL_OUT="/tmp/bazel-${USER}-no-space"
mkdir -p "$BAZEL_OUT"
bazel --output_user_root="$BAZEL_OUT" test //oauth:oauth_test
bazel --output_user_root="$BAZEL_OUT" test //1p-oauth/handlers/introspect_token:introspect_token_test
bazel --output_user_root="$BAZEL_OUT" test //1p-oauth/handlers/revoke_token:revoke_token_test
bazel --output_user_root="$BAZEL_OUT" test //1p-oauth/handlers/send_login_code:send_login_code_test
```

### Configuration and Secrets Process

For new env vars/secrets and safe rollout procedure, follow:

- `Savi/docs/config_values_and_secrets.md`

This includes:

- adding config to deployment first
- defining schema in service config
- then consuming config in code

### CI and Automation

Representative workflow files:

- `Savi/.github/workflows/ci_main.yaml`
- `Savi/.github/workflows/ci_pr.yaml`
- `Savi/.github/workflows/sf1-ci.yml`
- `Savi/.github/workflows/e2e_smoke-tests_staging.yaml`
- `Savi/.github/workflows/sba_mobile_jest.yaml`

## Architecture, Design, and Tech Stack

For full monorepo architecture map, see:

- `Savi/SERVICE_GRAPH.md`

### System Architecture (OAuth scope)

```mermaid
flowchart LR
    U[User / Reviewer] --> D[Developer Dashboard Frontend]
    U --> O[OAuth Endpoints]
    D --> O
    O --> M[(MongoDB)]
    O --> S[Other Savi Services]
    C[GitHub Actions CI] --> O
```

### Registration UX Design Flow (Implemented)

```mermaid
flowchart TD
    A[Step 1 Basic Info] --> B[Step 2 Redirect URIs]
    B --> C[Step 3 Scopes]
    C --> E[Step 4 Review]
    E --> F[Submit]
    F -->|Success| G[Show client_id and client_secret status]
    F -->|Error| H[Inline error + retry]
```

### Tech Stack Summary

- Backend: Go (`sf1/*`) with Bazel build/test
- Frontend dashboard: React + TypeScript + Tailwind (`sf1/developer-dashboard`)
- API style: JSON-RPC handlers in `sf1/api/rpc/handlers/*`
- Data: MongoDB for OAuth/session/token-related persistence
- CI/CD: GitHub Actions workflows in `Savi/.github/workflows/`
- Deployment used in review: Railway (OAuth deployment URL listed above)

### File Structure

```
sf1/
├── api/
│   ├── rpc/handlers/
│   │   ├── register_oauth_application/       # NEW: Register 3P app
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── get_oauth_applications/          # NEW: List developer's apps
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── get_oauth_application/           # NEW: Get app details
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── update_oauth_application/        # NEW: Update app
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── delete_oauth_application/        # NEW: Delete app
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── rotate_oauth_client_secret/      # NEW: Rotate secret
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── get_user_oauth_apps/             # NEW: User's authorized apps
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── revoke_user_oauth_access/        # NEW: Revoke app access
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   └── ...
│   │
│   ├── models/
│   │   ├── user.go                          # SHARED with 1p-oauth
│   │   ├── user_credentials.go              # SHARED with 1p-oauth
│   │   ├── oauth_client.go                  # NEW: 3P OAuth client entity
│   │   ├── oauth_token.go                   # NEW: 3P token entities
│   │   ├── authorization_code.go            # EXTENDED: Support 3P clients
│   │   └── user_consent.go                  # NEW: User consent entity
│   │
│   ├── oauth/                               # NEW: OAuth service package
│   │   ├── service.go                       # OAuth business logic
│   │   ├── client_manager.go                # Client management
│   │   ├── token_manager.go                 # Token management
│   │   ├── consent_manager.go               # Consent tracking
│   │   └── BUILD.bazel
│   │
│   ├── scope/                               # NEW: Scope registry
│   │   ├── registry.go                      # Scope definitions
│   │   ├── validator.go                     # Scope validation
│   │   └── BUILD.bazel
│   │
│   └── httpmw/                              # SHARED: Middleware
│       ├── auth.go                          # Token validation
│       └── ...
│
├── 1p-oauth/
│   ├── handlers/
│   │   ├── oauth_authorize/                 # EXTENDED: Support 3P clients
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── oauth_token/                     # EXTENDED: Support 3P clients
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── introspect_token/                # EXTENDED: Support 3P tokens
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   ├── revoke_token/                    # EXTENDED: Support 3P tokens
│   │   │   ├── handler.go
│   │   │   ├── types.go
│   │   │   └── BUILD.bazel
│   │   └── consent/                         # NEW: Consent screen
│   │       ├── handler.go
│   │       ├── types.go
│   │       └── BUILD.bazel
│   │
│   └── templates.go                         # EXTENDED: 3P consent template
│
└── cfgdata/
    └── oauth.go                              # EXTENDED: Add 3P config
```


## Handoff and Ownership Notes

This repository is a course handoff and grading artifact. Active partner operations may continue in `cheapreats/ce`.

Before continuing development, confirm with partner team:

1. source-of-truth repository for new feature branches
2. current deployment targets and ownership
3. secret-management ownership and rotation process
4. access to required private/internal hosts and dashboards

## Video Link and Permission

- Video Link: `https://drive.google.com/file/d/1nom2Sbpxm9SOfKtsc2o2ff5B-U12SGN8/view?usp=sharing`
- Permission: `Teaching team only`
