# MMA Performance Arena

Standalone contact-center performance wallboard from MMA Digital Labs. This repository is separate from MMA Voice Agent Console.

## Features in this initial implementation
- Broadcast-inspired dark stadium UI with live ticker, KPI scorecards, leaderboard, top performer, agent status summary, team standings and campaign scoreboard.
- Demo data mode, responsive styling and reduced-motion support.
- Node/Express backend, SQLite configuration storage, Socket.IO updates and a server-side VICIdial Non-Agent API adapter scaffold.
- Configurable connection URL, API path, Non-Agent API username/password and polling interval.
- AES-256-GCM encryption for stored VICIdial API credentials.

## Quick start
1. Install Node.js 20+.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Generate a key: `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`.
5. Set that value as `CREDENTIAL_ENCRYPTION_KEY` in `.env`.
6. Run `npm run dev` and open http://localhost:5173.

Demo mode works without a PBX connection.

## VICIdial boundary
The app uses only `/vicidial/non_agent_api.php`. It does not connect to VICIdial MySQL and does not use Agent API. The initial adapter attempts several Non-Agent API reporting functions, but exact availability, parameters, permissions and response shapes must be verified against the target VICIdial installation. The adapter is a scaffold, not a certified production parser. Non-Agent API results are snapshots, not a call-by-call event stream. Do not use unverified disposition totals for commissions or compliance decisions.

The MMA Voice Agent Console adapter is intentionally pending until its actual API contract is provided; no undocumented endpoint is invented.

## Security status
This initial internal starter does not yet include user login/RBAC. Do not expose it publicly until authentication, authorization, rate limiting, CSRF/session controls, TLS and a security review are completed. Full deployment and scope boundaries are in [docs/SETUP.md](docs/SETUP.md).

## Commands
- `npm run dev` — frontend and backend
- `npm run build` — production frontend build and TypeScript check
- `npm test` — unit tests
- `npm run typecheck` — TypeScript check
