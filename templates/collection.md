---
title: Collection
layout: default
parent: Templates
nav_order: 3
permalink: /templates/collection/
---

# Collection

The **collection** template is the page of each collection: its opening, filters and sorting, and its products. A collection that is a chapter opens in the chapter's way; in Estampa, a collection page is a drop page.

| | |
|---|---|
| **Page** | Every collection page (`/collections/...`), including all products (`/collections/all`) |
| **Template file** | `collection.json` |
| **Assign it** | Every collection uses it unless you choose another template in the collection's **Theme template** field. |

## Sections in each style

| Style | Sections, top to bottom |
|---|---|
| Default | [Collection](../../sections/main-collection/) (with an empty Note block after piece 6), [Next chapter](../../sections/next-chapter/) |
| {{ site.base_style }} | [Collection](../../sections/main-collection/) (with an empty Note block after piece 6), [Next chapter](../../sections/next-chapter/) (its **“Every piece” line** set to "Every chapter, in one place") |
| Pliego | [Collection](../../sections/main-collection/) (with an empty Note block after piece 6) |
| Estampa | [Collection](../../sections/main-collection/) (with an empty Note block after piece 6) |

An empty Note block shows nothing. Write its text to place a line in the grid, or remove it.

## Sections made for this template

[Next chapter](../../sections/next-chapter/) can only be added to collection and product pages.

## What it needs

- **Filters** come from the **Search & Discovery** app. See [Faceted search filtering](../../features/faceted-filtering/).
- **The chapter opening** needs the collection to be a chapter: the `custom.chapter_ground` and `custom.chapter_ink` metafields. See [Collection](../../sections/main-collection/#what-it-needs).
