---
title: Predictive search results
layout: default
parent: Sections
nav_order: 110
permalink: /sections/predictive-search/
---

# Predictive search results

**Predictive search results** is what the [search panel](../search-panel/) shows while a customer types. The theme asks Shopify's predictive search for the term and shows the answer under the field. You don't add this section to a page and it has no settings.

| | |
|---|---|
| **Where it is** | Inside the search panel, on every page |
| **Made for** | Every style |
| **Ships in** | Loaded by the search panel; never placed on a page |

## What it shows

Up to four of each:

- **Suggestions:** search terms Shopify suggests for what was typed. In {{ site.base_style }}, choosing one fills the field and searches for it; in the other styles it opens the search page for it.
- **Chapters** (Pliego: **Systems**; Estampa: **Drops**): matching collections. A chapter shows as a band in its colors with its numeral; any other collection as a plain link.
- **Pieces:** matching products. In {{ site.base_style }}, as four product cards; in Pliego and Estampa, as rows with a photo, the name, the price and, in Estampa, the drop.

Then a **See all results for “*term*”** link to the search page for the term. In {{ site.base_style }} it carries the number of pieces found ("10+" when there are more).

When nothing matches, the panel says so and shows the popular searches again.

### How results are found

Shopify's predictive search decides what matches. Sold-out products are listed after the available ones. To add synonyms or change how results are ranked, use the **Search & Discovery** app in your Shopify admin.

## Settings

None.

## What it needs

Nothing. Chapter bands need chapters (collections with `custom.chapter_ground` and `custom.chapter_ink`); other collections show as plain links.
