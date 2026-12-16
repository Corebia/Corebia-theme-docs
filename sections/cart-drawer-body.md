---
title: Bag drawer lines
layout: default
parent: Sections
nav_order: 105
permalink: /sections/cart-drawer-body/
---

# Bag drawer lines

**Bag drawer lines** is what the [bag drawer](../cart-drawer/) shows inside: the lines, the shipping bar, the suggestion, the totals and checkout. The theme loads it into the drawer when the drawer opens and after every change to the bag. You don't add it to a page and it doesn't appear in the editor's section list.

| | |
|---|---|
| **Where it is** | Inside the bag drawer, on every page |
| **Made for** | Every style |
| **Ships in** | Loaded by the bag drawer; never placed on a page |

## What it shows

### The lines

Each line shows the product photo, its title (a link to the product), its variant, the line price and a quantity stepper with a remove button. A line also shows, when they apply:

- the selling plan's name, for a subscription;
- the line item properties a customer entered on the product page (properties whose name starts with `_` are hidden; an uploaded file shows as a link with the file name);
- each line discount, by title and amount;
- the unit price, for products with a unit price set in Shopify.

Changes apply at once and the totals update. If Shopify refuses a change (for example more than the stock allows), the line shows the reason and the quantity goes back to what Shopify accepts.

- **{{ site.base_style }}:** the lines are one list. Each line shows its chapter's dot and name before its variant values.
- **Pliego:** the lines are one list. A product with a `custom.version` metafield shows it after its variant ("Ochre / M · v3.0").
- **Estampa:** the lines are one list. Each line shows its values with the size first, the drop it belongs to ("Drop 07, *name*"), and, for a product with a `custom.edition_size` metafield, "Edition of N · M left". The count shows only when every variant's inventory is tracked by Shopify and **Continue selling when out of stock** is off, so the number is real stock.

### Free shipping bar

Shown when **Theme settings > Bag > Free shipping from** is above 0 and the customer shops in your store's currency. It says how much is left, or that shipping is free. Lines that aren't shipped, such as a gift card, don't count toward it; a bag holding only such lines shows no bar.

- **{{ site.base_style }}:** one colored segment per line, in its chapter's ink, each as wide as the line's share. With **Show free-shipping bar** off, there is no bar.
- **Pliego:** "*amount* from free shipping", then "Free shipping unlocked".
- **Estampa:** one plain fill.

### Kit weight (Pliego)

With **Theme settings > Bag > Kit weight bar** on, a bar with one segment per line, sized by the line's weight, and the total ("1,240 g"). Weights come from each variant's **Weight** in Shopify. Lines that weigh 0 are left out; a bag that weighs 0 g shows no bar.

### The one suggestion

With **Theme settings > Bag > Bag suggestion** on, one product is suggested under the lines ("Wear it with"; in Pliego, "Pairs well"). It is the first available product from the chapters of the bag's lines that isn't in the bag. A product with sizes opens a choice of sizes from its **Add** button. No chapter in the bag, or no such product: no suggestion.

### Totals and checkout

- The subtotal, each order discount by title and amount, and the gift wrap as a row of its own when the bag has it.
- **{{ site.base_style }}:** a **Gift wrap** checkbox when **Theme settings > Bag > Gift wrap product** is set and available. Ticking it adds that product's first available variant to the bag.
- **Pliego:** a **Shipping** row: "Free" at or above the threshold, else "At checkout".
- **Estampa:** a summary with the number of pieces and "Shipping: Calculated at checkout".
- On a store that shows prices with taxes, a "Taxes included" line.
- The checkout button, the **Text under checkout** line when set, your accelerated checkout buttons, and a link to the bag page.

### The empty bag

- **{{ site.base_style }}:** "Nothing here yet." and the chapters of your Chapters menu as bands, or a **Keep looking** link to all products when the menu has no chapter.
- **Pliego:** the free shipping bar at 0, "Your bag is empty.", **Shop all**, the totals at 0, a disabled **Checkout** and **View bag**.
- **Estampa:** "nothing yet.", a button to the first open drop of your Chapters menu ("Drop 07 is on now"; with none, all products), and **The last pieces**, a button to the first closed drop that still has a piece for sale.

## Settings

None. The section reads **Theme settings > Bag**: see [Bag](../../theme-settings/bag/).

## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| Shipping bar | **Theme settings > Bag > Free shipping from** | No bar |
| Gift wrap | **Theme settings > Bag > Gift wrap product**, a product with an available variant | No gift wrap |
| Suggestion | Products in chapters (collections with `custom.chapter_ground` and `custom.chapter_ink`) | No suggestion |
| Chapter dot and name ({{ site.base_style }}) | The product's chapter | No dot or name |
| Version (Pliego) | Product metafield `custom.version` (single line text) | Nothing after the variant |
| Drop and edition (Estampa) | Product metafield `custom.edition_size` (integer); the drop's `custom.chapter_numeral` | No edition line |
| Estampa empty bag buttons | Collection metafield `custom.drop_state` (`upcoming`, `open` or `closed`) on the drops in your Chapters menu | A link to all products |
