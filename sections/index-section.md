---
title: Product index
layout: default
parent: Sections
nav_order: 13
permalink: /sections/index/
---

# Product index

**Product index** lists every piece of the shop, or of one collection, as product cards, with tabs that filter the grid by chapter.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | {{ site.base_style }}. It works in every style. |
| **Ships in** | The {{ site.base_style }} home page |

## What it shows

- **The heading**, then a grid of product cards: 2 columns on a phone, 4 from 900 px wide. Up to 50 products.
- **Chapter tabs.** **All**, then one tab for each chapter that has a product in the grid, with the chapter's numeral and name. The tabs appear only when there is more than one chapter to choose from. A bar under the selected tab takes the chapter's color. In the {{ site.base_style }} style the tabs follow the order of the Chapters menu.
- **Show all.** With JavaScript, **All** shows the first 8 cards and a **Show all** button with the number of products. Without JavaScript every card shows.

A product belongs to a chapter through its `custom.chapter` metafield, or else through the first of its collections that is a chapter. With no products, the section shows nothing.

The product cards follow **Theme settings > Product cards**.

## Settings

- **Heading.** Text with bold, italic and links. Default: `Every piece, by chapter`, with *by chapter* in italics.
- **Collection.** The products to list. Empty: every product in the shop.

The section has no color scheme setting.

## What it needs

For the chapter tabs:

- Chapters: collections with the collection metafields `custom.chapter_ground` and `custom.chapter_ink` (type **Color**), linked in **Theme settings > Chapters > Chapters menu**.
- Optional: the product metafield `custom.chapter` (type **Collection**, a collection reference) to place a product in a chapter when it belongs to more than one chapter collection.

Without chapters, the grid shows with no tabs.
