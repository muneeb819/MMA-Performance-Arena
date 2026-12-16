# Setup and integration notes

## Local development
Use Node.js 20+ and npm. Run `npm install`, copy `.env.example` to `.env`, generate a 32-byte hex key with `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`, set it as `CREDENTIAL_ENCRYPTION_KEY`, then run `npm run dev`. Open http://localhost:5173. Demo mode is the default.

## VICIdial connection
Configure the base URL, Non-Agent API path `/vicidial/non_agent_api.php`, API user, password, and polling interval in the Settings dialog. The backend encrypts the stored password with AES-256-GCM. Do not use database credentials or the Agent API. Use a least-privilege Non-Agent API user.

The current adapter is an integration scaffold. It attempts the `version`, `logged_in_agents`, `campaigns_list`, and `call_dispo_report` functions. Function availability, permissions, required parameters, and output fields vary across VICIdial versions and installations. Verify each call against the installed Non-Agent API documentation and map the actual response before operational use. A successful version check does not certify report access. Missing report data is not equivalent to zero activity.

The Non-Agent API provides report/status snapshots rather than a guaranteed event stream. This application must not be used as a call-by-call audit ledger or to calculate commission until sales are reconciled against a verified source and disposition mapping.

## MMA Voice Agent Console
The connector selector is reserved for a future adapter. It deliberately returns a not-configured response because no Console API contract has been supplied. No API routes are invented.

## Security and production
This initial build is an internal wallboard starter and does not include user authentication or role-based access. Do not expose it publicly until authentication/SSO, authorization, rate limiting, secure cookie/session handling, CSRF controls appropriate to the deployment, TLS, monitoring, backups and a security review are added. Keep secrets in environment variables, not Git. Restrict the service to a trusted network/VPN. SQLite stores Arena settings and audit metadata only; it is not connected to VICIdial's database.

## Scope boundaries
The Overview wallboard, demo feed, configuration screen, encrypted credential storage, polling adapter scaffold and basic tests are included. Team/campaign/agent drill-down routes, user administration, event-grade sales reconciliation, celebration rules, configurable targets/dispositions, and the MMA Console API adapter are not implemented in this initial code drop. The top navigation currently acts as a visual tab selector; it does not yet switch to separate drill-down pages.
