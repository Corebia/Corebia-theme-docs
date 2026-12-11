---
title: Bag drawer
layout: default
parent: Sections
nav_order: 104
permalink: /sections/cart-drawer/
---

# Bag drawer

The **Bag drawer** is the panel that slides in from the side when a customer opens the bag or adds a piece. It lists the bag's lines, the totals and the checkout button, so customers can check out without leaving the page.

| | |
|---|---|
| **Where it is** | The **Header** group, on every page |
| **Made for** | Every style |
| **Ships in** | The header group of every style |

The section has no settings. Its contents come from the [Bag drawer lines](../cart-drawer-body/) section, and what it shows is set in **Theme settings > Bag** (see [Bag](../../theme-settings/bag/)).

## How it opens

- The **Bag** link in the header opens the drawer. Without JavaScript, or with a modified click (for example a middle click), it goes to the bag page.
- After a piece is added from any **Add to bag** button, the drawer opens on the new line. It doesn't open when it is already open, when the customer is on the bag page, or, in Estampa, when the product page shows its "In your bag." screen instead (see [Product](../main-product/)).
- If an add fails, Shopify's message shows in a short notice at the foot of the screen.

## What it shows

The title reads **Bag** with the number of items ("Bag (2)" in {{ site.base_style }}); in Estampa it reads **Your bag**. Under it, each style draws the bag in its own way:

- **{{ site.base_style }}:** the free shipping bar; the lines in one list, each with its chapter's dot and name; the bag's one suggestion; the subtotal; a gift wrap checkbox when a gift wrap product is set; **Checkout** and **View bag**.
- **Pliego:** the free shipping bar; the lines; the kit weight bar and the one suggestion under them; the **Subtotal** and **Shipping** rows; **Checkout** and **View bag**.
- **Estampa:** the free shipping bar; the lines with the size first, the drop each piece belongs to and, for numbered editions, "Edition of N · M left"; the one suggestion; the summary with "Shipping: Calculated at checkout"; **Check out · *total*** and **See the full bag**.

In every style, the line from **Theme settings > Bag > Text under checkout** shows under the checkout button when it is filled, and the accelerated checkout buttons your store offers (such as Shop Pay or Apple Pay) show under it.

See [Bag drawer lines](../cart-drawer-body/) for the details of each part and of the empty bag.

## Settings

None. Use **Theme settings > Bag**.

## What it needs

Nothing to show the bag. The suggestion, the shipping bar, the gift wrap and the weight bar each depend on a theme setting; see [Bag drawer lines](../cart-drawer-body/).
