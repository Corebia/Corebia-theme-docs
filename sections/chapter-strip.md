---
title: Chapter strip
layout: default
parent: Sections
nav_order: 30
permalink: /sections/chapter-strip/
---

# Chapter strip

**Chapter strip** sits under the product and leads back to the product's chapter: its numeral, name, line and photo, with a **Back to the chapter** link.

| | |
|---|---|
| **Where you can add it** | Product pages only |
| **Made for** | {{ site.base_style }}. It works in every style. |
| **Ships in** | The {{ site.base_style }} product page |

## What it shows

- **{{ site.base_style }} style.** The chapter's ground wipes in along the chapter's own seam shape, with a line in the chapter's ink. The strip then holds on screen while its photo zooms out and its lines rise one after another. It is labeled **From the chapter**, and its line carries the chapter's local time when the chapter has a time zone.
- **Pliego and Estampa styles.** Under the heading **The chapter keeps going**, a sheet in the chapter's ink rises over its ground with the chapter's numeral, name, line, photo and link.

Without scroll-driven motion (an older browser, **Theme settings > Motion > Motion** not **Full**, or reduced motion), the strip shows its final state.

The photo is the chapter collection's image, else the featured image of its first product, else none. A product that belongs to no chapter shows nothing on your store; in the theme editor the section shows a line saying what it needs.

## Settings

This section has no settings.

## What it needs

| Metafield | Owner | Type | Used for | Without it |
|---|---|---|---|---|
| `custom.chapter_ground`, `custom.chapter_ink` | Collection | Color | Makes the collection a chapter | The section shows nothing |
| `custom.chapter` | Product | Collection | The product's chapter | The first of the product's collections that is a chapter |
| `custom.chapter_name` | Collection | Single line text | The name | The collection title |
| `custom.chapter_line` | Collection | Single line text | The line | No line |
| `custom.chapter_timezone` | Collection | Single line text (IANA time zone) | The local time ({{ site.base_style }} style) | No time |

The numeral is the chapter's place in **Theme settings > Chapters > Chapters menu**.
