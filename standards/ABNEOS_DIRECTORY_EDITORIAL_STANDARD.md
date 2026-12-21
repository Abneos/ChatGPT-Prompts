# Abneos directory editorial standard

Applies to every Abneos directory brand, including BizThrive and UAEThrive, for shopping, dining, attractions, seasonal, service and other local discovery guides.

## Reusable filterable guide contract
- Start with a customer-focused H1, practical introduction, locality and evergreen canonical URL; use the season/year in visible copy when relevant, not the slug.
- Render all eligible cards in accessible, responsive HTML. Start with All; provide meaningful, mutually understandable filter labels, visible result count, keyboard-operable buttons with pressed states, and a useful empty state. Suppress empty groups. Use filters for reader intent (location, service, dates, access, delivery or booking type), never internal approval/claim status.
- Each card contains business/event name, precise locality or service area, useful differentiator, material price/date/booking conditions where evidenced, action and specific provider links. Never imply availability, licence, rating, endorsement or ownership without evidence; mark requests as subject to confirmation. No decorative badges, database language or misleading rankings.
- Deduplicate by business/branch and link to canonical directory profiles and related category/guide pages. Prefer direct official booking/menu/voucher links; keep editorial evidence and review timestamps internally, not intrusive verification labels.
- Keep essential information available without JavaScript. Filter state is not a new indexed URL. Provide accessible mobile and desktop layouts, readable featured images with optional editorial text, and optimised image files/alt text. Do not imply an illustration depicts an actual business.
- Review date-sensitive cards before publication and after each season; remove expired offers from actionable groups. Keep evergreen URLs, metadata, internal links and relevant structured data accurate.
- Use existing hosting and capabilities; respect existing publication approval gates. Preview QA: content, action links, filters, keyboard, mobile, SEO/robots and evidence. Post-live: confirm exact deployed revision, representative pages, canonical/sitemap, interactions and links. No new spending or outreach without approval.

Reference implementation: [BizThrive filterable cards](https://github.com/Abneos/bizthrive/blob/main/lib/directory-next/SeasonalGuideCards.tsx). Apply the contract to each directory's own data and branding; this standard does not itself deploy changes to other directories.

For the full directory profile and enrichment workflow, apply the [Listing Excellence Standard](ABNEOS_LISTING_EXCELLENCE_STANDARD.md).
