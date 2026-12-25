# Abneos Production Readiness Standard

## Purpose
Mandatory production-readiness baseline for Abneos-owned websites and web applications. Adapted for our GitHub/Codex workflow from the production-audit material supplied to Abneos.

This is a baseline audit, not a penetration test, infrastructure audit, business-logic certification or legal compliance certification.

## Portfolio-wide task and test evidence — mandatory before starting work

Applies to every Abneos-owned brand, client project, shared product and integration (including non-website work), across chats, agents, repositories and implementations. The purpose is to prevent duplicate engineering, repeated setup, unnecessary charges and loss of operational knowledge.

**Before starting:** identify the brand, exact capability and intended environment. Read the existing private Brand Wiki / Digital Home record and the canonical repository's implementation, releases and test evidence; verify the active deployment and relevant configuration when needed. Search shared components and prior provider registrations first. A missing binding or a missing link in one client interface is not evidence that the shared integration does not exist. Do not create a replacement application, OAuth registration, database, webhook, workflow or test suite merely because the current agent cannot see it.

**After work:** update the existing authoritative evidence record before declaring completion. The private Brand Wiki should link to that record (not duplicate it); reuse the shared product's evidence record across brands and add only tenant-specific evidence to each brand. The portfolio owner entry remains home.abneos.com. Public wikis must never disclose private operational details, credentials or customer/account data. Do not create a new tracking system where GitHub, the existing Wiki and Digital Home suffice.

For each task/capability, retain:
- stable task/capability ID, brand/shared component, concise intended outcome and current status;
- implementation/repository path, commit, environment, exact deployment/version and verified URL where applicable;
- test date, command or test evidence link, result (including failures/deferred checks), what was actually exercised and its limits;
- evidence classification: planned, implemented but unverified, fixture/simulation, actual provider sandbox, actual isolated test organisation, staged/preview, or live verified. Record PASS/FAIL/DEFERRED/N/A separately for each check; passing sample tests is not live acceptance;
- approval/ownership/tenant, dependencies and configuration requirements by name only, no secrets, tokens or real customer data;
- precisely what remains, who owns it, and any rollback/reference.

Mark older instructions as historical/superseded; put the current reconciled status and latest evidence first. Keep historical evidence rather than wiping it. Do not rerun passed unchanged tests solely because a new agent/chat is involved; however, recheck material changes, stale/deployment-sensitive evidence, mandatory scheduled audits and the exact pre-live/post-live release gates. Prior shared tests prove only the tested code/configuration: new client authorisation, tenant isolation, callback, currency, permissions and live journey verification remain distinct until observed.

Every handover/completion report must link the canonical evidence, distinguish new work from reused work and identify genuine blockers. If evidence is absent, conflicting or inaccessible, mark it DEFERRED and reconcile it rather than assume completion or rebuild. This is a standing workflow requirement, not authority to publish, spend, change permissions or activate live providers.


## ByzHubz client Brand Wiki — mandatory BB3.0 release gate

All future ByzHubz client implementations must satisfy the [BB3.0 Living Brand Wiki Standard](ABNEOS_BB3_LIVING_BRAND_WIKI_STANDARD.md). The client must never have a separate manual Wiki maintenance task. Use approved content, normal business decisions and existing source/version records; no Buzz or Simon dependency. Apply the standard in the existing client workstream and retain both private preview and post-live evidence.

## Client-facing integration readiness — mandatory release gate

For every brand, client and provider, do not equate a working reusable integration, passed fixture, sandbox payment, provider registration, present credential binding, or verified test organisation with a real client's production connection. For each client-facing Connect, Authorise, Enable or Pay action record the exact provider application, environment/data centre, tenant/business entity, permission scopes, callback/redirect URI, credentials' binding names, active release and evidence revision. Preserve prior shared tests; test only the changed or unverified boundaries.

Maintain distinct evidence states: **shared implementation verified**, **production registration/transport/configuration verified**, **client consent required**, **actual client identity verified**, **durable access/sync verified**, and **enabled customer-facing journey verified**. Record PASS/FAIL/DEFERRED/N/A individually. An identity-only consent that intentionally discards credentials is not a persistent connection. Explicitly state when the client's first consent is still the first test of their own account; never promise a tested live account journey before it has occurred.

Client interfaces must fail closed: show an actionable Connect button only after genuine, dated production pre-consent checks of the exact application, intended region, permission configuration, reachable callback and safe transport/response handling, using permitted central test identities/fixtures and existing registrations. A mere presence check for client ID/secret is insufficient. If no production-tier validation can be performed without the client's consent, clearly label the first authorisation as a controlled verification, not a completed integration, and provide a single supported action only with approval. After a failed client callback, hide or disable blind retries, record a bounded non-sensitive stage/outcome (no OAuth codes, tokens, provider response bodies, customer data or secrets), and require a new dated central readiness review before enabling another attempt. No impersonation, replay or repeated sign-ins. A new consent is requested only where technically essential after a specific validated correction. Preserve tenant and currency checks when fixing failures; never relax them just to show green status.

Before handing a task to a client, cold-read the actual mobile customer interface, verify links, permissions and the precise action. Distinguish a sent request from an actual successful callback and a completed client journey. As soon as the client responds, reconcile the existing checklist and evidence before asking anything further. Keep basic website release gates independent of optional provider activation. Never use a last-uploaded source endpoint as proof of the active release: reconcile deployment traffic/version metadata and exact source provenance, especially where temporary versions or probes have been uploaded. Remove temporary diagnostic schedules/paths after the bounded check.

## Invisible optional CRM backend — mandatory BB3.0 client release gate

Client Digital Homes, Connections Centre and BookBizzy must remain the sole routine client interface. HighLevel/GHL or any equivalent service may be an optional, replaceable server-side adapter, never a client login, dashboard, white-labelled dashboard, required marketplace screen or mandatory embedded management interface. Providers may present their own legitimate consent/authentication screens when needed; do not proxy credentials, impersonate a client, bypass provider restrictions or conceal legally/contractually required processor disclosures.

- Prefer supported direct integrations. Reuse the existing provider-independent integration layer and authoritative business, consent, booking, payment and accounting records. Do not duplicate databases or registrations merely to provide an alternate route.
- Classify each proposed backend route: (1) native customer experience, (2) provider-hosted consent only, or (3) backend interface required (reject). Unknown, unverified, unsupported and unapproved routes fail closed. Require a tested server-owned adapter, scoped permissions, explicitly approved release evidence and both UI and server enforcement; never infer readiness from a white-labelled domain, documentation, installed app, prior tenant, or fixture. Existing direct provider origin allowlists remain enforced server and client side. Error, retry, reauthorisation and disconnect must be reachable within the owned interface without backend login; allow safe withdrawal even when a route is suspended.
- Isolate independent client legal entities with separately authorised provider accounts and location-scoped credentials; server resolves tenant/entity/location, never trusts browser IDs, tags or a shared agency token for tenant isolation. Verify negative cross-tenant requests, credential storage, webhook signature/replay, explicit consent and lifecycle, provider identity/currency, and no cross-client leakage. An agency-only central CRM is not a client connection broker.
- Payments go directly to the client's approved merchant account; no Abneos/platform settlement or invoice creation on their behalf unless separately authorised and supported. Read-only accounting must not silently become invoice/contact/tax/currency writes. Keep WhatsApp number ownership, approved consent/templates, and per-location and per-message charges within approved entitlements.
- No chargeable app installations, subscriptions, message sends, production client/provider changes, or agency transfers without approval. Before release, measure incremental costs, document equivalent direct/fallback behaviour, and verify the receiving agency's transfer eligibility, API access, location/number ownership, token reauthorisation, webhooks, data export/restore and rollback. Do not assume a lifetime sub-account can accept an existing location or retain every connection. Preserve owned records and a kill switch so optional backend loss does not stop the core business.
- Verify the exact client-facing mobile journey and account-specific provider consent, including failure and revocation. Document fixture vs actual sandbox vs preview/live and retain both QA gates. Reject an integration if the client must use the backend interface for setup or normal operations. No live activation from this standard alone.

## Provider credential lifecycle and incident response — mandatory BB3.0 gate

Apply this gate to HighLevel and every optional provider adapter, including preview, production and shared-platform credentials. Reuse the existing private connections inventory and release evidence; never record credential values, masked fragments, authentication responses or customer data in public repositories, wikis, logs or reports.

- Register every credential by provider, environment, authorised tenant/location, purpose, minimum required scopes, secret-binding names, consuming deployment/automation, owner, last verified use and rotation/revocation state. Never assume an absent last-used timestamp proves a credential is unused. Agency-wide credentials are prohibited for independent client data access.
- On a provider security notification, verify the notice through the authenticated provider dashboard or official support, classify affected credentials, review available activity and reconcile all deployed bindings and third-party consumers. Preserve evidence privately; absence of logged events is not proof of no compromise.
- For an uncompromised credential use the provider-supported overlap window only after mapping all consumers and establishing a secure replacement path. Rotate one credential at a time, update existing secret bindings without exposing values, verify the active release and authorised tenant using non-mutating or isolated tests, then retire the old credential promptly. Retest after retirement. Do not start an expiring overlap window without an accountable cutover owner and verified update route.
- If unauthorised access is suspected, prioritise containment and immediate revocation via the incident owner, capture non-sensitive evidence, and restore with newly scoped credentials. Obtain required approval for disruptive changes; never widen permissions, send test messages to real recipients, or use live payments merely to verify a credential.
- Review scopes against the exact consuming API operations; remove excess privileges after verification and approval where continuity could be affected. Separate preview and production, enforce server-owned tenant mapping, validate negative cross-tenant access, and preserve unrelated connections (including messaging) without changing their credentials blindly.
- Review provider rotation requirements and rotate at least every 90 days where supported, or earlier if provider guidance requires. Keep an auditable private record of completion, old-token retirement, tests, blockers and next review date. No raw credentials in reports, source, prompts, diagnostic output or public records.

## Public brand assets and social metadata — mandatory BB3.0 release gate

Extend SEO-01 and the existing Brand Identity and Website Excellence standards. This is an acceptance requirement, not permission to publish or introduce a new service.

- Verify initial HTML for each shareable route: canonical URL, unique title and description, Open Graph and X metadata (matching image URL/alt, actual dimensions and MIME). Prefer 1200 × 630 PNG/JPEG for platform compatibility; use existing approved, relevant artwork and record any deliberate fallback. Never invent new marks or treat pending brand-registry assets as approved.
- Verify favicon SVG/ICO, a square raster variant at least 48 px, Apple touch icon, and, where app installation is offered, manifest plus 192/512 px icons (actual dimensions; correct MIME); no claims of installability/offline use without testing.
- On approved live marketing origins, fetch exact repository-owned intended-public icon/social-image URLs by GET and HEAD without authentication, including crawler user-agent checks. Require 200, correct MIME, actual file signature/dimensions and absence of unintended noindex directives. An HTML link or successful browser rendering alone is not evidence of crawler eligibility. Never remove robots restrictions for all images, tenant uploads, private hosts, auth/admin routes, API responses or errors; use exact asset allowlists and the existing publishing/hostname gate.
- Protected preview remains authenticated and non-indexable. Test the production-host header branch using isolated fixtures; test actual private preview protection, then recheck actual public URLs after explicit production approval. Verify intended release, social platform previews where available, and report cache/recrawl limitations separately. Do not claim the favicon is displayed by Google merely because its HTTP response passes.
- Record exact release, asset checksum/provenance, test evidence, rollback, approval and both QA gates in the existing brand evidence record. No duplicate infrastructure or added expenditure.

## Required triggers
Run the audit:
- before first production launch;
- after a major architecture, authentication, payments, forms, tracking or data-flow change;
- quarterly for live properties;
- whenever production readiness, security hardening or unexplained reliability/performance issues are in scope.

For ordinary PRs, run targeted checks for affected categories. Do not regenerate a full workbook for every copy-only change.

## Intake
Before a full audit confirm, from repository/deployment evidence where possible and ask only for unresolved facts:
- live URL;
- actual production hosting platform;
- repository visibility;
- backend/services and third-party processors;
- framework/stack;
- protected/admin/private areas and data APIs;
- analytics/ad pixels and expected jurisdictions;
- inbound webhooks;
- personal-data collection.

Do not guess facts that materially change severity.

## 32-check baseline

### Security
- S-01 Secrets in code — Critical
- S-02 Public environment variables — High
- S-03 Vulnerable dependencies — High
- S-04 Security headers — High
- S-05 CORS — Medium
- S-06 Rate limiting — High
- S-07 Bot protection — Medium
- S-08 HTTPS/TLS — High
- S-09 Access control/authorisation — Critical
- S-10 Injection/unsafe input — High
- S-11 Webhook signature verification — High

### Performance
- P-01 Core Web Vitals — High
- P-02 Image optimisation — High
- P-03 Bundle size — Medium
- P-04 Caching/CDN — High
- P-05 Font loading — Low
- P-06 Third-party scripts — Medium

### Reliability
- R-01 Error monitoring — High
- R-02 Uptime monitoring — Medium
- R-03 Error boundaries/failure UX — Medium
- R-04 Backups and restore evidence — High
- R-05 Runtime resilience/configuration — High

### SEO
- SEO-01 Metadata/social cards — Medium
- SEO-02 Structured data — Low
- SEO-03 Sitemap/robots/indexability — Low

### Accessibility
- A-01 Semantic HTML/ARIA/keyboard accessibility — Medium
- A-02 Alt text/contrast — Medium

### Operations
- O-01 Staging/preview environment — Medium
- O-02 Version-control/deployment hygiene — Low

### Compliance
- C-01 Cookie consent/tracking behaviour — High
- C-02 Privacy policy and actual data-processing disclosure — High
- C-03 Content/asset licensing provenance — Medium

## Audit evidence
Every check must be PASS, FAIL, DEFERRED or N/A and retain concrete evidence where available: file/path/line, configuration, live header, measurement, workflow result or reason it could not be checked.

A PASS means the specific baseline issue was not found by this audit. It is not a warranty of security, availability, performance or legal compliance.

## Scoring for full periodic/launch audits
Start at 100:
- Critical FAIL: -15
- High FAIL: -5
- Medium FAIL: -2
- Low FAIL: -1
- DEFERRED/N/A: no deduction.

Category grades: A >=90% passing, B 75–89%, C 60–74%, D 40–59%, F <40%, excluding DEFERRED/N/A.

The score is descriptive only. Critical findings always take priority over the headline score.

## Fix order and execution
Critical → High → Medium → Low.

Use **audit → fix safe/material deficiencies → verify → re-audit**.

Do not create a report-only task when fixes can reasonably be implemented in the current work. Never automatically make destructive production changes, rotate credentials, alter legal text as final legal advice, or change production data without required approval.

## Verification
Every FAIL requires a concrete verification method. A fix is not complete merely because code changed.

## Boundaries
This baseline does not replace:
- penetration testing;
- business-logic/security-design review;
- DNS/server/DDoS/platform infrastructure assessment;
- third-party processor assurance;
- professional legal/compliance review;
- specialist review for sensitive data, children's data, health data, government IDs, payments or personal data at scale.

## Integration with Copy & Conversion
Customer-facing work must also satisfy the canonical Abneos Copy & Conversion Standard. Production readiness and conversion quality are separate gates; neither substitutes for the other.


## Abneos extensions beyond the 32-check baseline

### Infrastructure & Deployment (I)
- I-01 DNS/domain — canonical domain, redirects and relevant DNS are intentional.
- I-02 Cloud/edge configuration — production and preview bindings/routes/settings are separated and least-privilege where possible.
- I-03 Environment separation — test/staging/production secrets, databases, payment modes and integrations cannot be accidentally crossed.
- I-04 Database security — RLS, grants, security-definer functions and storage policies preserve public/private boundaries.
- I-05 Privileged-key containment — service-role/administrative credentials execute server-side only and are appropriately scoped.
- I-06 Deployment provenance — the deployed version can be tied to the intended repository commit/SHA.
- I-07 Preview safety — staging/previews are non-indexable and access-controlled where private/admin functionality exists.
- I-08 Edge resilience — rate limiting, WAF/DDoS and cache behaviour are reviewed where the platform supports them.

### Business Logic & Journeys (J)
Derive these checks from actual product rules. Never mark them PASS from generic static inspection alone.
- J-01 Identity/ownership — a user cannot act as another user or business.
- J-02 Object access — changing IDs/slugs/parameters cannot expose another party's private object.
- J-03 State transitions — approval, claim, booking, redemption, order and workflow steps cannot be skipped or replayed incorrectly.
- J-04 Payments/entitlements — provider success is verified server-side; amount/currency/entitlement are server-controlled; retries/replays are idempotent.
- J-05 Privileged actions — admin/owner/tutor/staff operations require the intended role.
- J-06 Communications — emails/messages go to the correct party once, with safe links and no unintended data disclosure.
- J-07 Failure/recovery — interrupted external calls do not leave contradictory state.
- J-08 Abuse/economic controls — coupons, credits, gift cards, quotas, trials and costly API/AI actions resist trivial replay/manipulation.

## Release decision
Use **BLOCKED / WARNING / PASS** as the primary release status. The numeric score is secondary and must never override severity.
- BLOCKED: unresolved Critical finding, or High finding creating material security, privacy, data-loss, payment, authorisation or production-availability risk.
- WARNING: non-blocking residual finding with a documented owner/next action.
- PASS: no blocking findings and required verification completed.

If a check cannot be performed, record **DEFERRED** with the exact reason and verification required. Never silently convert missing evidence into PASS.

## Production verification
For every material release:
1. Verify intended commit/deployment provenance.
2. Smoke-test representative public routes at mobile and desktop widths.
3. Verify critical forms/actions using production-safe test paths.
4. Verify authentication/authorisation boundaries where relevant.
5. Check console/runtime errors and critical network failures.
6. Verify canonical/indexability behaviour.
7. Re-run affected readiness checks.
8. Record residual WARNING/DEFERRED items and owner/next action.


## Standing infrastructure and CI cost policy

For infrastructure, CI/CD, runtime automation, scheduled processing and communications, also apply the [Abneos Infrastructure and CI Cost Standard](ABNEOS_INFRASTRUCTURE_CI_COST_STANDARD.md). Prefer the existing Cloudflare runtime and compatible cost-effective native builds; retain GitHub source control and essential checks. Verify costs and equivalent release safeguards before changing the deployment route.
