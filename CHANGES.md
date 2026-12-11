# Changes to the plan — Fit & Sip Studio website

This file reports every change made to the plan after the first submission, as required by the
grading table ("planned changes must be reported").

## Submission 1 — single page, JavaScript, working form (16.47 / 20)

One `index.html` of about 5.9 MB with everything inlined: all images as base64 data URIs, one
inline `<style>` block, one inline `<script>` block that switched between five views, sorted
the menu, filtered the class list, translated the page and posted the contact form to a
Supabase endpoint.

Teacher feedback received: *"a submission form cannot be implemented using HTML and CSS
alone, so the final website must not include a fully working form."*

## Submission 2 — same page, form removed

The whole `<form>` block, the Supabase keys and the submit code were deleted and replaced by a
static "How to reach us" card with `mailto:` and `tel:` buttons. This fixed the form problem
but left two other weaknesses of the grading table untouched: everything was still one huge
file with an inline stylesheet, and the images were still inlined.

## Submission 3 (this version) — static multi-page site, HTML + CSS only

### What changed and why

| # | Change | Reason |
| --- | --- | --- |
| 1 | JavaScript removed completely; the site has no `.js` file at all | "styles and behaviour should be in an external stylesheet" and the form must not work; a JS-free site guarantees no hidden submission logic |
| 2 | The single page became **25 real pages** (5 pages × 5 languages, in `/zh/`, `/fi/`, `/ko/`, `/ja/`) | proper URLs, one `h1` per page, working browser back/forward and deep links without JavaScript |
| 3 | The five in-page "views" became real pages: home, classes & café, membership, about, contact | navigation is now a real `nav` with `aria-current="page"` instead of JavaScript tabs |
| 4 | Menu categories (smoothies, bowls, juices, coffee, light meals, snacks) became six anchored `section`s with anchor links instead of the JS filter | same content, no script needed |
| 5 | Session breakdown and ingredient lists moved into `<details>/<summary>` | keeps the cards compact without JavaScript |
| 6 | The inline `<style>` became **`css/styles.css`**, written by hand and split into 14 commented sections | requirement: styles in a separate, commented stylesheet |
| 7 | All base64 images were extracted, resized to 400 px and converted to AVIF; the inlined video was extracted and re-encoded (7 s, 480 px, muted, no audio) | total page weight went from 5.9 MB to a **392 kB media budget**, inside the 300–400 kB target |
| 8 | `width`/`height`/`loading="lazy"`/`decoding="async"` added to every image | performance and layout stability |
| 9 | `<figure>` + `<figcaption>` around the hero video; `<article>` for each class, plan and menu card | semantic structure |
| 10 | A `<table>` with `<caption>` and `<th scope="col">` on the membership page | requirement: a real table |
| 11 | The contact **form returned as a design demo**: same fields as before, no `action`, no `method`, single `<button type="button">`, plus a note explaining that it cannot send anything | teacher feedback: the form must not be a working form |
| 12 | Skip link, `:focus-visible` rings, `aria-current`, `aria-hidden` decorations, `lang` per language folder | accessibility |
| 13 | `a11y-check.html` (a duplicate copy of the old page kept only for accessibility testing) was deleted | one source of truth, no duplicate site |
| 14 | Weekday names, durations and coach labels are localised in all five languages | coherent user experience per language |
| 15 | A **Clear form** button (`<button type="reset">`, plain HTML) sits next to *Send message* | visitors can empty the demonstration form in one click; a reset button needs no script, while a per-field clear button would require JavaScript and was therefore not added |
| 16 | **The contact form was removed completely** and replaced by a "How to book" card: three numbered lines (class or plan, two suitable times, name and phone) plus `mailto:` and `tel:` buttons | final decision on the teacher's feedback: even a form with no `action` still looks like a form that could work. A static site cannot submit anything, so the page now shows only what it can really do. Booking by e-mail and phone is honest and needs no server |

### What stayed the same

- The visual identity: deep green, cream and orange palette, the "Fit & Sip" wordmark, the same
  photography and the same prices (¥120 drop-in, ¥380 monthly, ¥3,500 annual).
- All content: 10 group classes, 4 personal-training plans, 55 café items with nutrition and
  allergens, membership comparison, studio details.

### Known limits (stated honestly)

- There is **no contact form at all** now, by design: a form that really sends data needs a
  server. The contact page explains this and offers `mailto:` and `tel:` instead.
- The hero video is muted and has no audio track; there are no captions because there is no
  speech in it.
- Five full language versions make the repository larger than a single page would be; that is
  intentional, since each language now has its own URL.

### Where the earlier versions are

| Tag | What it is |
| --- | --- |
| `v3-working-form` | the first submission: one page, JavaScript, a form that really posted to a database |
| `v2-no-form-js` | the same page with the form deleted |
| `v4-static-html-css` | the 25-page static rebuild |
| `v4-form-nosubmit` | the static site with the demonstration form (no `action`, `type="button"`) and the Clear form button |
| `v5-no-form` | **current**: the same site with the form removed and the booking card in its place |

`git checkout v4-form-nosubmit -- .` restores the demonstration-form version.