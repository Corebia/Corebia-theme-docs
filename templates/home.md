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
| Default | [Cover](../../sections/cover/), [Manifesto](../../sections/manifesto/), four [Chapter](../../sections/chapter/) sections (color schemes 3 to 6), [Index](../../sections/index/), [Forecast](../../sections/forecast/) |
| {{ site.base_style }} | [Cover](../../sections/cover/), [Manifesto](../../sections/manifesto/), four [Chapter](../../sections/chapter/) sections (each with its own scene, seam and layout), [Index](../../sections/index/), [Forecast](../../sections/forecast/) |
| Pliego | [Launch](../../sections/launch/), [Measured](../../sections/measured/), [Systems](../../sections/systems/), [Fabric](../../sections/fabric/), [Conditions](../../sections/conditions/), [Release](../../sections/release/), [Changelog](../../sections/changelog/) |
| Estampa | [Drops](../../sections/drops/) |

The sample texts in these sections, and the figures in Pliego's **Measured**, **Fabric** and **Changelog**, are placeholders for your own: replace them before you open your store.

## What it needs

Most of these sections are built from your chapters: the collections linked in **Theme settings > Chapters > Chapters menu** that have the `custom.chapter_ground` and `custom.chapter_ink` metafields. Without chapters, they show their texts only, or nothing. See each section's page, and [Getting started](../../getting-started/).

The Pliego bag page's empty state links to the **Conditions** section of the home page. If you remove it, that link opens the top of the home page.
