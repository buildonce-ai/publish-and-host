# Publish and host web pages from your AI

**Build Once AI Pages** puts the web pages your AI assistant makes online, at their own address on
`buildonce.page`, in one step:

> Make an invitation page for Saturday's garden party and **publish it**.

The page goes online exactly as it was written and you get a link to share. Change it later and the
link stays the same.

This repository gives your assistant what it needs to do that well:

- **The `publish-and-host` skill**: how to write a page that publishes on the first try (one HTML
  file, pinned library versions, no build step on the server), how to report the address, change a
  page at the same address, and handle a refusal.
- **The Build Once MCP server** at `https://mcp.buildonce.ai`: the tools that publish, update, list
  and take down pages in your Build Once account. Sign-in happens in the browser; there is no key to
  paste.

Works with any MCP client: chat apps that take custom connectors, coding agents and editors.

## What you can ask

- "Make a one-page site for my bakery and publish it."
- "Host this HTML file and give me the link."
- "Publish the `dist` folder of this project."
- "Change the date on the page I published yesterday."
- "Which of my pages are online, and until when?"
- "Take my résumé page down."

## What a page can be

HTML with its CSS and JavaScript, images and fonts, up to 100 files. Scripts run, so menus,
galleries, calculators, quizzes and small games work. Code and fonts from outside load from
well-known libraries (jsDelivr, unpkg, cdnjs, esm.sh, Google Fonts, Bunny Fonts and a few more) with
an exact version. Forms are shown but send nothing, and pages cannot ask for passwords or payment
details. Every page is checked before it goes online.

## Setup

1. Create a Build Once account at [buildonce.ai](https://buildonce.ai) and confirm
   your email address.
2. Add the connector: `https://mcp.buildonce.ai`. In a plugin-aware client, install this repository
   as a plugin and the connector and the skill come together.
   In Claude Code:

   ```
   /plugin install buildonce --marketplace buildonce-ai/publish-and-host
   ```
3. Ask for a page and say "publish it". The first time, your assistant asks you to sign in to Build
   Once and allow the connection.

## Tools

| Tool | What it does |
| --- | --- |
| `publish_page` | Puts a new page online and returns its address |
| `update_page` | Replaces a page with a new version at the same address |
| `list_pages` | The account's pages, whether each is online, and until when |
| `get_page` | One page's address and status |
| `delete_page` | Takes a page offline for good |
| `get_account` | The plan the pages are on and how many pages can be online |

## Links

- [Build Once AI Pages](https://buildonce.ai/ai-pages/)
- [Documentation](https://buildonce.ai/docs/ai-pages/): setup for each assistant, the tools, what a page can contain
- [Privacy policy](https://buildonce.ai/legal/privacy/) · [Terms](https://buildonce.ai/legal/terms/) · [Acceptable use](https://buildonce.ai/legal/acceptable-use/)
- Support: support@buildonce.ai

## License

MIT
