# Setup and operations

## Local development
Use Node.js 20.19+ and npm. Run npm install, copy .env.example to .env, generate a 32-byte hex key with:

`node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`

Set the result as CREDENTIAL_ENCRYPTION_KEY, then run npm run dev and open http://localhost:5173. Demo mode is the default.

On first run, create the Admin account in the browser. The first account is the sole Admin. Admins can create read-only Viewer accounts from Admin settings.

## Production
1. Set NODE_ENV=production.
2. Set CREDENTIAL_ENCRYPTION_KEY to a unique 64-character hex value. Back it up securely; losing it makes stored external API credentials undecryptable.
3. Set APP_ORIGIN to the exact Arena origin.
4. Set REPORT_TIMEZONE to the timezone used by VICIdial reports, for example America/New_York.
5. Put the service behind HTTPS and restrict access to a private network or VPN.
6. Run npm run build and npm start, or use Docker Compose with a populated .env file.
7. Persist /app/data (or DATABASE_PATH) and back up SQLite data securely.

The Express backend serves the built frontend and Socket.IO from the same origin. The app does not deploy itself.

## VICIdial connection
In Admin settings, enter the VICIdial server URL and authorized Non-Agent API username/password, then choose Test & connect. Arena uses /vicidial/non_agent_api.php automatically and manages the refresh interval. The connection test checks API version, campaign discovery, live-agent access and daily campaign-report access before saving. Stored passwords are encrypted with AES-256-GCM. Do not use VICIdial database credentials, a MySQL connection, or Agent API.

The adapter uses version, logged_in_agents, campaigns_list, call_status_stats and call_dispo_report. The Non-Agent API user must have appropriate function permissions; report functions have different privilege requirements. A successful version check does not certify report access.

Admin must explicitly classify VICIdial disposition codes as sale, DNC, transfer or other. Sales/DNC/transfers are calculated only from mapped codes in the documented status breakdown. Agent-level sales are not inferred from campaign totals. Talk time is not reported unless a verified source is added. Missing metrics are N/A, not zero.

## MMA Voice Agent Console
Configure the Console base URL, any Basic Auth username and the Console CONSOLE_PASSWORD in Admin settings. Arena uses the inspected Console /api/board and /api/calls routes; the backend stores the password encrypted and sends Basic Auth server-to-server.

The inspected endpoints return a bounded recent-call sample (up to 40 calls), not a complete date-filtered daily report. Sales and DNC are therefore unavailable and are not inferred. See INTEGRATION-CONTRACTS.md.

## Roles and security
- Admin: read/write control, user management, data connections, targets, disposition mapping, diagnostics and audit.
- Viewer: read-only dashboard and drill-down pages.
- Only the first account is Admin; Admins can create Viewer accounts, not additional Admins.
- Backend routes enforce role checks. Socket.IO requires an authenticated session.
- Passwords use scrypt hashing; session cookies are HttpOnly and SameSite=Strict, Secure in production.

Read SECURITY-AND-ROLES.md for the full security model and remaining hardening requirements. This is not a formal penetration-tested certification. MFA/SSO, account recovery, shared multi-instance sessions and centralized rate limiting remain future work.

## Metric integrity
Non-Agent API responses are snapshots, not guaranteed event streams. Do not treat aggregate disposition counts as unique sale events or a call-by-call audit ledger. Reconcile commission and compliance data against the authoritative source before operational use.
