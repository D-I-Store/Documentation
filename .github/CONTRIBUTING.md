# Writing the D-I Store documentation

This repository is the documentation of every D-I Store resource. Every Markdown file here is published on the D-I Store website under `/docs`, and it reads just as well on GitHub. A push to `main` rebuilds the website (see `workflows/publish.yml`).

## Structure

One folder per resource, each with a `README.md` as its start page. Further pages sit next to it.

```
README.md                     -> /docs                      (introduction)
getting-started/README.md     -> /docs/getting-started
di_core/README.md             -> /docs/di_core
di_core/configuration.md      -> /docs/di_core/configuration
airdrops/README.md            -> /docs/airdrops
airdrops/call-items.md        -> /docs/airdrops/call-items
airdrops/images/drop.webp     (an image used by a page)
```

- File names are lowercase with dashes: `call-items.md`, not `Call Items.md`.
- A new folder is a new group in the sidebar. A new file is a new page in its group.
- Everything under `.github/` is not published.

## A page

```md
---
order: 2
icon: i-lucide-settings
---

# Configuration

One or two sentences that say what this page is for. This first paragraph is the page's lead and its description in search results.

## A section

Text, lists, tables and code.
```

- Start every page with exactly one `#` heading: it is the page title on the website and on GitHub.
- The first paragraph after it is the lead. Keep it short.
- Use `##` for sections and `###` below them. They form the "On this page" list.
- Front matter is optional:
  - `order`: position in the folder's group. `README.md` is always first; lower numbers come first after it.
  - `icon`: on a folder's `README.md` only, the icon of the group in the sidebar. Any Lucide icon as `i-lucide-<name>`, see https://lucide.dev/icons.
  - `title` / `description`: override the `#` heading or the first paragraph where they need to differ.

## Links and images

Write links the way GitHub understands them. The website rewrites them to its own addresses.

```md
[Call items](./call-items.md)
[di_core configuration](../di_core/configuration.md#ui-providers)
![A drop landing](./images/drop.webp)
```

Images live next to the pages that use them, in an `images/` folder. Keep them under 300 KB (WebP, 1280 px wide is plenty).

## Notes and warnings

GitHub's alert syntax becomes a styled box on the website:

```md
> [!NOTE]
> Useful information the reader should know.

> [!TIP]
> A better or faster way to do something.

> [!IMPORTANT]
> Something the reader must not miss.

> [!WARNING]
> Something that can break a server.

> [!CAUTION]
> Something that can lose data or money.
```

## Code

Always give the language: `lua` for Lua and config files, `bash` for `server.cfg` lines and console commands, `json` and `sql` where they apply.

## Style

- English, short sentences, active voice. Address the reader as "you".
- Never use the em dash. Use a comma, a colon, parentheses or a new sentence instead.
- Describe what the resource does today. Do not promise features.
- Configuration keys, file names, commands and exports always in `code`.
