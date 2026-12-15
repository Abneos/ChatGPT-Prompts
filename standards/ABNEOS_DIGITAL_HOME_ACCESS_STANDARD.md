# Universal Abneos Digital Home and Brand Wiki Access Standard — 2026-12-15

- Brand apex routes: /digital-home and /wiki, including trailing-slash variants. Central owner entry: home.abneos.com. Use the existing destination and authentication; do not create a separate Worker, database or identity store.
- The portfolio registry is docs/brand-access-registry.json. Record stable brand IDs, primary domain, destination type, and verified access state. A missing destination must remain null, not silently link to another brand.
- Use fixed HTTPS GET/HEAD 302 redirects on proxied Cloudflare origins for reversible rollout. No forwarding of arbitrary query strings, credentials, or share tokens. Do not replace existing rules, DNS, public content, login flows or API routes. Keep old URLs usable.
- The existing Daily Ops registry is not an authorisation system. A brand ID is navigation only. Owner-wide access remains subject to existing server-side session and role checks; external destinations retain their own access and share controls. No cross-tenant identity, token exchange or permissions changes.
- Public Wiki links may point only to already approved public content; retain existing noindex and sharing policy. Private content remains protected; do not use noindex as authentication. Controlled share links remain separate from canonical entry URLs.
- Before release: inspect source and actual active Cloudflare version; check path collision, anonymous and authenticated destination, wrong-brand denial, mobile and desktop. After release repeat tests on exact URLs, confirm existing routes and rollback by exact rule ID or Worker version. Record observations, not inferred success.
- Register each future brand at creation. Do not mark a website or dashboard live solely because an SPA returns 200 or a login wall returns 302. Alias-verified means only redirect plus destination response verified. Authenticated verification is a separate required gate.


Implementation registry: [Digital Home owner access](https://github.com/Abneos/abneos-digital-home-backend/pull/43). Reconcile verified live routes before extending the registry; the PR is not evidence of publication.
