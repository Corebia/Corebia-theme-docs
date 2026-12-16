---
title: Search panel
layout: default
parent: Sections
nav_order: 109
permalink: /sections/search-panel/
---

# Search panel

The **Search panel** opens from the header's search button. It holds a search field and, before the customer types, shortcuts: recent searches, popular searches and your chapters. As the customer types, it shows results without leaving the page (see [Predictive search results](../predictive-search/)).

| | |
|---|---|
| **Where it is** | The **Header** group, on every page |
| **Made for** | Every style. In Pliego, the header's [command bar](../command-search/) takes its place while **Command bar** is on. |
| **Ships in** | The header group of every style |

## What it shows

### Before typing

- **Recent searches:** the customer's own last searches on this device, each with a button to remove it. Hidden until there is one.
- **Popular searches:** the links of the menu chosen in **Popular searches menu**. In {{ site.base_style }}, each link's title is a word that fills the field and searches for it. In Pliego and Estampa, each one is a link to its own address.
- **Chapters** (Pliego: **Systems**; Estampa: **Drops**): the chapters of **Theme settings > Chapters > Chapters menu**, as bands in their colors. In {{ site.base_style }} each band also shows its data line; in Estampa, each drop's numeral and state ("Opens 12.03", "On now").
- **{{ site.base_style }} only, "This season":** four product cards from **“This season” collection**, or the newest products of the store.
- **Estampa only, "Fewest left":** the four pieces of open drops with the fewest left. A piece counts only when it has a `custom.edition_size` and its stock is tracked. With none, the group is not shown.

### While typing

Results appear under the field as the customer types. Pressing Enter opens the search page with the results for that term. See [Predictive search results](../predictive-search/).

### Per style

- **{{ site.base_style }}:** the field is set in large display type, Enter searches, and an icon closes the panel.
- **Pliego:** the field has a **Search** button.
- **Estampa:** the field reads "Search pieces and drops", Enter searches, and an icon closes the panel.

## Settings

- **Popular searches menu.** Links shown before typing. Leave empty to show none. Create the menu in **Content > Menus** in your Shopify admin. Default: empty.
- **“This season” collection.** Four pieces shown before typing ({{ site.base_style }} style). Empty: the newest pieces of the shop. Default: empty.

## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| Popular searches | A menu, chosen in **Popular searches menu** | No popular searches |
| Chapters group | Chapters in **Theme settings > Chapters > Chapters menu** | No chapters group |
| Estampa drop states | Collection metafields `custom.drop_state` and `custom.drop_opens_at` | No state line |
| Estampa "Fewest left" | Open drops (`custom.drop_state` set to `open`) with products that have `custom.edition_size` and tracked stock | No "Fewest left" group |
