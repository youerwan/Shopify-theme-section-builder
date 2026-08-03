# Schema Design Guide

## General rules

- Use valid JSON only inside `{% schema %}`.
- Use stable snake_case IDs.
- Use merchant-facing Chinese or English labels matching the user's language.
- Put global layout/style controls in section settings.
- Put repeatable content in blocks.
- Add a `presets` entry for dynamically addable sections.
- Use `block.shopify_attributes` on each block wrapper.
- Do not invent metafields, snippets, objects, or app settings.

## Default Whalebud settings

For most sections include only settings that are relevant:

- `custom_class`
- `container_mode`: theme / full / custom
- `custom_max_width`
- `padding_top`: text, default `80;60;40`
- `padding_bottom`: text, default `80;60;40`
- background color or color scheme
- optional background media contract

For an optional section header, keep this exact schema/editor order:

1. sidebar header: `顶部设置`
2. `show_header`: checkbox, label `显示顶部标题`
3. `header_title`: liquid, label `顶部主标题`
4. `header_title_font_size`: text, default `44;36;30`
5. `header_title_color`: color
6. `header_subtitle`: liquid, label `顶部副标题`
7. `header_subtitle_font_size`: text, default `16;15;14`
8. `header_subtitle_color`: color
9. `header_subtitle_position`: select, `above_title` / `below_title`
10. `header_alignment_pc`: `text_alignment`, used for PC and PAD
11. `header_alignment_m`: `text_alignment`, used for mobile
12. `header_margin_bottom`: text, default `48;36;24`

The top-header subtitle position selector belongs to the top header. Do not add `body_subtitle_position` by default. Tablet alignment inherits `header_alignment_pc`.

For responsive numeric fields, including every visible text font size, use one `PC;PAD;M` text input per property. Add help text explaining the format and unit.

## Visible content and typography settings

Follow `text-content-typography.md`. Every storefront-visible merchant-authored text field uses `liquid` by default and receives a same-scope color plus responsive font-size setting. Examples:

- `body_subtitle`, `body_subtitle_color`, `body_subtitle_font_size`
- `body_title`, `body_title_color`, `body_title_font_size`
- `body_description`, `body_description_color`, `body_description_font_size`
- `button_label`, `button_label_color`, `button_label_font_size`
- block `title`, `title_color`, `title_font_size`
- block `description`, `description_color`, `description_font_size`

Body subtitle/title order follows the module archetype by default. Only add a body-order selector when the user explicitly requests one; do not confuse it with the required top-header `header_subtitle_position`.

Do not use `liquid` for URLs, alt text, accessibility labels, custom classes, responsive numeric strings, or other structural values. Disclose that Liquid settings are not available in Translate & Adapt when multilingual translation matters.

## Media settings

Use a select named `media_type` with values:

- image
- video
- youtube

Image fields:

- `image_pc`
- `image_pad`
- `image_m`
- optional image alt override

Uploaded video fields:

- `video_pc`
- `video_pad`
- `video_m`

External video fields:

- `youtube_pc`
- `youtube_pad`
- `youtube_m`

Also include only relevant controls such as autoplay, muted, loop, controls, ratio, object fit, and radius.

## Organize comprehensive schema

Whalebud modules intentionally expose comprehensive merchant controls. Every visible text role must include content, color, and responsive font size. Keep the editor usable by grouping related content and typography with sidebar headers, using clear labels, and avoiding redundant controls. Do not generate three separate settings for PC/PAD/M when the triple-value protocol applies.


## Accessibility and semantic settings

Do not expose accessibility as a merchant on/off switch. Accessible markup is mandatory.

Use these settings only when the section genuinely needs them:

- `heading_tag`: `h2` or `h3`; default `h2`. Do not offer `h1` by default.
- `media_alt`: optional override when the Shopify image alt text is insufficient.
- `video_title`: required merchant-facing accessible title for YouTube or content video embeds.
- `video_caption` or transcript content/link when the module presents important video information.
- `prioritize_media`: optional checkbox only for sections likely to be placed above the fold; default false.

Do not add settings that allow merchants to remove focus styles, disable captions, disable reduced-motion handling, use positive tabindex, or suppress alt attributes.

## SEO settings boundary

Do not add “SEO title,” “SEO keywords,” canonical, robots, meta description, or JSON-LD settings to a normal section. Section SEO comes from visible content, semantic headings, alt text, and descriptive internal links.

Only expose a heading-tag choice when the same module may appear at different hierarchy levels. Otherwise choose the correct semantic default automatically.

## Performance-safe settings

- Keep `prioritize_media` false by default.
- Do not expose arbitrary preload or fetch-priority fields.
- Do not expose external script/CDN URLs.
- Prefer one uploaded video field. Add PC/PAD/M video variants only when the visual requirement truly needs different assets.
- A YouTube media option should include an optional Shopify-hosted poster image for click-to-load behavior.
- Keep animation, autoplay, and continuous rotation disabled by default.
