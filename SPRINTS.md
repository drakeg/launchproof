# Rapid sprints

Each sprint is a small independently reviewable increment, not a fixed two-week period. Build, deploy, test, fix, redeploy, continue. No customer validation gate for approved development.

| Sprint | State | Acceptance criteria |
|---|---|---|
| 0A | In progress | Public repo, license, standards, funding, CI, backlog and project brief reviewed |
| 0B | Ready | Django foundation, PostgreSQL Compose and persistent storage; secure one-time owner setup, auth/logout, revocable sessions, roles, branded admin GUI, audited DB settings; tests for permissions, restart and concurrent bootstrap |
| 1 | Ready after 0B | Creator dashboard, tenant-scoped campaign CRUD, validation, publish/unpublish and preview; cross-tenant denial tests |
| 2 | Planned | Responsive public campaign pages, verified free reservations, unique reservations, deadline and goal progress; mobile workflow tested |
| 3 | Planned | Stripe Connect sandbox onboarding and checkout, signed idempotent webhooks, transaction reconciliation; no live charges |
| 4 | Planned | Atomic deadline processing, refund and fee reconciliation, insufficient balance exceptions, retries and race tests |
| 5 | Planned | Buyer notifications, campaign analytics, exports and delivery updates |
| 6 | Planned | Customer branding, creator teams, fulfillment, accessibility and backup/restore |
| 7 | Planned | Independent deployment evidence, security review, demo and pilot readiness; live payments separately authorized |

Update status and test evidence in each PR. Keep Morgan informed of completed work; do not wait for external coordination when independent work is ready.
