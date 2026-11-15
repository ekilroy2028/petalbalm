# Petal & Balm — Responsive Layout System (Module 3) and Media & Typography (Module 4)
 
Websites selling different types of custom lipstick.
 
- **Author:** Elizabeth Kilroy
- **Repository:** https://github.com/ekilroy2028/petalbalm
- **Published preview:** https://ekilroy2028.github.io/petalbalm/test.html
 
## Files
 
| File | Purpose |
| --- | --- |
| `css/styles.css` | The one stylesheet for the whole site, split into cascade layers. |
| `test.html` | Pattern library: every component in the main theme, then in the seasonal theme. Used for the width, focus and print checks. |
| `shop.html` | The first real page built on the system: featured product, filters beside a product grid, and a seasonal teaser. |
| `img/products/` | Product photos in WebP and JPEG, square and portrait, at four widths (Module 4). |
| `tools/export_images.py` | Turns a high-resolution photo into the files in `img/products/` (Module 4, section 9). |
| `source/` | Original PSDs. Not linked from any page; add to `.gitignore` if the repository should stay small. |
| `README.md` | These notes. |
 
To view the pages, keep the HTML files next to the `css` and `img` folders and open them in a browser.
 
This is a foundation, not the final visual design. Later modules will extend it, and colors and fonts may change after the full site is reviewed.
 
---
 
## 1. Layer and order strategy
 
The stylesheet uses cascade layers, declared once at the top:
 
```css
@layer tokens, base, layout, components, states, utilities, overrides, print;
```
 
A later layer always wins over an earlier one, no matter how specific the selectors are. That means:
 
- Selectors can stay short (mostly one class), because I don't need extra specificity to win.
- The file uses no `!important` and no ID selectors.
- Each kind of rule has one obvious home.
| Layer | What goes here |
| --- | --- |
| `tokens` | Custom properties only: brand colors, seasonal colors, type, spacing, layout sizes, shape, focus. |
| `base` | Reset and plain HTML elements (`body`, headings, links, images). |
| `layout` | Placing things on the page: `.container`, `.section`, `.grid`, `.split`, `.row`, `.shop-layout`. |
| `components` | Repeated patterns: skip link, button, header/nav, page intro, card slot, card, shop filters, swatch, comparison table, form field, FAQ, footer. |
| `states` | Hover, focus-visible, current page, menu open, disabled, invalid field. Comes after components so a state always beats a component's normal look. |
| `utilities` | Single-job classes that should win over components: `.visually-hidden`, `.flow`, `.measure`, `.text-center`. |
| `overrides` | Documented one-offs only. Currently one: on the contact page, the form is centered when it stacks above the FAQ. It needs no media query, because when the form sits beside the FAQ its column is narrower than `--max-form` and the auto margins have no effect. |
| `print` | Last, so print rules beat everything. |
 
## 2. Responsive layout system
 
The layout is built so that content decides when things change, not device sizes. Most components need no breakpoint at all.
 
### Logical properties
 
The stylesheet uses `inline`/`block` properties (`padding-inline`, `margin-block-start`, `inset-inline-start`, `max-inline-size`, `text-align: start`) instead of left/right/top/bottom, so the layout would still work in a right-to-left language.
 
### Page width
 
`.container` uses `padding-inline: max(var(--gutter), (100% - var(--max-page)) / 2)` instead of a fixed width. Content never goes wider than 1200px, and the same element can still carry a full-width background (header, footer, seasonal section) without an extra wrapper. `--gutter` is fluid, from 1rem on phones to 2rem on wide screens.
 
### Intrinsic grids
 
| Pattern | Rule | Behavior |
| --- | --- | --- |
| Product grid (`.grid`) | `repeat(auto-fill, minmax(min(var(--card-min), 100%), 1fr))` | As many 15rem columns as fit. `auto-fill` keeps empty tracks, so a short last row doesn't stretch one card across the page. `min(…, 100%)` stops a card overflowing a very narrow screen. |
| Split (`.split`) | `repeat(auto-fit, minmax(min(var(--split-min), 100%), 1fr))` | Two halves when both fit at 24rem, otherwise stacked. `auto-fit` lets a stacked half fill the row. A heading inside the split spans both columns. |
| Shop filters (`.filters`) | `repeat(auto-fit, minmax(min(9rem, 100%), 1fr))` | The Tint and Scent groups sit side by side when they fit, one column in the narrow sidebar. |
| Shop layout (`.shop-layout`) | `fit-content(var(--sidebar-max)) minmax(0, 1fr)` from 52em | The filter column is only as wide as its labels (up to 15rem); the products take the rest. Below 52em the filters sit above the products. |
 
### Breakpoints
 
Media queries use `em`, so they follow the user's font size, and each value was measured from the content:
 
- **50em:** the logo (about 15em) and all six nav links (about 30em) fit on one line with gaps and gutters. I measured 47.5em and added room for a scrollbar and font differences. Below this, the links collapse behind the Menu button.
- **52em:** the shop filters (15rem) fit beside a product grid that still holds two 15rem cards plus gaps.
Custom properties can't be used in media queries, so both values are listed in a comment in the `tokens` layer.
 
### Subgrid card alignment
 
In supporting browsers, each card in `.grid` spans four rows of the grid and uses `grid-template-rows: subgrid`. The image, name, details line and buy row line up across a whole row, even when one product name wraps (for example, "Berry Bloom Tinted Balm with Shea" on the shop page). It's wrapped in `@supports`. Without subgrid, the card is a flex column and `margin-block-start: auto` still pushes the buy row to the bottom.
 
### Container query
 
`.card-slot` is a size container (`container: card-slot / inline-size`). A card inside a slot takes its layout from the slot's width, not the screen's:
 
- Slot under 34rem: image on top, text below.
- Slot 34rem or wider: image beside the text.
The featured product on the shop page uses this, and `test.html` shows the same card in a narrow slot and a wide slot side by side. Cards in `.grid` are not in slots, because an element can't be both a size container and a subgrid, so the two techniques are kept apart.
 
### Fluid type and spacing
 
The hero heading, the two largest spacing steps, the gutter and the logo height use `clamp()`, so they grow smoothly with the screen instead of jumping at a breakpoint.
 
### User preferences
 
- `prefers-reduced-motion: no-preference`: smooth scrolling and short color transitions are only added for people who haven't asked for reduced motion.
- `prefers-contrast: more`: borders and muted text switch to the full text color in both themes, links get a thicker underline, and cards get a visible outline.
## 3. Token decisions
 
All reusable values live in the `tokens` layer and are named by **job, not appearance**. For example, I use `--color-accent` rather than `--berry`, so the name stays correct if the color changes.
 
- **Color:** `--color-bg`, `--color-surface`, `--color-text`, `--color-muted`, `--color-accent`, `--color-on-accent`, `--color-border`, `--color-focus`, `--color-error`, `--color-swatch-outline`, `--color-image-bg`.
- **Type:** `--font-heading` (Italiana, for the logo and headings only, because it is slim and decorative) and `--font-body` (DM Sans). Five size steps run from `--text-s` to `--text-2xl`, and the hero size uses `clamp()` so it is 2rem on phones.
- **Spacing:** five steps, `--space-xs` to `--space-xl` (the two largest are fluid), plus `--gutter` for page edges.
- **Layout sizes:** `--card-min`, `--split-min` and `--sidebar-max`, the smallest comfortable width of each kind of content.
- **Shape and sizes:** `--radius-s/m/round`, `--max-page`, `--max-form`, `--max-text`, `--logo-height`, and `--tap-min: 44px` for touch targets.
- **Focus:** `--focus-width` and `--focus-offset`, used by every focus ring.
### Component-level scopes
 
Two components define their own tokens. Variants and states change the token, not the property:
 
- **`.btn`:** `--btn-bg` and `--btn-fg`. The outline variant and the hover/focus state only swap these values.
- **`.swatch`:** `--swatch-color`. Each shade modifier (`.swatch--pink`, etc.) is one line.
### The seasonal theme, and why some names appear twice
 
The color names (`--color-bg`, `--color-accent`, …) are set in **two places on purpose**:
 
1. In `:root`, they hold the **regular brand colors** (cream, blush, berry).
2. In `.theme-seasonal`, the same names are given the **seasonal colors** (currently Halloween: plum, midnight, lavender).
This is not a conflict. Components only ever use the main names, such as `var(--color-accent)`, and the browser uses the value from the nearest place it is set. So the same `.btn` is berry on regular pages and lavender in the Halloween section, with no extra CSS.
 
**How the browser chooses:**
 
- Inside an element with `class="theme-seasonal"`, it uses the seasonal color.
- Everywhere else, it uses the regular color from `:root`.
- If a color is **not** set in `.theme-seasonal`, the seasonal section uses the regular color from `:root` for it. Anyone adding a new color token to `:root` must also add it to `.theme-seasonal` if it should change for the season.
`.theme-seasonal` is the only place seasonal colors are written. To change seasons (for example, from Halloween to 4th of July), only the values in that block change. The class can go on `<body>` for a full seasonal page, or on one section, as in `test.html` and `shop.html`.
 
### Contrast (AC2)
 
Text needs 4.5:1, and borders and focus rings need 3:1. Recheck these after any color change.
 
| Pair | Main theme | Halloween theme |
| --- | --- | --- |
| Text on background | 15.5:1 | 14.8:1 |
| Muted text (main: on surface; Halloween: on bg) | 6.1:1 | 9.4:1 |
| Button text on accent | 8.1:1 | 7.6:1 |
| Accent / focus ring on background | 8.1:1 | 7.6:1 |
| Border on background | 3.6:1 | 4.8:1 |
| Error text on background | 7.4:1 | 10.1:1 |
 
## 4. Naming approach
 
- **Components** use a block name with BEM-style modifiers and elements: `.btn` and `.btn--outline`, `.swatch` and `.swatch--pink`, `.card` and `.card__title`, `.card-slot` and `.card-slot--narrow`, `.field` and `.field__error`.
- **Layout classes** describe the arrangement, not the content: `.grid`, `.split`, `.row`, `.shop-layout`.
- **Utilities** describe their one job: `.visually-hidden`, `.measure`.
- **Page classes** (`.page-contact`) are used only in the `overrides` layer.
- **Tokens** are named by job (see section 3).
## 5. Refactoring evidence
 
| # | Before | After | Why |
| --- | --- | --- | --- |
| 1 | A missing `}` left `@layer tokens` open, so every other layer was nested inside it. Rules placed directly in `tokens` outranked its nested layers, so the print colors never applied. | Closed `tokens` after the seasonal block, and removed the stray `}` at the end of the file. All eight layers are now top level, in the declared order. | The cascade strategy only works if the layers are in the declared order. |
| 2 | The seasonal theme defined separate `--color-ts-*` values, but no component read them, so the Halloween section looked like the main theme. | `.theme-seasonal` now sets the same token names as `:root`, with seasonal values. | Components update automatically, and there is one place per theme to change colors. |
| 3 | Error colors were `#ff002b` (about 3.8:1 on cream, failing AC2) and `#00ff0d` (green, which reads as "success"). | `#A3122A` (7.4:1 on cream) and `#FFB4C2` (10.1:1 on plum). | Readable, and still clearly an error color. |
| 4 | The disabled button changed color on hover. | `.btn:not(:disabled):hover`. | A disabled button should not look clickable. |
| 5 | If the phone menu was opened and the window widened, the `states` rule `display: block` broke the desktop nav. | The "menu open" rule now applies only below the nav breakpoint, `(width < 50em)`. | States should not override layout outside the size they are meant for. |
| 6 | A copy of the contact-page override had been pasted into the `states` layer in place of the menu rule, with an extra `}`. The menu could not open, the extra `}` made the browser drop the whole `utilities` layer, and the focus and invalid-field rules ended up outside every layer. | Removed the duplicate block and the extra `}`, and restored the menu rule. The contact-page rule now lives only in `overrides`. | One home per rule, and every layer works as declared. |
| 7 | The scrollable table wrapper was a `<figure>`. | `<section class="table-wrap" tabindex="0" aria-labelledby="compare-heading">`, labelled by a visually hidden heading. | A labelled, focusable region lets keyboard users reach and scroll the table. |
| 8 | Breakpoints were set in px at device sizes (600px and 1024px). | Two `em` breakpoints measured from the content: 50em (nav) and 52em (shop filters). | Breakpoints follow the user's font size and change only where the content needs it. |
| 9 | Fixed column counts were set for each screen size. | Intrinsic grids with `auto-fill`, `auto-fit`, `minmax()` and `fit-content()`. | Columns reflow on their own, so most components need no media query. |
| 10 | Physical properties (left/right/top/bottom). | Logical properties (`inline`/`block`). | The layout works in any writing direction. |
| 11 | Card titles in the demo slots are `<h4>`, which the base heading rule (`h1, h2, h3`) didn't cover, so they showed in bold DM Sans. | `.card__title` now sets the heading font, weight and line height itself. | A card looks the same whatever heading level it uses. |
 
## 6. Browser checks
 
Checked on `test.html` and `shop.html` in Chrome on macOS, using DevTools responsive mode for the width checks. Zoom and print were checked with responsive mode off, and the preference checks used the macOS accessibility settings.
 
| # | Check | What to look for | Result |
| --- | --- | --- | --- |
| 1 | Narrow (360px) | One-column cards; logo and Menu button on one line; Menu opens the nav; the table scrolls on its own and the Shade column stays pinned; both container-query demo cards stacked; no sideways page scroll. | Pass (`m3-01`, `m3-02`) |
| 2 | Medium (768px) | Two-column cards; Menu button still shows; form centered above the FAQ; shop filters above the products; featured card shows image beside text (its slot is wider than 34rem). | Pass (`m3-03`, `m3-04`) |
| 3 | Nav breakpoint (800px) | At 799px the Menu button shows; at 800px it disappears and all six links sit in one row. | Pass |
| 4 | Shop breakpoint (832px) | At 831px the filters are above the products; at 832px they move beside the grid. | Pass |
| 5 | Split (861px) | Form and FAQ go side by side at exactly 861px: two 24rem columns plus the fluid gap and gutters. Below that they stack. | Pass |
| 6 | Wide (1200px) | test.html: three cards with an empty fourth track (`auto-fill` keeps it, so cards don't stretch). shop.html: filters beside a three-column grid. Content stops at 1200px. | Pass (`m3-05`, `m3-06`) |
| 7 | Subgrid | On `shop.html`, the long "Berry Bloom…" name wraps, and the price rows in that row of cards still line up. | Pass (`m3-05`) |
| 8 | Menu then resize | Opened the menu at 360px, then widened to 1200px: the nav shows as a normal row, not a stacked list. | Pass |
| 9 | 200% zoom / reflow | Browser zoom at 200%: all text and components double in size, nothing is cut off, and the page does not scroll sideways. On my wide display the zoomed page still has more than 50em of room, so the nav correctly stays in one row; on a narrower window it collapses to the Menu button. | Pass (`m3-09`) |
| 10 | Keyboard focus, main theme | Tabbing from the top: the skip link appears first; every link, button, field, summary and the table get a berry ring. A focused button also turns dark. | Pass (`m3-07`) |
| 11 | Keyboard focus, seasonal | In the Halloween section, the focus ring is lavender and clearly visible on plum. | Pass (`m3-08`) |
| 12 | Current page | "Shop" is bold with a thick underline (not color alone). | Pass (`m3-05`) |
| 13 | Invalid field | No errors on load. After typing in Name and clearing it, a red border and "! Enter your name." appear. | Pass |
| 14 | Disabled button | Faded, shows the not-allowed cursor, and does not change on hover. | Pass |
| 15 | Print preview | Black on white, including the Halloween section; header, footer, buttons and form hidden; swatch colors print; cards and table not split. (The printer's "Black and white" setting grays the swatches; with "Color" they print correctly.) | Pass (`m3-10`, `m3-11`) |
| 16 | Preference: `prefers-contrast: more` | With macOS **Increase contrast** on, cards get a dark outline and muted text ("Strawberry", "Cherry") switches to the full text color. | Pass (`m3-12`) |
| 17 | Preference: `prefers-reduced-motion` | With macOS **Reduce motion** on, button colors change instantly. With it off, they fade over 150ms. | Pass |
| 18 | Fallback: no subgrid | In DevTools, unticked the four declarations in the `@supports (grid-template-rows: subgrid)` rule on a shop card. The card falls back to a flex column: price and button still sit at the bottom and still line up with the neighboring card; only the details line under the long name sits lower. | Pass |
 
### What testing found
 
- **Split breakpoint:** the README said "about 860px." Measuring showed the exact switch is 861px, so the row above now says that.
- **Testing method:** in DevTools responsive mode, Chrome's page zoom (Cmd +) behaves like a phone pinch-zoom and only magnifies the top-left corner, which made the 768px shop page look cut off. The real page was fine. Zoom must be tested with responsive mode off.
- **Preference emulation:** my Chrome's Rendering panel did not offer `prefers-contrast`, so I used the macOS accessibility settings instead, which is closer to what a real user would do.
### Layout screenshots
 
| File | What it shows |
| --- | --- |
| `m3-01-narrow-test.png` | test.html at 360px |
| `m3-02-narrow-shop.png` | shop.html at 360px |
| `m3-03-medium-test.png` | test.html at 768px |
| `m3-04-medium-shop.png` | shop.html at 768px |
| `m3-05-wide-shop.png` | shop.html at 1200px |
| `m3-06-wide-test.png` | test.html at 1200px |
| `m3-07-focus-main.png` | Berry focus ring on a button |
| `m3-08-focus-seasonal.png` | Lavender focus ring in the Halloween section |
| `m3-09-zoom-200.png` | test.html at 200% browser zoom |
| `m3-10-print.png` | Print preview, main theme |
| `m3-11-print-seasonal.png` | Print preview, Halloween section |
| `m3-12-contrast-more.png` | Cards with `prefers-contrast: more` |
 
![test.html at 360px: one column, Menu button, both slot cards stacked](screenshots/m3-01-narrow-test.png)
 
![shop.html at 360px: filters above one column of cards](screenshots/m3-02-narrow-shop.png)
 
![test.html at 768px: two-column cards, form centered above the FAQ](screenshots/m3-03-medium-test.png)
 
![shop.html at 768px: Menu button, featured card with image beside text, filters above the products](screenshots/m3-04-medium-shop.png)
 
![shop.html at 1200px: full nav, filters beside a three-column grid, subgrid rows aligned](screenshots/m3-05-wide-shop.png)
 
![test.html at 1200px: three cards with room for a fourth](screenshots/m3-06-wide-test.png)
 
![Focused Add to bag button with a berry focus ring](screenshots/m3-07-focus-main.png)
 
![Focused Shop online button with a lavender focus ring on plum](screenshots/m3-08-focus-seasonal.png)
 
![test.html at 200% zoom: larger text, nothing cut off](screenshots/m3-09-zoom-200.png)
 
![Print preview: black on white, colored swatches, header and buttons hidden](screenshots/m3-10-print.png)
 
![Print preview of the Halloween section: black on white, colored swatches](screenshots/m3-11-print-seasonal.png)
 
![Product cards with dark outlines and dark detail text in high-contrast mode](screenshots/m3-12-contrast-more.png)

 
### Validation
 
Both HTML pages and the stylesheet were run through W3C validators after the final fixes and again on November 15, 2026 (after all Module 4 changes) (Nu HTML Checker vnu 26.11.14). The results were the same both times: no HTML errors, the CSS errors and warnings are expected because of reasons below.
 
| File | Validator | Errors | Warnings | Screenshot |
| --- | --- | --- | --- | --- |
| `test.html` | W3C Nu HTML Checker | 0 | 4 | `11-html-validator.png` |
| `styles.css` | W3C Jigsaw (CSS level 3 + SVG) | 2 | 4 | `12-css-validator.png` |
| `shop.html` | W3C Nu HTML Checker | 0 | 3 | `13-shop-html-validator.png` |
 
**HTML warnings (both pages):** every warning says the `list` role is unnecessary on `<ul>`. The role is there on purpose. Lists used for layout (product grid, swatches, footer links) have their bullets removed in CSS, and Safari with VoiceOver stops announcing a `<ul>` as a list when that happens. `role="list"` puts the list semantics back, so screen reader users still hear "list, 6 items." test.html has four of these lists and shop.html has three.
 
**Fixed during validation:** test.html had a stray `<` before a comment (`<<!--`) on line 63, which the HTML checker reported as an error. It has been removed.
 
**CSS errors:** both are for the container query: .card-slot’s container property (line 375) and @container rule (line 449). Both are valid CSS from Level 3 of the CSS Containment Module and work in current Chrome, Firefox and Safari but Jigsaw doesn’t recognise them yet. I kept them because card-slot layout depends on them (section 2): they put the product photo beside text when a card has room to do so (that’s how the featured Rose Petal card art direction works; section 9). Remove them and all errors go away but that layout breaks.
 
**Fixed during validation (Module 4):** Jigsaw rejected `line-gap-override: 0%` in the two fallback `@font-face` rules ("0 is not a line-gap-override value"), although it is valid CSS. I removed the descriptor. It only affects text with `line-height: normal`, and this stylesheet sets an explicit line height on `body`, headings and card titles, so nothing changes on the page.
 
**CSS warnings:** four lines get the note that CSS custom properties are not checked statically. That's a general limit of the validator, not a problem in the code.
 
![W3C HTML validator result for test.html: no errors, four role="list" warnings](screenshots/11-html-validator.png)
 
![W3C CSS validator result for styles.css: two container-query errors, four custom-property warnings](screenshots/12-css-validator.png)
 
![W3C HTML validator result for shop.html: no errors, three role="list" warnings](screenshots/13-shop-html-validator.png)
 
---
 
# Module 4 — Media and typography
 
Sections 8–13 cover the media and type work. Module 3 (sections 1–6) is unchanged except where a section below says so.
 
All Module 4 checks below were run on the published site.
 
## 8. Asset inventory
 
No audio, video, animation or embeds (maps, video players, social widgets) are used on these pages yet. Section 11 says how they will be handled when they are added.
 
### Images and SVG
 
| Asset | Used on | Source and license | Purpose | Optimization |
| --- | --- | --- | --- | --- |
| `source/pink_lipstick.psd`, `red_lipstick.psd`, `tan_lipstick.psd` (1200×1500, sRGB, ~8 MB each) | Not served; masters only | "Lipstick brand photo" by [Jen Vazquez](https://unsplash.com/@jenvazquezmedia) on [Unsplash](https://unsplash.com/photos/a-silver-lipstick-tube-with-coral-lipstick-n6952gZMtdI), published March 12, 2026. [Unsplash License](https://unsplash.com/license): free for commercial use, modification allowed, attribution not required (given anyway). The original lipstick is coral; I recolored the bullet in Photoshop for each shade. | Product photos for Petal Pink, Cherry Red, Honey Tan | Kept out of the published site. Exported with `tools/export_images.py` (section 9). |
| `img/products/{petal-pink,cherry-red,honey-tan}-square-{320,480,640,960}.{webp,jpg}` | Product cards on both pages; narrow and wide slots on test.html | Derived from the PSDs above | Informative: shows the shade | 1:1 crop centered on the product, WebP q78 + JPEG q80 progressive, metadata stripped. 1.5–6.9 KB WebP. |
| `img/products/{…}-portrait-{320,640,960}.{webp,jpg}` | Wide card slot (test.html) | Derived from the PSDs above | Informative | 4:5 crop for art direction. 1.5–7.5 KB WebP. |
| `source/cocoa_lipstick.psd`, `berry_lipstick.psd`, `clear_lipstick.psd` (1200×1500, sRGB) | Not served; masters only | Same Unsplash photo by Jen Vazquez, recolored (see above) | Product photos for Cocoa Brown, Berry Bloom, Clear | Exported the same way. Clear needed `--center-y 780`: its pale bullet is too close to the gray background for auto-centering, which cropped off the top. |
| `img/products/{cocoa-brown,berry-bloom,clear}-{square,portrait}-*.{webp,jpg}` | Product cards on shop.html; Cocoa Brown card on test.html | Derived from the PSDs above | Informative | Same settings as above. 1.5–6.8 KB WebP. |
| `source/blue_lipstick.psd` (1200×1500, sRGB) | Not served; master only | Same Unsplash photo by Jen Vazquez, recolored | Halloween shade (Blue) | Exported to `img/products/blue-{square,portrait}-*.{webp,jpg}` (14 files, 1.6–7.4 KB WebP). Not on a page yet: the Halloween page is a later module. |
| `source/black_lipstick.psd`, `purple_lipstick.psd` | Not used yet | Same Unsplash photo by Jen Vazquez, recolored | Halloween page (later module) | Not exported yet. |
| `img/products/petal-rose-{square,portrait}-*.{webp,jpg}` | shop.html, featured image | Copies of the Petal Pink files (same photo, same source and license) | Informative | Placeholder until Rose Petal has its own photo. Separate file names so a real photo needs only new files, not new HTML. Art-directed like the wide slot. Trade-off: at narrow widths a visitor downloads the same 1.7 KB photo twice under two names. `rose-petal.png` is no longer used and can be deleted. |
### Image credit
 
All nine lipstick images come from one photo: "Lipstick brand photo" by Jen Vazquez on Unsplash (https://unsplash.com/photos/a-silver-lipstick-tube-with-coral-lipstick-n6952gZMtdI). The Unsplash License doesn't require credit, but the site footer's "Image credits" link (`about.html#credits`) will carry it when the About page is built.
 
| Asset | Used on | Source and license | Purpose | Optimization |
| --- | --- | --- | --- | --- |
| `img/logo.svg` (563×95) | Header, every page | Temporary placeholder: the "Petal & Balm" name with an flower graphic beside it, generated with Claude (Anthropic). Will be replaced by the final brand logo. | Functional: it is the home link, so `alt="Petal & Balm home"` names the link's destination | Not run through an SVG optimizer yet (next step: SVGOMG). `width`/`height` set. |
| `img/favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Browser tab / home screen | My own design: the "Petal & Balm" name with a flower beside it | Browser UI, not page content: no alt text applies | SVG for modern browsers, ICO as the fallback, PNG for iOS home screens. Not optimized further this module. |
| `screenshots/*.png` | README only | My own screenshots | Evidence | Each has alt text in the README. |
| Shade swatches | Both pages | CSS only (`.swatch::before`), no file | Decorative circle; the shade name is visible text | Nothing to download. |
 
### Fonts
 
| Font | Designer | License | Files loaded | Size (Latin subset, WOFF2) |
| --- | --- | --- | --- | --- |
| DM Sans 400, 600, 700 | Colophon Foundry, for Google | SIL Open Font License 1.1 (free for web use, self-hosting allowed) | Google Fonts CSS2 API | 13.9 + 13.8 + 14.0 KB |
| Italiana 400 | Santiago Orozco | SIL Open Font License 1.1 | Google Fonts CSS2 API | 9.9 KB |
 
License confirmed from the `@fontsource/dm-sans` and `@fontsource/italiana` package metadata (OFL-1.1). The four font files (about 52 KB) now weigh more than all the product images on shop.html at 1x (about 5 KB for the three optimized ones), so fonts are the bigger performance cost (section 10).
 
## 9. Responsive images and art direction
 
### Formats
 
These are smooth studio photos with no transparency.
 
- **PNG** (current site files) is lossless and the wrong format for photos. The 600×600 Petal Pink crop saved as an optimized PNG is **203 KB**; the 640×640 WebP is **3.9 KB**.
- **WebP** is the main format, supported by every current browser.
- **JPEG** is the `<img>` fallback for anything older.
- **AVIF was tested and rejected.** At quality 55 it was *larger* than WebP at every width on these photos (for example 6.2 KB vs 3.9 KB at 640px). Smooth gradients compress so well in WebP that AVIF's fixed overhead wins nothing. `tools/export_images.py --avif` re-runs the comparison for future photos.
### Dimensions and `srcset`/`sizes`
 
Widths 320, 480, 640, 960 cover 1x–3x screens. Nothing larger: the biggest a card image ever renders is 471 CSS px (one column, just under 34em), and 960 covers that at 2x.
 
The `sizes` values were measured, not guessed. I rendered both pages in Chromium at 12 widths from 400 to 1600px and recorded the image's real width:
 
| Layout | Measured image width | `sizes` value |
| --- | --- | --- |
| One column (under 34em) | up to 471px | `calc(100vw - 4.5rem)` |
| Two columns (34em–52em) | 212–330px | `calc(50vw - 4rem)` |
| 52em and wider | 209–305px | `19rem` (304px) |
| Narrow slot | 288px | `18rem` |
 
The first version used `calc(50vw - 3rem)`, which made a 768px phone at 2x load the 960w file (21.9 KB of product images on test.html). The measured value loads 640w (12.2 KB).
 
### Art direction
 
The wide card slot on test.html uses `<picture>` with two compositions:
 
- **Stacked** (slot under 34rem): a **square** crop. It sits above the text, so a tall image would push the name and price far down a phone screen.
- **Beside the text** (slot 34rem+): a **4:5 portrait** crop. It shows the whole tube with more air, and the card has room for the height.
The layout switch is a container query, but `<source media>` can only test the viewport. The slot fills the page width, so it reaches 34rem when the viewport is about 36.7em (0.96 × viewport − 19.2px ≥ 544px, from the fluid gutter). The source switches at `37em`. In the small window where they disagree, CSS sets the box shape and `object-fit: cover` crops the photo to fit, so it is never stretched.
 
**Grid cards use one composition everywhere** (square) and don't need `<picture media>`: every card shows the image above the text at the same 1:1 ratio, and the product is centered with even margins, so the same crop reads well from 209px to 471px. They use `<picture>` only to offer WebP with a JPEG fallback.
 
The featured Rose Petal card on shop.html uses the same art direction (its `petal-rose-*` files are currently copies of the Petal Pink photo). Measured: 360px gets the 278×278 square, 768px and 1200px get the 288×360 portrait, CLS 0 at every width.
 
### Loading
 
- Grid and slot images: `loading="lazy"` and `decoding="async"`.
- Featured Rose Petal image (likely the Largest Contentful Paint on shop.html): eager, with `fetchpriority="high"`.
## 10. Typography system and font loading
 
### Type system
 
| Token | Size | Used for | Font |
| --- | --- | --- | --- |
| `--text-s` | 0.875rem (14px) | Swatch labels, tags, footer, errors | DM Sans |
| `--text-m` | 1rem (16px) | Body | DM Sans |
| `--text-l` | 1.5rem (24px) | h3, card names, logo text | Italiana |
| `--text-xl` | 2rem (32px) | h2 | Italiana |
| `--text-2xl` | `clamp(2rem, 1.3rem + 3vw, 3.5rem)` | h1 | Italiana |
 
- **Italiana only at 24px and up.** Its strokes are very thin and it has one weight, so it is never used for body text, labels or buttons.
- **Line height:** 1.6 for body text, 1.2 for headings (large text needs less).
- **Line length:** `--max-text: 65ch` on the page intro and `.measure`.
- **Wrapping (new):** `text-wrap: balance` on headings and `text-wrap: pretty` on paragraphs and list items, so headings don't end with one word on a line. Browsers without support ignore it.
- **Zoom:** every size is in `rem`, and the breakpoints are in `em`, so text and layout follow the user's font setting and browser zoom.
### Font loading
 
- Both families come from one Google Fonts request with `display=swap`, after `preconnect` to both Google origins. Google sends only the Latin subset a page needs (`unicode-range`).
- **Fallback stacks:** web font → a size-matched local font → system fonts → generic family.
- **Privacy:** Google Fonts receives each visitor's IP address. Because both fonts are OFL, they could be self-hosted from `@fontsource` with the same files, which would also remove the third-party connection. Not done yet (section 13).
### Layout-shift fix: metric-matched fallbacks (new)
 
With `font-display: swap`, text first shows in a local font and swaps when the web font arrives. If the two fonts are different widths, lines rewrap and content below moves.
 
`css/styles.css` now has two `@font-face` rules, `"DM Sans fallback"` (local Arial) and `"Italiana fallback"` (local Times New Roman), that scale the local font to match. `size-adjust` is the width ratio of the site's own body and heading text rendered in Chromium in each font; the ascent/descent overrides are the web font's metrics divided by that ratio.
 
Measured on one unwrapped line at 16px:
 
| Font | Width | Line box height |
| --- | --- | --- |
| DM Sans (web font) | 868.0px | 21px |
| Arial, unadjusted | 831.5px (−4.2%) | 17px |
| **DM Sans fallback** | **866.5px (−0.2%)** | **21px** |
| Italiana (web font) | 499.3px | 19px |
| Times New Roman, unadjusted | 482.6px (−3.3%) | 17px |
| **Italiana fallback** | **501.0px (+0.3%)** | **19px** |
 
Georgia stays later in the heading stack, but it is no longer the first fallback: it is noticeably wider than Italiana, and the measured Times face is a much closer match. (Georgia isn't installed in the test environment, so I couldn't measure it directly.) On a device with neither Arial nor Times, `local()` finds nothing, the matched face is skipped, and the next font in the stack is used, as before. Browsers that don't support the override descriptors use the local font unadjusted.
 
## 11. Alt text and media accessibility
 
| Image | Decision | Alt text |
| --- | --- | --- |
| Product photos (grid and slots) | Informative. The product name is the heading right after the image, so the alt doesn't repeat it; it describes what only the photo shows. | e.g. "Bright pink balm, uncapped in a silver tube, with the cap lying beside it" |
| Cocoa Brown, Berry Bloom, Clear | Informative, same pattern | "Warm brown balm…", "Deep berry-red balm…", "Pale, nearly colorless balm…" |
| Rose Petal (placeholder photo) | Informative. The alt describes the photo actually shown (a copy of the Petal Pink photo), not the product name, so it stays accurate while the placeholder is in use. Update it when the real photo arrives. | "Bright pink balm, uncapped in a silver tube, with the cap lying beside it" |
| Logo | Functional (link to home) | "Petal & Balm home" |
| Swatches | CSS decoration next to visible text | none needed |
| Favicons | Browser UI | none applies |
 
Changed in test.html: "Pink Balm" and "Red Balm" didn't describe the photo, and the note about `loading="eager"` was a leftover comment pasted onto the same line as the `<img>`; it has been removed.
 
**SVG:** the logo is an `<img src="…svg">`, so its alt text is its accessible name and nothing inside the SVG is read. Inline SVG icons, if added later, get `aria-hidden="true"` when next to visible text, or `role="img"` plus `<title>` when they stand alone.
 
**Audio, video, animation and embeds:** none on these pages. Rules for when they are added:
 
- **Video:** `controls`, no autoplay with sound, `<track kind="captions">`, a text transcript link, and a poster image with `width`/`height`.
- **Audio:** `controls` and a transcript.
- **Animation:** only inside `prefers-reduced-motion: no-preference`, as the existing transitions are.
- **Embeds** (for example a map on Where to Buy): an `<iframe title="…">`, `loading="lazy"`, a fixed `aspect-ratio`, and the store addresses as plain text, so the information doesn't depend on the map.
## 12. Layout stability and testing evidence
 
### How space is reserved
 
- Every product `<img>` has `width`/`height`, and `.card__img` sets `aspect-ratio`. The 4:5 `<source>` elements carry their own `width`/`height`.
- `--color-image-bg` fills each image box while it loads.
- The logo has `width`/`height`; swatches are CSS-only.
- Fonts: metric-matched fallbacks (section 10).
### Automated checks (scripted Chromium; see section 7, AI disclosure)
 
Pages served from a local web server. Product images were scrolled into view so lazy images loaded. CLS is the browser's own `layout-shift` total.
 
| Page | Viewport | Files chosen | Product image bytes | CLS |
| --- | --- | --- | --- | --- |
| test.html | 360px @1x | square-320.webp | 3.4 KB | 0.0000 |
| test.html | 360px @3x | square-960.webp | 13.8 KB | 0.0000 |
| test.html | 768px @2x | square-640.webp; wide slot portrait-640.webp | 12.2 KB | 0.0000 |
| test.html | 1200px @1x | square-320.webp; wide slot portrait-320.webp | 5.2 KB | 0.0000 |
| test.html | 1200px @2x | square-640.webp; portrait-640.webp | 12.2 KB | 0.0000 |
| shop.html | 360px @1x | square-320.webp | 4.9 KB | 0.0000 |
| shop.html | 768px @2x | square-640.webp | 11.5 KB | 0.0000 |
| shop.html | 1200px @2x | square-640.webp | 11.5 KB | 0.0000 |
| test.html | 768px @2x, throttled (400 ms latency, 400 kbit/s) | as above | — | 0.0000 |
 
- The wide slot shows the portrait crop at 768px and 1200px (288×360) and the square at 360px (288×288).
- The PNG images that were missing in the test environment still kept their full square box, so a slow or failed image doesn't move anything either.
- **Font swap:** with the font files held back until the page had rendered, then released, no section moved on shop.html at 360, 768 or 1200px, before or after the fallback change. These short texts happen to keep the same line count either way. The width match above is what protects longer text, such as future product descriptions.
### Manual checks
 
| # | Check | How | Result |
| --- | --- | --- | --- |
| 19 | Slow network | DevTools → Network → "Slow 4G", cache disabled, reload the published shop.html | Pass. Every image box appeared at its full size and stayed put; the photos filled in as they arrived, and nothing moved from its spot. (`m4-01`) |
| 20 | Layout shift | Lighthouse (mobile, navigation) on the published shop.html | **CLS 0.** LCP 2.8 s, FCP 2.7 s, Speed Index 2.7 s. Scores: Performance 67, Accessibility 100, Best Practices 100, SEO 91. Total Blocking Time was 1,200 ms, but the page has no JavaScript, and Lighthouse warned that Chrome extensions affected the run, so that number reflects my extensions, not the site. The featured Rose Petal image is the largest element in the first view, which is why it loads with `fetchpriority="high"`. (`m4-02`) |
| 21 | Image choice | Which file the browser picks at each width and pixel density | Covered by the automated Chromium checks above (file names recorded per width). Not repeated in Firefox or Safari. |
| 22 | 200% zoom | Responsive mode off, Cmd + to 200%, scroll the published shop.html | Pass. All text and photos scaled up and stayed readable; nothing was cut off or overlapping, and there was no sideways scrolling. (`m4-03`) |
| 23 | Alt text | Chrome DevTools → Inspect the featured image → Accessibility pane, on the published shop.html | Pass. Computed Name: "Bright pink balm, uncapped in a silver tube, with the cap lying beside it", taken from `alt`; Role: image. The pane also showed the browser loaded `petal-rose-portrait-640.webp`, confirming the art-directed WebP portrait on a wide screen. (`m4-05`) |
| 24 | Fonts blocked | DevTools → Network: blocked the `fonts.gstatic.com` domain and reloaded the published shop.html. All seven font files showed "(blocked:devtools)", 0.0 kB. | Pass. The page showed the fallback fonts; all text stayed readable and the layout looked the same. (`m4-04`) |
| 25 | Validators | Nu HTML Checker on both pages; Jigsaw on styles.css | Pass. shop.html 0 errors, 3 warnings; test.html 0 errors, 4 warnings (all the intentional `role="list"`). styles.css: 2 errors (container query, expected) and 4 custom-property warnings. Two `line-gap-override` errors were fixed (section 6). (`11`, `12`, `13`) |
 
### Screenshots
 
| File | What it shows |
| --- | --- |
| `m4-01-slow-network.png` | shop.html loading on Slow 4G: image boxes already full size |
| `m4-02-lighthouse.png` | Lighthouse (mobile): CLS 0, LCP 2.8 s, Accessibility 100 |
| `m4-03-zoom-200.png` | shop.html at 200% browser zoom |
| `m4-04-fonts-blocked.png` | DevTools: all seven font files blocked, page on fallback fonts |
| `m4-05-alt-text.png` | Accessibility pane: the featured image's name comes from its alt text |
| `m4-06-shop-360.png` | shop.html at 360px: square featured image, one column of cards |
| `m4-07-shop-768.png` | shop.html at 768px: portrait featured image, two columns |
| `m4-08-shop-768-featured.png` | Close-up of the featured card at 768px: 4:5 portrait beside the text |
| `m4-09-shop-1200.png` | shop.html at 1200px: filters beside a three-column grid |
| `m4-10-test-1200.png` | test.html at 1200px: swatches and product cards |
| `m4-11-test-768.png` | test.html at 768px: narrow slot square, wide slot portrait |
 
![shop.html loading on a throttled connection, with every image box already at full size](screenshots/m4-01-slow-network.png)
 
![Lighthouse mobile report: Performance 67, Accessibility 100, Best Practices 100, SEO 91, CLS 0](screenshots/m4-02-lighthouse.png)
 
![shop.html at 200% zoom: larger text, nothing cut off](screenshots/m4-03-zoom-200.png)
 
![DevTools Network panel: seven font files with the status blocked by DevTools](screenshots/m4-04-fonts-blocked.png)
 
![DevTools Accessibility pane: Name "Bright pink balm, uncapped in a silver tube…" from the alt attribute](screenshots/m4-05-alt-text.png)
 
![shop.html at 360px: Rose Petal as a square above its text, then one column of six photographed product cards](screenshots/m4-06-shop-360.png)
 
![shop.html at 768px: Rose Petal as a tall photo beside its text, product cards in two columns](screenshots/m4-07-shop-768.png)
 
![Featured Rose Petal card at 768px: tall 4:5 photo on the left, name, description, price and button on the right](screenshots/m4-08-shop-768-featured.png)
 
![shop.html at 1200px: filters in a column beside three columns of product cards](screenshots/m4-09-shop-1200.png)
 
![test.html at 1200px: shade swatches and three product cards with photos](screenshots/m4-10-test-1200.png)
 
![test.html at 768px: narrow slot with a square photo, wide slot with a tall photo beside the text](screenshots/m4-11-test-768.png)
 
## 13. Module 4 limitations and next steps
 
- Rose Petal, the featured image, uses copies of the Petal Pink photo (`petal-rose-*`), so the photo doesn't match its "sheer rose tint" description. When it has its own photo: `python tools/export_images.py source/<file> petal-rose` overwrites the copies with no HTML change; then update the alt text.
- **Content check:** the photos show bullet lipsticks, but the copy says lip balm, and Petal Pink is listed as "Sheer pink" while the photo is a bright, opaque pink. The photos, the product copy, or the alt text should be brought into line, or the photos labeled as placeholders.
- The photo backgrounds are cool gray; `--color-image-bg` (light lilac) shows briefly before each image loads. A gray closer to the photos would make the swap less visible.
- Fonts: DM Sans 600 is used only for buttons and labels. Using 700 instead would remove one 14 KB file. Self-hosting would remove the Google connection.
- test.html links its pink card to `product-pink.html`, while shop.html uses `product-petal-pink.html`.
## Known limitations and next steps (Module 3)
 
- The outline button's border stays the accent color on hover while its fill changes. A `--btn-border` component token would let the hover state change it too.
- Print resets the text, background, surface, muted, swatch-outline and image-background colors. Accent, border and error colors are not reset, so they could print faintly on a seasonal page if those elements are shown in print later.
- `.theme-seasonal` doesn't set `--color-image-bg`, so a product card placed inside a seasonal section would keep the light lilac behind its image.
- The shop filters are static for now; filtering the grid will need JavaScript in a later module.
- The nav and footer link to pages (home, Halloween, about, where to buy, contact, product pages) that will be built in later modules, so those links don't work yet.
 
## 7. AI disclosure
 
**Tool:** Claude (Anthropic), used during this assignment.
 
- **Purpose:** to review my finished CSS and test page against the rubric, find bugs, suggest fixes, and help proofread these notes.
- **Output considered:**
  - Suggested code fixes, explanatory comments about the repeated token names.
  - A first review that found the unclosed layer, the unused seasonal tokens, and the error-color contrast failure.
  - A second review that found the misplaced block in the `states` layer, which broke the menu and dropped the utilities layer.
  - A third review that compared the Module 3 stylesheet with this README, found that the breakpoints and browser checks still described the older px version, and rechecked the contrast ratios from the hex values.
- **What I changed or decided:** I decided to have `.theme-seasonal` reuse the main token names instead of separate `--color-ts-*` names, and asked for comments explaining that anything outside the seasonal section uses the regular colors.
- **Verification:** 
I opened `test.html` and `shop.html` in Chrome and Firefox and ran every check in section 6, and recorded the results myself. Along the way I found and fixed several places where the stylesheet was not linked correctly. I re-ran both W3C validators on the final files.
### Module 4
 
**Tool:** Claude (Anthropic).
 
- **Purpose:** to optimize the product photos, review the media and typography against the Module 4 rubric, and draft sections 8–13.
- **Output considered:**
  - `tools/export_images.py`, and the WebP/JPEG files it made from my three PSDs, including the comparison that showed AVIF was larger than WebP for these photos.
  - The `<picture>` markup in both pages, the measured `sizes` values, and the art-directed wide slot.
  - The `.card__media` class, needed because the container-query rule `.card > :not(.card__img)` would have moved a `<picture>` into the text column.
  - The size-matched fallback `@font-face` rules. The first values (from glyph widths) were 5% off for Italiana because they ignored kerning and capitals; they were recalibrated from text rendered in Chromium.
  - New alt text for the three photographed products.
  - The automated checks in section 12, run by Claude in headless Chromium. Claude's test environment could not reach Google Fonts, so the font tests used the same font files from `@fontsource`.
  - Drafts of sections 8–13 of this README.
- **Other AI use:** the flower graphic in the temporary header logo (`img/logo.svg`) was generated with Claude (Anthropic). It is a placeholder and will be replaced by the final brand logo.
- **What I changed or decided:** I recolored the Unsplash photo in Photoshop to make each shade (pink, red, tan, cocoa, berry, clear, blue, black and purple). I decided to use the Petal Pink photo as a placeholder for Rose Petal and made the `petal-rose` copies myself, kept my existing favicon, and kept the AI-made logo as a temporary placeholder. I made the CSS and HTML fixes in my own files line by line, and kept Claude's suggested alt text after checking that it describes what each photo shows.
- **Verification:** I ran the W3C validators on `styles.css`, `shop.html` and `test.html` until they showed only the expected results, checked both pages in Chrome, and ran Lighthouse and the four manual checks (slow network, 200% zoom, blocked fonts, alt text) myself on the published site, recording what I saw.
