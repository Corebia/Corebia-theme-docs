---
title: Cart
layout: default
parent: Templates
nav_order: 6
permalink: /templates/cart/
---

# Cart

The **cart** template is the bag page: the bag's lines, the summary and checkout. The storefront calls the cart "bag".

| | |
|---|---|
| **Page** | The bag page (`/cart`) |
| **Template file** | `cart.json` |
| **Assign it** | It is always the bag page. |

## Sections in each style

| Style | Sections, top to bottom |
|---|---|
| Default and Estampa | [Bag](../../sections/main-cart/) |
| {{ site.base_style }} | [Bag](../../sections/main-cart/) (with **Fixed checkout bar on phones** off) |
| Pliego | [Bag](../../sections/main-cart/), [Empty bag products](../../sections/cart-popular/) |

## Sections made for this template

[Empty bag products](../../sections/cart-popular/) and [Bag suggestions](../../sections/cart-suggestions/) can only be added to the bag page, once each.

## Related

The bag drawer, which opens on every page: [Bag drawer](../../sections/cart-drawer/). Most of the bag's options are in **Theme settings > Bag**: see [Bag](../../theme-settings/bag/).
