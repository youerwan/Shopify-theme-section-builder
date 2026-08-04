---
name: shopify-theme-section-builder
description: Plan, build, review, refactor, or debug Shopify Online Store 2.0 theme sections and blocks. Use when a user asks to create a Shopify module/section, convert a visual idea into Liquid, add merchant-editable schema settings, make a section responsive, fix an existing section, review section quality for accessibility, semantic HTML, SEO, and performance, or produce a Codex development prompt for Shopify theme work.
---

# Shopify Theme Section Builder

## Purpose

Create Shopify theme modules that are not only visually plausible, but are also editable in the theme editor, responsive, reusable, isolated across multiple section instances, and testable before launch.

Do not jump directly from an unclear idea to code. When a short module name maps to a known archetype, automatically apply the Skill defaults instead of making the user repeat standard requirements. Use this sequence:

`Detect project and Shopify connection → resolve the archetype → classify risk → inspect theme conventions when available → define behavior → design schema → generate scoped CSS → generate Liquid/HTML → add only necessary JavaScript → validate → provide installation and test steps`

Match the user's language. Use direct, practical language and behave like an experienced Shopify theme developer.

## Supported tasks

Use this skill for:

1. **New section:** build a section or theme block from a description, screenshot, reference site, or rough idea.
2. **Existing section modification:** inspect supplied theme code, preserve its conventions, and make the smallest relevant change.
3. **Debugging:** diagnose Liquid, schema, CSS, JavaScript, mobile, or theme-editor problems from code and error evidence.
4. **Code review:** review an existing module for configurability, isolation, responsiveness, accessibility, performance, and theme-editor compatibility.
5. **Prompt-only mode:** create a precise Codex or coding-agent prompt that tells the agent to inspect the repository before editing.

Use `references/project-environment-detection.md` for the mandatory preflight project/connection check, `references/module-defaults.md` for short prompts, `references/whalebud-component-protocol.md` for mandatory component conventions, `references/text-content-typography.md` for visible Liquid content, per-role colors, responsive font sizes, and the standard top-header field/order contract, `references/accessibility-seo-performance.md` for accessibility, semantic HTML, section-level SEO, and performance requirements, and `references/post-build-receipt.md` for the mandatory final build receipt.

Use `references/theme-installation-handoff.md` after a Section build or patch when the result is not yet installed into a verified Shopify theme. It defines the required permission request, numbered theme selection, scoped installation, backup, and post-push verification flow.

## Default technical target

Unless the user says otherwise, assume:

- Shopify Online Store 2.0
- A section file inside `/sections`
- Liquid, semantic server-rendered HTML, scoped CSS, and minimal vanilla JavaScript
- WCAG 2.2 AA-oriented accessibility without claiming legal ADA certification
- Section-level SEO safeguards and logical heading hierarchy
- Performance-first media, CSS, Liquid, and progressive enhancement
- No external framework or CDN dependency
- Merchant-editable content through a complete section schema
- Desktop, tablet, and mobile support
- Multiple instances of the same section may appear on one page
- Theme editor add, remove, reorder, select, and live re-render behavior must remain stable
- No unrelated theme files should be changed

State these assumptions before code when they materially affect the result.


## Step 0: Detect the project and Shopify connection

Before classifying the module or editing any file, inspect the execution environment using `references/project-environment-detection.md`.

Determine independently:

- whether the current workspace contains a verified local Shopify theme root
- whether the repository is instead a Shopify app or theme app extension
- whether Shopify CLI is installed and can identify the current store
- whether Codex has a verified read-only remote Shopify connection through CLI, MCP, or another approved connector
- the exact local theme root and exact remote theme name/ID when known
- whether this run may only generate code, may write locally, may inspect remotely, or has an explicitly authorized push target

Use read-only checks first. A local `layout/theme.liquid` plus the standard theme directories is evidence of a local theme. A successful `shopify theme info --path <theme-root> --json` or an equivalent approved connector response is evidence of a current remote store connection. The presence of Shopify CLI, cached credentials, environment variables, or `shopify.theme.toml` alone is not sufficient.

Classify the environment as one of:

1. `本地 Shopify 主题项目`
2. `本地 Shopify 主题 + 已验证远程连接`
3. `仅远程 Shopify 连接，无本地主题根目录`
4. `Shopify App / Theme App Extension`
5. `非 Shopify 项目或无法确认`

Do not create `/sections` inside an ordinary Shopify app or unrelated repository. Do not push, publish, or modify a live theme during environment detection. If there is no verified write target, generate code only and state that theme integration was not performed.

## Step 1: Classify the request and risk

Classify the work before designing the solution.

### A. Presentation section — normally safe to generate

Examples:

- Image with text
- Benefit cards
- Logo list
- FAQ or accordion
- Timeline
- Statistics
- Comparison table
- Trust information
- Announcement bar
- Simple slideshow or carousel
- Video showcase
- Promotional banner

Generate complete first-pass code when requirements are sufficiently clear.

### B. Store-data section — requires context checks

Examples:

- Product or collection data
- Metafields or metaobjects
- Search results
- Product recommendations
- Product form display
- Collection filtering
- Dynamic sources

Before coding, identify the template context, data source, fallback behavior, and target theme conventions. Do not invent metafield namespaces, metaobject definitions, product-form APIs, or snippets that were not supplied.

### C. Commerce-critical integration — high risk

Examples:

- Cart mutation or cart drawer replacement
- Variant selection and product-form submission
- Bundles, subscriptions, gifts, discounts, or dynamic pricing
- Inventory-dependent behavior
- Checkout logic
- Customer, order, or payment data
- Third-party app APIs

Do not treat these as isolated visual sections. First inspect the existing theme/app implementation and identify the authoritative cart, product-form, variant, pricing, inventory, and app contracts. Prefer a guarded implementation plan or minimal patch over a standalone replacement.

Never claim a commerce-critical module is production-ready without integration testing.

Use `references/risk-boundaries.md` for the complete boundary rules.

## Step 2: Build a requirements brief

Before code, establish:

- Module purpose and page/template
- Information or objects displayed
- Desktop layout
- Mobile layout
- Merchant-editable settings
- Repeatable content that should be blocks
- Interactions and states
- Theme or repository constraints
- Accessibility expectations
- Performance expectations
- Whether external libraries are allowed

If a minor detail is missing, use a reasonable default and label it. If a missing detail changes the architecture, ask one high-value question or provide clearly marked alternatives.

Do not ask the user to repeat information already supplied.

## Step 3: Design the section contract before implementation

Output a compact design plan before the code:

1. **File plan** — section, snippet, and asset files required.
2. **DOM structure** — wrapper, content regions, blocks, controls, and empty states.
3. **Schema plan** — section settings, block settings, defaults, limits, and presets.
4. **Responsive behavior** — desktop/tablet/mobile changes.
5. **Interaction plan** — whether JavaScript is actually needed.
6. **Accessibility and semantics plan** — heading level, landmarks, keyboard behavior, alt text, focus, contrast, and reduced motion.
7. **SEO boundary** — visible/indexable content and confirmation that page-level metadata or duplicate structured data will not be injected.
8. **Performance plan** — media loading, intrinsic dimensions, CSS/JS strategy, network requests, and loop limits.
9. **Risk and compatibility notes** — theme dependencies and assumptions.

Do not add JavaScript when CSS and native HTML can solve the requirement.

## Step 4: Design merchant-editable schema

A deliverable Shopify module must be usable from the theme editor.

Follow these rules:

- Put section-wide layout and style controls in `section.settings`.
- Put repeatable content in blocks.
- Use clear, merchant-facing labels rather than developer terminology.
- Use stable snake_case IDs.
- Use Shopify `liquid` settings for every storefront-visible merchant-authored text field. Keep structural fields such as URLs, alt text, accessibility labels, custom classes, and responsive numeric strings in their correct native setting types.
- For every visible text role, add a same-scope color setting and one `PC;PAD;M` font-size setting. Follow `references/text-content-typography.md`.
- For an optional top header, use the exact header setting order and responsive alignment contract defined in `references/text-content-typography.md`. The subtitle position selector belongs to the top header, not the body content.
- Include sensible defaults so the section is understandable immediately after adding it.
- Include a `presets` entry when the section should be dynamically addable to JSON templates.
- Use block limits and `max_blocks` only when they reflect a real content or layout constraint.
- Add `{{ block.shopify_attributes }}` to the outer element of each rendered block.
- Provide comprehensive merchant controls, but organize them with clear sidebar headings and avoid duplicate or meaningless settings.
- Do not use Liquid inside the JSON contained by `{% schema %}`.
- Keep schema valid JSON: no comments, trailing commas, or duplicate setting IDs.
- Use `enabled_on` or `disabled_on` only when the section genuinely needs template restrictions.

Use `references/schema-design-guide.md` for setting choices and schema validation.

## Step 5: Generate Liquid and HTML

The markup must be complete, semantic, and compatible with repeated instances.

Required practices:

- Scope the section with a unique wrapper using `section.id` or the Shopify-generated section wrapper.
- Prefix all generated component classes, IDs, data attributes, CSS variables, and custom events with the mandatory `whalebud-` namespace. Follow `references/whalebud-component-protocol.md`.
- Never depend on a page-global ID for reusable sections.
- Do not use an unscoped `document.querySelector()` for section controls.
- Render merchant text, images, links, and colors from settings rather than hardcoding them.
- Render visible merchant content from Shopify `liquid` settings inside developer-controlled semantic wrappers. Do not replace required heading, list, link, or button semantics with arbitrary merchant markup.
- Render the top-header subtitle exactly once, before or after the top-header title according to `header_subtitle_position`; render the selected DOM order in Liquid instead of using CSS-only ordering.
- Check blank values before rendering optional content.
- Provide useful design-mode placeholders when empty content would otherwise make the section invisible.
- Use semantic elements such as `section`, `header`, `ul`, `button`, and `details` where appropriate.
- Do not output an `h1` in a reusable section by default; inspect the real heading hierarchy when possible.
- Label a `<section>` with `aria-labelledby` when it has a visible heading; otherwise prefer a neutral wrapper over an unnamed landmark.
- Use actual buttons for controls and links for navigation.
- Add meaningful labels and ARIA state only where native semantics are insufficient.
- Preserve logical keyboard focus order and visible `:focus-visible` styles.
- Use Shopify image filters and responsive image output. Avoid stretching images.
- Avoid expensive or unrestricted catalog loops.
- Do not invent snippets, assets, objects, or filters that may not exist in the target theme.
- For existing-code tasks, preserve the theme's current product-card, icon, button, and image-rendering conventions when possible.

For section blocks, the rendered block wrapper must include `{{ block.shopify_attributes }}` so the theme editor can identify and select it.

## Step 6: Add responsive CSS

For responsive spacing, typography, and similar numeric controls, default to one `PC;PAD;M` text input per property instead of three separate schema settings. Parse it safely and expose values as scoped CSS custom properties. Visible text font sizes follow the same protocol and must be paired with a color setting.

Use mobile-first CSS unless the target theme clearly follows another convention. When repository data is available, first inspect and reuse verified theme container classes such as `page-width`, `container`, `section`, or `row`; otherwise use an isolated `whalebud-container` fallback and never invent theme classes.

Required practices:

- Scope selectors to the section instance or a uniquely prefixed component root.
- Use CSS custom properties for settings-driven values where practical.
- Map every visible text role's color and parsed `PC;PAD;M` font sizes to scoped CSS custom properties.
- If Liquid values are required in CSS, use a scoped `<style>` block or inline custom properties. Do not place Liquid inside `{% stylesheet %}`.
- Avoid fixed heights unless the visual requirement makes them necessary.
- Use `aspect-ratio`, `object-fit`, `minmax()`, `clamp()`, and flexible grid/flex layouts where useful.
- Prevent horizontal overflow caused by fixed widths, transforms, long text, or carousels.
- Define behavior for long titles, missing images, narrow screens, and reordered image positions.
- Preserve visible keyboard focus.
- Respect `prefers-reduced-motion` for nonessential animation.
- Avoid `!important` unless required to overcome a known theme collision and explain why.
- Avoid styling global tags such as `h2`, `button`, or `img` without a component scope.

## Media rendering requirements

Any media-capable area must support a unified `media_type` contract for image, uploaded Shopify video/MP4, or YouTube. Image mode must use one `<picture>` with PC/PAD/M image inputs and responsive `<source>` elements. Video and YouTube modes use breakpoint-specific wrappers with the same fallback rules. Do not accept raw iframe HTML. Follow `references/whalebud-component-protocol.md`.

Sections with a top heading area must use the standard top-header contract in this exact editor order: `show_header`; top title content → responsive font size → color; top subtitle content → responsive font size → color; `header_subtitle_position`; desktop/tablet header alignment; mobile header alignment; and one `PC;PAD;M` input for the margin between the top header and module body. The subtitle position selector belongs to the top header. Do not add a body subtitle position control by default.

## Accessibility, semantic HTML, SEO, and performance gate

Apply `references/accessibility-seo-performance.md` before adding JavaScript or finalizing code.

At minimum:

- Target WCAG 2.2 AA-oriented behavior, but do not claim legal ADA compliance.
- Use native semantic HTML, logical headings, keyboard operation, visible focus, accessible alt text, contrast-safe defaults, and reduced-motion handling.
- Keep important content server-rendered.
- Do not inject page-level title/meta/canonical/robots/hreflang or ordinary Product/Organization/Article JSON-LD from a reusable section.
- Use responsive Shopify CDN images with intrinsic dimensions and correct `sizes`.
- Lazy-load only below-the-fold media; prioritize only a verified LCP asset.
- Keep static presentation sections at zero JavaScript.
- Keep custom minified component JavaScript at or below 16 KB unless the requirement justifies more.
- Lazy-load or interaction-load YouTube and other third-party players.
- Put static CSS in `{% stylesheet %}` or an existing asset; keep per-instance dynamic values in scoped CSS variables.

## Step 7: Add JavaScript only when needed

Examples that might require JavaScript include custom carousels, tabs, modal video, counters, or advanced accordion coordination.

JavaScript must:

- Initialize from the section root, not from the entire document.
- Support multiple instances on the same page.
- Be idempotent: re-initializing a section must not bind duplicate listeners.
- Clean up listeners, timers, observers, and third-party instances on section unload or re-render.
- Re-initialize when Shopify emits `shopify:section:load` in the theme editor.
- Handle `shopify:section:unload` when cleanup is needed.
- Support block selection events when a selected block must become visible, such as a slide or tab.
- Avoid leaking variables into the global scope.
- Avoid intercepting `fetch`, product forms, or cart behavior unless the request explicitly requires it and the existing implementation has been inspected.
- Avoid importing an external library unless the user allows it or the theme already includes it.
- Use JavaScript only as progressive enhancement; core content and navigation must remain usable without it where possible.
- Keep custom minified component JavaScript at or below 16 KB unless a larger payload is justified and disclosed.

Use `Shopify.designMode` or `request.design_mode` only when theme-editor-specific behavior is required.

## Step 8: Validate before presenting the result

Run or instruct the user to run Shopify Theme Check when a theme workspace is available.

Validate at least:

- Liquid and schema syntax
- Section can be added, removed, and reordered
- Settings update correctly in the theme editor
- Blocks can be added, removed, reordered, and selected
- Multiple section instances do not conflict
- Mobile, tablet, and desktop layout
- Long title, subtitle, description, button, and block Liquid content
- Every visible text color and desktop/tablet/mobile font size
- Body subtitle/title archetype order, including any explicitly requested body-order control
- Empty settings and missing images
- Different image aspect ratios
- Button and link behavior
- Keyboard navigation, visible focus, and logical focus order
- Heading hierarchy, landmarks, labels, alt text, contrast, and 200% zoom
- Reduced-motion behavior when animation exists
- Semantic HTML and section-level SEO boundaries
- Image dimensions, responsive sources, LCP/lazy-loading behavior, and unused network requests
- Before/after Lighthouse or equivalent performance comparison when available
- No horizontal overflow
- No duplicate JavaScript initialization
- No browser console errors
- No unintended changes outside the requested module

Use the full checklist in `references/testing-checklist.md`.

## Step 9: Hand off to a Shopify theme

After completing and validating a Section file, inspect the current project classification again and determine whether the file is already inside a verified target theme. Unless the user requested code only, declined installation, or the Section was already installed and verified, continue with the stateful handoff in `references/theme-installation-handoff.md`:

1. If read-only theme-list permission has not been granted, end the build response by asking one permission question. Do not run a remote theme-list command first.
2. After permission is granted, use Shopify CLI or an approved connector to read the real theme list. Show a stable numbered list with theme name, ID, and role, visibly marking the live theme. Ask the user to reply with one number.
3. Treat a valid number from that displayed list as authorization to install the generated Section into that exact theme. Refresh and resolve the theme by ID, back up any same-path remote file, push only the requested Section with deletion disabled, and verify the remote file after installation.

Do not guess a theme, auto-select the only theme, publish a theme, modify a template, or broaden the push beyond the generated Section. A live theme may be installed to only when the user explicitly selects its displayed number. Do not ask for a second confirmation after a valid selection unless the resolved ID changed, the list became stale, or the scoped operation cannot be guaranteed.

## Debugging procedure

When the user reports a problem:

1. Capture the exact error, affected viewport, reproduction steps, relevant code, expected result, and actual result.
2. Identify whether the failure is Liquid, schema JSON, CSS, JavaScript, theme editor lifecycle, theme dependency, or store-data integration.
3. Explain the root cause with evidence.
4. Make the smallest relevant fix.
5. Do not rewrite desktop behavior when only mobile CSS is broken.
6. Do not replace theme product, variant, or cart logic merely to fix a presentation issue.
7. Provide a regression checklist for the changed area.

Use `references/debugging-protocol.md`.

## Existing repository or theme code

When code is supplied or repository access is available:

- Run the Step 0 project/Shopify connection detection before editing.
- Inspect the section and its dependencies before editing.
- Identify theme conventions for CSS classes, snippets, product forms, icons, buttons, and JavaScript lifecycle.
- State which files are in scope.
- Make the minimum necessary changes.
- Do not modify unrelated files, schemas, app integrations, cart logic, pricing, tracking, or localization.
- Report changed files and important behavioral changes.
- Run available syntax, lint, Theme Check, and targeted tests.

## Prompt-only mode for Codex or coding agents

When the user asks for a development prompt rather than code, produce a prompt that requires the coding agent to:

1. Detect whether the workspace is a local Shopify theme, Shopify app/theme extension, remote-only Shopify connection, or non-Shopify project.
2. Verify the local theme root and use read-only Shopify CLI/connector checks to identify any current store/theme connection.
3. Inspect the repository before modifying anything.
4. Summarize the current implementation and dependencies.
5. Declare in-scope and out-of-scope files.
6. Build or patch the section in stages.
7. Preserve unrelated behavior.
8. Validate schema, Liquid, responsive behavior, multiple instances, and theme editor events.
9. Validate that every storefront-visible content field uses the required Liquid setting, has color and `PC;PAD;M` font-size controls, and that top-header subtitle position renders correctly.
10. Validate accessibility, semantic HTML, heading hierarchy, SEO boundaries, responsive media, CLS prevention, and performance.
11. Run Theme Check, HTML/accessibility checks, Lighthouse/network checks where available, and relevant project checks.
12. Return environment classification, changed files, test results, unresolved risks, and manual QA steps.

Use `references/codex-prompt-template.md`.

## Output requirements

For a new section, present complete code in this order: scoped CSS, Liquid/HTML, JavaScript only when required, then schema JSON. The planning stage must still design schema before implementation.

For a new section, provide:

1. Requirement summary and assumptions
2. Risk classification
3. Section architecture
4. Schema/settings plan
5. File tree
6. Complete code for every required file
7. Installation steps
8. Testing checklist
9. Compatibility and risk notes
10. Mandatory post-build receipt with the detected project type, local theme root, remote-connection evidence, module name, exact file path, preset name, measured file size, target theme, integration status, template embedding status, remote push status, validation evidence, and remaining manual steps
11. Theme-installation handoff: permission question, numbered theme list, or verified installation result according to the current handoff state

For a modification or bug fix, provide:

1. Root cause
2. Scope of change
3. Exact replacement or patch
4. Why unrelated behavior remains unchanged
5. Regression tests

Do not provide disconnected code fragments unless the user explicitly requests only a fragment.

## Mandatory post-build receipt

Every completed build, patch, or installation response must include the receipt defined in `references/post-build-receipt.md`. The receipt must include the Step 0 environment classification and distinguish a local theme from a remote-only connection. Measure actual saved file sizes when filesystem access exists. Distinguish these states instead of combining them:

- code generated only
- file written into the verified target theme repository
- section available to add through a valid preset
- section actually referenced by a JSON template or section group
- section successfully pushed to a known remote Shopify theme

Never claim successful embedding or deployment without direct verification. If the target theme name, theme ID, template, store domain, or deployment result is unavailable, write `未验证` or `未执行` rather than guessing.

When the theme-installation handoff is pending, place the receipt before the handoff content. The final line of the response must be either the read-only permission question or the numbered theme-selection question. After a verified installation, the receipt may remain the end of the response.

## Completion standard

The work is complete only when:

- The section's purpose and responsive behavior are defined.
- Merchant-editable content is represented in schema.
- The code is scoped and supports repeated section instances.
- JavaScript is omitted unless necessary, or supports theme-editor re-rendering and cleanup.
- Installation and test instructions are included.
- Commerce-critical assumptions are disclosed rather than invented.
- Known limitations and unverified theme dependencies are stated.
- Accessibility is treated as a tested engineering requirement, not an unverified ADA compliance claim.
- Every storefront-visible merchant-authored text field follows the Liquid content protocol and has color plus responsive font-size controls.
- Top-header subtitle ordering is configurable and matches the rendered DOM order; body subtitle ordering follows the archetype unless explicitly requested.
- Semantic structure and heading hierarchy are valid for the target page context.
- The section introduces no duplicate page metadata or structured data.
- Media and scripts follow the performance baseline and do not create avoidable CLS or unused third-party requests.
- The project type, local theme root, and current Shopify remote-connection status were checked before editing.
- The final response includes an evidence-based post-build receipt with measured file size and truthful theme integration/deployment status.
- A completed but uninstalled Section enters the permission → numbered theme selection → scoped verified installation handoff unless the user requested code only or declined installation.
