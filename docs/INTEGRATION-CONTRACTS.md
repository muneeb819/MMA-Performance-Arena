# Data integration contracts

## VICIdial
The integration uses only /vicidial/non_agent_api.php; no VICIdial database connection and no Agent API are used.

The adapter uses the fixed Non-Agent API endpoint /vicidial/non_agent_api.php; users only provide the server URL and authorized API credentials. The connection test validates the API version, discovers campaigns, and separately reports live-agent and campaign-report permissions. A reachable server can be connected even if some optional report permissions need administrator attention. The adapter uses documented Non-Agent API functions:
- version for a connection check.
- logged_in_agents for current agent status.
- campaigns_list to discover campaign identifiers.
- call_status_stats for daily campaign/ingroup call totals and status breakdown.
- call_dispo_report as a detailed report diagnostic.

Sale, DNC and transfer counts are derived only from status codes explicitly configured by the Admin in the categorized disposition mapping, using the documented status breakdown from call_status_stats. No default codes are assumed. Agent-level sales are not fabricated from campaign-level reports. Talk-time remains N/A until a verified report source is mapped. The raw response sample is exposed only in diagnostic metadata for Admin troubleshooting; do not expose it to viewers or public clients.

Daily report dates use REPORT_TIMEZONE (set it to the VICIdial reporting timezone, e.g. America/New_York). The exact API user permissions, response headers, delimiter and campaign configuration vary by VICIdial version. Validate a real test response against the installed server before using numbers for payouts, compliance, or operational decisions. The parser intentionally keeps unknown/unmapped values out of sales totals.

## MMA Voice Agent Console
The adapter uses the actual inspected app routes:
- GET /api/board
- GET /api/calls

Authentication is HTTP Basic using the Console's CONSOLE_PASSWORD; the username may be any value per the Console's own auth implementation. The password is encrypted at rest in Arena.

Important limitation: the inspected /api/board route returns a bounded recent-call sample (24 calls) and the /api/calls route returns up to 40 recent calls. These are not a date-filtered complete performance report. Arena labels this as sampled data and does not infer sales or DNC counts. The Console's current calls schema does not provide a verified sales outcome field for this integration. A full daily performance integration requires a documented date-range aggregate/report endpoint in the Console.

## Metric integrity
A missing metric is not zero. Where the source does not provide a verified value, Arena displays N/A or a diagnostic warning rather than manufacturing a number.
