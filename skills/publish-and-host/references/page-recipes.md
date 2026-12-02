# Page recipes

Short structures that publish well. Write the real content the person gave you; where something is
missing, ask or leave a clearly marked placeholder rather than inventing facts (dates, prices,
addresses, names).

## Invitation or event page

Title and date first, large. Then time, place (with a map link), what to bring or wear, and how to
reply (`mailto:` link or a phone number: forms do not send). Optional: a countdown in JavaScript and
an "Add to Google Calendar" link (`https://calendar.google.com/calendar/render?action=TEMPLATE&...`).

## Menu, price list or opening hours

Group by section; each item with name, short description, price. A sticky section bar on phones.
Opening hours and address at the bottom. Mark allergens or dietary labels consistently.

## Résumé or CV

Name, role, one-line summary, contact links. Experience newest first (role, organisation, dates,
two or three results each), skills, education. Add a print style sheet (`@media print`) so it prints
on one or two pages.

## Landing page or one-page website

Headline that says what it is, one sentence for whom, one primary action (a `mailto:`, booking or
shop link). Then three short benefit blocks, social proof if the person supplied it, and a short FAQ.
Keep it fast: system fonts or one web font, compressed images.

## Portfolio or gallery

A grid of work with captions; a lightbox in plain JavaScript. Send the images as files (base64) or
link to `https` images the person already hosts.

## Link-in-bio page

Avatar, name, one line, then a stack of large tap targets (one per link), social icons as inline SVG.
Centred, one column, works at 360 px wide.

## Quiz, calculator or small tool

All logic in one `<script>`; state in memory or `localStorage`. Data the tool needs goes in the page
or a JSON file sent with it.

## After publishing

Offer one concrete next step only if it helps: "Want me to change anything? The link stays the same."
