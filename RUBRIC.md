# Grading table → where it is fulfilled

A short map from each row of the course grading table to the artefact that answers it.
Everything below can be checked in the browser on https://liee-zh.github.io/fitsip-studio/.

| Criterion | How this site answers it |
| --- | --- |
| **Semantic structure** — appropriate use of HTML and semantic elements | `header`/`nav`/`main`/`section`/`article`/`aside`/`footer`; one `h1` per page and a clean heading outline; `figure` + `figcaption` for the hero video; `dl` for studio details; `<details>/<summary>` for the session breakdown and ingredient lists; `time`-style hour ranges as plain text inside `dd` |
| **Coherent user experience** | five pages with the same header, footer and card language; each page states where the visitor is (`aria-current`, page heading, eyebrow line); the class and menu cards always show price, duration/energy, level and coach in the same order; weekdays, durations and labels are localised in all five languages |
| **Usable navigation** | real page links in `nav` (no JavaScript), a language switcher that goes to the equivalent page in the other language (`hreflang` + `rel="alternate"`), six anchored menu categories, "see full membership plans" and CTA links on every entry point |
| **Media optimisation, ca. 300–400 kB** | 68 AVIF images at 400 px (317.0 kB) + 7 s muted H.264 hero clip (68.8 kB) + poster (6.2 kB) = **392.0 kB** in total; every image is lazy-loaded with `width`/`height`; the video does not autoplay |
| **Responsive design** | mobile-first CSS with breakpoints at 480/680/900/1320 px, single column → two → three columns; header reflows; checked at 390 px, 768 px and 1280 px |
| **Accessibility implementation** | skip link, `aria-label` on both navigations, `aria-current`, `aria-describedby` on the form, text alternatives for every image, `aria-hidden` on decorative marks, visible `:focus-visible` outlines, colour pairs above WCAG AA, no motion without a click |
| **Styles in a separate stylesheet** | one file: `css/styles.css`, 14 numbered sections with comments (tokens, base, header, rail, hero, cards, forms, footer, breakpoints) |
| **Required HTML elements implemented** | `<ul>/<li>` (class list, menu, muscle and allergen chips, stats, why-list, plan benefits), a real `<table>` with `<caption>` and `<th scope="col">` on the membership page, buttons and CTAs built with CSS (`.btn`, `.btn-primary`, `.btn-outline`, `.btn-ghost`) |
| **Accessibility of the content** | meaningful `alt` texts written per image, labels tied to every form field with `for`/`id`, headings never skipped, contrast checked by hand, language of the document set per folder (`lang="zh"`, `lang="fi"`, …) |
| **Usability and user-centredness** | prices, opening hours, phone and e-mail repeated in the footer; the form explains itself before the visitor fills it in; the menu shows nutrition and allergens without opening anything; the error-prone parts (submitting a form with no backend) are removed instead of faked |
| **Valid, effective technical implementation** | HTML5 + CSS3 only, no JavaScript file anywhere, no build step, no third-party request; `html lang`, `charset`, `viewport`, `description`, `theme-color`, favicon as inline SVG; relative links so the site also works from disk |
| **Clear naming and commenting of HTML/CSS** | class names describe roles (`.class-card`, `.menu-grid`, `.form-note`, `.side-rail`), HTML is indented and grouped with comments (`<!-- the studio loop is muted … -->`), CSS is split into commented sections |
| **Planned changes reported** | [`CHANGES.md`](CHANGES.md) — three submissions, what changed and why, including the form decision and the removal of JavaScript |
| **Presentation with the whole group present** | live site plus this README, `CHANGES.md` and the screenshots in the presentation folder |