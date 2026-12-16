---
title: Multi-level menus
layout: default
parent: Features
nav_order: 10
permalink: /features/multi-level-menus/
---

# Multi-level menus

Menus can have up to three levels: top-level links, sublinks, and sublinks of those.

## How it works in this theme

The header's links come from the menu chosen in **Theme settings > Chapters > Chapters menu**.

- **{{ site.base_style }} and Estampa:** a top-level link with sublinks shows a small arrow in the header bar. The arrow opens a dropdown with the sublinks and their own sublinks. In the menu panel (on phones and tablets, and on desktop when the links don't fit), the same links expand under their parent.
- **Pliego:** a top-level link with sublinks shows a small arrow in the header bar, which opens a dropdown with the sublinks and their own sublinks. A chapter link also opens its mega menu (pointer or down arrow). The menu panel lists every link with its sublinks and their sublinks under it.
- **Footer:** a **Link list** block lists the top-level links of its menu. In Pliego, a block without a heading shows a nested menu as one column per top-level link, with its sublinks.

## Where to configure it

1. In your Shopify admin, open **Content > Menus** and the menu.
2. Drag a link under another one to nest it. Repeat to add a third level.
3. In the theme editor, choose the menu in **Theme settings > Chapters > Chapters menu** for the header, and in each **Link list** block of the footer.
