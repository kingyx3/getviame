# GetViaMe — product brief (v0.12)

## Purpose
A traveller-powered marketplace that makes overseas products accessible to Singapore shoppers. Start with Singapore-based frequent travellers, air crew and round trips returning to Singapore, while keeping future corridors possible. Priority: accessibility > discovery > traveller supplementary earnings > savings.

## MVP experience
- **Browse and account:** responsive installable PWA, guest browse, Google-only sign-in, 18+, one person/account with both roles, risk-based shopper checks and lawful Singapore individual traveller eligibility/KYC. Preserve obligations during suspension or deletion.
- **Find and request:** sparse reusable searchable parent/variant catalogue, regional availability, reviewed corrections, optional indicative MSRP, private receipt intelligence and user-confirmed enrichment. Shoppers choose total price, quantity and deadline; one variant/full quantity per request. Only approved permitted goods/corridors.
- **Match:** manual trips or free browsing; optional city/airport and dates, no luggage capacity input. Group similar opportunities but keep orders independent. Competing offers and counteroffers, exact net shown; shopper selection alone is not funded acceptance. Discover featured products and clone independent requests separately from referrals.
- **Transact:** Singapore/SGD-only, traveller fronts lawful sourcing/import costs and retains legitimate savings. Verified funding before purchase, consented amendments, private purchase receipts, meetup/handover evidence, sequential confirmation and dispute rights, role-scoped history, reviews and safe messaging. Human decisions on exceptions. Financial terms, deadlines and edge cases are specified in the referenced policies and OpenSpec, not redefined here.
- **Controlled growth:** pilot limited to approved categories/corridors and evidence of marketplace liquidity, reliable fulfilment, contribution margin and support readiness. Marketing/referral incentives remain separate and off until cleared.

## Non-goals and hard boundaries
No customer-money or earnings wallet, top-ups, cash-redeemable promotions, funded rematching, payment-provider FX or early/instant payout. Stripe Connect direct charges and PayNow-only selected for design, but payment controls, legal/contract, tax and reserve gates remain unverified; no live funding until all applicable gates pass. Food/high-risk goods, cards/PayLah, automated itinerary imports, courier, bookmarks, collective buying, new corridors and recurrent orders are deferred, not current implementation work. No live cloud spend or production action from a spec merge.

## Read only the detail needed for your change
- [Decision register](decisions.md): latest founder decisions and unresolved questions. Historical `owner-answers-v*.md` are evidence, not competing specifications; later explicit decisions prevail.
- [Roadmap](roadmap.md): scope, priority and approval/dependency status.
- [OpenSpec](../../openspec/changes/): precise proposed behavior, scenarios and tasks. [Accepted behavior](../../openspec/specs/) is the implemented baseline.
- [Payment and promotional policy](wallet-policy.md) and [mandatory acceptance gates](direct-charge-acceptance-v0.11.md): financial rules and provider/external evidence; never omit these for money changes.
- [Domain model](domain-model.md), [metrics](metrics.md) and [architecture](../engineering/architecture.md): logical contracts, measurable outcomes and implementation constraints. The architecture is cost-gated and staged.

The founder approved Q127–205 for specification reconciliation, not implementation or launch. This summary is intentionally non-normative: if details appear to conflict, resolve via the decision register and approved requirement revision before changing behaviour.
