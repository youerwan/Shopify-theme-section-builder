# Accessibility, SEO, Semantics, and Performance Standard

This standard is mandatory for every section generated or reviewed by this Skill unless the user explicitly requests a narrower audit. It applies to presentation sections, store-data sections, and interactive components.

## 1. Accessibility / ADA-oriented baseline

Target a WCAG 2.2 AA-oriented implementation. Treat this as an engineering target, not a legal certification. Never claim that one generated section makes an entire storefront ADA-compliant.

### Structure and navigation

- Use valid HTML and native elements before adding ARIA.
- Use headings to represent content hierarchy, not visual size.
- Do not output an `h1` in a reusable section by default. A page should normally reserve `h1` for its primary topic.
- Default a top-level section heading to `h2`; use `h3` or lower for nested card or block titles.
- When repository or rendered-page context is available, inspect the surrounding heading hierarchy and choose the correct level.
- Render the root as `<section aria-labelledby="...">` only when it has a visible heading that labels it. If no heading exists, prefer a neutral `<div>` instead of creating an unnamed landmark.
- Use lists for repeated peer items, tables only for tabular data, `details`/`summary` for basic disclosures, links for navigation, and buttons for actions.
- Never add positive `tabindex` values or `autofocus`.

### Keyboard and focus

- Every interactive control must work with keyboard alone.
- Preserve logical DOM/focus order even when CSS changes visual order.
- Keep a visible `:focus-visible` state with adequate contrast.
- Do not make hover the only way to reveal essential content or controls.
- Modal, drawer, tab, carousel, and disclosure behavior must include correct focus handling, Escape behavior where relevant, and state communication.
- Primary touch targets should be at least 44 × 44 CSS pixels where practical.

### Images, icons, and video

- Every `<img>` must have an `alt` attribute.
- Meaningful images use concise descriptive alt text. Decorative images, background media, and redundant icons use `alt=""` and may use `aria-hidden="true"` where appropriate.
- Prefer the Shopify image object's existing alt text; allow a merchant override only when it adds value.
- Icon-only controls require an accessible name.
- Video must provide controls unless there is a justified non-interactive decorative use.
- Autoplay is off by default. If explicitly required, it must be muted, `playsinline`, pausable, and disabled when `prefers-reduced-motion: reduce` is active.
- Content video should have captions; important visual-only information should have an equivalent description or transcript.
- YouTube/iframe output must have a meaningful `title`.

### Color, motion, and content

- Normal text should meet at least 4.5:1 contrast; large text and meaningful UI graphics should meet at least 3:1.
- Do not use color alone to communicate state.
- Preserve browser zoom and layout usability at 200% zoom.
- Respect `prefers-reduced-motion` and avoid flashing or unnecessary continuous movement.
- Do not hide meaningful text from sighted users only to expose it to search engines or screen readers.

## 2. Semantic HTML contract

Choose elements based on meaning:

- Module root: `section` when it has a visible label; otherwise `div`.
- Optional module heading region: `header`.
- Repeated benefits, logos, statistics, timeline entries: `ul`/`ol` with `li` when items are peers.
- Media with a visible caption: `figure` and `figcaption`.
- Navigation: `nav` only when the content is truly navigational.
- Data comparison: `table`, `caption`, `thead`, `tbody`, `th scope`, and `td`.
- FAQ: native `details` and `summary` before custom scripting.
- Actions: `button type="button"`.
- Destinations: `a href` with descriptive text.

Do not add redundant ARIA roles that duplicate native semantics. Use ARIA only to fill a real semantic gap or communicate dynamic state.

## 3. Section-level SEO rules

A normal section improves SEO through useful visible content and correct structure. It must not pretend to control page-level SEO.

Required:

- Maintain a logical heading hierarchy and descriptive visible headings.
- Use meaningful link text rather than generic repeated labels such as “Click here”.
- Provide descriptive image alt text when the image contributes content.
- Keep important copy server-rendered in Liquid/HTML; do not require JavaScript to reveal the only version of indexable content.
- Use concise, unique merchant content and avoid duplicated boilerplate across blocks when possible.
- Preserve internal links supplied by the merchant.

Do not generate by default inside a reusable section:

- `<title>`
- meta description
- canonical URL
- robots directives
- Open Graph/Twitter meta tags
- page-level hreflang
- Product/Organization/Article JSON-LD

Those belong in the appropriate layout, template, or authoritative structured-data snippet. Add structured data only when the user explicitly requests it, the entity is clear, and the target theme has been inspected to prevent duplicate or conflicting markup.

Never add hidden keyword text, keyword stuffing, deceptive markup, fake reviews, or unsupported ratings.

## 4. Performance baseline

### CSS and JavaScript

- Use HTML and CSS for core content and layout. JavaScript is progressive enhancement only.
- A static presentation section should ship with zero JavaScript.
- Do not add external frameworks, icon libraries, fonts, or CDN dependencies by default.
- Keep custom minified JavaScript at or below 16 KB per component unless the requirement justifies more and the tradeoff is disclosed.
- Wrap injected JavaScript in an IIFE, module scope, or custom element; do not leak globals.
- Avoid parser-blocking scripts. Use theme-managed assets or `defer` where an external asset file is necessary.
- Put reusable static CSS in `{% stylesheet %}` or an existing theme asset. Put only per-instance dynamic values on the root as CSS custom properties or in a very small scoped style block.
- Do not duplicate a large static `<style>` block for every section instance.

### Images and layout stability

- Use Shopify CDN image filters with appropriate widths, `srcset`, and `sizes`.
- Always output intrinsic `width` and `height`, or an equivalent reliable `aspect-ratio`, to prevent layout shift.
- Do not send desktop-sized images to mobile when smaller sources are available.
- Use `loading="lazy"` for verified below-the-fold images.
- Do not lazy-load a verified above-the-fold/LCP image. Use `fetchpriority="high"` or preload only when the section is confirmed to contain the primary LCP asset.
- Never mark every instance as high priority.
- A responsive `<picture>` must load one appropriate source, not three visible images.
- Decorative background media should use an absolutely positioned responsive media element with empty alt text when that avoids oversized CSS background downloads.

### Video and embeds

- Default uploaded video to no autoplay and `preload="metadata"` or `none` when appropriate.
- Provide a poster image and stable aspect ratio.
- Do not render several hidden autoplaying videos for PC/PAD/M.
- Prefer one responsive video asset. If device-specific videos are required, use media-aware `<source>` selection or lazy activation so only the selected source loads.
- YouTube should be lazy-loaded. Prefer a merchant-provided Shopify-hosted poster with an accessible click-to-load facade; otherwise use a lazy iframe.
- Do not load YouTube, Vimeo, or another third-party player when the selected media type is image or uploaded video.

### Liquid and data

- Avoid unrestricted loops over products, variants, collections, or metaobjects.
- Use pagination, explicit limits, or preselected resources.
- Avoid repeated expensive filters and repeated snippet rendering inside large loops.
- Reuse verified theme snippets only when they exist and are appropriate.
- Render only the selected media/content branch so unused settings do not create network requests.

## 5. Validation gates

A section is not complete until the relevant checks pass:

- Shopify Theme Check
- HTML validity for generated markup
- Keyboard-only operation
- Visible focus and logical focus order
- Automated accessibility scan with Lighthouse, Accessibility Insights, WAVE, or axe where available
- Contrast check for merchant-selected defaults
- 200% zoom and narrow viewport test
- Heading-outline review on the real page template
- Lighthouse/network comparison before and after the module
- CLS review: media dimensions and no unexpected content jump
- Confirm only the selected image/video/embed resources load
- Confirm no duplicate structured data or page-level metadata is introduced

When a complete theme workspace or live preview is unavailable, clearly label these as required manual checks rather than claiming they passed.

## 6. Official reference basis

- Shopify theme accessibility best practices: https://shopify.dev/docs/storefronts/themes/best-practices/accessibility
- Shopify theme performance best practices: https://shopify.dev/docs/storefronts/themes/best-practices/performance
- Shopify SEO metadata guidance: https://shopify.dev/docs/storefronts/themes/seo/metadata
- Shopify sections best practices: https://shopify.dev/docs/storefronts/themes/architecture/sections/best-practices
