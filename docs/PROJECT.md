# LaunchProof project brief

Sell it before you build it. Creator-owned product validation and conditional preorder campaigns, not a crowdfunding marketplace. Target independent creators, coaches, course publishers and SMBs. Aim for a five-minute campaign setup after onboarding.

## Architecture
Django monolith first; server-rendered accessible pages, PostgreSQL for concurrent deployments, evaluate SQLite for single-instance use. Docker Compose, persistent storage, configurable ports, operator-owned infrastructure. Astro deferred pending measured need. No mandatory paid service. Database-backed users, roles and configurable branding; secrets limited to infrastructure bootstrap or encrypted storage.

## Scope
Creators set product, description, price, target, deadline and estimated delivery date, preview/publish/share, track verified reservations and paid orders, notify buyers, export and track fulfillment. Free validation first; paid campaigns use Stripe Connect sandbox, signed webhooks and verified reconciliation. No escrow claims, indefinite card holds or live charges. Protect against duplicates, deadline races, cross-tenant access and insufficient refund funds. Document disputes and fee responsibility.

## Commercialization
Open-source self-hosted core, AGPL-3.0. Hypotheses: hosted 3% successful sales; $19/month plus 1%; $49/month flat; managed launch $199 plus 2%; agency $99/month. Processing fees separate. Competitors include crowdfunding marketplaces, storefronts and payment links. Validate demand with a clearly fictional RV guide demo and voluntary pilots. No fabricated sales or customer feedback.

## Handoff
Repository: https://github.com/drakeg/launchproof
Morgan: coordinate sprint assignments; independent Chat development continues. No scheduled ChatGPT tasks. No paid resources without authorization. Current status: foundation only, no running app yet.
