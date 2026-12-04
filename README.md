## A. Replace lines 1–26 (title, links, Files table) with this
 
# Petal & Balm — Final release (Modules 3–7)
 
A website for Petal & Balm, a fictional brand of tinted lip balm, built with semantic HTML and CSS only (no JavaScript) for an HTML and CSS capstone.
 
- **Author:** Elizabeth Kilroy
- **Repository:** https://github.com/ekilroy2028/petalbalm
- **Live site:** https://ekilroy2028.github.io/petalbalm/
- **Pattern library:** https://ekilroy2028.github.io/petalbalm/pattern-library.html
 
### What the pattern library is
 
A pattern library is one page that shows every reusable piece of the site on its own: shade swatches, product cards, buttons, the comparison table, the contact form and FAQ. It isn't a page for shoppers, so it isn't in the menu and is marked `noindex`. It's a workbench for building and testing.
 
What it's for:
 
- **One place to check everything.** Each component appears once in the main theme and once inside the seasonal theme, so a CSS change can be checked in a single page instead of nine.
- **Proof the components are reusable.** The cards and buttons on the shop, seasonal and product pages use the same HTML and classes shown here. The seasonal section shows that adding one class (`theme-seasonal`) re-colors the same HTML.
- **Testing.** The width checks (360px to desktop), the keyboard focus checks and the print check were all run on this page first. The container query demo (the same card in a narrow slot and a wide slot) only appears here.
 
## Files
 
| File | Purpose |
| --- | --- |
| `index.html`, `shop.html`, `seasonal.html`, `about.html`, `where-to-buy.html`, `contact.html` | Public pages (section 31) |
| `product-petal-pink.html`, `product-cherry-red.html`, `product-cocoa-brown.html` | Product pages |
| `bag.html`, `thanks.html`, `store-*.html` | Class-project notice pages (`noindex`) |
| `pattern-library.html` | Pattern library: every component in the main theme, then in the seasonal theme. Used for the width, focus and print checks. Was `test.html`. |
| `css/styles.css` | The main stylesheet, split into cascade layers (Modules 2–6). |
| `css/background.css` | Final-release additions, loaded after `styles.css` (section 33). |
| `fonts/` | Self-hosted DM Sans and Italiana (WOFF2) and their SIL Open Font License files. |
| `img/products/` | Product photos in WebP and JPEG, square and portrait, at four widths (Module 4). |
| `img/stores/` | Logos for the four fictional stores. |
| `img/bg-petals.svg`, `img/bg-halloween.svg` | Background patterns. |
| `screenshots/` | Test evidence for every module (`m3-`, `m4-`, `m5-`, `m6-`, `m7-`). |
| `sitemap.xml` | The nine public pages (sections 24 and 31). |
| `README.md` | These notes. |
 
To view the pages locally, keep the HTML files next to the `css`, `fonts` and `img` folders and open them in a browser.
 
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

---

# Module 5 — Accessibility conformance

Sections 14–20 cover accessibility testing, fixes and retesting. The target is WCAG 2.2 Level AA. Modules 3 and 4 are unchanged except where the remediation log (section 17) says so.

## 14. Test scope

Only two HTML files exist so far, but between them they hold every component the finished site will reuse. I tested three page types:

| # | Page type | Tested on | Why it was chosen |
| --- | --- | --- | --- |
| 1 | **Product listing** (Shop; later Home and Halloween use the same grid) | `shop.html` | The page shoppers use most. It has the most repeated controls (7 cards, 7 buttons, 7 filter checkboxes), a featured card in a container-query slot, and the CSS-only menu. Repeated controls are where unclear names and tab order problems show up. |
| 2 | **Contact / form page** (form, FAQ, comparison table) | `test.html` (body class `page-contact`) | Forms and tables are the most complex content on the site. Errors, required fields, the scrolling table and the FAQ disclosures only exist here until the contact and product pages are built. |
| 3 | **Seasonal (Halloween) theme** | The `.theme-seasonal` sections on both pages | My planning package named the dark theme as the biggest risk (berry focus ring on plum, black swatch on plum). The Halloween page will put the class on `<body>`, so these sections stand in for that whole page. |

**Not in scope yet:** product detail, About, Where to Buy and `thanks.html`. They aren't built. Section 19 lists what to check on them.

## 15. How the testing was done

| Kind | Tool / method | Conditions |
| --- | --- | --- |
| Automated | **axe-core 4.14.1** (WCAG 2.0/2.1/2.2 A + AA rules plus best practices) | Both pages at 1280px and 320px wide, before and after the fixes. |
| Scripted manual checks | Real key presses and measurements in headless **Chromium 157** (Playwright) | Tab walk through every focus stop, recording the focus ring's style and its contrast against what is behind it. Reflow at 320px. Text resized to 200%. WCAG 1.4.12 text spacing. Forced colors. Reduced motion. Menu, skip link, FAQ, table and form operated from the keyboard. |
| Accessibility tree | Chromium's computed accessibility tree (ARIA snapshot + DevTools Protocol) | Accessible names, roles, descriptions and states for the product cards, buttons, filters, form, table and FAQ. |
| Contrast | Computed colors from the rendered page, WCAG luminance formula | Every text and non-text pair in both themes, including the hover and focus fills. |
| By hand (Modules 3–4, still valid) | Chrome on macOS; Lighthouse; DevTools Accessibility pane | 200% browser zoom, keyboard focus in both themes, `prefers-contrast`, reduced motion (README section 6, checks 9–17, and section 12). |

**Test setup and its limits:**

- Pages were served from a local web server. Google Fonts can't be reached from the test environment, so the same DM Sans and Italiana files were loaded from `@fontsource`, as in Module 4.
- Only the Berry Bloom photo set was available to the test environment, so it stood in for every product photo. That changes nothing being tested: no text sits on a photo, and alt text, sizes and layout come from the HTML, not the pixels.
- 320 CSS px wide is what a 1280px window shows at 400% zoom, which is the WCAG 1.4.10 reflow test. Real browser zoom at 400% still needs to be done by hand (section 19).
- axe can't decide whether names are *clear*, whether errors make sense, or whether anything happens when a control is used. Most of the findings below came from the scripted manual checks and the accessibility tree, not from axe.

## 16. Results by area

### Semantic structure

| Check | shop.html | test.html |
| --- | --- | --- |
| `lang`, page `<title>` | `en`; "Shop lip balms – Petal & Balm" | `en`; "Pattern library – Petal & Balm" |
| Landmarks | banner, navigation "Main", main, contentinfo; regions "Featured balm", "All balms (6)", "Halloween collection"; form "Filter balms" | banner, navigation, main, contentinfo; regions per demo slot, the table (named by its caption) and the FAQ |
| Headings | One h1; h2 per section; h3 per product. No skipped levels. | One h1; h2 → h3 → h4 in the slot demos. No skipped levels. |
| Links | Every link has text. Product name is the only link per card (A5). Logo link is named "Petal & Balm home" by its alt. | Same. Pattern-library "Shop online"/"Find a store" go to `#` on purpose. |
| Buttons | Native `<button type="button">` throughout. **Before:** seven buttons all named "Add to bag" (finding 3). | Native buttons. Disabled button uses the `disabled` attribute, so it is skipped by Tab. |
| Lists | `role="list"` restores list semantics on unstyled lists (Module 3). Accessibility tree confirms "list" for the grid, swatches and footer. | Same. |

### Keyboard and focus

- **Order:** Tab follows the reading order on both pages at 1280px and 320px: skip link → logo → nav (or Menu at 320px) → content → footer. On shop.html at 1280px the filters (left column) come before the product grid (right column), which matches what's on screen. 31 stops on shop.html, 30 on test.html.
- **Skip link:** first stop on the page, visible when focused; after Enter, the next Tab lands on "Rose Petal", the first link inside `<main>`.
- **Focus visible:** every stop showed a 3px solid outline. The lowest ring contrast measured was **7.25:1** (berry on blush card); nav 8.14:1; Halloween section **7.65:1** (lavender on plum). The Readiness 2 risk (berry ring on plum, about 2:1) is resolved: the seasonal block sets `--color-focus` to lavender.
- **Focus fill:** focused buttons also change fill. Main theme: cream on dark plum-brown, 15.5:1. Halloween: plum on mist, 14.8:1.
- **Menu (360px):** Tab reaches the hidden checkbox, its ring is drawn on the visible "Menu" label, Space opens the panel, and the next Tab goes to "Home". Closed, the links are `display: none`, so they aren't hidden Tab stops.
- **FAQ:** Enter opens a `<summary>`, Space closes it (native `<details>`).
- **Table:** the scroll region is a Tab stop; at 320px, Arrow Right scrolled it 187px.
- **Traps:** none. Tab passed through every control and off the end of both pages.
- **Focus not obscured (2.4.11):** there are no sticky headers or overlays, and every focused element was inside the viewport.

### Zoom, reflow, text spacing and contrast

| Check | Result |
| --- | --- |
| Reflow at 320px (= 400% of 1280px) | Pass on both pages. Page width 320, scroll width 320, so no sideways scrolling. Only the comparison table scrolls, inside its own box (tables are allowed to). (`m5-01`) |
| Text at 200% (root font size 200%, 1280px) | Pass. No overflow. Because the breakpoints are in `em`, the nav still fits in one row at that width. (`m5-07`) |
| Text spacing (1.4.12: line height 1.5, letter 0.12em, word 0.16em, paragraph 2em) | Pass at 320px and 1280px. No clipped text, no overlapping blocks inside cards, fields, swatches or the header, and no sideways scrolling. (`m5-02`) |
| Text contrast, main theme | Body 15.5:1; muted on cream 6.9:1; muted on card 6.1:1; button 8.1:1; tag 8.1:1; error 7.5:1; footer 13.8:1. |
| Text contrast, Halloween | Text 14.8:1; button 7.65:1; outline button 7.65:1. |
| Non-text contrast (1.4.11) | Input borders 3.58:1. Swatch rings 15.5:1 (main) and 14.8:1 (Halloween). The black swatch's fill is 1.12:1 on plum, but its light ring (the Readiness 2 fix) gives a 14.8:1 edge, and the shade name is text. |
| Reduced motion | With `reduce`, button transitions are 0s and smooth scroll is off; with `no-preference` they are 150ms and smooth. No animations on either page. |
| Forced colors | **Before:** every swatch turned into the same empty circle (finding 4). **After:** real shade colors kept. (`m5-03`) |

### Forms and tables

- **Labels:** every field has a visible `<label for>`; required fields say "(required)" in the label and use `required`, so screen readers also say "required".
- **Errors:** none show on load. After a field is edited and left wrong, `:user-invalid` shows a text message with a "!" marker and a red border, so the error isn't color alone. On an empty submit, the browser keeps the page, focuses Name and gives its own message ("Please fill out this field."). See finding 1 for how the messages were wired.
- **Input purpose (1.3.5):** fixed in finding 2.
- **Filters:** native `<fieldset>`/`<legend>` groups ("Tint", "Scent"), so each checkbox is announced with its group. See finding 7.
- **Table:** `<caption>`, `scope="col"` and `scope="row"`. The accessibility tree reads row "Pink, Sheer pink, Strawberry, $6.00" with column headers. Responsive strategy: the table scrolls in a focusable, labelled region with the Shade column pinned.

### Media, motion and alternatives

- **Product photos:** informative alt describing what only the photo shows; the product name comes from the heading right after it (Module 4, section 11). All present and computed as the image name.
- **Logo:** `<img src="logo.svg" alt="Petal & Balm home">`. Because it is an `<img>`, the `<title>` inside the SVG is ignored and the alt names the link destination, which is correct.
- **Swatch circles:** CSS `::before`, so nothing is announced; the shade name is the text.
- **Captions, transcripts, embed titles, fallback links:** not applicable. There is no audio, video or iframe on either page (rules for adding them later are in section 11).
- **Motion:** only 150ms color transitions and smooth scrolling, both off under reduced motion.

### Module 5 screenshots

| File | What it shows |
| --- | --- |
| `m5-01-shop-320-reflow.png` | shop.html at 320px (400% equivalent): one column, no sideways scrolling |
| `m5-02-test-320-text-spacing.png` | test.html at 320px with WCAG text-spacing overrides: nothing clipped |
| `m5-03-forced-colors-before-after.png` | Swatches in forced colors: empty circles before, real shades after |
| `m5-04-focus-seasonal.png` | Lavender focus ring and mist fill on a focused button in the Halloween section |
| `m5-05-form-errors.png` | Email hint, and error messages with "!" marker and red border after editing |
| `m5-06-shop-filters-note.png` | Filter note above the Tint and Scent groups at 1280px |
| `m5-07-shop-text-200.png` | shop.html with text at 200%: nav still one row, no overflow |
| `m5-08-menu-keyboard-360.png` | Menu opened with Space at 360px, focus ring on "Home" |

> **Note:** The Module 5 screenshots listed above weren't kept in the repository. The same behaviour was re-checked on the published site during release testing (section 34).



## 17. Remediation log

Priority: **High** = blocks or misleads assistive-technology users. **Medium** = harder to use, or a WCAG AA failure with a workaround. **Low** = clarity or best practice.

| # | Issue | Evidence | Impact | Priority | Fix | Retest |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Form error messages were read before any error happened. | Accessibility tree, before: Name's description was "! Enter your name." on page load. A hidden element named in `aria-describedby` is still read. | A screen reader user hears "Name, required, exclamation, Enter your name" on an empty, untouched form and can't tell whether something is wrong. | **High** | Removed `aria-describedby` from the error messages. Added an always-visible hint for email ("Use the format name@example.com.") and linked that instead. Wrapped the "!" marker in `aria-hidden="true"`. New `.field__hint` style. | **Pass.** Name and Message have no description; Email's is the hint. Errors still appear after editing (`m5-05`). Chrome marks Email "invalid" for a bad address, but not an empty required field until submit, which is one reason a scripted fix is still listed in section 19. |
| 2 | Name and email fields had no `autocomplete` (WCAG 1.3.5, AA). | Form check, before: `autocomplete: null` on both. | Autofill and assistive tools can't recognize the fields, so people with motor or memory disabilities type more. | Medium | Added `autocomplete="name"` and `autocomplete="email"`. | **Pass.** Both attributes present; axe passes on test.html went from 49 to 51 checks. |
| 3 | Seven buttons on shop.html were all named "Add to bag". | Accessibility tree, before: 7 × "Add to bag", no description. | In a screen reader's buttons list, or from voice control, the buttons can't be told apart. | Medium | Added a visually hidden product name after the visible text: `Add to bag<span class="visually-hidden">: Petal Pink</span>`. The visible words come first, so voice control ("click Add to bag") still matches (2.5.3). | **Pass.** Chrome computes "Add to bag : Rose Petal", "Add to bag : Petal Pink", etc. Looks the same on screen (`m5-06`). |
| 4 | Swatch colors disappeared in forced colors mode. | Forced-colors emulation, before: all 8 swatch fills computed as `rgb(255, 255, 255)`. | People using a Windows Contrast theme saw 8 identical empty circles. The name still said the shade, but the picture of the color was gone. Planned in Readiness 3 but never added. | Medium | `@media (forced-colors: active) { .swatch::before { forced-color-adjust: none; border-color: CanvasText; } }` in the components layer. | **Pass.** All 8 keep their real color, with a ring in the system text color (`m5-03`). |
| 5 | Duplicate landmark names (axe `landmark-unique`, test.html). | axe, before: 1 violation. Two cards labelled "Petal Pink" were both `<section aria-labelledby>`, which makes each a "region" landmark; shop.html also had a "Rose Petal" region. | A screen reader landmark list shows repeated, meaningless regions, which makes landmark navigation harder. | Low | Stand-alone cards are now `<article class="card" aria-labelledby>`. An article is a self-contained item and not a landmark. No CSS change (`.card` styles the class). | **Pass.** axe: 0 violations on both pages at both widths. Landmarks no longer include card regions. |
| 6 | test.html marked "Shop" as the current page. | Markup and accessibility tree: `aria-current="page"` on Shop while the page is the Pattern library. | Screen readers said "Shop, current page" and Shop was bold and underlined, which is wrong (1.3.1). | Low | Removed `aria-current` on test.html (no nav link matches this page). | **Pass.** No link is current on test.html; shop.html still marks Shop. |
| 7 | Filter checkboxes did nothing, and nothing said so. | Space checked "Sheer"; visible cards stayed 6 → 6. | Users think filtering is broken, or that every product matches. | Medium | Visible note at the top of the form, also linked as the form's description: "Filtering is coming soon. All six balms are shown below." New `.filters__note` style. Real filtering needs JavaScript (later module). | **Pass** for honesty: the note appears in the tree and on screen (`m5-06`). The filters still don't filter (section 19). |
| 8 | FAQ had no heading and was a nested `<aside>`. | Accessibility tree: complementary "Frequently asked questions" inside main; no heading. | Heading navigation skipped the FAQ, and a complementary landmark inside main confuses landmark navigation. | Low | `<section class="faq flow" aria-labelledby="faq-heading">` with `<h3 id="faq-heading">Frequently asked questions</h3>`. | **Pass.** Heading list includes it; axe clean. |
| 9 | The Menu control is announced as a checkbox. | Accessibility tree at 360px: role "checkbox", name "Menu". | Screen readers say "Menu, checkbox, not checked" instead of "Menu, button, collapsed". It works, but it's an unexpected role, and the visible button looks the same open or closed. | Medium | **Not fixed.** The CSS-only toggle is a planning-package decision (no JavaScript). The proper fix is a `<button aria-expanded>` with a few lines of JS. | Still open (section 19). |
| 10 | The table had two names: a visually hidden heading "Shade comparison (scrolls sideways)" and the caption "Compare everyday shades". | Accessibility tree: region "Shade comparison (scrolls sideways)" > heading > table "Compare everyday shades". Found when checking against the W3C Tables Tutorial (section 20). | Screen reader users heard two different names for one table. The hidden heading added an extra entry to the headings list that sighted users never see. | Low | Removed the hidden `<h3>`. The scroll region is now labelled by the caption: `aria-labelledby="compare-caption"` on the wrapper and `id="compare-caption"` on `<caption>`. | **Pass.** Region and table are both "Compare everyday shades"; still a Tab stop with an 8.14:1 ring; axe 0 violations. |

## 18. Accessibility tree sample and its limits

**Sampled:** one product card and the featured card on shop.html, the filter form, and the contact form, table and FAQ on test.html, all after the fixes.

```
- listitem:
  - img "Bright pink balm, uncapped in a silver tube, with the cap lying beside it"
  - heading "Petal Pink" [level=3]:
    - link "Petal Pink"
  - paragraph: Sheer pink · Strawberry
  - paragraph:
    - text: $6.00
    - button "Add to bag : Petal Pink"
```

```
- textbox "Name (required)"            required
- textbox "Email (required)"           required, description "Use the format name@example.com."
- textbox "Message (required)"         required
- group "Tint": checkbox "Sheer", "Medium", "Deep", "No tint"
- region "Frequently asked questions" > heading level 3 > 2 disclosure groups
```

**What this confirms:** the names, roles, states and descriptions that a screen reader gets from Chrome; reading order inside a card; that the image is read before the product name (normal for this card pattern, and the alt doesn't repeat the name).

**What it doesn't confirm:**

- How a real screen reader *speaks* this. For example, whether VoiceOver reads the "·" as "middle dot", or how much of the card it reads in one swipe.
- Whether errors are announced when they appear. They aren't live regions, so I expect they are only read when the user moves to them.
- Other browser and screen reader pairs (Safari + VoiceOver, Firefox + NVDA).

A VoiceOver pass on shop.html and the form is the first item in section 19.

## 19. Conformance summary

**Tested:** shop.html and test.html (product listing, contact/form components, Halloween theme) at 320px and 1280px, against WCAG 2.2 AA, with axe, scripted keyboard/zoom/spacing/contrast checks and an accessibility-tree sample.

**Appears to conform** (on what was tested): page titles and language; landmarks and heading order; link, image and button names; keyboard access with no traps, a working skip link and a logical order; visible focus of 7.25:1 or better in both themes; reflow at 320px; 200% text; text spacing; text and non-text contrast in both themes, including hover, focus, error and current-page states (the disabled button is exempt); form labels, required states and input purpose; table caption and header scope; reduced motion; forced colors.

**Fixed in this module:** 9 of 10 findings (section 17). axe went from 1 violation to 0. Files changed: `shop.html`, `test.html`, `css/styles.css` (three additions, all marked "Module 5").

**Still limited:**

- The Menu control is announced as a checkbox (finding 9).
- Custom error messages aren't announced when they appear; screen reader users rely on the browser's own message on submit.
- "Add to bag" and the filters don't do anything yet (JavaScript is a later module).
- **Content accuracy:** photos show bullet lipsticks but the copy says lip balm; Rose Petal uses the Petal Pink photo; Petal Pink's alt says "bright pink" while its tint is "sheer pink"; test.html still has "Pink balm"/"Red balm" linking to `product-pink.html` (Module 4, section 13).
- `method="get"` puts names and emails in the URL (Readiness 4). It's not an accessibility failure, but it's still a privacy issue.

**Check again before final release:**

1. VoiceOver (Safari, macOS): shop.html product grid and test.html form. Record what is spoken for one card, one Add to bag button, an error, and the Menu control.
2. Keyboard pass by hand on the **published** site in Chrome and Firefox, including the open menu.
3. Real browser zoom at 400% (responsive mode off) on both pages.
4. WAVE on the published pages, as a second automated checker (Readiness 4 planned WAVE + axe).
5. Re-run the W3C Nu HTML Checker: the markup changed in this module.
6. Every new page: product detail (gallery thumbnails' link names, sticky info column at 200%, breadcrumb `aria-current`), Halloween with the theme on `<body>`, Where to Buy (store list as text), About (`#credits`), and `thanks.html`.
7. Windows Contrast themes on a real Windows machine (only emulated here).

## 20. Checked against this week's resources

I used this week's six readings as checklists for the two pages. I didn't add these links to the website itself: Petal & Balm's visitors are shopping for lip balm, and a list of developer tutorials would be off-topic for them. They are recorded here as the sources behind the decisions. The text is my own summary; nothing is copied from MDN (CC BY-SA) or W3C.

| Resource | What I checked | Result |
| --- | --- | --- |
| [MDN: Structuring documents](https://developer.mozilla.org/docs/Learn/HTML/Introduction_to_HTML/Document_and_website_structure) (formerly "Document and website structure") | One `<header>`, `<nav>`, `<main>` and `<footer>` per page; `<nav>` holds only the main links (footer links stay outside it); `<section>` used for themed groups with headings; `<article>` for self-contained items. | Pass. This is what led to using `<article>` for stand-alone cards (finding 5) and a headed `<section>` instead of `<aside>` for the FAQ (finding 8). |
| [MDN: WAI-ARIA basics](https://developer.mozilla.org/en-US/docs/Learn/Accessibility/WAI-ARIA_basics) | Every ARIA attribute on both pages, asking "could native HTML do this?" Kept: `role="list"` (restores list semantics Safari drops), `aria-label="Main"` on nav, `aria-labelledby` on sections, `aria-current`, `aria-describedby` for the email hint and the filter note, `aria-hidden` on the "!" marker. | Removed one unnecessary piece: the hidden table heading, now that the caption names the region (finding 10). Native elements do the rest: `<button>`, `<details>`, `<fieldset>`/`<legend>`, `<label>`, `required`. The Menu checkbox is the one place where native HTML without script gives the wrong role (finding 9). |
| [MDN: Keyboard accessible](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Understanding_WCAG/Keyboard) | Everything clickable also works from the keyboard; no custom click handlers; focus order and visibility. | Pass (section 16). All controls are native, so Enter/Space work without extra code. One note: the table wrapper is a Tab stop even on wide screens where it doesn't scroll. Making that conditional needs script, so it stays. |
| [W3C WAI: Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/) | Page title, image text alternatives, headings, contrast, text resize, keyboard access and visible focus, forms (labels, required fields, errors), multimedia, basic structure. | All pass on both pages (sections 16 and 19). Multimedia: not applicable, none on these pages. |
| [W3C WAI: Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/) | Labels, grouping (`fieldset`/`legend` on the filters), instructions (the email format hint), validation (`required`, `type="email"`, `:user-invalid` messages), notifications, multi-page forms. | Labels, grouping and instructions pass (findings 1 and 2 fixed). **Still to do:** a success notification (`thanks.html` doesn't exist yet), and an announced error summary on submit, which needs script. Multi-page forms: not applicable. |
| [W3C WAI: Tables Tutorial](https://www.w3.org/WAI/tutorials/tables/) | Caption, `<th>` for headers, `scope="col"`/`scope="row"` for a two-header table, no layout tables. | Pass. Found that the table had a second, hidden name competing with its caption, and fixed it (finding 10). |

---
 
# Module 6 — Discoverability and structured content
 
Sections 21–30 are the discoverability package: one section for each required part (part 10, the AI disclosure, is in section 7). They build on the Module 5 evidence: the same headings, link names and alt text that help screen reader users also give search engines and share previews a clear, machine-readable outline of each page. No visible content and no CSS changed. Everything new is in each page's `<head>`, plus one new file, `sitemap.xml`.
 
## 21. Metadata inventory (part 1)
 
### Built pages
 
| | `shop.html` | `test.html` |
| --- | --- | --- |
| **Page purpose** | The store's product listing: every balm with its shade, scent and price, plus a featured balm and a Halloween teaser. | Internal pattern library: every component in both themes, for width, focus and print checks. Not for shoppers. |
| **User task** | Compare shades, scents and prices, pick a balm, and open its product page or add it to the bag. | (Developer/tester) check that every component looks and works right before it's used on a real page. |
| **Title** | "Shop lip balms – Petal & Balm" (29 characters) | "Pattern library – Petal & Balm" (30) |
| **Meta description** | "Small-batch lip balms in six shades, from sheer pink to no tint. Made with shea butter and plant oils. $5–$7 each." (114) | "Petal & Balm pattern library: every component in the main and seasonal themes, used for width, focus and print checks." (118) |
| **Primary heading (h1)** | "Shop lip balms" | "Pattern library" |
| **Canonical decision** | **Yes, now:** `https://ekilroy2028.github.io/petalbalm/shop.html` | **No, on purpose:** the page is `noindex`, and a canonical on a page that asks not to be indexed sends mixed signals |
| **Robots** | none (default: index, follow) | `noindex` |
| **Social / structured data** | Open Graph + card (section 25); `CollectionPage` JSON-LD (section 26) | none, on purpose (section 26) |
 
Other `<head>` items, already there or added this module: `lang="en"`, `charset`, `viewport`, `author`, favicons (Module 4), and `theme-color` `#FFF8F0` (cream, the same as `--color-bg`; a meta tag can't read a CSS variable, so update it by hand if the color changes).
 
### Planned pages (not built yet)
 
These are linked from the nav and footer already, so their metadata is planned now to keep titles unique:
 
| Page | Purpose / user task | Planned title | Canonical | h1 |
| --- | --- | --- | --- | --- |
| `index.html` | Introduce the brand; get to the shop | "Petal & Balm – Small-batch lip balms" | Yes | Brand headline |
| `product-*.html` (7) | Decide on one balm and buy it | "[Product name] lip balm – Petal & Balm" | Yes, one per product | Product name |
| `halloween.html` | Browse the three seasonal shades | "Halloween lip balms – Petal & Balm" | Yes | "Halloween collection" |
| `about.html` | Learn who makes the balms; image credits | "About – Petal & Balm" | Yes | "About Petal & Balm" |
| `where-to-buy.html` | Find a store | "Where to buy – Petal & Balm" | Yes | "Where to buy" |
| `contact.html` | Ask a question | "Contact – Petal & Balm" | Yes | "Contact us" |
| `thanks.html` | Confirm the message was sent | "Message sent – Petal & Balm" | No: `noindex`, since it's a form result | "Thank you" |
 
## 22. Titles and descriptions (part 2)
 
- **Unique:** the two built titles are different and so are the two descriptions; every planned title in section 21 is different too. Pattern: page first, brand last, so the useful words show in a narrow tab or search result.
- **Based on visible content:** the shop description restates the page intro ("Small-batch balms in six shades, from a sheer pink to no tint at all … shea butter and plant oils"), and its "$5–$7" is the lowest and highest price on the cards. The test page description restates its intro paragraph. Nothing is in the metadata that a visitor can't see on the page.
- **Length:** titles 29–30 characters and descriptions 114–118 characters, short enough that they usually aren't cut off in search results.
- **No meta keywords:** not added, because Google ignores them (section 29).
- **Known content mismatch, carried into the metadata on purpose:** the page says "six shades" but shows seven balms (Rose Petal plus the six in the grid), and the photos show bullet lipsticks while the copy says lip balm (Modules 4–5). The description repeats the page as it is. When the page copy is fixed, the description, `og:description` and JSON-LD should change with it.
## 23. Semantic headings and crawlable links (part 3)
 
### Heading outlines (from the source, section 28)
 
```
shop.html                                  test.html
h1 Shop lip balms                          h1 Pattern library
  h2 Featured balm (visually hidden)         h2 Shade swatches
    h3 Rose Petal                            h2 Product cards
  h2 All balms (6)                             h3 Pink balm · Red balm · Cocoa Brown
    h3 Petal Pink · Cherry Red ·             h2 Card in different containers
       Cocoa Brown · Honey Tan ·               h3 Narrow slot > h4 Petal Pink
       Berry Bloom… · Clear Balm               h3 Wide slot > h4 Petal Pink
  h2 Halloween collection                    h2 Buttons · Comparison table
                                             h2 Contact form and FAQ > h3 FAQ
                                             h2 Seasonal theme (currently Halloween)
```
 
- One h1 per page, and it matches the title's first words. No skipped levels on either page (checked by script).
- Every product name is an h3 that contains the product link, so a screen reader's heading list (Module 5) and a crawler both get the list of products.
- The visually hidden "Featured balm" h2 is real text in the HTML, so it's in the outline for both. It's a label for the section, not hidden keywords.
### Links
 
| Check | shop.html | test.html |
| --- | --- | --- |
| Links found | 18 | 19 |
| All are `<a href>` (no JavaScript links, no `onclick`) | Yes | Yes |
| Every link has text (the logo's comes from its alt, "Petal & Balm home") | Yes | Yes |
| Link text says where it goes | Yes: product names, page names, "Shop Halloween", "Image credits" | Yes, except 4 pattern-library demo buttons that go to `#` on purpose |
| Links to pages that exist now | `shop.html` (nav), `#main` (skip link) | `shop.html`, `#main` |
| Links to pages not built yet | 13: `index`, `halloween`, `about` (+ `#credits`), `where-to-buy`, `contact`, 7 product pages | 10, including `product-pink.html` and `product-red.html` |
 
**Discovery now:** a crawler that reaches `shop.html` will find every planned page through these links, but today they return 404. That's a known gap until the pages are built, not a markup problem. `test.html` isn't linked from `shop.html`, which suits a `noindex` test page.
 
**To fix:** test.html's "Pink balm"/"Red balm" cards link to `product-pink.html`/`product-red.html`, while shop.html uses `product-petal-pink.html`/`product-cherry-red.html` (Module 4, section 13). One product should have one URL, so change test.html to match shop.html.
 
## 24. Canonical, robots and sitemap (part 4)
 
| Item | Now | After publication of more pages | Not at all | Reasoning |
| --- | --- | --- | --- | --- |
| **Canonical** on shop.html | ✔ added | keep | | Gives the one official URL, so a future filtered version (`?tint=sheer`) or a copy isn't treated as a separate page. Absolute URL, matches `og:url`. |
| **Canonical** on test.html | | | ✔ | `noindex` page; nothing to consolidate. |
| **Canonical** on new pages | | ✔ one per page | | Each page canonicalizes to itself (section 21). |
| **`noindex`** on test.html | ✔ (already there) | keep | | Internal page; it shouldn't show in search. |
| **`noindex`** on thanks.html | | ✔ | | A form result has nothing to find. |
| **`robots.txt`** | | | ✔ while the site is a GitHub Pages project site | Google: the file must be at the root of the site host, not in a subdirectory, and if you can't reach the root you should use meta tags instead (see sources). This site lives at `/petalbalm/`, so a `robots.txt` in this repo would be ignored. `noindex` does the job. **Reconsider** if the site moves to its own domain. |
| **`sitemap.xml`** | ✔ added: lists `shop.html` | add each new page as it's published | | Only indexable, finished pages. test.html is left out because it's `noindex`. Can be submitted in Google Search Console after publication, since there's no root `robots.txt` to point to it. |
| **Search Console** | | ✔ | | Verify the site and submit the sitemap. Needed before any claim about indexing (section 29). |
 
## 25. Social metadata (part 5)
 
Shareable page: `shop.html`.
 
| Tag | Value | Note |
| --- | --- | --- |
| `og:title` | Shop lip balms – Petal & Balm | Same as `<title>`. |
| `og:description` | Description without the price range | Share previews are shorter. |
| `og:url` | `https://ekilroy2028.github.io/petalbalm/shop.html` | Same as the canonical. |
| `og:type` | `website` | A listing page, not one product. |
| `og:image` | `…/img/products/petal-pink-square-960.jpg` | Absolute URL; JPEG because some share scrapers don't read WebP. |
| `og:image:type`, `:width`, `:height` | `image/jpeg`, 960, 960 | The real size of that file. |
| `og:image:alt` | Same alt as the photo on the page | The preview image gets a text alternative too (Module 5). |
| `og:site_name`, `og:locale` | Petal & Balm, `en_US` | Prices are in USD. |
| `twitter:card` | `summary` | X reads the `og:` tags for the rest. `summary` (square) fits a square photo; `summary_large_image` would crop it to 2:1. |
 
**Image choice:** Petal Pink, not Rose Petal, because the Rose Petal files are copies of the Petal Pink photo (section 13). A preview showing "Rose Petal" would picture the wrong product. **After publication:** a 1200×630 share image (logo + several shades) would fill wide previews better.
 
## 26. Structured data (part 6)
 
### What's on shop.html, and why only that
 
One JSON-LD block: a `CollectionPage` with the page's name, description (from the visible intro), URL, language, and its publisher (`Organization` "Petal & Balm" with the logo).
 
**Why there is no `Product` markup yet.** The first draft of this module marked up all seven balms as `Product` with prices. I took it out after checking Google's documentation:
 
1. Google's product snippet guide says product rich results only support pages about a single product, and recommends putting markup on product pages rather than on pages that list products. shop.html is a listing page.
2. Google's general guidelines say not to mark up content readers can't see, and that structured data must truly represent the page. The product pages the markup would point to don't exist yet (section 23).
3. A product snippet needs `name` plus one of `offers`, `review` or `aggregateRating`. The balms have real prices, so `offers` is possible, but there is no stock system, no ratings and no reviews. I won't invent `availability`, ratings or reviews.
**Why no `BreadcrumbList` or `Organization` URL.** There's no visible breadcrumb on the page, and the home page (`index.html`) isn't built, so both would point to things a visitor can't see or reach.
 
**Plan:** each `product-*.html` gets one `Product` with `name`, `description`, `image` (absolute URL), `brand`, and an `Offer` with `price` and `priceCurrency: "USD"`, matching the visible price. Add `availability` only once there's real stock information. The home page gets `Organization` (and `WebSite`); Where to Buy gets `Store` with the addresses shown as text.
 
### Why nothing on test.html
 
It's a `noindex` demo page with placeholder product names ("Pink balm"). Google's guidelines say not to block structured-data pages with `noindex`, so markup there could never be used, and it would describe products under the wrong names.
 
## 27. Image discoverability (part 7)
 
All product images are served from `img/products/` in WebP with a JPEG fallback, at 320–960px (Module 4). Every `<img>` has `width`/`height` and alt text (checked by script, section 28).
 
| Image (JPEG fallback shown) | Filename meaning | Alt decision | Surrounding text / context | Dimensions | Page relevance |
| --- | --- | --- | --- | --- | --- |
| `petal-rose-square-640.jpg` / `petal-rose-portrait-*.jpg` (featured, shop) | Product + crop. **Placeholder:** copy of the Petal Pink photo | Informative; describes the photo actually shown, not the product name | h3 "Rose Petal", the description line, the price | 640×640 (square), 640×800 (portrait source) | High: the largest image on first view (`fetchpriority="high"`) |
| `petal-pink-square-*.jpg` | Product + crop + width | "Bright pink balm, uncapped in a silver tube…" | h3 "Petal Pink", "Sheer pink · Strawberry", $6.00 | 640×640 | High: also the `og:image` (960×960) |
| `cherry-red-`, `cocoa-brown-`, `honey-tan-`, `berry-bloom-`, `clear-square-*.jpg` | Product + crop + width | Informative, one per shade ("Red balm…", "Warm brown balm…", "Pale nude balm…", "Deep berry-red balm…", "Pale, nearly colorless balm…") | Each card's h3, tint · scent line, price | 640×640 | High: the photo is how a shopper sees the shade |
| `logo.svg` | Brand logo | Functional: "Petal & Balm home" (it's the home link) | Header, every page | 563×95 | Brand; also the `publisher` logo in JSON-LD |
| Swatches | CSS only, no file | None needed; the shade name is visible text | | | Not discoverable as images, which is correct for decoration |
 
**Notes:**
 
- The product name comes from the h3 right after each photo, so the alt describes the photo instead of repeating the name. Search engines read the alt *and* the nearby heading and text, so both are covered without repeating keywords.
- Filenames use the product's slug, with words separated by hyphens. One mismatch: the featured files are `petal-rose-*` while the product is "Rose Petal" (`product-rose-petal.html`). When the real Rose Petal photo is exported, name the files `rose-petal-*` and update the six `srcset` lines.
- test.html has the same images; it's `noindex`, so they don't count toward image discovery.
- **Content check (Module 4):** the photos show bullet lipsticks, the copy says lip balm. An image result for "lip balm" that shows a lipstick would mislead people, so this should be fixed before launch.
## 28. Validation evidence (part 8)
 
### Source inspection
 
| # | What | How | Result |
| --- | --- | --- | --- |
| 26 | `<head>` of both pages | View Page Source (Chrome: Cmd + Option + U) on the published pages | **Pass.** shop.html: title, description, canonical, theme-color, 11 `og:` tags, `twitter:card`, and one JSON-LD block (`CollectionPage`). test.html: title, description, `robots` `noindex`, theme-color; no canonical, OG or JSON-LD, as planned. (`m6-01`, `m6-02`) |
| 27 | Metadata, headings, links and images as a crawler reads them | Scripted: `extruct` (an open-source library that reads Open Graph and JSON-LD the way SEO tools do) plus Python's HTML parser, on the final files | **Pass.** One title, description and h1 per page; no heading skips; 18 and 19 links, all `<a href>` with text; 8 and 6 images, all with alt and dimensions; shop.html: canonical = `og:url`, 11 `og:` properties, one valid `CollectionPage` block; test.html: `noindex`, no canonical, no OG, no JSON-LD. Raw output: `evidence/metadata-check.json`. |
| 28 | JSON-LD parses | Same script (Python's JSON parser) | **Pass.** One syntax error would make crawlers drop the whole block. |
| 29 | Sitemap well-formed | Python XML parser | **Pass.** One `<loc>`, in the sitemaps.org namespace. |
 
### Official validators (run on the published URLs)
 
| # | Check | Tool | Expected | Result |
| --- | --- | --- | --- | --- |
| 30 | HTML | [W3C Nu HTML Checker](https://validator.w3.org/nu/), shop.html and test.html | 0 errors; the same `role="list"` warnings as before (3 and 4) | **Pass.** shop.html: 0 errors, 3 warnings. test.html: 0 errors, 4 warnings. All warnings are the intentional `role="list"` (section 6). The first test.html run also flagged "Section lacks heading" on the table wrapper, left over from Module 5 finding 10. I changed it from `<section>` to `<div role="region">`, which keeps the same accessible name and Tab stop, and re-ran. (`m6-03`, `m6-04`) |
| 31 | Structured data | [Schema Markup Validator](https://validator.schema.org/) (schema.org's official validator), shop.html | `CollectionPage` with `Organization` publisher detected; 0 errors, 0 warnings | **Pass.** `CollectionPage` with `Organization` publisher detected; 0 errors, 0 warnings. The first run showed a JSON-LD syntax error: a duplicate `<script type="application/ld+json">` line was left over from replacing the old block. I removed it, pushed, and re-ran. (`m6-05`) |
| 32 | Google | [Rich Results Test](https://search.google.com/test/rich-results), shop.html | Page crawled; **"No items detected"** or no rich result types | **Pass (as expected).** Google crawled the page; no rich result items detected. That's correct: `CollectionPage` isn't a rich result type, and Product markup is waiting for the single-product pages (section 26). (`m6-06`) |
| 33 | Share preview | [opengraph.xyz](https://www.opengraph.xyz/), shop.html | Title, description and the pink balm photo; no missing-tag warnings | **Pass, with one known limitation.** Preview shows the title, site and photo; 10 tags passed, none missing. Flagged: (1) image aspect ratio, since the 960×960 square is cropped to about 1.91:1 on Facebook/LinkedIn, cutting off the top of the balm, which is the reason a 1200×630 share image is listed in sections 25 and 30; (2) `summary` card instead of `summary_large_image`, kept on purpose (section 25); (3) "no headline on the image", which is marketing advice, not a metadata requirement. (`m6-07`) |
| 34 | Lighthouse SEO | DevTools → Lighthouse → SEO, mobile, Incognito, shop.html | No "Document does not have a meta description" audit failure; score recorded (was 91 in Module 4) | **Pass.** SEO score 100 (Module 4: 91). The meta description audit now passes. This is a check of technical basics on one page load, not a ranking measure (section 29). (`m6-08`) |
| 35 | Sitemap live | Open `https://ekilroy2028.github.io/petalbalm/sitemap.xml` | XML with one `<loc>` | **Pass.** Chrome shows the XML tree with one `<url>`: `<loc>` = the shop.html URL, `<lastmod>` 2026-11-27. The first try returned 404 because of a file-name problem in the repo; fixed, pushed, and re-checked after GitHub Pages rebuilt. (`m6-09`) |
 
**Local HTML check:** an older bundled copy of the Nu checker found no errors in any new `<head>` line. It also flagged `width`/`height` on `<source>` and `fetchpriority`, which are valid in current HTML and which the current checker passed in Modules 4–5. Row 30 is the official result.
 
## 29. Ranking-claim limits (part 9)
 
Claims this project does **not** make, and why:
 
| # | Claim I won't make | Why it's unsupported or outside my evidence |
| --- | --- | --- |
| 1 | "The meta description (or any metadata here) will improve the shop page's Google ranking." | Google says it uses the description for snippets sometimes but not for ranking. I have no ranking data at all. |
| 2 | "The structured data will give the page rich results / star ratings / price snippets." | Google doesn't guarantee structured data will show in results even when it validates. And `CollectionPage` isn't a rich result type. |
| 3 | "The page is indexed and will appear for searches like 'lip balm'." | The site isn't verified in Search Console, so I have no indexing or impressions data. Most linked pages return 404 today. |
| 4 | "A higher Lighthouse SEO score means better rankings." | Lighthouse checks a short list of technical basics on one page load; it doesn't measure where a page ranks. |
| 5 | "Structured data raises click-through by X%." | Google's intro to structured data quotes case studies from other, much larger sites. Those numbers don't transfer to a two-page student site with no traffic. |
 
What I *can* say from the evidence: the pages give accurate, machine-readable titles, descriptions, headings, links, alt text and share metadata that match what visitors see, and the official validators accept them (section 28, once filled in).
 
## 30. Module 6 limitations and next steps
 
- **Build the linked pages.** 13 links on shop.html are 404 today. Each new page needs its title and description from section 21, a canonical, a sitemap `<url>`, and its JSON-LD (section 26).
- **Product pages:** single `Product` + `Offer` JSON-LD; `availability` only with real stock data.
- **Fix the content mismatches** (six vs seven balms; lipstick photos vs "lip balm" copy), then update the description, `og:description` and JSON-LD to match.
- **Unify product URLs** between test.html and shop.html (section 23).
- **Share image:** a 1200×630 `og:image`, then `summary_large_image`.
- **Rose Petal photo:** export as `rose-petal-*` and update the alt text.
- **Seasonal page:** its own `theme-color` (for example `#2A1530`).
- **Search Console:** verify the site and submit `sitemap.xml`. Only then can indexing be discussed.
### Sources
 
- Google Search Central, [Product snippet structured data](https://developers.google.com/search/docs/appearance/structured-data/product-snippet): single-product pages; required `name` + `offers`/`review`/`aggregateRating`.
- Google Search Central, [General structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies): mark up only visible content; no guarantee of rich results; don't use structured data on `noindex` pages.
- Google Search Central, [How to write and submit a robots.txt file](https://developers.google.com/crawling/docs/robots-txt/create-robots-txt): file must be at the site root; use meta tags if you can't reach it.
- Google Search Central blog, [Google does not use the keywords meta tag in web ranking](https://developers.google.com/search/blog/2009/09/google-does-not-use-keywords-meta-tag): also says the description tag isn't used for ranking.
- Google Search Central, [Introduction to structured data](https://developers.google.com/structured-data/): source of the click-through case studies in claim 5.
 
# Module 7 — Final release
 
Sections 31–38 are the release package. They cover what was built after Module 6, the release testing on the published site, every fix that testing led to, and what is still limited. The AI disclosure for this module is in section 7, under "Module 7".
 
## 31. Release summary
 
- **Live site:** https://ekilroy2028.github.io/petalbalm/
- **Repository:** https://github.com/ekilroy2028/petalbalm
- **Release date:** December 3, 2026
 
### Pages
 
| Page | Purpose | Indexed? |
| --- | --- | --- |
| `index.html` | Home: brand intro, everyday shades, seasonal teaser, links to stores and contact | Yes |
| `shop.html` | Everyday shades, Clear, comparison table | Yes |
| `product-petal-pink.html`, `product-cherry-red.html`, `product-cocoa-brown.html` | One page per tinted shade, with `Product` JSON-LD | Yes |
| `seasonal.html` | Limited-edition collection, whole page in the seasonal theme | Yes |
| `about.html` | Brand story, how to get in touch, image credits (`#credits`) | Yes |
| `where-to-buy.html` | Four fictional stockists with a class-project notice | Yes |
| `contact.html` | Contact form and FAQ | Yes |
| `thanks.html` | Form result page | No (`noindex`) |
| `bag.html` | Where every "Add to bag" goes: explains there is no real bag or checkout | No (`noindex`) |
| `store-*.html` (4) | One notice per fictional store: "This store is not real" | No (`noindex`) |
| `pattern-library.html` | Internal pattern library (was `test.html`) | No (`noindex`) |
 
`sitemap.xml` lists the nine indexed pages.
 
## 32. What changed since Module 6
 
- **New pages:** Home, three product pages, Seasonal, About, Where to Buy with four store notices, Contact, Thanks and Bag. Module 6 only had `shop.html` and `test.html`, and 13 of their links returned 404 (section 30). All of them now work.
- **Renamed:** `test.html` → `pattern-library.html`. `halloween.html` became `seasonal.html`, so the same page can be reused every season.
- **Fonts:** self-hosted from `/fonts` (release sprint), with both SIL Open Font License files.
- **New stylesheet:** `css/background.css` (section 33).
- **Honesty about the project:** a class-project notice on Where to Buy, Contact, Bag, Thanks and each store page, and a short note on Home. The stockists are fictional, with original logos, so the site never implies that a real store sells this product.
- **"Add to bag":** every button now goes to `bag.html` instead of doing nothing (Module 5, still-limited list).
- **Image credit:** the Unsplash photo by Jen Vazquez is credited on `about.html#credits` (Module 4, section 8).
 
## 33. `background.css`
 
`styles.css` is unchanged apart from a comment. Everything new for this release is in a second file, `css/background.css`, which every page loads **after** `styles.css`.
 
- **Why a second file:** the release additions (decorative background, new page components, seasonal page fixes) are kept apart from the layered system built in Modules 2–6.
- **Unlayered on purpose:** `background.css` is not inside `@layer`, and unlayered styles beat every layer in `styles.css`. That's why the order of the two `<link>` tags matters, and why some rules use `:where()` to keep their specificity at zero, so component styles can still win where they should.
- **Decorative background:** SVG petal pattern (main) and moon-and-star pattern (seasonal), each under 1 KB, plus two soft corner glows. Turned off in print and in forced-colors mode. Solid surfaces sit behind cards, the form, the table and the FAQ so text never sits on the pattern.
- **Seasonal page:** the Module 3 theme was designed as a dark section (plum background, lavender accents). As a whole page it now sits on the cream background, so text uses brand burgundy `#7F2047` (9:1 on cream), and the focus ring, footer and skip link were changed to match (section 35, fixes 13–15).
- **New components:** hero (`.home-hero`, `.product-hero`), seasonal teaser, store cards, store notice card, class-project notice, call-to-action panel.
 
## 34. Release testing
 
All checks were run on December 3, 2026, in Chrome on macOS, with a second pass in Firefox (section 34.8). Screenshots are in `screenshots/` with the prefix `m7-`.
 
### 34.1 HTML validation
 
W3C Nu HTML Checker (vnu 26.11.28), by text input of the final files.
 
| Page | Errors | Warnings | Screenshot |
| --- | --- | --- | --- |
| Home | 0 | 4 | `m7-01-html-home.png` |
| Shop | 0 | 2 | `m7-02-html-shop.png` |
| Seasonal | 0 | 2 | `m7-03-html-seasonal.png` |
| Petal Pink | 0 | 1 | `m7-04-html-product-petal-pink.png` |
| Cherry Red | 0 | 1 | `m7-05-html-product-cherry-red.png` |
| Cocoa Brown | 0 | 1 | `m7-06-html-product-cocoa-brown.png` |
| About | 0 | 1 | `m7-07-html-about.png` |
| Where to Buy | 0 | 2 | `m7-08-html-where-buy.png` |
| Contact | 0 | 1 | `m7-09-html-contact.png` |
| Pattern library | 0 | 4 | `m7-09a-html-pattern-library.png` |
 
Every warning is the intentional `role="list"` (section 6). The first run of `product-cherry-red.html` had **2 errors**: the `<body>` tag and the whole header had been pasted twice, which also duplicated the `menu-toggle` ID. Fixed and re-checked (section 35, fix 10).
 
### 34.2 CSS validation
 
W3C Jigsaw (CSS level 3 + SVG).
 
| File | Errors | Warnings | Screenshot |
| --- | --- | --- | --- |
| `styles.css` | 2 | 4 | `m7-10-css-styles.png` |
| `background.css` | 0 | 0 | `m7-11-css-background.png` |
 
The two `styles.css` errors are the same container-query errors explained in section 6 (`container` on `.card-slot`, now line 412, and `@container`, now line 486). The line numbers moved because the font rules were added at the top. The warnings are the usual note that custom properties can't be checked.
 
### 34.3 Link check
 
W3C Link Checker on the live home page.
 
| Run | Broken links | Screenshot |
| --- | --- | --- |
| Before | 4 | `m7-12a-link-check-before.png` |
| After | 0 ("Valid links! Valid anchors!") | `m7-12-link-check.png` |
 
All four were files missing from the published site, not wrong links (section 35, fixes 16–18).
 
### 34.4 Responsive checks
 
DevTools device toolbar at 360, 768 and 1200px.
 
| Page | 360px | 768px | 1200px |
| --- | --- | --- | --- |
| Home | `m7-13` | `m7-14` | `m7-15` |
| Shop | `m7-16` | `m7-17` | `m7-18` |
| Seasonal | `m7-19` | `m7-20` | `m7-21` |
| Where to Buy | `m7-22` | `m7-23` | `m7-24` |
 
**Pass on all four pages.** No sideways scrolling, nothing overlapping or cut off. At 360px the Menu button shows and the hero photo moves below the text; the open menu is in `m7-25-menu-open-360.png`. At 768px the photo sits beside the text and product cards are in two columns. At 1200px the full nav shows with the current page in bold, and cards are in three columns with an empty fourth track (`auto-fill`, section 2).
 
### 34.5 Keyboard and focus
 
| Check | Result | Screenshot |
| --- | --- | --- |
| Skip link is the first Tab stop on Home | Pass | `m7-26-focus-skip-link.png` |
| Visible ring and dark fill on a focused button, Home | Pass | `m7-27-focus-button-home.png` |
| Focus ring on Seasonal | **Fail, then fixed.** The lavender ring was about 2.1:1 on cream (needs 3:1). Now burgundy, about 9:1. | `m7-28a-focus-seasonal-before.png`, `m7-28-focus-seasonal.png` |
| Focus in the Contact form | Pass | `m7-29-focus-contact-form.png` |
 
Tab order followed the reading order on every page tested, with no traps.
 
### 34.6 WAVE
 
| Page | Errors | Contrast errors | Alerts | AIM score | Screenshot |
| --- | --- | --- | --- | --- | --- |
| Home | 0 | 0 | 1 | 10 / 10 | `m7-30-wave-home.png` |
| Seasonal, before | 0 | 4 | 3 | 7.9 / 10 | `m7-31a-wave-seasonal-before.png` |
| Seasonal, after | 0 | 0 | 3 | 10 / 10 | `m7-31-wave-seasonal.png` |
 
The four Seasonal contrast errors were the three footer items (burgundy on the theme's dark midnight footer, about 1.8:1) and the skip link (burgundy on lavender, about 4.3:1). Both fixed (section 35, fixes 14–15). **Alerts:** "Redundant link", because the logo and "Home" sit next to each other and go to the same page. That's a common, expected pattern, so it was left as is.
 
### 34.7 Lighthouse
 
Mobile, navigation mode, in an Incognito window (so extensions didn't affect the run).
 
| Page | Performance | Accessibility | Best Practices | SEO | FCP | LCP | TBT | CLS | Screenshot |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Home | 100 | 100 | 100 | 100 | 1.1 s | 1.2 s | 0 ms | 0 | `m7-32-lighthouse-home.png` |
| Seasonal | 100 | 100 | 100 | 100 | 1.0 s | 1.1 s | 0 ms | 0 | `m7-33-lighthouse-seasonal.png` |
 
Module 4 recorded Performance 67 on `shop.html` (section 12, check 20). The main differences now are the self-hosted fonts (no Google Fonts stylesheet or extra connections) and running in Incognito. CLS is still 0, so the image dimensions and font fallbacks from Module 4 still hold.
 
### 34.8 Compatibility
 
**Tested:** Chrome and Firefox on macOS. I clicked through Home, Shop, a product page, Seasonal, Where to Buy, a store page and Contact in Firefox: fonts, backgrounds, layout and the form error matched Chrome (`m7-34-firefox-home.png`).
 
Newer features this site depends on, and what happens without them:
 
| Feature | Used for | Without support |
| --- | --- | --- |
| Cascade layers (`@layer`) | The whole `styles.css` structure | Required; supported in all current browsers |
| Media query range syntax (`width >= 50em`) | Breakpoints | Required; supported in all current browsers |
| Container queries | Wide card slot (pattern library) | Card stays stacked |
| Subgrid | Lining up card rows | Falls back to a flex column (section 6, check 18) |
| `:is()`, `:where()` | Seasonal text colour, low-specificity surfaces | Required; supported in all current browsers |
| `text-wrap: balance / pretty` | Headings and paragraphs | Normal wrapping |
| `:user-invalid` | Form errors only after the user types | Errors don't show; the browser's own message on submit still works |
 
## 35. Remediation log (final release)
 
| # | Problem | How it was found | Fix |
| --- | --- | --- | --- |
| 1 | Cherry Red card in the pattern library was missing its Add to bag button | Line-by-line file comparison | Restored the button and its closing tags |
| 2 | A personal note was pasted into the pattern library's HTML (line 45) | File comparison | Removed it |
| 3 | Seasonal page text was light lavender on cream and hard to read | Visual check | Brand burgundy `#7F2047`, about 9:1 |
| 4 | Dark first column of the seasonal table had dark text | Visual check | White text in that column |
| 5 | "Add to bag" row overlapped the description on seasonal cards | Visual check | Card restacked as a flex column on that page |
| 6 | Seasonal photos on Home were stacked with bullets | Visual check | More specific selector, so the `styles.css` list rule can't override it |
| 7 | Home page was the pattern library (noindex) | Review | Built a real home page; pattern library kept as its own page |
| 8 | Several page heads copied from other pages (About used the seasonal theme; Bag, Thanks and three store pages had wrong titles) | File audit | Each page has its own title, description, body class, current menu item and `noindex` where needed |
| 9 | `background.css` loaded before `styles.css` on Home and Shop, so it was overridden | File audit | Moved after `styles.css` on every page |
| 10 | `product-cherry-red.html` had a second `<body>` and header | HTML validator (2 errors) | Removed the duplicate |
| 11 | Live `seasonal.html` had Cherry Red's `<title>` | Keyboard test (browser tab) | Restored the Seasonal `<head>` |
| 12 | Shop metadata promised seven shades, shea butter and $5–$7 | File audit | Description, `og:description` and JSON-LD match the page |
| 13 | Seasonal focus ring about 2.1:1 on cream | Keyboard test | Burgundy ring, about 9:1 |
| 14 | Seasonal footer text about 1.8:1 on the dark theme footer | WAVE (3 contrast errors) | Blush footer, about 8:1 |
| 15 | Seasonal skip link about 4.3:1 | WAVE (1 contrast error) | Cream on burgundy, about 9:1 |
| 16 | `fonts/` folder missing from the repository | Link checker (404) | Added the four WOFF2 files and two licenses |
| 17 | `About.html` with a capital A; GitHub Pages is case-sensitive | Link checker (404) | Renamed with `git mv -f About.html about.html` |
| 18 | Cherry Red and Cocoa Brown product pages were saved inside `.vscode/` | Link checker (404) | Moved to the site root |
| 19 | `.store-card__logo` rule was missing its dot, so the store logos were never sized | Code review | Added the dot |
| 20 | `sitemap.xml` listed only `shop.html`, then lost its `<urlset>` tag | File audit | Nine public pages, valid XML |
| 21 | About page credited the photos to "Petal & Balm" and showed a placeholder email | File audit | Credits Jen Vazquez / Unsplash; email removed |
| 22 | Three of the four fictional store names matched real businesses (a Peony Apothecary, a Velvet Lane and a Copper & Clay) | My own web search before release | Replaced all four with names that searches didn't find: Plumquist Beauty, Tansywick Apothecary, Lumivelle Cosmetics, Quillberry Market. The file names stayed the same, so no links changed. |
| 23 | Seasonal page Menu button was very light (the theme's mist colour on cream) and hard to find | Final visual review | Burgundy text and border on cream, about 9:1 (`background.css`) |
| 24 | Header logo looked small and lost on wide screens | Final visual review | Raised the `--logo-height` token in `styles.css` from `clamp(1.75rem, …, 2.5rem)` to `clamp(1.8rem, …, 3.15rem)`. It still fits beside the Menu button at 320px. |
| 25 | Seasonal page background was plain cream, so it didn't feel seasonal | Final visual review | Moonlit blue background (`#E9EEF8`) with deeper blue corner glows behind the moons and stars. Burgundy text stays about 8:1. Re-checked with WAVE. |
 
## 36. Known limitations
 
- **No real shopping.** "Add to bag" goes to a class-project page. A working bag and checkout would need JavaScript, a server and a payment provider, which are outside this course.
- **Contact form is a demo.** It goes to `thanks.html` and nothing is sent. It still uses `method="get"`, so entries appear in the address bar (section 19).
- **Fictional stores.** Where to Buy lists made-up shops with original logos on purpose.
- **Menu is a checkbox** to screen readers (section 17, finding 9).
- **Content mismatch (section 13):** the photos show bullet lipsticks while the copy says lip balm.
- **Planning was informal.** I planned the site in my head and didn't draw wireframes before building. The sitemap and annotated wireframes in `planning/` were drawn at release from the finished pages.
- **No product pages for the seasonal shades.**
- **Canonical links** are on Shop, Seasonal, About and the product pages; Home, Where to Buy and Contact don't have one yet.
- **Testing limits:** two browsers, both on macOS (Chrome and Firefox); HTML validated by text input of the final files; the link check covered the home page and every page it links to, not a full recursive crawl. No screen reader pass yet (section 19, item 1).
 
## 37. Release readiness
 
The site is ready to release. All nine public pages validate with 0 HTML errors, `background.css` has 0 CSS errors, the link check found 0 broken links, the responsive checks passed at 360, 768 and 1200px, WAVE reports 0 errors and 0 contrast errors with an AIM score of 10 on both pages tested, and Lighthouse scores 100 in all four categories on Home and Seasonal. Every problem testing found was fixed and re-checked (section 35). The limits in section 36 are known, stated on the site where a visitor would meet them, and don't block release.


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
 
## 7. AI disclosure
 
**Tool:** Claude (Anthropic), used during this assignment.
 
- **Purpose:** to review my finished CSS and test page against the rubric, find bugs, suggest fixes, and help proofread these notes.
- **Output considered:**
  - Suggested code fixes, explanatory comments about the repeated token names.
  - A first review that found the unclosed layer, the unused seasonal tokens, and the error-color contrast failure.
  - A second review that found the misplaced block in the `states` layer, which broke the menu and dropped the utilities layer.
  - A third review that compared the Module 3 stylesheet with this README, found that the breakpoints and browser checks still described the older px version, and rechecked the contrast ratios from the hex values.
- **What I changed or decided:** I decided to have `.theme-seasonal` reuse the main token names instead of separate `--color-ts-*` names, and asked for comments explaining that anything outside the seasonal section uses the regular colors.
- **Verification:** I opened `test.html` and `shop.html` in Chrome and Firefox and ran every check in section 6, and recorded the results myself. Along the way I found and fixed several places where the stylesheet was not linked correctly. I re-ran both W3C validators on the final files.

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

### Module 5

**Tool:** Claude (Anthropic).

- **Purpose:** to run the automated and scripted accessibility checks, find problems, suggest fixes, draft sections 14–20, and check the pages against the six course readings.
- **Output considered:**
  - The contrast ratios for my Readiness 2 palette. Claude flagged the berry focus ring on plum (1.96:1) and the black swatch on plum (1.25:1). Both were already fixed in my Module 3 tokens, and this module confirmed it.
  - Test scripts (Playwright + axe-core) that ran in Claude's environment: axe at two widths, a Tab walk measuring each focus ring, reflow at 320px, 200% text, text spacing, forced colors, reduced motion, and an accessibility-tree sample. The raw results are `evidence/before.json` and `evidence/after.json`. The scripts aren't in the repository because they depend on Claude's test setup.
  - Findings 1–10 and the code changes for 1–8 and 10 in `shop.html`, `test.html` and `styles.css`.
  - Screenshots `m5-01` to `m5-08`.
  - Drafts of sections 14–20.
- **Limits of the AI testing:** it ran in headless Chromium only, with stand-in photos (Berry Bloom for every product) and fonts from `@fontsource` instead of Google. Forced colors and reduced motion were emulated, not set in an operating system. No real screen reader was used. Section 19 lists the checks I still need to do myself.
- **What I changed or decided:** I kept the fixes for findings 1–8 and 10 as suggested and applied them to my own `shop.html`, `test.html` and `styles.css`. I accepted leaving the Menu as a checkbox (finding 9) until JavaScript is added in a later module. I also updated the card comment in `styles.css` myself, so it says a stand-alone card is an `<article>`, not a `<section>`. I decided not to link this week's readings from the website itself, because they don't belong on a shop page, and cited them in section 20 instead.
- **Verification:** After making the changes, I had Claude double-check to make sure that the code still flows well. line by line. That caught a paste error that had duplicated the product cards in `test.html`, and two fixes I had missed (the `<article>` cards and the table label). 

### Module 6
 
**Tool:** Claude (Anthropic).
 
- **Purpose:** add the page metadata, check pages against Module 6 requirements and draft sections 21–30.
- **Output considered:**
  -   - The `<head>` additions in `shop.html` and `test.html` (description, canonical, theme-color, Open Graph/card tags, JSON-LD) and `sitemap.xml`.
  - A first draft that put `Product` markup for all seven balms on shop.html. When checked against Google's product snippet guide (single-product pages only), it was replaced with a `CollectionPage` block (section 26).
  - The decision not to add `robots.txt` on a GitHub Pages project site, checked against Google's robots.txt documentation.
  - A Python inspection script (`extruct` + Python's HTML, JSON and XML parsers) and its output, `evidence/metadata-check.json`. The script isn't in the repository because it depends on Claude's test setup.
  - The list of ranking claims not to make (section 29), with Google sources.
  - Drafts of sections 21–30, and removing a duplicated copy of the Module 3 disclosure in this section.
- **Limits of the AI testing:** it ran on local copies of files not the published site. The official validators (rows 26 and 30–35) need live URL and are mine to run; the local HTML check used an older Nu checker.
- **What I changed or decided:** _to fill in. For example: I pasted the `<head>` changes into my own files; my first paste was missing the meta description and the Cherry Red entry, which the check caught; I agreed to drop the Product markup until the product pages exist._
- **Verification:** _I ran rows 26 and 30–35 myself on the published site (View Source, W3C Nu HTML Checker, Schema Markup Validator, Rich Results Test, opengraph.xyz, Lighthouse, and the live sitemap), fixed what they found, re-ran them, and saved screenshots `m6-01` to `m6-09`._

### Module 7
 
**Tool:** Claude (Anthropic), used as an assistant during the final build and release.
 
**What it helped me do:**
 
- Compare versions of my pattern library line by line and point to the exact lines that were broken.
- Find decorative background for website decorative background. 
- Audit all my files together before release. This found the copied page heads, the stylesheet order, the out-of-date Shop metadata and the broken sitemap.
- Create fictional store names and logos, so the Where to Buy page would not send anyone to a real store expecting to buy this product.
- Draft this document from notes on what we had done. 
 
**What I decided, accepted or rejected:**
 
- I renamed Halloween to Seasonal, chose burgundy for the seasonal text, and asked for the class-project notices.
- I chose a simple class-project bag page over a more complex CSS-only bag.
- I rejected using real store logos and chose fictional stores instead.
- I removed the placeholder email rather than invent one.
- The seasonal shade names and scents were AI suggestions that I reviewed and approved.
- In my final visual review I asked for a darker seasonal Menu button, a larger logo and a blue seasonal background (section 35, fixes 23–25).
- I applied every fix to my own files myself, line by line.
 
**How I verified it:**
 
- I ran every release test myself on the published site (section 34), fixed what it found and re-ran it. Screenshots `m7-01` to `m7-34` are in `screenshots/`.
- I opened every page after each change, compared the code against my approved versions, and confirmed every store page says the store is fictional.
- I searched each store name myself. Three of the first four matched real businesses, so I had them replaced and searched the new names before publishing.