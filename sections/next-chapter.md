---
title: Next chapter
layout: default
parent: Sections
nav_order: 31
permalink: /sections/next-chapter/
---

# Next chapter

**Next chapter** is a full-width link to the chapter that comes after the current one in your Chapters menu, in that chapter's colors. It keeps visitors moving from chapter to chapter.

| | |
|---|---|
| **Where you can add it** | Product and collection pages |
| **Made for** | Every style |
| **Ships in** | The {{ site.base_style }} product page and collection page |

## What it shows

The current chapter is the product's chapter on a product page, or the collection on a collection page. After the last chapter in the menu comes the first.

- **{{ site.base_style }} style.** The next chapter's numeral, name, line and local time, with no arrow. Below a collection, the band after the last chapter is **Every piece**, which links to all products and shows the numerals of every chapter (for example `I–IV`) and the **“Every piece” line**. Below a collection that is not a chapter, the band leads to the first chapter.
- **Pliego style.** The words **Next chapter** with the next chapter's numeral, its name, its line and an arrow. Below a collection that is not a chapter, the band links to the list of all collections (**All chapters**).
- **Estampa style.** As Pliego, but below a chapter's collection the section shows nothing: the Estampa collection page already ends with links to the newer and older drop. In the theme editor, a line says so.

On your store, the section shows nothing when (in the theme editor it shows a line saying what it needs):

- the product belongs to no chapter, or its chapter is not in the Chapters menu;
- the Chapters menu has only one chapter.

## Settings

- **“Every piece” line.** {{ site.base_style }} style: shown under **Every piece**, the band after the last chapter, on collection pages.

## What it needs

- The menu in **Theme settings > Chapters > Chapters menu**, with each chapter linked at the top level.
- Chapters: collections with `custom.chapter_ground` and `custom.chapter_ink` (type **Color**).
- Optional: `custom.chapter_name` (the name, else the collection title), `custom.chapter_line` and `custom.chapter_timezone` ({{ site.base_style }} style).
- On product pages, the product's chapter comes from its `custom.chapter` metafield, else its first chapter collection.
