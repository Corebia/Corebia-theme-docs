---
title: Chapter cover
layout: default
parent: Sections
nav_order: 10
permalink: /sections/cover/
---

# Chapter cover

**Chapter cover** opens the home page. It shows a large heading and one line, then one strip for each chapter in your Chapters menu. Each strip links to its chapter.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | {{ site.base_style }} (first section of its home page). It works in every style. |
| **Ships in** | The {{ site.base_style }} home page |

## What it shows

- **The heading.** Each sentence of the heading (text ending in a period and a space) is its own line. In Pliego and Estampa, with **Theme settings > Motion > Motion** set to **Full**, the lines rise in when the page loads; in {{ site.base_style }} the heading shows at once. A heading with italics or a link stays one line. When Chapter cover is the first section of the page, its heading is the page's main heading.
- **One strip per chapter**, in the order of the Chapters menu (**Theme settings > Chapters > Chapters menu**). A strip shows the chapter's roman numeral and name, its line and the local time in the chapter's time zone, on the chapter's colors, over the collection's image. In Pliego and Estampa the strips lift in one after another; in {{ site.base_style }} they show at once.
- **On a phone**, in the {{ site.base_style }} style, the strips become a carousel: one chapter at a time, about 3.6 seconds each, with one progress bar per chapter and a pause button. The carousel advances on its own unless **Theme settings > Motion > Automatic carousel on mobile** is off or the visitor's device asks for reduced motion.

Without chapters, Chapter cover shows the heading and the line only; in the theme editor, a line says it needs chapters in the Chapters menu.

## Settings

- **Heading.** Text with bold, italic and links. Default: `A heading with one italic word`, with *italic* in italics.
- **Line.** One line under the heading. Default: `One line under the heading.`

The section has no color scheme setting: each strip takes its chapter's colors.

## What it needs

The strips come from your chapters. For a collection to appear as a strip:

1. It is linked at the top level of the menu chosen in **Theme settings > Chapters > Chapters menu**.
2. It has the collection metafields `custom.chapter_ground` and `custom.chapter_ink` (type **Color**).

Optional collection metafields shown on the strip:

| Metafield | Type | Shown as | Without it |
|---|---|---|---|
| `custom.chapter_name` | Single line text | The strip's name | The collection title |
| `custom.chapter_line` | Single line text | The line on the right | No line |
| `custom.chapter_timezone` | Single line text, an IANA time zone such as `Europe/Madrid` | The local time after the line | No time |

The strip's photo is the collection's image. Set it in the collection's **Collection image** field in your Shopify admin.
