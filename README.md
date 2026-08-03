# Shopify Theme Section Builder

A reusable Skill for planning, generating, reviewing, and debugging Shopify Online Store 2.0 sections.

Minimal usage:

`请使用 Shopify Theme Section Builder 开发一个图文卖点模块。`

The Skill automatically applies:

- mandatory preflight detection of local Shopify theme, Shopify app/theme extension, remote-only Shopify connection, or non-Shopify workspace
- read-only Shopify CLI/connector verification before any claim that Codex is connected to a store or theme
- `whalebud-` namespace
- complete Shopify schema
- theme container inspection or safe fallback container
- one-input `PC;PAD;M` responsive values
- image `<picture>` sources for PC/PAD/M
- uploaded MP4/Shopify video and YouTube support
- optional top header with title-first field order, subtitle position above/below title, PC/PAD and mobile alignment, responsive spacing, per-role colors, and PC/PAD/M font sizes
- all storefront-visible merchant content uses Shopify `liquid` settings by default
- every visible text role gets independent color and PC/PAD/M font-size controls
- body subtitle follows the module archetype; no body-position control is added by default
- WCAG 2.2 AA-oriented accessibility and ADA-aware implementation boundaries
- semantic server-rendered HTML and logical heading hierarchy
- section-level SEO safeguards without duplicate page metadata or structured data
- performance-first CSS/HTML, zero JavaScript for static modules, responsive media, stable dimensions, and lazy third-party embeds
- multiple-instance isolation
- theme-editor lifecycle and full QA rules
- mandatory post-build receipt: module name, section path, preset name, measured file size, target-theme integration, template embedding, and remote push status

Visible content uses Shopify `liquid` settings by default. Because Shopify Liquid settings are not available in Translate & Adapt, multilingual projects should review whether specific fields need a translatable text type instead.

The Skill does not claim legal ADA compliance or guaranteed SEO/performance scores. It produces an implementation and validation checklist that must be tested in the real target theme.


## Top header defaults

Optional top headers use title → title size → title color → subtitle → subtitle size → subtitle color → subtitle position → PC/PAD alignment → mobile alignment → header/body margin. The subtitle-position control belongs to the top header; no body subtitle position control is added by default.
