---
title: Home page (index)
layout: default
parent: Templates
nav_order: 1
permalink: /templates/index/
---

# Home page (index)

The **index** template is your home page. Each style ships a different home page, made of sections you can edit, reorder, remove or add to.

| | |
|---|---|
| **Page** | The home page (`/`) |
| **Template file** | `index.json` |
| **Assign it** | It is always the home page. |

## Sections in each style

| Style | Sections, top to bottom |
|---|---|
| Default | [Chapter cover](../../sections/cover/), [Statement](../../sections/manifesto/), four [Chapter](../../sections/chapter/) sections (color schemes 3 to 6), [Product index](../../sections/index/), [Next drop signup](../../sections/forecast/) |
| {{ site.base_style }} | [Chapter cover](../../sections/cover/), [Statement](../../sections/manifesto/), four [Chapter](../../sections/chapter/) sections (each with its own scene, seam and layout), [Product index](../../sections/index/), [Next drop signup](../../sections/forecast/) |
| Pliego | [Launch banner](../../sections/launch/), [Figures](../../sections/measured/), [Collection tabs](../../sections/systems/), [Fabric details](../../sections/fabric/), [Layers by weather](../../sections/conditions/), [Release grid](../../sections/release/), [Changelog](../../sections/changelog/) |
| Estampa | [Drop screens](../../sections/drops/) |

The sample texts in these sections, and the figures in Pliego's **Figures**, **Fabric details** and **Changelog**, are placeholders for your own: replace them before you open your store.

## What it needs

Most of these sections are built from your chapters: the collections linked in **Theme settings > Chapters > Chapters menu** that have the `custom.chapter_ground` and `custom.chapter_ink` metafields. Without chapters, they show their texts only, or nothing. See each section's page, and [Getting started](../../getting-started/).
