---
title: Collection
layout: default
parent: Sections
nav_order: 115
permalink: /sections/main-collection/
---

# Collection

**Collection** is the main section of every collection page: an opening, a bar with filters and sorting, and the products. A collection that is a chapter opens in the chapter's way; in Estampa, a collection page is a drop page.

| | |
|---|---|
| **Where it is** | The **Collection** template, as its first section. You can't add it to any other template. |
| **Made for** | Every style. **View** applies in {{ site.base_style }}; **System photo in the grid** applies in Pliego. |
| **Ships in** | The collection template of every style |

## What it shows

### The opening

- **{{ site.base_style }}:** a chapter opens as a sheet in its colors: its place and data line (`custom.chapter_line`) with the local time (`custom.chapter_timezone`), its numeral and large name, the collection's description, and a photo with the number of pieces on it. The photo is the collection image, else the image of the product in `custom.chapter_product`, else the first product's. Any other collection opens with its title, its description and its image, then one photo tile per chapter of your Chapters menu.
- **Pliego:** the collection's title (when the system photo isn't showing, as it carries the name) and its description, over a bar with one tab per collection linked in your Chapters menu, each with its number of pieces.
- **Estampa:** the drop's head: its number (`custom.chapter_numeral`, or its numeral in the menu) over its name, its state, its edition line and its data line. The state depends on `custom.drop_state`:
  - `upcoming`: "Opening soon", the opening date from `custom.drop_opens_at` with a countdown, and a **Join the list** email form. Sign-ups become customers tagged `drop-` followed by the collection's ID.
  - `open`: how many pieces are left in the edition, or "On now".
  - `closed`: "Closed".
  - A collection that isn't a chapter shows how many pieces can be bought now across drops. Pieces of an upcoming drop are not counted.

### The bar

- **{{ site.base_style }} and Estampa:** **Filter** with the number of active filters, the piece count, **Sort** and, in {{ site.base_style }}, a **Grid** / **Index** switch. In {{ site.base_style }} the active filters sit inside the bar.
- **Pliego:** the chapter tabs, then your size and color filters as lists, **Filter** with the number of active filters, the piece count and the sort order, which offers every sort Shopify provides (relevance on search results). Under 900 px the lists and the sort order give way to one **Filter and sort** button.
- **Estampa:** rows of chips for the size and product type filters, under the head.

Active filters show as chips, each removable, with a link to clear them all. Filters and sorting apply in place without reloading the page. Without filters set up, there is no **Filter** button.

### The pieces

- **Grid:** product cards.
- **Index** ({{ site.base_style }} only): one row per piece with its thumbnail, name, material (the first `Material:` line of `custom.specs`), chapter and price. A row takes its chapter's color on hover. The customer's choice between Grid and Index is remembered on their device.
- **Pliego, System photo:** on the first page, a large photo of the chapter opens the grid, with its name, data line and a link to its product (`custom.chapter_product`, else the first product). It is hidden while a size or color filter is active.
- **Estampa:** in an upcoming drop, each piece shows "E made · opens dd.mm" (`custom.edition_size`, `custom.drop_opens_at`). In any other drop, "What's left" follows the pieces: each piece with real stock and its edition grid. At the foot, links to the newer and older drop of your Chapters menu.

A **Show *N* more** button adds the next page of pieces, with how many are shown out of the total.

### Empty states

- **No products in the collection:** the **Line when the collection is empty**, or the theme's own line. On a chapter, the chapters of your menu follow as chips.
- **Filters that match nothing:** a line saying nothing matches and a link that clears the filters.

## Settings

- **Pieces per page.** From 8 to 48, in steps of 4. Default: 24.
- **View.** **Grid** or **Index**. The view a customer sees first; they can switch. {{ site.base_style }} style only: Pliego and Estampa always show the grid. Default: **Grid**.
- **Filters.** Shows the **Filter** button and panel. Shown when the store has filters (Search & Discovery app). Default: on. Off, filters already in the page address still show as chips.
- **System photo in the grid.** Pliego style only. Default: on.
- **Color scheme.** When the collection is not a chapter. Default: **Scheme 1**. The bar, the pieces and the empty states use this scheme in every style; in {{ site.base_style }} only the opening of a chapter takes the chapter's colors.
- **Line when the collection is empty.** Blank: the theme's own line ("No products found in this collection."). Default: empty.

## Blocks

Up to 4 blocks. Blocks sit in the grid on the first page only, after the piece number you choose (or after the last piece when the page has fewer). They don't show in the Index view.

### Note

- **Text.** One line set in the grid. Default: empty.
- **Link.** Makes the line a link. Default: empty.
- **After piece.** From 1 to 24. Default: 6.

Every collection template ships with one empty Note after piece 6. An empty Note shows nothing.

### Image

- **Image.** Default: empty. With no image, the block shows nothing.
- **Caption.** Shown under the image. Default: empty.
- **Link.** Makes the caption, or the image's alt text when there is no caption, a link. Default: empty.
- **After piece.** From 1 to 24. Default: 12.

## Filters

The filters are Shopify's storefront filters, set up in the **Search & Discovery** app: availability, price, product type, vendor, tags, variant options and metafields. Each value shows its count; values with no pieces are disabled. Price is a **From** and **To** range in your store's currency. A color or image filter shows swatches. Shopify offers no filters on collections with more than 5,000 products.

In Pliego, the lists in the bar are the list filters whose option is a size or a color, by its name in any of the theme's languages ("Size", "Taille", "Größe", "Talla"…; "Color", "Colour", "Couleur", "Farbe"…); every filter, these included, is in the panel that **Filter** opens. In Estampa, the chip rows are the size filter (named the same way) and the product type filter.

## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| Chapter opening and colors | Collection metafields `custom.chapter_ground` and `custom.chapter_ink` (type **Color**) | A plain opening |
| Data line, local time | `custom.chapter_line`, `custom.chapter_timezone` | No line or time |
| Chapter photo | The collection image, or `custom.chapter_product` (product reference) | The first product's photo |
| Index material | Product metafield `custom.specs` with a `Material:` line | No material |
| Estampa drop head | `custom.drop_state` (`upcoming`, `open` or `closed`), `custom.drop_opens_at` (date and time), `custom.chapter_numeral` | No state line or date |
| Estampa edition counts | Product metafield `custom.edition_size` (integer), with inventory tracked and **Continue selling when out of stock** off | No counts |
| Pliego tabs | Collections linked in **Theme settings > Chapters > Chapters menu** | No tabs |
| Filters | The **Search & Discovery** app | No **Filter** button |
