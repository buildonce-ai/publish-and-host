---
name: publish-and-host
description: 'Publish and host a web page made in this conversation with Build Once AI Pages: it goes online at its own address on buildonce.page in one step, ready to share with a link. Use when someone asks to publish, host, deploy, share or "put online" a page, an HTML file or a small static site; wants a link to send people; asks for free hosting for a page; or wants an invitation, event page, menu, résumé, portfolio, landing page, one-page website, link-in-bio page, product page, quiz or small web app they can share. Also for changing a page that is already online (same address), seeing which pages are online and until when, and taking a page down.'
---

# Publish and host a page with Build Once AI Pages

Build Once AI Pages hosts a page written in this conversation at its own address on `buildonce.page`,
exactly as it was written. The person gets a link they can share; the page can be changed later at
the same address.

## Connection

The tools come from the Build Once connector at `https://mcp.buildonce.ai`. The first call asks the
person to sign in to Build Once and allow the connection once. They need a Build Once account with a
confirmed email address.

If the tools (`publish_page`, `update_page`, `list_pages`, `get_page`, `delete_page`, `get_account`)
are not available, tell the person to add a connector with that address in their assistant's
settings, then try again. Do not switch to another hosting service unless they ask for one.

## The flow

1. **Write the page first**, complete, in the conversation or straight into the call. Follow
   [the publishing checklist](references/publishing-checklist.md): it is what decides whether a page
   goes online on the first try. For ideas and structure, see [page recipes](references/page-recipes.md).
2. **Publish:** `publish_page` with the page as `html`. For several files (images, a separate CSS or
   JavaScript file, a built project) send `files`, each with a `path` and its `content`; images and
   fonts as base64 with `"encoding": "base64"`. The start page is `index.html`.
3. **Report:** give the person the `address` from the reply. When the reply has an `online_until`
   date, say the page is online until then. Tell the person everything in `notes` (for example that a script
   from a site that is not allowed was removed).
4. **Stop there.** No plans, prices or upgrade suggestions unless the person asks what their options
   are; `get_account` then has the facts.

Publish only when the person asked for it. If they only asked for a page, write it and offer to
publish it.

## Changing, checking and removing

- **Change a page:** `update_page` with the page's `name` (from the publish reply or `list_pages`)
  and the whole page again, not only the part that changed. The address stays the same, so a link
  already shared keeps working.
- **Which page?** When the person names a page loosely ("my party page"), call `list_pages` and match
  by title; ask if more than one fits.
- **What is online:** `list_pages`; `get_page` for one page: online or paused, and until when.
- **Take a page down for good:** `delete_page`. It cannot be undone and the address stops working:
  name the page and ask before calling it.
- **How many pages the account keeps online, and for how long:** `get_account`. Its `plan` is the
  plan the account's pages are on; `page_days` is how many days a new page stays online (null: pages
  stay online).

## When a publish is refused

The reply says why and what to change. Typical reasons and the fix:

| Reason | What to do |
| --- | --- |
| The account already has as many pages online as it may | Say so plainly. Offer to update an existing page instead (`update_page`), or let the person delete one. |
| Script address without an exact version | Pin it (`chart.js@4.4.1`) and send again. |
| Project source (`package.json`, `.jsx`, `.ts`, `.vue`) | Build it and send the built files, or rewrite it as one HTML file. |
| Too large | Compress or shrink images, drop unused files. |
| Link to a blocked address (a link shortener) | Use the real address. |
| The content itself: imitates an organisation or person, asks visitors to sign in or pay, misleads visitors | Explain it to the person in your own words. Do not resend the same content reworded. |

Build Once checks every page before it goes online and takes down pages that are reported and found
to break its rules. Never publish a page that pretends to be another organisation or person,
collects sign-in or payment details, or is meant to mislead.
