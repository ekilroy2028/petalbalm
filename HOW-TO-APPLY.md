# Release sprint fixes: how to apply

These are the only files that change for the release sprint. Don't add any other pages yet; they belong to the final release.

## 1. Replace or add these files in your project folder

| File in this folder | What to do | What changed |
| --- | --- | --- |
| `shop.html` | Replace your `shop.html` | Fix 1: fonts load from `fonts/`, not Google. Fix 2: "six shades" is now "seven shades" (intro, meta description, og:description, JSON-LD); heading is "More balms (6)". Fix 3: the 7 "Add to bag" buttons are removed; the intro says "Online ordering is coming soon." |
| `test.html` | Replace your `test.html` | Fix 1: fonts load from `fonts/`. Fix 4: "Pink balm" is now "Petal Pink" (`product-petal-pink.html`) and "Red balm" is now "Cherry Red" (`product-cherry-red.html`). |
| `css/styles.css` | Replace your `css/styles.css` | Fix 1: four `@font-face` rules added at the top of the `tokens` layer. Nothing else changed. |
| `fonts/` (whole folder) | Add it next to your `css` and `img` folders | New: 4 font files (DM Sans 400/600/700, Italiana 400) and their 2 license files. |

Leave everything else alone: `img/`, `README.md`, `sitemap.xml` and `screenshots/` don't change.

Your folder should look like this afterwards:

```
petalbalm/
  css/styles.css      (replaced)
  fonts/              (new)
  img/                (unchanged)
  screenshots/        (unchanged)
  shop.html           (replaced)
  test.html           (replaced)
  README.md           (unchanged)
  sitemap.xml         (unchanged)
```

## 2. Push to GitHub

Commit message suggestion: `Release sprint: self-host fonts, fix shade count, remove dead buttons, fix test links`

Wait 1–2 minutes for GitHub Pages to rebuild.

## 3. Check the live site

Open https://ekilroy2028.github.io/petalbalm/shop.html (press Ctrl+Shift+R or Cmd+Shift+R to skip the cache) and confirm:

- [ ] The intro says "seven shades" and ends with "Online ordering is coming soon."
- [ ] The heading says "More balms (6)".
- [ ] There are no "Add to bag" buttons.
- [ ] Headings still use the thin Italiana font (if they look like Times, the `fonts` folder didn't upload).
- [ ] DevTools > Network > reload: no requests to fonts.googleapis.com or fonts.gstatic.com.
- [ ] W3C Nu HTML Checker on the live shop.html and test.html: 0 errors.
- [ ] Lighthouse (mobile, Incognito) on shop.html: write down FCP and LCP.
- [ ] Tab through the page once and save one focus screenshot.

## 4. Submit

Add your live Lighthouse numbers to the checklist doc, export it to Word, and submit it.