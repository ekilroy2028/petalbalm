# Petal & Balm — Responsive Layout System (Module 3)
 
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
 
Both HTML pages and the stylesheet were run through the W3C validators after the final fixes. There are no HTML errors. The CSS errors and all the warnings are expected, for the reasons below.
 
| File | Validator | Errors | Warnings | Screenshot |
| --- | --- | --- | --- | --- |
| `test.html` | W3C Nu HTML Checker | 0 | 4 | `11-html-validator.png` |
| `styles.css` | W3C Jigsaw (CSS level 3 + SVG) | 2 | 3 | `12-css-validator.png` |
| `shop.html` | W3C Nu HTML Checker | 0 | 3 | `13-shop-html-validator.png` |
 
**HTML warnings (both pages):** every warning says the `list` role is unnecessary on `<ul>`. The role is there on purpose. Lists used for layout (product grid, swatches, footer links) have their bullets removed in CSS, and Safari with VoiceOver stops announcing a `<ul>` as a list when that happens. `role="list"` puts the list semantics back, so screen reader users still hear "list, 6 items." test.html has four of these lists and shop.html has three.
 
**Fixed during validation:** test.html had a stray `<` before a comment (`<<!--`) on line 63, which the HTML checker reported as an error. It has been removed.
 
**CSS errors:** both are for the container query, the `container` property on `.card-slot` (line 336) and the `@container` rule (line 399). Both are valid CSS from the CSS Containment Module Level 3 and work in current Chrome, Firefox and Safari, but Jigsaw doesn't recognize them yet. I kept them because the card-slot layout depends on them (see section 2).
 
**CSS warnings:** lines 142, 148 and 281 get the note that CSS custom properties are not checked statically. That's a general limit of the validator, not a problem in the code.
 
![W3C HTML validator result for test.html: no errors, four role="list" warnings](screenshots/11-html-validator.png)
 
![W3C CSS validator result for styles.css: two container-query errors, three custom-property warnings](screenshots/12-css-validator.png)
 
![W3C HTML validator result for shop.html: no errors, three role="list" warnings](screenshots/13-shop-html-validator.png)
 

## Known limitations and next steps
 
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