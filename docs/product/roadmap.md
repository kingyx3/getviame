# GetViaMe — execution roadmap (v0.12, lean sequence)

The accepted application remains the scaffold. Founder-approved policy defaults Q127–205 constrain the proposed specification; a documentation merge is not product implementation or release approval. Choose the first approved, unblocked slice below. Do not wait on unrelated future/payment gates.

## Now: get ready to build

| ID | Smallest useful outcome | Status / gate |
| --- | --- | --- |
| R-000 | HTTP scaffold | Done |
| R-001 | Pinned OpenSpec, project-scoped agent skills, one CI verification command | Setup implemented in reconciliation PR; see verification evidence, merge pending |
| R-002 | Review reconciled baseline and authorise next bounded revision | Review; no implicit implementation authority |
| R-003A | Local responsive PWA shell and automated browser smoke test, synthetic fixtures only | Needs explicit bounded R-003 approval after R-001/002; no cloud provisioning, real auth, card/payment or customer data |

## Next: usable non-financial marketplace

| ID | Outcome | Dependencies / gate | OpenSpec change |
| --- | --- | --- | --- |
| R-003 | Identity, account lifecycle, environment isolation, privacy, safety and essential ops | R-003A; applicable approved architecture, cost forecast/bootstrap and security policies before actual integration/provisioning | establish-marketplace-foundation |
| R-004 | Sparse catalogue, search, requests, eligibility and moderation | R-003 accepted; any bounded resequencing requires founder-approved scope and implemented/verified relevant R-003 dependencies | enable-product-requests |
| R-005 | Trips, matching, offers/selection and messaging | R-004; nonbinding selection, never mock production acceptance | enable-trip-matching |
| R-007A | Featured discovery and independent cloned requests | R-004; can proceed independently of R-005/006 and referrals with scoped approval | enable-marketplace-discovery |

R-003A is a local-first slice of `establish-marketplace-foundation`, not a new capability or substitute for its full acceptance. Build only the simplest required UI and interfaces for each slice. Complete all applicable requirements before accepting/archiving a change; phased implementation does not waive them.

## Separate gated track: safe money and pilot

| ID | Outcome | Dependencies / gate | OpenSpec change |
| --- | --- | --- | --- |
| R-006A | Synthetic Stripe technical/sandbox evaluation | R-002 + explicit evaluation authority; no live funds or production implementation | complete-marketplace-transaction |
| R-006 | Verified funding, fulfilment, cancellation, disputes, settlement, history/reviews | R-005/006A + approved technical/legal/cost and implementation gates | complete-marketplace-transaction |
| R-009 | Controlled live pilot, then measured expansion | R-006 + all applicable launch approvals | complete-marketplace-transaction |
| R-007 | Platform-funded referral discounts | R-006 + separate promo funding/classification/acceptance gates; off by default, not a dependency for nonfinancial work or a non-promo pilot | grow-marketplace |

All applicable AC-01–16, AC-18–22 and AC-24/PAY-001–017 must pass before R-006 acceptance/live release; AC-17/23 and PAY-018/REF-001–007 additionally required for referrals. See [mandatory acceptance matrix](direct-charge-acceptance-v0.11.md). R-006A is separate from product and launch approval. No customer wallets, funded rematch or real money before approvals. Preserve existing rights even when flags are disabled. Pilot scope, thresholds, reserve and clearances recorded privately with redacted evidence.

## Parked (not current implementation work)

R-008: bookmarks, collective buying, courier, itinerary, food, new corridors, recurrent orders, future cards. `explore-marketplace-expansion` is a dormant guardrail/reference draft, not an active build item or launch dependency. Preserve requirements and founder history; create distinct scoped proposals only with evidence and approval. No speculative infrastructure, integrations or future-mode UI.
