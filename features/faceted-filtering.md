---
title: Faceted search filtering
layout: default
parent: Features
nav_order: 4
permalink: /features/faceted-filtering/
---

# Faceted search filtering

Customers can narrow collection pages and search results by availability, price, product type, vendor, variant options such as size and color, and any other filter you set up.

## How it works in this theme

- **Collection pages and the search page** show a **Filter** button with the number of active filters. It opens a panel with every filter. Each value shows how many pieces it has; a value with no pieces is disabled. Price is a **From** and **To** range in your store's currency. Color and image filters show swatches.
- Active filters show as chips you can remove one by one, or all at once with **Clear all**.
- Filters and sorting apply without reloading the page. Without JavaScript, the same forms reload the page with the filters applied.
- **{{ site.base_style }}:** the panel applies each change at once and stays open, and its button reads "Show N pieces".
- **Pliego:** the size and color filters also sit in the bar as lists; **Filter** opens the panel with every filter. Under 900 px the button reads **Filter and sort**.
- **Estampa:** rows of size and product type chips sit under the drop's head.

See [Collection](../../sections/main-collection/#filters) and [Search results](../../sections/main-search/#filters).

## Where to configure it

1. Install Shopify's **Search & Discovery** app.
2. In the app, open **Filters** and add the filters you want: availability, price, product type, vendor, tags, variant options or metafields.
3. Make sure **Filters** is on in the **Collection** and **Search results** sections (it is on by default).

Shopify offers no filters on collections with more than 5,000 products.
