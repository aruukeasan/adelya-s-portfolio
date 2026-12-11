# Adelya Chyngyzova — portfolio site

Personal portfolio for Adelya Chyngyzova, a content creator, director and cinematographer
(Communication & Media student at the University of Central Asia, based in Bishkek & Naryn).
Live at https://adelyasportfolio.netlify.app/

## Layout

- `site/` — everything that gets published. Nothing outside it is public.
  - `site/index.html` — the whole site: one self-contained page (HTML + CSS + JS, no build step).
  - `site/images/` — every photo the page uses. Keep this folder free of unused files.
- `netlify.toml` — tells Netlify to publish `site/` only.
- `CLAUDE.md` — this file (not published).

## Editing content

All text, projects, jobs and links live in the `DATA` object at the top of `site/index.html`
(the block marked "EDIT HER INFO HERE"). Change content there, not in the HTML below it.

- **projects** (Work section): `title`, `by`, `category` (drives the filter buttons), `year`, `role`,
  `summary` (card), `description` (array of popup paragraphs), `tags`, plus media:
  - `image` cover (+ optional `imagePos`, e.g. `"center 6%"`, to adjust the crop),
  - `gallery` of stills shown in the popup,
  - `youtube` video id, or `reels` (Instagram reel ids; `label` is only used as the iframe title, never shown).
- **jobs** (Experience section): one short line per role = role + a measurable result.
  - `work: "<project title>"` adds a "See the work →" button opening that project's popup.
  - `group: "also"` moves a role into the smaller "Also" list (used for the teaching roles).
  - `link` makes the company name a link.
- **facts** are the About stats; keep them consistent with the projects and jobs
  (e.g. promo reels = 12 for Rocket Group + 6 for 4Life Naryn = 18).

## Conventions

- Work = her pieces (what she made); Experience = the timeline of roles (CV-style).
  The same internship may appear in both, linked by `work:`. Don't duplicate the long text:
  details go in the Work popup, Experience stays one line.
- Media roles first; teaching roles stay in "Also", not removed.
- Style: dark/orange theme (light mode via toggle), Syne + Inter fonts, film touches (REC loader,
  timecode). Keep new UI consistent with it, and check both themes and phone width.
- Instagram links: strip tracking params, keep only the reel id.
- Contact: email, WhatsApp (wa.me link), Instagram, LinkedIn. Her phone number is not written out on the page.

## Link preview & QR

- `site/images/share.jpg` (1200×630) is the Open Graph image; the `og:*` tags in `<head>` point to the
  absolute Netlify URL. If the domain changes, update `og:url`, `og:image` and `canonical`.
- QR codes for print were made separately and are not part of the site.

## Previewing & publishing

- Preview locally: serve `site/` with any static server (e.g. `py -m http.server 5173 -d site`)
  and open http://localhost:5173 — YouTube/Instagram embeds need http, not file://.
- Publishing: if Netlify is connected to the GitHub repo, pushing to `main` deploys automatically.
  Otherwise upload a zip of the *contents* of `site/` via Netlify's "Drop new files".
  On Windows build that zip with forward-slash entry paths (`images/x.jpg`); PowerShell 5.1's
  Compress-Archive writes backslashes, which breaks every image on Netlify.
