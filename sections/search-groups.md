---
title: Search groups
layout: default
parent: Sections
nav_order: 112
permalink: /sections/search-groups/
---

# Search groups

**Search groups** adds two groups of results to the [search page](../main-search/), under the pieces: matching **Chapters**, and matching **Journal & pages**. The search page loads it after the page opens. You don't add this section to a page and it has no settings.

| | |
|---|---|
| **Where it is** | Inside the search results page |
| **Made for** | Every style |
| **Ships in** | Loaded by the search page; never placed on a page |

## What it shows

- **Chapters:** up to 10 matching collections. A chapter is a band in its colors with its numeral and name; any other collection is a plain band. In Estampa, each drop shows its state ("Opens 12.03", "On now", "The last pieces").
- **Journal & pages:** up to 10 matching blog articles and pages, articles first, each with its kind ("Journal" or "Page") and title.
- A group with no result is left out.

Per style:

- **{{ site.base_style }}:** related searches suggested by Shopify, as words with the matching part marked, beside the piece count; and the matching chapters above the pieces, with the term marked in their names.
- **Pliego:** the matching chapters as chips under the search field.

Without JavaScript, or when the request fails, the search page shows a link to search journal articles and pages instead.

## Settings

None.

## What it needs

Nothing. The bands need chapters to show colors; Estampa's state lines need the `custom.drop_state` collection metafield.
