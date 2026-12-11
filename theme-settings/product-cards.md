---
title: Product cards
layout: default
parent: Theme settings
nav_order: 8
permalink: /theme-settings/product-cards/
---

# Product cards

A product card is the tile that shows a product in a grid: its photo, name, price and badge. These settings apply to every card in the store, but each style uses them differently.

To open them, go to **Theme settings > Product cards**.

## Settings

### Quick add

A checkbox. Default: on. Help text in the editor: "{{ site.base_style }} style: only on an article's pieces, a chapter scene and the bag's suggestions." In Estampa the editor shows it only while **Struck-through sold-out pieces** is on, where it adds the disabled button to struck-through cards.

Lets the visitor add a product to the bag from the card, by choosing a size.

- **Pliego:** an **Add** button on the photo, shown on hover, and a round **+** button on touch screens. A product with sizes opens a row of sizes in its place.
- **{{ site.base_style }}:** only on the cards of three places: the products at the end of an article, a chapter's opening scene, and the bag page's suggestions. Other cards link to the product.
- **Estampa:** never. An Estampa card lists its sizes and their stock instead.

There is no quick add on a card whose product is sold out, has more than 250 variants, or has two or more options to choose, other than size, that have no swatches. Those cards link to the product page.

### Second photo on hover

A checkbox. Default: on.

When a product has two or more photos, the second shows over the first while the pointer is over the card or the card has keyboard focus. It arrives across a seam in {{ site.base_style }}, fades in Pliego and switches at once in Estampa.

### Struck-through sold-out pieces

A checkbox. Default: on. The editor shows it only while **Theme settings > Style** is Estampa.

**Estampa only.** A sold-out product's card stays in the grid with its photo grayed under black bars, its name struck through and, when **Quick add** is on, a disabled **Add to cart** button. Off, it shows the ordinary sold-out card with the **Sold out** badge. The other styles ignore this setting.

## What a card shows in each style

| | {{ site.base_style }} | Pliego | Estampa |
|---|---|---|---|
| Chapter label | No | Yes, when the card is outside its chapter's own page | Under the price, as the drop's name and color |
| Color swatches | Only with two colors or more | Yes; hovering one previews that color | Yes |
| Extra information | None | The product's weight, when it is above 0 | A **Sizes** list with the stock of each size, and "N of E left" for an edition |

A card shows up to five swatches, then a "+" count that links to the product. Swatches come from Shopify's own option swatches, described in [Metafields](../../getting-started/metafields/#color-swatches). Badges are set in [Badges](../badges/).

## Related

- [Badges](../badges/)
- [Motion](../motion/): **Card to product transition**.
