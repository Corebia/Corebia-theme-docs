---
title: Search results
layout: default
parent: Sections
nav_order: 114
permalink: /sections/main-search/
---

# Search results

**Search results** is the main section of the search page (`/search`): a large search field, the number of results, the matching pieces with filters and sorting, and then the matching chapters, articles and pages.

| | |
|---|---|
| **Where it is** | The **Search** template, as its first section. You can't add it to any other template. |
| **Made for** | Every style |
| **Ships in** | The search template, the same in every style |

## What it shows

### With a search term

1. **The field**, holding the term, and one line with the number of pieces found.
2. **The pieces**, as product cards, with the same bar as a collection page: **Filter** with the number of active filters, the piece count and **Sort**. Active filters show as chips you can remove one by one, or all at once. Filters and sorting apply in place, without reloading the page. A **Show *N* more** button adds the next page of pieces.
3. **Chapters** and **Journal & pages**: the matching collections, blog articles and pages (see [Search groups](../search-groups/)).

When a filter combination matches nothing, the page says so and offers a link that clears the filters. When the term matches nothing at all, the page says "Nothing matches “*term*”" and shows your popular searches and your chapters.

### Without a term

The field, the popular searches, the customer's recent searches, and the chapters of **Theme settings > Chapters > Chapters menu** as bands. Each part is left out when it has nothing. {{ site.base_style }} shows a prompt line and the popular searches only.

### Per style

- **{{ site.base_style }}:** the submit button is a magnifier. Without a term, the field takes the focus. With results, "N pieces" with Shopify's related searches beside it, and the matching chapters above the pieces. When nothing is found: "Try", the popular searches, and four chapter photo tiles.
- **Pliego:** the magnifier sits before the term, with a **Clear** link in the field. "Try" and the popular searches sit beside the count as chips. Matching chapters show as chips under the field. Under each piece, the first line of its `custom.specs` metafield that holds the term, with the term marked. Without a term, the prompt reads "Try a product, a color or a system." When nothing is found: a drawn magnifier and "Start here", a row of products.
- **Estampa:** when nothing is found, "no “*term*” here." in large type, then "The last pieces" (products of closed drops), or "Start here" when no drop is closed. Drops in the chapters group show their state.

## Settings

- **Pieces per page.** From 8 to 48, in steps of 4. Default: 24.
- **Filters.** Shows the **Filter** button and panel. Shown when the store has filters (Search & Discovery app). Default: on.
- **Popular searches menu.** Each link's title is searched. Shown with no search and when nothing matches. Leave empty to show none. Default: empty.

## Filters

The filters are Shopify's storefront filters. Set them up in the **Search & Discovery** app: availability, price, product type, vendor, tags, variant options and metafields. The panel shows each value with its count; values with no pieces are disabled. Price is a **From** and **To** range in your store's currency. A color or image filter shows swatches.

The theme's search fields search for products, so the main list, its count and its filters are about pieces. Articles and pages are listed in their own group below the pieces.

## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| Filters | The **Search & Discovery** app | No **Filter** button |
| Popular searches | A menu, chosen in **Popular searches menu** | No popular searches |
| Chapter bands | Chapters in **Theme settings > Chapters > Chapters menu** | No bands |
| Pliego spec lines | Product metafield `custom.specs` (multi-line text, one `Label: value` per line) | No line under the piece |
