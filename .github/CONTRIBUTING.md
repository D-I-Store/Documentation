# Writing the D-I Store documentation

Every Markdown file in this repository is published on the D-I Store website: the English pages under `/docs`, the German pages under `/de/docs`. The same files read well on GitHub.

## Structure

One folder per resource. Its `README.md` is the start page, further pages sit next to it. The German pages mirror the same tree under `de/`.

```
README.md                       -> /docs
getting-started/README.md       -> /docs/getting-started
di_core/configuration.md        -> /docs/di_core/configuration
airdrops/call-items.md          -> /docs/airdrops/call-items
airdrops/images/drop.webp       (an image used by a page)

de/README.md                    -> /de/docs
de/airdrops/call-items.md       -> /de/docs/airdrops/call-items
```

- File names are lowercase with dashes: `call-items.md`, not `Call Items.md`.
- A new folder is a new group in the sidebar. A new file is a new page in its group.
- Nothing under `.github/` is published.

## Two languages

- English is the original. Change the English page first, then the German page with the same path under `de/`.
- A German page has the same sections, tables and code as the English one, and the same front matter.
- A page without a German version shows the English one on the German site.
- Images exist once, in the English tree. A German page points there: `../../airdrops/images/drop.webp`.
- Links between German pages stay inside `de/` (`./configuration.md`). An anchor is the German heading: `## Eigene Sprachen` is `#eigene-sprachen`.

## A page

```md
---
order: 2
icon: i-lucide-settings
---

# Configuration

One or two sentences that say what this page is for.

## A section

Text, lists, tables and code.
```

- Exactly one `#` heading: the page title.
- The first paragraph is the lead and the description in search results. Keep it to one or two sentences.
- `##` and `###` headings form the "On this page" list. Other pages link to them, so rename one only together with its links.
- Front matter is optional:
  - `order`: position in the folder's group. `README.md` is always first; lower numbers come first after it.
  - `icon`: on a folder's `README.md` only, the group's icon in the sidebar. Any Lucide icon as `i-lucide-<name>`, see https://lucide.dev/icons.
  - `title` / `description`: override the `#` heading or the first paragraph.

## Links and images

Write links the way GitHub understands them. The website rewrites them.

```md
[Call items](./call-items.md)
[di_core configuration](../di_core/configuration.md#ui-providers)
![A drop landing](./images/drop.webp)
```

Images live in an `images/` folder next to the pages that use them. Keep them under 300 KB (WebP, 1280 px wide is plenty).

## Notes and warnings

GitHub's alert syntax becomes a styled box. The marker stays English in German pages too.

```md
> [!NOTE]
> Useful to know.

> [!TIP]
> A better or faster way.

> [!IMPORTANT]
> The reader must not miss this.

> [!WARNING]
> This can break a server.

> [!CAUTION]
> This can lose data or money.
```

## Code

Always give the language: `lua` for Lua and config files, `bash` for `server.cfg` lines and console commands, `json` and `sql` where they apply.

## Style

- Short sentences, one idea each, active voice. Say it once.
- English pages address the reader as "you", German pages as "du".
- Never use the em dash. Use a comma, a colon, parentheses or a new sentence.
- Describe what the resource does today. Do not promise features.
- Configuration keys, file names, commands and exports always in `code`, never translated.
- German pages use the same terms throughout: Ressource, Script, Kiste, Belohnungen, Ruf-Item, Abklingzeit, Zapfsäule, Kraftstoff, Warenkorb, Geldautomat, Schalter, Verlauf.

## Publishing

The website takes the pages from the `main` branch when it is built. A change here goes live with the next deploy of the website.
