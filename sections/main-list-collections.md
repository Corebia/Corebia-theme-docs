---
title: Collections list page
layout: default
parent: Sections
nav_order: 123
permalink: /sections/main-list-collections/
---

# Collections list page

**Collections list page** is the main section of the page that lists all your collections (`/collections`). It is not the [Collection list](../collection-list/) section you can add to other pages; this one belongs to the **list-collections** template.

| | |
|---|---|
| **Where it is** | The **list-collections** template, as its first section. You can't add it to any other template. |
| **Made for** | Every style |
| **Ships in** | The list-collections template, the same in every style |

## What it shows

1. **The heading:** "All chapters" ({{ site.base_style }}), "All systems" (Pliego) or "All drops" (Estampa), or "Collections" when your Chapters menu links no chapter, with a table of contents of the chapters. Pliego numbers each one by its `custom.chapter_version`, Estampa by its drop number (`custom.chapter_numeral`); without them, roman numerals. The 404 and search pages number them the same way.
2. **One band per chapter**, in the order of **Theme settings > Chapters > Chapters menu**, in the chapter's colors: its numeral and name (the whole band is a link), its data line (`custom.chapter_line`), the number of pieces, and a strip of the collection image and its first products.
3. **Archive**, with **Archive** on: chapters that are no longer in the Chapters menu, as rows with a thumbnail, the name, the two chapter colors as dots, the data line (from 750 px) and the number of pieces.
4. **Other collections**, with **Other collections** on: every other collection that has products, as rows with a thumbnail, the name and the number of pieces.

Collections are listed 50 a page. A group with nothing to show is left out.

## Settings

- **Archive.** Chapters that are no longer in the Chapters menu. Default: on.
- **Other collections.** Default: on.
- **Color scheme.** Default: **Scheme 1**. The chapter bands keep their own colors.

## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| Chapter bands | Collections with `custom.chapter_ground` and `custom.chapter_ink`, linked in your Chapters menu | No bands; the heading reads "Collections" |
| Archive | Chapters (collections with both color metafields) that are not in the menu | No archive |
| Data line | `custom.chapter_line` | No line |
