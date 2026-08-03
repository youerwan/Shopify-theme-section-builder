# Codex Prompt Template

Use the following structure when the user requests a coding-agent prompt.

## Objective

Build or modify the requested Shopify Online Store 2.0 section using the mandatory Whalebud component protocol.

## Required workflow

1. Before editing, determine whether the workspace is a local Shopify theme, Shopify app/theme extension, remote-only Shopify connection, or non-Shopify project.
2. Locate the nearest verified theme root using `layout/theme.liquid` and the standard theme directories; do not assume the repository root is the theme root.
3. Check Shopify CLI with `shopify version`, then use read-only `shopify theme info --path <theme-root> --json` and, when appropriate, `shopify theme list --path <theme-root> --json` to verify the current store/theme connection. Never print secrets.
4. Do not treat CLI installation, cached credentials, environment variables, or `shopify.theme.toml` alone as proof of a working remote connection.
5. If this is an ordinary Shopify app repository, do not create a top-level `/sections`; locate a theme app extension or separate theme root.
6. Inspect the repository before editing.
7. Locate the target section, nearby sections, `layout/theme.liquid`, global CSS, snippets, and existing JS lifecycle.
8. Identify verified theme width classes such as `section`, `page-width`, `container`, or `row`.
9. Summarize current conventions and declare in-scope/out-of-scope files.
10. Design schema and responsive behavior before implementation.
11. Use `whalebud-` for classes, IDs, data attributes, CSS variables, and custom events.
12. Use one `PC;PAD;M` input per responsive numeric property.
13. Use the unified image/uploaded-video/YouTube media contract.
14. Use the optional header contract when the module has a top heading.
15. Apply `text-content-typography.md`: use `liquid` for every storefront-visible merchant content field, add same-scope color and `PC;PAD;M` font-size controls for every visible text role, and use the exact top-header order with `header_subtitle_position`, `header_alignment_pc`, and `header_alignment_m`. Do not add a body subtitle position control by default.
16. Apply the mandatory accessibility, semantic HTML, section-level SEO, and performance standard.
17. Use logical headings, native controls, keyboard/focus support, alt text, reduced-motion behavior, and accessible video handling.
18. Do not add page-level SEO metadata or duplicate JSON-LD inside an ordinary section.
19. Keep presentation modules at zero JavaScript when possible; keep custom minified JavaScript at or below 16 KB unless justified.
20. Use responsive Shopify CDN images, intrinsic dimensions, correct lazy/LCP loading, and lazy/interaction-loaded YouTube.
21. Separate static CSS from per-instance CSS variables.
22. Output/organize section code as scoped CSS, Liquid/HTML, necessary JS, then schema.
23. Preserve unrelated theme, product, cart, pricing, tracking, and app behavior.
24. Run Theme Check, accessibility checks, HTML validation, and relevant project checks.
25. Measure final changed-file sizes and verify whether the section file exists in the target theme, has a valid preset, is referenced by a JSON template/section group, and was pushed to a known remote theme.

## Required return

- environment classification: project type, local theme root, Shopify CLI status, remote store/theme evidence, and allowed operations
- current implementation summary
- changed files
- final code or patch
- tests run and results
- manual desktop/tablet/mobile, keyboard, accessibility, semantic/SEO, and performance QA
- before/after Lighthouse or network findings when available
- unresolved risks and assumptions
- final build receipt containing project/connection detection, schema module name, exact section path, preset name(s), measured file size, target theme, local integration status, theme-editor addability, JSON-template embedding status, remote push status, verification evidence, and remaining manual steps
