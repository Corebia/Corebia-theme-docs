---
title: Chapters
layout: default
parent: Getting started
nav_order: 4
permalink: /getting-started/chapters/
---

# Chapters

{{ site.theme_name }} tells your store in **chapters**. A chapter is a collection with its own colors, and optionally its own name, line, photo and opening. The header, the home page, the collection page, the product page and the bag all speak in chapters: each chapter's pages take its colors, and the theme numbers the chapters I, II, III in the order of your menu.

Use chapters for whatever divides your catalog in a way worth telling: seasons, stories, places, releases. In the Estampa style, a chapter is a **drop**; in Pliego, the theme's sections call it a **system**.

## What makes a collection a chapter

Two things:

1. The collection has the metafields `custom.chapter_ground` and `custom.chapter_ink`, both of type **Color**. The ground is the chapter's background, the ink its text.
2. The collection is a top-level link of the **Chapters menu**, chosen in **Theme settings > Chapters**. This gives the chapter its place and its number.

A collection with both colors but not in the menu still colors its own pages and products, but it has no number and the sections that list chapters skip it.

## Make your first chapter

1. **Create the definitions.** In your Shopify admin, go to **Settings > Metafields and metaobjects > Collections**, and add two definitions of type **Color**: `custom.chapter_ground` and `custom.chapter_ink`. You do this once for the whole store. The steps are in [Metafields](../metafields/#how-to-add-a-metafield).
2. **Give the collection its colors.** Open the collection in **Products > Collections**, and in its **Metafields** section set a ground and an ink. Choose an ink that reads well on the ground; when the contrast is below 4.5:1, the theme replaces it with one that reads.
3. **Give it a photo.** Set the collection's image. Chapters show it in the header's preview, the menu and the home page.
4. **Add it to the menu.** In **Content > Menus**, open the menu chosen in **Theme settings > Chapters** (by default your main menu) and add a top-level link to the collection. Link to the collection itself: a link with a filter or a sort order is not a chapter.
5. **Order the menu.** The first chapter link is chapter I, the second chapter II, and so on. Other links, such as a link to a page, stay in the menu as plain links and do not take a number.

Repeat for each chapter. The {{ site.base_style }} home page is built for four chapters.

## Optional details

All on the collection, all of type **Single line text** unless noted. Details and the style each one shows in are in [Metafields](../metafields/#chapters).

- `custom.chapter_name`: the name the theme shows. Without it, the collection title.
- `custom.chapter_line`: a short "data line", such as the place. The theme shows the place's live time beside it, so keep readings such as a temperature out of it.
- `custom.chapter_timezone`: a time zone such as `Europe/Madrid`. The current local time there shows next to the line.
- `custom.chapter_scene`: how the Chapter section opens the chapter: `still`, `window`, `sand`, `current` or `zoom`.
- `custom.chapter_product` (**Product**): a product whose photo stands for the chapter when the collection has no image.
- `custom.chapter_numeral`: Estampa's drop number, such as `08`.
- `custom.chapter_version` and `custom.chapter_released` (**Date**): Pliego's version and release date.

## Products

A product belongs to the first of its collections that is a chapter. When a product is in more than one chapter, add the product metafield `custom.chapter` (type **Collection**) and choose its chapter.

A product in a chapter takes the chapter's colors on its page in {{ site.base_style }}, the chapter's label on its card in Pliego, and its drop's name and color in Estampa. Its bag line shows the chapter, and the bag suggests other products of the same chapters.

## Articles

A blog post belongs to a chapter when one of its tags matches the chapter collection's handle. For a collection at `/collections/summer-coast`, tag the post `summer-coast`. The first matching tag wins. The article then uses the chapter's colors. On the blog page, the tag bar lists chapter tags first, each with a dot in its chapter's color; Pliego's tag tabs leave chapter tags out.

## What each style does with chapters

| | {{ site.base_style }} | Pliego | Estampa |
|---|---|---|---|
| Header | Numbered links; the header takes the colors of the chapter on screen and shows its data line and local time | Plain links; a mega menu per chapter with its first four products | Links with the drop's number |
| Chapter pages | Painted in the chapter's ground and ink | Keep their color scheme | Keep the first scheme, with the ground as accent |
| Home page (as shipped) | Chapter cover, one Chapter section per chapter, Product index | Launch banner, Collection tabs | Drop screens |

## Without chapters

The store works without chapters. Without them:

- The header shows the menu's links without numbers or chapter colors.
- The {{ site.base_style }} Chapter cover section shows its heading and line only, and the Chapter section shows a placeholder until you choose a collection.
- The Drop screens section shows placeholder screens on a fresh install, until it has a drop.
- The Next chapter section, the footer's chapter colors strip and the bag's suggestion show nothing. In the theme editor, the Next chapter section shows a line saying what it needs.
- An empty bag links to all your products instead of to the chapters.
- Product cards and collection pages show no chapter label.

## Related

- [Metafields](../metafields/): every metafield the theme reads.
- [Theme settings > Chapters](../../theme-settings/chapters/)
- [The three styles](../styles/)
