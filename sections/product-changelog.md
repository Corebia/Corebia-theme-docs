---
title: Product changelog
layout: default
parent: Sections
nav_order: 61
permalink: /sections/product-changelog/
---

# Product changelog

**Product changelog** shows a product's history as a timeline: what changed in each version, and when. It reads the history from a product metafield, so each product shows its own.

| | |
|---|---|
| **Where you can add it** | Product pages only |
| **Made for** | Pliego. It works in every style. |
| **Ships in** | The Pliego product page |

## What it shows

One entry per line of the product's `custom.changelog` metafield, in the order of the lines, each with its date and text. A line drawn down the timeline lights each entry's dot as the section scrolls into view. In older browsers, or with reduced motion, the line shows fully drawn and every entry lit.

With **Beside the next section** on, from 900 px wide, the changelog shares one band with the section that follows it, half each. In the Pliego product page that is **Complete the look**. When there is no section after it, or that section shows nothing, the changelog takes the full width.

Without `custom.changelog`, the section shows nothing on your store. In the theme editor it shows its heading and a line that names the metafield, so you can see where it is.

## Settings

The settings open with a note: "Entries come from the product metafield custom.changelog, one “date · text” per line. A product without it shows nothing here."

- **Heading.** Default: `Changelog`.
- **Beside the next section.** Default: off.
- **Color scheme.** Default: **Scheme 1**.

## What it needs

| Metafield | Owner | Type |
|---|---|---|
| `custom.changelog` | Product | Multi-line text |

Write one change per line, as the date, a space, a middle dot (`·`), a space and the text:

```
2026-10-14 · Taped seams on the hood.
2026-03-02 · New recycled face fabric.
```

A line without ` · ` is shown as text with no date. In the Pliego style a date written `YYYY-MM-DD` is shown as day, short month and year (for example `14 Oct 2026`); in the other styles it is shown as written.
