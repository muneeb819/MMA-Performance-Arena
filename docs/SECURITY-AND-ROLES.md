# Security model and roles

## Roles
- **Admin:** one bootstrap Admin account. Full read/write permissions, connection management, user creation/deactivation, target configuration, sale-code configuration and audit access.
- **Viewer:** read-only dashboard access, including team/campaign/agent drill-downs. No write endpoints.

The Admin account is created exactly once during first-run setup. A partial unique database index prevents a second Admin account. Admins can create Viewer accounts only; the UI and API do not expose a promotion path. Deactivated accounts lose existing sessions.

## Authentication
- First-run /api/auth/setup creates the Admin and is disabled once any account exists.
- Login uses password hashes derived with Node.js scrypt and per-password random salts.
- Sessions use cryptographically random bearer tokens; only SHA-256 token hashes are stored in SQLite.
- Session cookies are HttpOnly, SameSite=Strict, expire after 12 hours, and use Secure in production.
- Login attempts are throttled per process/IP (10 attempts per 15 minutes).
- Expired sessions are periodically removed.
- Socket.IO connections require a valid authenticated session.
- Admin-only routes enforce authorization in the backend, not just the UI.

## Production checklist before internet exposure
1. Terminate TLS at a trusted reverse proxy and set NODE_ENV=production.
2. Set a unique 32-byte hex CREDENTIAL_ENCRYPTION_KEY and keep it outside source control.
3. Restrict APP_ORIGIN to the exact Arena origin.
4. Restrict the service to VPN/private network where possible.
5. Configure persistent encrypted backups for the SQLite database and encryption key under separate access controls.
6. Add centralized rate limiting if running multiple server instances; current login throttle is in-memory per process.
7. Add monitoring, alerting, dependency scanning, backup-restore tests and an external security review.
8. Rotate credentials after any suspected exposure.

## Scope caveats
This implementation adds the requested Admin/Viewer authorization and session controls. It is not a formal penetration-tested security certification. Password reset, MFA/SSO, multi-instance shared sessions, and a full account recovery workflow remain future hardening items.
