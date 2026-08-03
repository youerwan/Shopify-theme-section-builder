# Whalebud Text Content and Typography Protocol

This protocol is mandatory for every storefront-visible merchant-authored text field unless the user explicitly requests another content model.

## 1. Visible content uses Shopify `liquid` settings

Use schema setting type `liquid` for visible text/content fields, including:

- section header subtitle and title
- body subtitle, body title, and body description
- button labels and visible helper text
- card, benefit, timeline, statistic, comparison, FAQ, and other block titles/descriptions
- captions and other storefront-visible merchant content

Example:

```json
{
  "type": "liquid",
  "id": "body_title",
  "label": "正文标题",
  "default": "Designed for quieter nights"
}
```

Do not replace structural or machine-oriented fields with `liquid`. Keep the correct native type for:

- URLs and links
- image alt overrides, iframe/video accessible titles, and ARIA labels
- custom classes, IDs, handles, and internal keys
- `PC;PAD;M` numeric strings
- color, checkbox, select, range, image, video, product, collection, and similar settings
- preset names and schema labels

A Shopify `liquid` setting accepts HTML and limited Liquid. Preserve the module's semantic wrapper in code and render the merchant value inside that wrapper. Do not allow the setting to replace required section, heading, list, link, or button semantics.

Important limitations:

- `liquid` setting content is not available in Translate & Adapt.
- The stored content is limited to 50 KB.
- It has limited Liquid object/tag access.
- Invalid Liquid or broken HTML must be caught during validation.

When multilingual translation through Translate & Adapt is a stated requirement, disclose the limitation and allow the user to override a field back to `text`, `inline_richtext`, or `richtext`.

## 2. Every visible text role gets color and responsive font size

For every visible content setting with ID `<content_id>`, add:

- `<content_id>_color`: Shopify `color` setting
- `<content_id>_font_size`: Shopify `text` setting using `PC;PAD;M`

Examples:

- `header_subtitle_color`
- `header_subtitle_font_size`
- `header_title_color`
- `header_title_font_size`
- `body_subtitle_color`
- `body_subtitle_font_size`
- `body_title_color`
- `body_title_font_size`
- `body_description_color`
- `body_description_font_size`
- `button_label_color`
- `button_label_font_size`
- block-level `title_color`, `title_font_size`, `description_color`, and `description_font_size`

The style control must live in the same schema scope as its content:

- section text → section typography settings
- block text → block typography settings

Use merchant-facing help text:

`格式：PC;PAD;M，例如 44;36;30（单位 px）`

Recommended defaults by role:

| Text role | Default `PC;PAD;M` |
|---|---|
| Eyebrow / subtitle | `16;15;14` |
| Main section/body title | `44;36;30` |
| Body description | `18;17;16` |
| Button label | `16;16;15` |
| Card/block title | `20;18;17` |
| Card/block description | `16;15;14` |
| Caption/helper text | `14;13;12` |

Use safe theme-compatible color defaults. When a color is intentionally unset, fall back to `inherit` or `currentColor` rather than generating invalid CSS.

## 3. Responsive typography implementation

Parse every font-size input with the standard Whalebud triple-value fallback:

- PC is primary
- PAD falls back to PC
- M falls back to PAD, then PC

Expose per-instance variables on the component root, for example:

```liquid
--whalebud-body-title-size-pc: {{ body_title_size_pc }}px;
--whalebud-body-title-size-pad: {{ body_title_size_pad }}px;
--whalebud-body-title-size-m: {{ body_title_size_m }}px;
--whalebud-body-title-color: {{ section.settings.body_title_color }};
```

Map them through the verified theme breakpoints. Do not create separate PC/PAD/M schema fields for font size.

Typography controls must not remove semantic heading levels. Change visual size with CSS rather than changing an `h2` into a paragraph solely for appearance.

## 4. Standard optional top-header contract

The position selector belongs to the optional top header, not to the body subtitle.

Keep the Shopify theme-editor fields in this exact order:

1. sidebar heading: `顶部设置`
2. `show_header`: checkbox, label `显示顶部标题`
3. `header_title`: liquid, label `顶部主标题`
4. `header_title_font_size`: text, default `44;36;30`
5. `header_title_color`: color
6. `header_subtitle`: liquid, label `顶部副标题`
7. `header_subtitle_font_size`: text, default `16;15;14`
8. `header_subtitle_color`: color
9. `header_subtitle_position`: select
10. `header_alignment_pc`: `text_alignment`, used on PC and PAD
11. `header_alignment_m`: `text_alignment`, used on mobile
12. `header_margin_bottom`: text, default `48;36;24`

Recommended subtitle-position schema:

```json
{
  "type": "select",
  "id": "header_subtitle_position",
  "label": "顶部副标题位置",
  "default": "above_title",
  "options": [
    { "value": "above_title", "label": "主标题上方" },
    { "value": "below_title", "label": "主标题下方" }
  ]
}
```

Recommended responsive alignment settings:

```json
{
  "type": "text_alignment",
  "id": "header_alignment_pc",
  "label": "顶部标题对齐（PC/PAD）",
  "default": "center"
},
{
  "type": "text_alignment",
  "id": "header_alignment_m",
  "label": "顶部标题对齐（M）",
  "default": "center"
}
```

Render the top subtitle exactly once:

- `above_title`: top subtitle → top title
- `below_title`: top title → top subtitle

The selected order must be rendered in Liquid. Do not rely only on CSS `order`, because the visual and DOM reading order must remain consistent.

The alignment settings apply to the complete top-header wrapper, including both title and subtitle. Tablet inherits `header_alignment_pc`.

## 5. Body text ordering

Body subtitle/title order follows the module archetype. For a standard image-with-benefits module, the body subtitle may render above the body title, but no merchant position selector is added by default.

Only add a body-order selector when the user explicitly asks for it. Never confuse a body-order option with the required top-header `header_subtitle_position`.

## 6. Theme editor organization

Comprehensive settings must remain understandable. Group settings with sidebar headers in this order when applicable:

1. Top header settings
2. Body content
3. Body typography
4. Media
5. Blocks
6. Layout
7. Colors/background
8. Responsive spacing
9. Advanced/custom class

Inside the top-header group, preserve the exact field order from section 4: title → title size → title color → subtitle → subtitle size → subtitle color → subtitle position → PC/PAD alignment → mobile alignment → header/body spacing.

Do not scatter a text field and its typography controls across unrelated setting groups.

## 7. Validation

Before completion, verify:

- every storefront-visible merchant text field uses `liquid`
- every visible text role has a color and responsive font-size control
- all `PC;PAD;M` sizes switch correctly on desktop, tablet, and mobile
- the top-header fields follow the required editor order
- top-header subtitle appears once in the selected position
- PC/PAD and mobile top-header alignment settings affect the entire header
- blank Liquid content does not output empty wrappers
- entered Liquid/HTML does not break the page or semantic wrapper
- long content wraps without overflow
- text colors still meet accessibility contrast requirements
- Liquid-setting translation limitations are disclosed when multilingual behavior matters
