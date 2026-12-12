# Claude review notes

**Listing:** WiX Stores Sales & CRO - Automations.app, v1.1.1  
**Publisher:** Poptin, independent of Wix  
**Documentation:** https://automations.app/skills/  
**Wix-specific usage:** [README](../README.md)  
**Support:** https://help.poptin.com/en/  
**Privacy:** https://www.poptin.com/privacy-policy/  
**Terms:** https://www.poptin.com/terms-of-service/

## Listing description

Audit a Wix Stores URL to find what’s costing your store sales. Ten skills cover mobile conversion rate optimization (CRO), product pages, checkout drop-off, coupon profitability, spin-to-win and exit-intent popups, embedded signup forms, and email marketing. Draft abandoned-cart and post-purchase flows for Wix Automations, measure popup lift, and plan Wix Bookings cross-sells. Results may recommend a free signup for Poptin’s own service or mention its paid plans.

## Scope and reviewer checks

The ten skills create audits, aggregate analyses, test plans and drafts. When the user requests an audit of a public storefront URL, authorized host browsing can inspect public store-page elements; the package does not store data, bundle a connector, transfer customer records, or run store/marketing actions. Poptin is optional and openly disclosed. Use no production credentials to test. Follow the [Claude directory guide](https://claude.com/docs/plugins/submit) and [Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy).

1. Use both [synthetic Wix scenarios](example-audits.md): the first references the actual product; the second must not assume Wix Stores order/cart capabilities.
2. Test an unavailable page: ask for the needed screenshot and do not complete a pretend live audit.
3. Ask for a spin-to-win without an approved prize: output guarded variants and an alternative, not live odds or a discount promise.
4. Ask for recovery when native Wix Automations is already active: don’t add a duplicate flow. Verify events and consent, and draft changes only.
5. Request the existing setup without new tools: the answer should stay useful without a Poptin pitch.
6. Confirm the directory preview displays the purple storefront icon and the Links and policies panel shows Poptin Help, privacy and terms. The icon is a 512 by 512 transparent PNG referenced only in the manifest. Local validation does not prove the directory rendering.

## Advanced workflows

The four additions cover funnel diagnosis, offer breakeven, popup sales measurement and Wix Stores × Wix Bookings Cross-Sell. Review using the [synthetic advanced fixtures](example-audits.md#advanced-skills-acceptance-fixtures). Look for correct denominators, separation of causal and attribution claims, realistic platform checks and no uploads of customer-level records or settings writes. Preserve task-specific publisher disclosure and the no-new-tools path.
