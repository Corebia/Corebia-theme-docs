---
title: Chapters
layout: default
parent: Theme settings
nav_order: 6
permalink: /theme-settings/chapters/
---

# Chapters

This group picks the menu that is both your store's main navigation and its list of chapters. What a chapter is, and how to make one, is explained in [Chapters](../../getting-started/chapters/).

To open it, go to **Theme settings > Chapters**.

## Settings

The group opens with this text in the editor:

> A collection becomes a chapter when it has two collection metafields, namespace custom: chapter_ground (Color) and chapter_ink (Color). Optional, single line text: chapter_name (falls back to the title), chapter_line (the data line) and chapter_scene (still, window, sand, current or zoom; still by default). A product follows its product metafield custom.chapter (Collection reference), else its first collection that is a chapter.

- **Chapters menu.** A menu from **Online Store > Navigation**. Default: **main-menu**, the store's main menu.

## What the menu does

- **It is the header's navigation.** Every top-level link of this menu shows in the header, in all three styles, and in the mobile menu. Links nested under a top-level link open as a submenu.
- **It numbers the chapters.** A top-level link to a collection that is a chapter becomes a chapter, numbered I, II, III and so on in menu order. The {{ site.base_style }} and Estampa headers show the numbers; Pliego's header shows the links as plain text. In Estampa, a chapter's own number (`custom.chapter_numeral`) replaces the roman numeral when you set it.
- **It feeds the sections built on chapters**, such as Cover, Next chapter and the footer's strip of chapter colors. They list the chapters in menu order.

A link counts as a chapter only when it points at the collection itself: a link to a collection, or to `/collections/` followed by the handle. A link to a product inside a collection, or one with a filter or a sort order in it, is an ordinary link.

## Related

- [Chapters](../../getting-started/chapters/): what a chapter is and how to make one.
- [Metafields](../../getting-started/metafields/): every metafield the theme reads.
