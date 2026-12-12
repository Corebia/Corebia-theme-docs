---
title: Collection tabs
layout: default
parent: Sections
nav_order: 52
permalink: /sections/systems/
---

# Collection tabs

**Collection tabs** presents several collections as tabs. Each tab opens a panel with the collection's photo, its version and release date, a short line, a fabric list, its first four products and a link to the collection.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | Pliego. It works in every style. |
| **Ships in** | The Pliego home page |

## What it shows

- The **Heading** and **Line**, then one tab per **System** block. Each tab shows the block's **Label** (else the collection title) and the collection's version after it.
- **The selected panel:** the collection's image; the name and version; **Released** with the release date; the block's **Line**; the **Fabric list**; the first four products as compact rows with photo, title and price; and **View the release**, a link to the collection.
- The panel takes the chapter's ground color when the collection is a chapter.
- **Advance systems automatically.** An indicator under the selected tab fills over 7 seconds, then the next tab opens. It pauses while the pointer is over the tabs or the panel, while the keyboard focus is inside, and while the section is off screen. A pause button stops and restarts it.

Without JavaScript every panel shows, one under the other.

A block with no collection still gets a tab (its **Label**, else a placeholder name), a placeholder image and two placeholder products with a price. With no blocks, the section shows nothing.

## Settings

- **Heading.** Default: `Collections, side by side`.
- **Line.** Default: `One line on what sets each collection apart.`
- **Advance systems automatically.** Default: on.

## Blocks

### System

Up to 6 per section.

- **Collection.**
- **Label.** The tab's name. Empty: the collection title.
- **Line.** Default: `A line or two on what this collection is for.`
- **Fabric list.** One entry per line, written `Label: value`, for example `Face: 3-layer nylon`. Default: two sample lines, `A detail: its value` and `Another detail: its value`.

## What it needs

| Metafield | Owner | Type | Shown as | Without it |
|---|---|---|---|---|
| `custom.chapter_version` | Collection | Single line text | The version beside the name, for example `v3.0` | Left out |
| `custom.chapter_released` | Collection | Date | **Released** and the date | Left out |
| `custom.chapter_ground`, `custom.chapter_ink` | Collection | Color | The panel's color | The page's colors |
