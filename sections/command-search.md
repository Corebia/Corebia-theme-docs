---
title: Command bar results
layout: default
parent: Sections
nav_order: 111
permalink: /sections/command-search/
---

# Command bar results

The command bar is the Pliego style's search: a box in the middle of the screen that searches products, collections, pages and journal articles as the customer types, and is driven from the keyboard. **Command bar results** is the list it shows. You don't add this section to a page and it has no settings.

| | |
|---|---|
| **Where it is** | Inside the header's command bar, on every page |
| **Made for** | Pliego only, with **Command bar** on in the [header](../header/) |
| **Ships in** | Loaded by the command bar; never placed on a page |

## How it opens

- The search button in the header (it shows a `Ctrl K` hint).
- `Ctrl K` on Windows, `⌘K` on a Mac, or `/` when the customer isn't typing in a field.
- The search entry at the top of the menu panel.

`Esc` closes it.

## What it shows

- **Before typing:** "Go to", the links of **Theme settings > Chapters > Chapters menu**.
- **While typing:** up to four groups, each left out when it has no result:
  - **Pieces:** photo, name, the chapter's name and version (`custom.chapter_name` and `custom.chapter_version`) when the product has a chapter, and the price;
  - **Collections**;
  - **Pages**;
  - **Journal** articles;
  - then a **See all results for “*term*”** row that opens the search page.
- Nothing found: "Nothing found for “*term*”."

The arrow keys move through the results and `Enter` opens one. On a product with a single available variant, `Shift` + `Enter` adds it to the bag.

## Settings

None. Turn the command bar on or off with **Command bar** in the [header](../header/). Off, the search button opens the [search panel](../search-panel/).

## What it needs

Nothing. The chapter line under a product needs the product to belong to a chapter.
