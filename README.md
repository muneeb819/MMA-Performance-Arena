# MMA Performance Arena

Standalone performance wallboard from MMA Digital Labs. This repository is separate from MMA Voice Agent Console.

## Implemented
- Broadcast-style dashboard, live ticker, KPI cards, leaderboard, top activity, team/campaign/agent drill-downs.
- First-run Admin creation; Admin read/write and Viewer read-only roles enforced by the backend.
- Secure scrypt password hashing, HttpOnly session cookies, hashed session tokens, login throttling and admin-only endpoints.
- Admin user management, global/team/campaign/agent sales targets, sale-disposition code mapping and audit log.
- Demo mode, Socket.IO live updates, SQLite settings storage and Docker support.
- VICIdial Non-Agent API integration using logged_in_agents, campaigns_list and call_status_stats; detailed call_dispo_report diagnostics.
- MMA Voice Agent Console adapter using its inspected /api/board and /api/calls routes with Basic authentication.

## First run
1. Install Node.js 20+.
2. Run npm install.
3. Copy .env.example to .env.
4. Generate an encryption key: node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))".
5. Put the 64-character hex value in CREDENTIAL_ENCRYPTION_KEY.
6. Run npm run dev and open http://localhost:5173.
7. Create your Admin account on the first-run screen. Use a unique password of at least 12 characters.
8. From Admin settings, create read-only Viewer accounts.

For production, build with npm run build and start with npm start. The Express server serves the built frontend from dist. Docker files are included.

## Roles
- Admin: full read/write access, create/deactivate Viewer users, change connections, targets and sale-code mapping, view integration diagnostics and audit events.
- Viewer: read-only dashboard and drill-down access. All writes are rejected by server-side authorization.

The first account created during setup is the single Admin. The application does not provide an in-app Admin promotion path.

## VICIdial boundary
The integration uses only /vicidial/non_agent_api.php. No VICIdial MySQL connection and no Agent API. Use an API-enabled VICIdial user with the required Non-Agent API reporting permissions.

Sale totals are calculated only from the status breakdown returned by call_status_stats and only for sale disposition codes explicitly configured by the Admin. No default codes are assumed. Campaign sales can be attributed from the report; agent-level sales are not inferred. DNC, transfer and talk-time totals show N/A where the current verified report mapping does not supply them. Verify real responses on the target VICIdial release before using values for payroll, compliance or customer billing.

## MMA Voice Agent Console boundary
The adapter calls the inspected /api/board and /api/calls endpoints using HTTP Basic authentication with the Console CONSOLE_PASSWORD. The Basic Auth username can be any value. The Console endpoints currently expose a limited recent-call sample, not a complete date-filtered daily sales report. Arena therefore reports sample-based call activity and does not invent sales or DNC results. See docs/INTEGRATION-CONTRACTS.md.

## Security / production
See docs/SECURITY-AND-ROLES.md. This implementation is a security-conscious application baseline, not a penetration-tested certification. Before public exposure, use TLS, private network restrictions, exact APP_ORIGIN, backups, monitoring and an external security review. Multi-instance deployments need shared session storage and centralized login rate limiting. MFA/SSO and password recovery are future hardening items.

## Commands
- npm run dev — frontend and backend
- npm run build — typecheck and production frontend build
- npm run test — unit tests
- npm run typecheck — TypeScript check
- npm start — production Express server
