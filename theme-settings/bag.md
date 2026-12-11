---
title: Bag
layout: default
parent: Theme settings
nav_order: 9
permalink: /theme-settings/bag/
---

# Bag

The theme calls the cart the **bag**. It opens as a panel when a visitor adds a product, and it has its own page at `/cart`. These settings apply to both.

To open them, go to **Theme settings > Bag**.

## Settings

### Free shipping from

A number. Default: `0`. Help text in the editor: "Whole amount in the shop currency; 0 shows no bar. Not converted between currencies."

The order amount from which you offer free shipping. With an amount above 0, the bag shows how much is left to reach it, with a progress bar. The theme only displays the message: set the free shipping rate itself in **Settings > Shipping and delivery** in your Shopify admin.

- The bar shows only when the visitor's bag is in your store's currency.
- **{{ site.base_style }}:** the bar is drawn in one segment per bag line, in the colors of each line's chapter (see **Show free-shipping bar** below). The bag page adds a **Shipping** row that reads **Free** once the amount is reached and **At checkout** before, and the product page shows "Free delivery over" and the amount.
- **Pliego:** the bar reads "… from free shipping", then "Free shipping unlocked", and the totals add a **Shipping** row with the same **Free** or **At checkout** values.
- **Estampa:** one bar that fills toward the amount ("… away from free shipping", "Free shipping is yours.").

### Bag note

A checkbox. Default: on.

Shows a note field on the bag page, saved as the order note. The note is on the bag page only, not in the bag panel. In {{ site.base_style }} it opens from **Add a note**. In the other styles it sits in a box titled **Note or gift wrap**, or **Note** when there is no gift wrap product.

### Gift wrap product

A product picker. Empty by default. Help text in the editor: "Its first available variant is added as a bag line when the customer ticks gift wrap. Empty or sold out: no gift wrap."

To offer gift wrap:

1. In your Shopify admin, create a product for the gift wrap, with its price. Keep it out of your collections if you don't want it in grids.
2. Make sure it is available on the Online Store sales channel and has stock, or does not track it.
3. Choose it in **Gift wrap product**.

The bag then shows a **Gift wrap** checkbox with its price. Ticking it adds the product to the bag; unticking removes it. The gift wrap shows as a row of the totals, not as a product line. In {{ site.base_style }} and Pliego the free shipping bar leaves it out; Estampa's bar counts the whole bag total. In {{ site.base_style }} the checkbox is in the bag panel and on the bag page; in the other styles it is on the bag page only.

### Show free-shipping bar

A checkbox. Default: on. Help text in the editor: "One segment per piece, in its chapter's ink."

**{{ site.base_style }} only**; the editor shows it only when **Theme settings > Style** is {{ site.base_style }}. On, the free shipping bar is split into one segment per bag line, each as wide as the line's share of the amount and drawn in the color of the line's chapter (the text color for a product without a chapter). Off, the {{ site.base_style }} style shows **no free shipping bar at all**. The other styles ignore this setting.

### Kit weight bar

A checkbox. Default: on.

**Pliego only**; the editor shows it only when **Theme settings > Style** is Pliego. Shows **Kit weight**: the total weight of the bag, a bar with one segment per line and the weight of each line, plus the total weight in the line under the bag page's title ("3 items · 1,240 g packed"). The weights come from each variant's **Weight** in your admin; a line that weighs 0 adds nothing, and a bag that weighs 0 shows no bar. Off, it also hides the weight of the bag's suggestion. The other styles ignore this setting.

### Bag suggestion

A checkbox. Default: on.

Shows one product to add, in the bag panel and on the bag page ("Wear it with" in {{ site.base_style }} and Estampa, "Pairs well" in Pliego). The theme picks the first product that is available, is not in the bag and is not the gift wrap, from the chapters of the products in the bag, in the order of the bag's lines. With no product in a chapter, there is no suggestion. The setting also turns the **Bag suggestions** section of the bag page on or off.

### Text under checkout

A text field. Empty by default. Help text in the editor: "One line under the checkout button in the bag panel and the bag page. Blank shows nothing."

Use it for a short promise such as your returns window. The theme writes no such line itself.

## Related

- [Chapters](../../getting-started/chapters/): what makes a product part of a chapter.
- [Bag drawer](../../sections/cart-drawer/) and [Bag](../../sections/main-cart/) sections.
