---
title: Collection list
layout: default
parent: Sections
nav_order: 80
permalink: /sections/collection-list/
---

# Collection list

**Collection list** shows the collections you choose as a list of bands, each with the collection's name and image, linking to the collection.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | Every style |
| **Ships in** | None. Add it from the theme editor. |

This is not the page that lists all your collections (`/collections`). That page uses the **Collections list page** section of its own template, described in [Collections list page](../main-list-collections/).

## What it shows

The heading, then one band per collection, in the order you chose. A chapter's band is painted in the chapter's colors and shows its roman numeral from the Chapters menu. Any other collection's band uses the section's color scheme.

With no collections chosen, three placeholder bands show.

## Settings

- **Heading.** Text with bold, italic and links. Default: `Every collection`, with *collection* in italics.
- **Collections.** Up to 8.
- **Color scheme.** For collections that are not chapters. Default: **Scheme 1**.

## What it needs

The band image is the collection's image. Chapter colors come from the collection metafields `custom.chapter_ground` and `custom.chapter_ink` (type **Color**); the numeral from the collection's place in **Theme settings > Chapters > Chapters menu**.
