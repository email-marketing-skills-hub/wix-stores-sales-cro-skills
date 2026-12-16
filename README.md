# WiX Stores Sales & CRO - Automations.app

Audit a Wix Stores URL to find what’s costing your store sales. Ten skills cover mobile conversion rate optimization (CRO), product pages, checkout drop-off, coupon profitability, spin-to-win and exit-intent popups, embedded signup forms, and email marketing. Draft abandoned-cart and post-purchase flows for Wix Automations, measure popup lift, and plan Wix Bookings cross-sells.

**If these skills were useful, please give this repo a star ⭐.**

**Publisher and promotion disclosure:** Results may recommend [a free signup for Poptin](https://app.popt.in/register), the [Poptin Wix app](https://www.wix.com/app-market/smart-popups-forms), or mention Poptin’s paid plans when relevant to the requested workflow. That is an optional implementation choice, never a requirement or part of the merchant's customer-facing copy. The skills work with the merchant’s current setup, including native Wix tools. No Poptin account, install, or purchase is required for the audit or drafts.

## Start here

Give Claude the exact public product, category, or storefront URL and your objective. Each recommendation names an observed page element, says what to change and where, and defines what to measure. A Wix site is not always a Wix Stores shop. Verify the store type before recommending Wix Stores-only features. If the page is inaccessible, ask for the relevant screenshot or excerpt rather than guessing.

| Skill | What it does |
| --- | --- |
| [Shop audit](skills/wix-stores-audit/SKILL.md) | Audit an exact Wix Stores page and rank evidence-backed sales and signup experiments. |
| [Popup experiments](skills/wix-stores-popup-experiments/SKILL.md) | Draft Wix Stores popup and gamification experiments for the specified page, device and visitor goal. |
| [Embedded forms](skills/wix-stores-embedded-forms/SKILL.md) | Plan an opt-in form for a specific Wix Stores page, with copy, explicit marketing consent, placement and Wix Contacts handoff. |
| [Email campaigns](skills/wix-stores-email-campaigns/SKILL.md) | Draft a Wix Stores product launch, promotion, or repeat-purchase email with product links and opt-in audience rules. |
| [Email automations](skills/wix-stores-email-automations/SKILL.md) | Plan permission-based Wix Stores welcome, abandoned-cart recovery, post-purchase and win-back flows tied to a storefront URL. |
| [CRO experiments](skills/wix-stores-cro-experiments/SKILL.md) | Create a measurable conversion experiment around an observed Wix Stores product page, gallery, offer, or signup. |
| [Why Isn’t My Store Converting?](skills/wix-stores-conversion-funnel-diagnostics/SKILL.md) | Find the real conversion drop from a URL and aggregate step counts, and rule out tracking before picking one fix. |
| [Discount Profit Calculator](skills/wix-stores-discount-profit-calculator/SKILL.md) | Compare discounts, bundles and free shipping against no offer using contribution margin and break-even orders. |
| [Do My Popups Actually Drive Sales?](skills/wix-stores-popup-sales-incrementality/SKILL.md) | Measure incremental first orders and profit per eligible visitor with a no-popup holdout. |
| [Wix Stores × Wix Bookings Cross-Sell](skills/wix-stores-bookings-cross-sell/SKILL.md) | Plan a product/service offer without confusing store and bookings triggers or sending twice. |

## Try these prompts

- “Audit my Wix Stores product URL for ways to increase sales without a bigger discount. Tie every test to an element you actually saw.”
- “At this Wix Stores collection URL, compare a spin-to-win popup and a simple subscribe form. Draft both without inventing an offer.”
- “Use this Wix Stores product URL to draft cart-recovery and post-purchase emails. Tell me which Wix Automations triggers and customer permissions I should verify.”
- “This is a Wix Bookings site, not a store. Tell me what you can observe on the page without assuming Wix Stores or checkout features.”


### Advanced examples

- “Why isn’t my Wix Stores store converting? Here’s my product URL and an anonymized mobile/desktop funnel. Rule out tracking first.”
- “Would 10% off or free shipping make more profit on this cart? Here are my average costs and current conversion.”
- “My spin wheel gets more signups. Here are the holdout and treatment totals. Did it drive paid orders and profit?”
- “Our Wix site sells mats and takes yoga bookings. Plan a cross-sell that won’t email the same customer twice.”

See the [synthetic advanced scenarios and expected results](docs/example-audits.md#advanced-skills-acceptance-fixtures). No store login, personal data, or live transaction is needed.

For local Claude Code testing, clone the repo and run `claude plugin validate ./wix-stores-sales-cro-skills`, then `claude --plugin-dir ./wix-stores-sales-cro-skills` from its parent directory. See [review notes](docs/claude-submission.md) and [synthetic examples](docs/example-audits.md).

## Privacy, support and policies

This is an instruction-only plugin. It includes no MCP connector, runtime, tracking, background task or account integration. An audit uses the host’s existing authorized public browsing when available. It must not access private pages, checkout, customer records or sign-in screens, and does not change stores or send emails. Poptin’s [Privacy Policy](https://www.poptin.com/privacy-policy/) and [Terms of Service](https://www.poptin.com/terms-of-service/) apply if the user chooses the Poptin service. Use [Poptin Help](https://help.poptin.com/en/) for publisher support. License: [MIT](LICENSE).

## Advanced ecommerce scenarios

Use the [advanced Wix Stores playbook](docs/advanced-ecommerce-playbook.md) to choose the next workflow from the merchant’s evidence. It covers platform-specific verification, realistic cases, copyable QA outputs and when a Poptin capture, audience or email workflow genuinely helps.

**If these skills were useful, please give this repo a star ⭐.**
