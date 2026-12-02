# Publishing checklist: what goes online on the first try

Build Once hosts the files exactly as sent. Nothing is installed, built or run on the server.

## The page

- **One HTML file is the normal case:** `index.html` with its CSS in `<style>` and its JavaScript in
  `<script>`. Menus, tabs, galleries, calculators, quizzes and small games work.
- Give it a `<title>` (it names the page in the person's list) and
  `<meta name="viewport" content="width=device-width, initial-scale=1">`; most visitors open a shared
  link on a phone.
- A short `<meta name="description">` and an `og:title` make the link preview look right when it is
  shared in a chat.

## Several files

Pass `files` instead of (or as well as) `html`: each entry has a `path` and its `content`.

- Accepted: HTML, CSS, JavaScript, JSON, images (PNG, JPEG, GIF, WebP, AVIF, SVG, ICO) and fonts
  (WOFF, WOFF2). Images and fonts as base64 with `"encoding": "base64"`.
- Paths are relative (`index.html`, `css/site.css`, `img/photo.jpg`), and the page refers to them
  the same way.
- At most 100 files. All files together: 5 MB on the free allowance, more on a paid plan
  (`get_account` does not report bytes; if a publish is refused as too large, shrink the images).

## Projects with a build step

React, Vue, Svelte, Astro, TypeScript or Tailwind-with-a-build projects: build them and send the
output (the contents of `dist/` or `build/`), never the source or `package.json`. Without a way to
build, rewrite the project as one HTML file; a single page can load React and Babel from a listed
library.

## Code, styles and fonts from other websites

They load only from well-known libraries:

| Kind | Hosts |
| --- | --- |
| Scripts | cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, cdn.tailwindcss.com, ajax.googleapis.com, code.jquery.com |
| Style sheets | cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, fonts.googleapis.com, fonts.bunny.net |
| Fonts | fonts.gstatic.com, fonts.bunny.net, cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com |

- **Pin the exact version** of every script: `https://cdn.jsdelivr.net/npm/chart.js@4.4.1`, not
  `chart.js`, `@4` or `@latest`; Tailwind's browser script as `https://cdn.tailwindcss.com/3.4.17`.
  An address that could later serve a different file is refused (a script with an `integrity` hash
  is accepted).
- Anything from another host is removed and named in `notes`: put that code in the page instead.

## What a page cannot do

- **Send data elsewhere.** A script can read the page's own files (a `data.json` sent with the page)
  and the libraries above, not an outside API. Frames and embeds (`<iframe>`) are removed.
- **Collect form input.** Forms are shown but send nothing. For contact, use a `mailto:` link, a
  phone number or a link to a booking page.
- **Ask for passwords or payment details.**
- **Link to link shorteners** (bit.ly and similar): use the real address.

Images from other websites load over `https`.
