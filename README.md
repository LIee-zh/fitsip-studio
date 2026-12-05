# Fit & Sip Studio — course project website

**Course:** Digital Services (Haaga-Helia University of Applied Sciences)
**Student:** Ziheng Zhou
**Live site:** https://liee-zh.github.io/fitsip-studio/
**Stack:** HTML5 + CSS3 only. **No JavaScript, no build step, no backend, no database.**

Fit & Sip Studio is a fictional fitness studio with a healthy café in Chengdu. The site
presents the studio, the class timetable, the café menu, the membership plans and a contact
page.

---

## 1. Site structure

The site is a set of real static pages. Every page exists in five languages, so the whole
site is **25 HTML pages** sharing **one stylesheet**:

```
index.html            home                     zh/  fi/  ko/  ja/   (same five pages)
classes.html          classes + café menu
membership.html       plans and plan comparison table
about.html            studio, coaches, opening hours
contact.html          contact details + contact form (design demo)
css/styles.css        the only stylesheet, 14 commented sections
assets/img/*.avif     68 images (400 px wide, AVIF)
assets/video/hero.mp4 7 s studio clip, 480 px wide, muted, no audio track
```

Language versions are real directories (`/zh/`, `/fi/`, `/ko/`, `/ja/`), not a JavaScript
switch, so each language has its own URL, its own `<html lang="…">` and works with
JavaScript disabled and with screen readers.

## 2. How the sections map to the HTML

| Page | Main semantic elements |
| --- | --- |
| home | `header`, `nav`, `main`, `section`, `article`, `figure`/`figcaption`, `video`, `ul`/`li` |
| classes | `section` per class group, `ul`/`li` card lists, `details`/`summary` for the session breakdown and ingredients, `h3` per card, muscle and allergen chips as `ul` |
| membership | `article` per plan, `<table>` with `<caption>` and `<th scope="col">` for the plan comparison |
| about | `article` for the studio story, definition list for facts, coach cards |
| contact | `form` (design demo), `fieldset`-free simple rows, `label` for every field, `dl` for studio details |

Requirements from the assignment that are covered explicitly: `<ul>/<li>` lists everywhere,
a real `<table>` on the membership page, buttons and CTAs built with CSS only (`.btn`),
`<details>/<summary>` used instead of JavaScript tabs, and `<figure>/<figcaption>` around the
hero video.

## 3. Media budget

| Asset | Size |
| --- | --- |
| 68 AVIF images (400 px wide, quality 38) | 317.0 kB |
| hero video (7 s, 480 px, H.264, muted, no audio) | 68.8 kB |
| hero poster frame (AVIF) | 6.2 kB |
| **Total media** | **392.0 kB** |

That is inside the 300–400 kB target in the grading table. Every `<img>` carries `width`,
`height`, `loading="lazy"`, `decoding="async"` and a descriptive `alt`; the video is not
autoplaying, so nothing moves or downloads until the visitor asks for it.

## 4. Responsive design

Mobile first. Breakpoints at 480 px, 680 px, 900 px and 1320 px:

- one column on phones, two columns from 680 px, three columns from 900 px;
- the page-link rail (`aside.side-rail`) only appears at 1320 px and above, where there is
  room next to the 1040 px content column;
- header reflows on small screens: brand and language links on the first line, the five page
  links underneath;
- tested at 390 px, 768 px and 1280 px.

## 5. Accessibility

- skip link to `#main-content` on every page;
- one `h1` per page, headings follow the document outline (no skipped levels);
- landmarks: `header`, `nav` with `aria-label`, `main`, `footer`, `aside`;
- `aria-current="page"` on the active page link and `aria-current="true"` on the active
  language;
- every image has a text alternative; decorative rules and the side-rail dot are
  `aria-hidden`;
- the form has a visible `label` for every field, a `hint` for the optional phone number, and
  `aria-describedby` pointing at the note that explains the demo;
- colour contrast: dark green `#123028` on cream `#FBF7EE`, orange `#C24A1E` on white, all
  above WCAG AA for normal text;
- visible focus rings (`:focus-visible`) on links, buttons and form fields;
- no motion starts by itself: the hero video is paused until the visitor presses play.

## 6. The contact form is a design demonstration

The teacher's feedback was that a submission form cannot be implemented with HTML and CSS
alone. The site now follows that rule:

- the form **looks** like the original form (name, e-mail, phone, interest, message);
- it has **no `action`, no `method` and no `name`-based submission target**, and the only
  button is `<button type="button">`, so pressing it cannot send anything anywhere;
- a note under the button says the form is a demonstration, and the real contact route is
  `mailto:` / `tel:`;
- there is no JavaScript at all on the site, so nothing is validated, collected or stored.

If the course later requires a working form, restore the archived version described in
section 9.

## 7. Plan changes (reported as required by the grading table)

The changes compared with the previous submission, and the reasons, are listed in
[`CHANGES.md`](CHANGES.md). In short:

1. JavaScript removed from the whole site; the five views of the single-page version became
   separate HTML pages, and the ten classes, four personal-training plans, 55 menu items and
   five languages are now static HTML.
2. The stylesheet was moved out of the page into `css/styles.css`.
3. Images and the hero video were taken out of the HTML (they were inlined as base64) and
   compressed to 392 kB in total.
4. The contact form came back as a non-submitting design demo.

## 8. Running it locally

No build step is needed:

```
python -m http.server 8000
```

then open http://127.0.0.1:8000/. Opening `index.html` directly from disk also works, because
there is no JavaScript and no fetch.

## 9. Versions and rollback

Older versions are kept as git tags, so a working-form version can be restored at any time:

| Tag / commit | What it is |
| --- | --- |
| `v4-static-html-css` | this version: 25 static pages, HTML + CSS only, non-submitting demo form |
| `v3-working-form` | the earlier single-page version with a real Supabase-backed form (JavaScript) |
| `v2-no-form-js` | the single-page version with the form removed completely |

To restore the working-form version: `git checkout v3-working-form -- index.html` (or
`git checkout v3-working-form` for the whole tree).