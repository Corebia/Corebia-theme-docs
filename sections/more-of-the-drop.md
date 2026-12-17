---
title: More of the drop
layout: default
parent: Sections
nav_order: 73
permalink: /sections/more-of-the-drop/
---

# More of the drop

**More of the drop** shows up to three other products from the same drop as the product on the page, as product cards, with available pieces first.

| | |
|---|---|
| **Where you can add it** | Product pages only |
| **Made for** | Estampa. It works in every style. |
| **Ships in** | No template. Add it to the Estampa product page with **Add section** (on a store with few orders it repeats what Related products shows: keep one of the two) |

## What it shows

The drop is the product's chapter collection. The heading depends on the drop's `custom.drop_state` metafield:

| Drop state | Heading |
|---|---|
| `open`, or no state | **Still open** |
| `upcoming` | **Also in drop** and the drop's number |
| `closed` | **Also left, also last** |

The drop's number is its `custom.chapter_numeral`, else its place among the chapters of the Chapters menu as two digits, else its name.

A product with no drop, or alone in its drop, shows nothing on your store; in the theme editor the section shows a line saying what it needs.

## Settings

- **Color scheme.** Default: **Scheme 1**.

## What it needs

- The product's drop: a chapter collection (with `custom.chapter_ground` and `custom.chapter_ink`, type **Color**). The product's `custom.chapter` metafield picks it, else the first of the product's collections that is a chapter.
- Optional collection metafields: `custom.drop_state` (`upcoming`, `open` or `closed`) and `custom.chapter_numeral`.
