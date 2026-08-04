# Testing Checklist

## Environment and target verification

- Confirm the exact local Shopify theme root before writing.
- Confirm whether the workspace is a theme, Shopify app, theme app extension, remote-only connection, or non-Shopify project.
- Confirm Shopify CLI version when installed.
- Verify any claimed store/theme connection with a successful read-only CLI or approved connector result from the current run.
- Confirm that no secret, Theme Access password, or token is printed.
- Confirm that no push, publish, delete, or live-theme mutation occurred during detection.
- Confirm that files were not written into an ordinary Shopify app or unrelated repository root.


## Theme editor

- Section can be added, removed, reordered, duplicated, and disabled where applicable.
- Settings update immediately.
- Blocks can be added, removed, reordered, and selected.
- Header toggle removes both markup and spacing.
- `header_alignment_pc` controls the complete top header on PC/PAD, and `header_alignment_m` controls it on mobile.
- Header title and subtitle each expose color and `PC;PAD;M` font-size controls.
- Every storefront-visible merchant text setting uses the required `liquid` content type.
- Every visible text role exposes color and `PC;PAD;M` font-size controls in the correct section/block scope.
- `header_subtitle_position` moves the top-header subtitle above or below the top title without duplicate output.
- `PC;PAD;M` inputs fall back safely when values are blank or incomplete.

## Responsive layout

Test desktop, tablet, and mobile:

- no horizontal overflow
- correct section padding and gaps
- correct header margin
- media position and stacking
- long Liquid title, subtitle, description, button, and block content
- text color and font-size switching for every visible text role
- top-header subtitle above-title and below-title modes
- PC/PAD and mobile top-header alignment modes
- missing optional content
- one and multiple section instances
- browser zoom at 200%
- portrait and landscape orientation where relevant

## Accessibility / ADA-oriented QA

- Generated HTML uses valid native semantics.
- The real page normally contains one `h1`; the reusable section does not add another by default.
- Heading levels are logical and do not exist only for visual styling.
- A labeled section uses `aria-labelledby`; an unlabeled module does not create an unnamed landmark.
- All controls work with Tab, Shift+Tab, Enter, Space, arrow keys, and Escape where relevant.
- Focus order matches DOM order and `:focus-visible` is obvious.
- No positive `tabindex`, autofocus, keyboard trap, or hover-only essential content.
- Primary touch targets are approximately 44 × 44 CSS pixels where practical.
- All images have meaningful or empty alt text.
- Icon-only controls have accessible names.
- Text contrast is at least 4.5:1 for normal text and 3:1 for large text/UI graphics.
- Color is not the only indicator of state.
- Reduced-motion preference disables or reduces nonessential animation and autoplay.
- Video controls, captions/transcript expectations, and iframe titles are handled.
- Run Lighthouse accessibility plus axe, WAVE, or Accessibility Insights where available.

## Semantic HTML and SEO

- Repeatable peer content uses lists where appropriate.
- Tables use caption, header cells, and `scope`.
- Links navigate and buttons perform actions.
- Link text describes its destination.
- Important content is server-rendered and does not require JavaScript to exist.
- No hidden keyword text, keyword stuffing, or misleading review/rating markup.
- The section does not output `<title>`, meta description, canonical, robots, hreflang, or page-level social meta.
- No Product/Organization/Article JSON-LD is added unless explicitly requested and checked for duplicates.
- Review the heading outline in the actual target template.

## Media

- Image mode renders one `<picture>` and one fallback `<img>`.
- PC/PAD/M images switch at the intended breakpoints.
- Missing mobile/tablet media follows the fallback chain.
- Images include responsive widths, `sizes`, intrinsic width/height, and stable aspect ratio.
- Above-the-fold media is not lazy-loaded; below-the-fold media is lazy-loaded.
- Only a confirmed LCP image receives high fetch priority.
- Uploaded video works with controls and has stable dimensions/poster behavior.
- Autoplay is disabled by default; when required it is muted, playsinline, pausable, and reduced-motion aware.
- Responsive video does not download multiple hidden device assets unnecessarily.
- YouTube embeds use valid URLs, accessible titles, and lazy or interaction loading.
- Only the selected media type creates network requests.

## Performance

- A static presentation section ships with zero JavaScript.
- Any custom minified JavaScript remains at or below 16 KB unless justified.
- No new framework, font, icon library, or external CDN dependency is introduced without approval.
- Static CSS is not duplicated in a large per-instance style block.
- Dynamic styling is passed through scoped CSS variables.
- Scripts are not parser blocking and do not pollute global scope.
- Product/collection/metaobject loops are explicitly limited.
- Media dimensions prevent avoidable CLS.
- Run Lighthouse and compare before/after results using repeated runs; document meaningful regression.
- Inspect the Network panel to confirm unused media and third-party players are not loaded.

## Theme compatibility

- Verified theme container classes are reused only when present.
- Fallback `whalebud-container` works when no theme convention is available.
- Custom class is applied only to the root.
- All component names use `whalebud-`.
- Multiple instances do not share IDs or selectors.

## Code quality

- Valid Liquid and schema JSON.
- Liquid setting content renders inside the intended semantic wrapper without broken or duplicated markup.
- Shopify Liquid setting limits and Translate & Adapt limitations are disclosed when relevant.
- W3C HTML validation has no module-caused errors when available.
- Theme Check passes or issues are documented.
- No global CSS leakage.
- No duplicate JavaScript initialization.
- No console errors.
- No unrelated files changed.


## Post-build receipt verification

- `schema.name` is reported as the module name.
- Every `schema.presets[].name` is reported exactly.
- The exact repository-relative section path is reported.
- File size is measured from the final saved file, not estimated from the response text.
- Target theme name, theme ID, store domain, and local path are reported only when verified.
- “已写入主题代码” is used only when the file exists in the verified theme repository.
- “可在主题编辑器添加” is used only when schema is valid and an applicable preset exists.
- “已嵌入模板” is used only when a target JSON template or section group references the section type.
- “已推送远程主题” is used only after a successful verified deployment.
- Unverified or unexecuted stages are clearly marked and never described as successful.
- An uninstalled completed Section asks for read-only theme-list permission before any remote list command is run, unless the user requested code only or declined installation.
- An authorized theme list is displayed with stable numbers, names, IDs, roles, and a conspicuous LIVE marker before selection.
- A numeric selection resolves to the same refreshed theme ID; installation is file-scoped, no-delete, backed up when replacing an existing file, and verified by a remote pull or content hash.
