---
title: Bag suggestions
layout: default
parent: Sections
nav_order: 108
permalink: /sections/cart-suggestions/
---

# Bag suggestions

**Bag suggestions** shows up to four more pieces from the chapters already in the bag, as product cards under the bag page. The heading reads "Complete your bag".

| | |
|---|---|
| **Where you can add it** | The **Cart** template only, once |
| **Made for** | Every style |
| **Ships in** | No template. Add it from **Add section** on the bag page. |

## What it shows

Up to four product cards. The products come from the chapters of the bag's lines, in the order of the lines and of each chapter's collection. A product is left out when it is sold out, already in the bag, the gift wrap product, or, in Estampa, part of a drop that hasn't opened yet. Each card has a quick add button.

When a suggested piece is added, the suggestions update without a reload.

On your store, the section shows nothing and takes no room when (in the theme editor it shows a line saying what it needs):

- the bag is empty;
- no product in the bag belongs to a chapter;
- no product qualifies;
- **Theme settings > Bag > Bag suggestion** is off. That setting also turns off the bag's one suggestion in the drawer and on the bag page.

## Settings

None.

## What it needs

Products in chapters: a chapter is a collection with the `custom.chapter_ground` and `custom.chapter_ink` metafields. A product belongs to the chapter in its `custom.chapter` product metafield (a collection reference), or else to the first of its collections that is a chapter.
