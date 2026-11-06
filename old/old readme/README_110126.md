# Petal & Balm — CSS Architecture Package
 
Websites selling different types of custom lipstick.
 
**Author:** Elizabeth Kilroy
**Repository:** https://github.com/ekilroy2028/petalbalm
**Published preview:** https://ekilroy2028.github.io/petalbalm/test.html
 
## Files
 
| File | Purpose |
| --- | --- |
| `css/styles.css` | The one stylesheet for the whole site, split into cascade layers. |
| `test.html` | Pattern library: every component in the main theme, then in the seasonal theme. Used for the width, focus and print checks. |
| `README.md` | These architecture notes. |
 
To view the test page, keep `test.html` next to the `css` folder (which holds `styles.css`) and open `test.html` in a browser.
 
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
| `tokens` | Custom properties only: brand colors, seasonal colors, type, spacing, shape, focus. |
| `base` | Reset and plain HTML elements (`body`, headings, links, images). |
| `layout` | Placing things on the page: `.container`, `.section`, `.grid`, `.split`, `.row`. |
| `components` | Repeated patterns: skip link, button, header/nav, card, swatch, comparison table, form field, FAQ, footer. |
| `states` | Hover, focus-visible, current page, menu open, disabled, invalid field. Comes after components so a state always beats a component's normal look. |
| `utilities` | Single-job classes that should win over components: `.visually-hidden`, `.flow`, `.measure`, `.text-center`. |
| `overrides` | Documented one-offs only. Currently one: below 1024px, the contact page stacks the form and FAQ and centers the form. |
| `print` | Last, so print rules beat everything. |

Breakpoints are `600px` (medium) and `1024px` (wide), mobile first
 
## 2. Token decisions

All reusable values live in the `tokens` layer and are named by **job, not appearance**. For example, I use `--color-accent` rather than `--berry`, so the name stays correct if the color changes.

- **Color:** `--color-bg`, `--color-surface`, `--color-text`, `--color-muted`, `--color-accent`, `--color-on-accent`, `--color-border`, `--color-focus`, `--color-error`, `--color-swatch-outline`.
- **Type:** `--font-heading` (Italiana, for the logo and headings only, because it is slim and decorative) and `--font-body` (DM Sans). Five size steps run from `--text-s` to `--text-2xl`, and the hero size uses `clamp()` so it is 2rem on phones.
- **Spacing:** five steps, `--space-xs` to `--space-xl`.
- **Shape and sizes:** `--radius-s/m/round`, `--max-page`, `--max-form`, `--max-text`, and `--tap-min: 44px` for touch targets.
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

`.theme-seasonal` is the only place seasonal colors are written. To change seasons (for example, from Halloween to 4th of July), only the values in that block change. The class can go on `<body>` for a full seasonal page, or on one section, as in `test.html`.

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
 
## 3. Naming approach
 
- **Components** use a block name with BEM-style modifiers and elements: `.btn` and `.btn--outline`, `.swatch` and `.swatch--pink`, `.field` and `.field__error`.
- **Layout classes** describe the arrangement, not the content: `.grid`, `.split`, `.row`.
- **Utilities** describe their one job: `.visually-hidden`, `.measure`.
- **Page classes** (`.page-contact`) are used only in the `overrides` layer.
- **Tokens** are named by job (see section 2).
## 4. Refactoring evidence
 
| # | Before | After | Why |
| --- | --- | --- | --- |
| 1 | A missing `}` left `@layer tokens` open, so every other layer was nested inside it. Rules placed directly in `tokens` outranked its nested layers, so the print colors never applied. | Closed `tokens` after the seasonal block, and removed the stray `}` at the end of the file. All eight layers are now top level, in the declared order. | The cascade strategy only works if the layers are in the declared order. |
| 2 | The seasonal theme defined separate `--color-ts-*` values, but no component read them, so the Halloween section looked like the main theme. | `.theme-seasonal` now sets the same token names as `:root`, with seasonal values. | Components update automatically, and there is one place per theme to change colors. |
| 3 | Error colors were `#ff002b` (about 3.8:1 on cream, failing AC2) and `#00ff0d` (green, which reads as "success"). | `#A3122A` (7.4:1 on cream) and `#FFB4C2` (10.1:1 on plum). | Readable, and still clearly an error color. |
| 4 | The disabled button changed color on hover. | `.btn:not(:disabled):hover`. | A disabled button should not look clickable. |
| 5 | If the phone menu was opened and the window widened, the `states` rule `display: block` broke the desktop nav. | The "menu open" rule now applies only at `(width < 600px)`. | States should not override layout outside the size they are meant for. |
| 6 | A copy of the contact-page override had been pasted into the `states` layer in place of the menu rule, with an extra `}`. The menu could not open, the extra `}` made the browser drop the whole `utilities` layer, and the focus and invalid-field rules ended up outside every layer. | Removed the duplicate block and the extra `}`, and restored the menu rule. The contact-page rule now lives only in `overrides`. | One home per rule, and every layer works as declared. |
| 7 | The scrollable table wrapper was a `<figure>`. | `<div role="region" tabindex="0" aria-label="…">`. | A labeled region is the standard pattern for a keyboard-scrollable table. |
 
 
## 5. Browser checks
 
Checked on `test.html`.
 
**Browsers used:** Chrome and Firefox
 
| Check | What to look for | Result |
| --- | --- | --- |
| Narrow (about 360px) | One-column cards; Menu button shows and opens the nav; the table scrolls on its own and the Shade column stays pinned; no sideways page scroll. | Pass |
| Medium (about 768px) | Two-column cards; nav visible without the Menu button; the form and FAQ stack (they sit side by side from 1024px). | Pass |
| Wide (1200px+) | Three-column cards; form and FAQ side by side; content stops at 1200px and centers. | Pass |
| Menu then resize | Open the menu at narrow width, then widen the window: the nav still shows as a row. | Pass |
| Keyboard focus, main theme | Tab from the top: the skip link appears first; every link, button, field, summary and the table show a berry focus ring. | Pass |
| Keyboard focus, seasonal | Inside the Halloween section, the focus ring is lavender and visible on plum. | Pass |
| Current page | "Shop" is bold with a thick underline (not color alone). | Pass |
| Invalid field | Type in a required field and clear it, or submit empty: a red border and error message appear only after interaction. | Pass |
| Disabled button | It is faded, shows the not-allowed cursor, and does not change on hover. | Pass |
| Print preview | Black on white, including the Halloween section; header, footer, buttons and form hidden; swatch colors still print; cards and table not split across pages. | Pass |

### Screenshots

Captured from the final `test.html`.

### Validation

**HTML validator (W3C Nu):** no errors.

![W3C HTML validator result with no errors](screenshots/11-html-validator.png)

**CSS validator (W3C Jigsaw):** no errors.

![W3C CSS validator result](screenshots/12-css-validator.png)

 
 
## 6. Known limitations and next steps
 
- The outline button's border stays the accent color on hover while its fill changes. A `--btn-border` component token would let the hover state change it too.
- Print resets text, background, surface, muted and swatch-outline colors. Accent, border and error colors are not reset, so they could print faintly on a seasonal page if those elements are shown in print later.

## 7. AI disclosure
 
**Tool:** Claude (Anthropic), used during this assignment.
 
- **Purpose:** to review my finished CSS and test page against the rubric, find bugs, suggest fixes, and help proofread these notes.
- **Output considered:**
  - A first review that found the unclosed layer, the unused seasonal tokens, and the error-color contrast failure.
  - A second review that found the misplaced block in the `states` layer, which broke the menu and dropped the utilities layer, and listed where the README did not match the CSS.
  - Suggested code fixes, explanatory comments about the repeated token names, and contrast ratios.
  - Contrast ratios.

- **What I changed or decided:** I asked for the seasonal colors to keep separate `--color-ts-*` names, because repeating the same names was confusing to read. I also asked for comments explaining that anything outside the seasonal section uses the regular colors.
- **Verification:** 
I opened test.html in both Chrome and Firefox and conducted all the checks outlined in Section 5. I noticed several instances where the CSS file was not properly linked to the HTML file, so I went in and resolved those issues. This HTML file serves as a test for when the website goes live; please note that it is not the final version. It's a preliminary setup to give you a sense of the design. We'll revisit the HTML file later to fine-tune it, but for now, this is a basic structure of what it is intended to look like.