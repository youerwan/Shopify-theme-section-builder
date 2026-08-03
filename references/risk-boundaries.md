# Risk Boundaries

## Safe presentation work

Complete first-pass code is normally appropriate for isolated visual sections such as image/text, benefits, FAQ, logos, timelines, statistics, banners, video showcases, and simple carousels.

## Context-dependent work

Inspect the target theme before implementing:

- product and collection rendering
- product cards
- metafields and metaobjects
- product recommendations
- search/filter behavior
- theme snippets and global utilities
- existing carousel libraries

Reuse only verified theme classes, snippets, events, and data contracts.

## Commerce-critical work

Do not replace or invent behavior for:

- product forms and variant selection
- cart mutations and cart drawers
- subscriptions and bundles
- discounts and dynamic prices
- inventory and selling plans
- checkout
- customer/order/payment data
- third-party app APIs

First identify the authoritative existing implementation. Prefer a minimal patch. Never call untested commerce-critical code production-ready.

## Security and privacy

- Never expose tokens, customer data, or order data.
- Never accept arbitrary script or iframe input when a native Shopify setting exists.
- Do not bypass app or theme access controls.
