# Default Module Archetypes

Use these defaults when the user provides only a short module name. The user may override any item. Apply the mandatory rules in `whalebud-component-protocol.md`, `text-content-typography.md`, and `accessibility-seo-performance.md` automatically.

## Image with benefits / 图文卖点

### Default use

- Homepage
- Product page
- Brand or landing page

### Optional section header

Provide a section-level header above the media/content body. Keep the theme-editor order exactly as follows:

1. `顶部设置` sidebar heading
2. Enable/disable header
3. Top title content → `PC;PAD;M` font size → color
4. Top subtitle content → `PC;PAD;M` font size → color
5. Top subtitle position: above the title / below the title
6. Top-header alignment for PC/PAD
7. Top-header alignment for mobile
8. Header-to-body margin: one `PC;PAD;M` input, default `48;36;24`

The two alignment controls apply to the complete top header, including title and subtitle. Tablet follows the PC alignment. Do not render the header or reserve margin when it is disabled.

### Layout

- Desktop: two-column media and content layout
- Media position: merchant can choose left or right
- Tablet: retain two columns when space permits; otherwise stack at the verified theme breakpoint
- Mobile: media first, content below
- Container mode: follow verified theme width / full width / custom width
- When theme source is available, inspect and reuse real `section`, `page-width`, `container`, `row`, or equivalent classes
- Otherwise use the isolated `whalebud-container` fallback

### Content

Section settings:

- Body eyebrow/subheading as Shopify `liquid` content
- Body heading as Shopify `liquid` content
- Body description as Shopify `liquid` content
- Primary button label as Shopify `liquid` content and a normal URL/link setting
- For every visible body text role: an independent color setting and one `PC;PAD;M` font-size setting
- Unified media type: image / uploaded video / YouTube
- Optional custom root class

Repeatable benefit blocks:

- Icon media type when media is supported: image / uploaded video / YouTube
- Icon or media fields relevant to the selected media type
- Title as Shopify `liquid` content, with block-level color and `PC;PAD;M` font size
- Description as Shopify `liquid` content, with block-level color and `PC;PAD;M` font size

Default block behavior:

- Preset creates three benefit blocks
- Allow 3–6 benefit blocks by default
- Use `block.shopify_attributes`

### Media

For the main media area:

- `media_type`: image / video / youtube
- Image mode: `image_pc`, `image_pad`, `image_m`, rendered as one `<picture>` with `<source>` elements and one fallback `<img>`
- Uploaded video mode: Shopify `video` settings for PC/PAD/M when responsive sources are useful
- YouTube mode: Shopify `video_url` settings for PC/PAD/M; never raw iframe HTML input
- Fallback order: M → PAD → PC, PAD → PC, PC → PAD → M
- Image ratio, object fit, radius, autoplay, loop, muted, controls, and cover behavior as appropriate
- JavaScript is not required for inline image/video display; add it only for modal, custom playback, or carousel behavior

### Style and layout settings

Use single responsive triple-value text inputs rather than separate PC/PAD/M fields:

- Top padding: default `80;60;40`
- Bottom padding: default `80;60;40`
- Header margin bottom: default `48;36;24`
- Column gap: default `64;40;24`
- Optional internal item gap: default `24;20;16`

Other controls:

- Per-role text colors and responsive font sizes for header, body, button, and blocks
- Media position
- Body content alignment
- Responsive top-header alignment for PC/PAD and mobile
- Media ratio
- Media radius
- Content maximum width
- Follow-theme width / full width / custom width
- Background color or color scheme
- Background media using the same image/video/YouTube contract when requested
- Background image PC/PAD/M rendered through responsive image rules
- Background position and object fit
- Optional background overlay
- Text and accent color when not using a theme color scheme
- Custom root class

### Accessibility, semantics, SEO, and performance

- If the optional section header is visible, render its title as the section heading and connect the root with `aria-labelledby`.
- When the header is disabled, the body heading becomes the primary section heading. Do not emit an `h1` by default.
- Render benefit items as a semantic list when they are peer items.
- Use headings for benefit titles only when they introduce content; otherwise use strong text.
- Use descriptive button text and a real link for navigation.
- Meaningful main media uses descriptive alt text; decorative background media uses empty alt text.
- Static image-with-benefits output uses no JavaScript.
- Put static CSS in `{% stylesheet %}` or a theme asset and per-instance values in root CSS variables.
- Reserve media space with intrinsic dimensions or `aspect-ratio`.
- Use responsive `srcset`/`sizes`; lazy-load only when the module is below the fold.
- Do not inject meta tags, canonical tags, or JSON-LD from this section.
- YouTube uses a lazy iframe or accessible click-to-load facade; do not load the player when another media type is selected.

### Namespace

Use only the `whalebud-` prefix:

- `whalebud-image-benefits`
- `whalebud-image-benefits__header`
- `whalebud-image-benefits__media`
- `whalebud-image-benefits__content`
- `whalebud-image-benefits__benefit`

### Interaction

No JavaScript by default. Use CSS Grid/Flexbox and responsive media queries. Add JavaScript only for an explicitly requested interaction.

## Logo list

- Repeatable logo blocks
- Optional header using the standard title-first field order, top-subtitle position, responsive PC/PAD + mobile alignment, and responsive header margin contract
- Optional image/video/YouTube media only when meaningful; normal logos remain responsive images
- Grid on desktop, smaller grid or horizontal overflow on mobile depending on logo count
- No JavaScript unless a true carousel is requested
- Configurable logo width, gap, grayscale/opacity, background, responsive spacing, theme width, and custom class
- Use `whalebud-logo-list` namespace

## FAQ

- Repeatable question/answer blocks
- Optional standard section header
- Native `details`/`summary` by default
- Optional first-item-open setting
- JavaScript only when exclusive-open behavior is specifically required
- Background, width, radius, borders, responsive spacing, and custom class
- Use `whalebud-faq` namespace

## Statistics

- Repeatable number/label/description blocks
- Optional standard section header
- Responsive grid
- No animated counter by default
- Counter JavaScript only when requested, with reduced-motion and theme-editor handling
- Use `whalebud-statistics` namespace

## Timeline

- Repeatable date/title/text/media blocks
- Media fields follow the unified image/video/YouTube protocol
- Desktop vertical or alternating timeline
- Mobile single-column timeline
- No JavaScript by default
- Use `whalebud-timeline` namespace

## Comparison table

- Optional standard section header
- Section-level column headings where practical
- Repeatable row blocks
- Horizontal overflow wrapper on narrow screens
- Sticky first column only when it can be implemented accessibly
- No JavaScript by default
- Use `whalebud-comparison` namespace

## Trust badges / selling points

- Optional standard section header
- Repeatable icon/title/text blocks
- Media-capable icons follow the unified media protocol only when requested; simple image/SVG icons remain preferred
- Responsive grid
- Avoid fake guarantees, fake scarcity, or unverifiable claims
- No JavaScript by default
- Use `whalebud-trust` namespace

## Simple carousel

- Optional standard section header
- Slides may use image, uploaded video, or YouTube through the unified media protocol
- Inspect whether the theme already has a carousel library and lifecycle
- Reuse a verified existing library when appropriate
- Otherwise prefer a small vanilla implementation
- Support multiple instances, editor re-rendering, block selection, cleanup, keyboard controls, and reduced motion
- Use `whalebud-carousel` namespace

## Announcement bar

- Static message and link by default
- Multiple messages become blocks
- Rotation requires JavaScript and lifecycle handling
- Never add fake urgency or countdown claims without merchant-provided content
- Use `whalebud-announcement` namespace
