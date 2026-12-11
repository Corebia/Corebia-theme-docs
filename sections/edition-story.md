---
title: Closed edition
layout: default
parent: Sections
nav_order: 72
permalink: /sections/edition-story/
---

# Closed edition

**Closed edition** explains that a piece is made in a fixed number, and shows how many are left: a heading and a line beside a piece of your choice, with its count, its edition grid and a link.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | Estampa. It works in every style. |
| **Ships in** | The Estampa About page |

## What it shows

- The **Heading** and **Line**, with a rule above in the accent color.
- **The piece:** `N of E left` and its name, then, with **Edition grid** on, the edition grid (one square per unit made, the ones left filled), then a link to the piece.

The count and the grid show only when the piece's stock is real (see below). Otherwise the piece shows only its link. With no piece, a placeholder photo and name show where the piece goes, with no count. With nothing set, the section shows nothing.

## Settings

- **Heading.** Default: `A heading for the edition`.
- **Line.** Default: `One line on the piece and how many there are.`
- **Piece.** The product.
- **Edition grid.** Shown only when the piece has an edition size and its stock is tracked with selling stopped at zero. Default: on.
- **Link label.** Default: `See the piece`. Empty: the product's title.
- **Color scheme.** Default: **Scheme 1**.

## What it needs

- The product metafield `custom.edition_size` (type **Integer**): how many were made.
- Every variant of the product tracked by Shopify, with **Continue selling when out of stock** off. The count is the sum of the variants' stock, never more than the edition size.
