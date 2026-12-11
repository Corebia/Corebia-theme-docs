---
title: Bag
layout: default
parent: Sections
nav_order: 106
permalink: /sections/main-cart/
---

# Bag

**Bag** is the main section of the bag page (`/cart`): the bag's lines, the summary with the totals, and checkout. The theme calls the cart the bag.

| | |
|---|---|
| **Where it is** | The **Cart** template, as its first section. You can't add it to any other template. |
| **Made for** | Every style |
| **Ships in** | The cart template of every style |

## What it shows

- **The heading.** {{ site.base_style }}: "Bag (2)" with the free shipping bar beside it. Pliego: "Bag" with "3 items · 1,240 g packed" under it and a **Continue shopping** link. Estampa: "Your bag" with the number of items.
- **The lines.** The same lines as the [bag drawer](../cart-drawer-body/#the-lines). On this page, a line with selling plans also shows a select to switch between them (and to a one-time purchase, unless the product requires a plan). The lines are grouped as follows:
  - **{{ site.base_style }}:** grouped by chapter, in the order of your Chapters menu, each group under a head in its chapter's colors. From 900 px, a chapter's data line (`custom.chapter_line`) and local time (`custom.chapter_timezone`) sit under its head. Lines of products without a chapter come last. A line with more than one item shows the price of one ("€180 each").
  - **Pliego:** one list. Each line shows its weight. The kit weight bar sits under the lines.
  - **Estampa:** one list. Each line shows its size first and its drop.
- **The one suggestion** (when **Theme settings > Bag > Bag suggestion** is on): in {{ site.base_style }} and Pliego between the lines and the summary, in Estampa under checkout.
- **The summary**, beside the lines from 900 px and under them on smaller screens:
  - the free shipping bar ({{ site.base_style }} shows it in the heading instead);
  - the subtotal, each order discount by title and amount, and the gift wrap row;
  - **{{ site.base_style }}:** a **Shipping** row ("Free" at or above **Free shipping from**, else "At checkout"); **Pliego:** a **Shipping** row with the same values; **Estampa:** "Shipping: Calculated at checkout";
  - the total (Estampa shows it on the checkout button instead);
  - the bag note and the gift wrap (see below);
  - the Shop Pay Installments banner, when your store offers Shop Pay Installments and the total qualifies;
  - the checkout button, the **Text under checkout** line when set, and your accelerated checkout buttons;
  - **{{ site.base_style }}:** a **Keep looking** link to all products.
- **Fixed checkout bar.** Under 900 px, a bar with the total and the checkout button stays at the foot of the screen until the summary's checkout button comes into view. Turn it off with **Fixed checkout bar on phones**.

### Bag note and gift wrap

- **Bag note.** With **Theme settings > Bag > Bag note** on, the summary holds a note field. The note is saved as the customer types and reaches you with the order.
- **Gift wrap.** With **Theme settings > Bag > Gift wrap product** set and available, a checkbox adds that product's first available variant to the bag, and unticking it removes it. The wrap shows as a row of the totals, not as a line.
- In Pliego and Estampa both sit in one **Note or gift wrap** disclosure, open when the bag has a note or a wrap. In {{ site.base_style }}, the note is an **Add a note** disclosure and the gift checkbox sits beside it whenever a gift wrap product is set.

### The empty bag

- **{{ site.base_style }}:** "Nothing here yet." and one photo tile per chapter of your Chapters menu, with its numeral, name and data line, or a **See all pieces** link when the menu has no chapter.
- **Pliego:** "Nothing packed yet.", a line, **Shop all gear** (all products) and **Build a kit for today**, a link to the **Conditions** section of your home page. The Pliego bag page also ships the [Popular right now](../cart-popular/) section under it.
- **Estampa:** "nothing yet.", a button to the open drop and one to its last pieces (as in the [drawer](../cart-drawer-body/#the-empty-bag)), and, beside them, the first available piece of the open drop with its edition count, edition grid and **Choose a size**.

Without JavaScript, the quantities post with an **Update** button, and checkout and remove still work.

## Settings

- **Fixed checkout bar on phones.** Under 900 px, keeps the total and checkout at the foot of the screen until the summary's checkout comes into view. Default: on. The {{ site.base_style }} bag page ships with it off.

The rest is set in **Theme settings > Bag**: see [Bag](../../theme-settings/bag/).

## Sections you can add under it

The cart template takes any section. Two are made for it and can only be added to this template:

- [Popular right now](../cart-popular/): products to start with, shown only when the bag is empty.
- [Bag suggestions](../cart-suggestions/): more pieces from the chapters in the bag.

## What it needs

See [Bag drawer lines](../cart-drawer-body/#what-it-needs). The **Build a kit for today** link (Pliego) needs the **Conditions** section on your home page; without it, the link opens the top of the home page.
