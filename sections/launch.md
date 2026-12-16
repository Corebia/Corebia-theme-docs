---
title: Launch banner
layout: default
parent: Sections
nav_order: 50
permalink: /sections/launch/
---

# Launch banner

**Launch banner** opens the home page with a headline, two buttons and a product window: one product with its photo, price and an **Add to bag** button.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | Pliego (first section of its home page). It works in every style. |
| **Ships in** | The Pliego home page |

## What it shows

- **The headline.** Its words come in one after another, from blurred to sharp. When Launch banner is the first section of the page, the headline is the page's main heading.
- An optional link line, a supporting line and up to two buttons.
- **The product window**, under them:
  - A title bar with the product's chapter and version and, on the right, the chapter's line, its local time and your **Window note**.
  - The product's photo, title and price, and **Add to bag**, which adds the selected variant and opens the bag.
  - The product's color swatches. Pressing one shows that color's photo, when the variant has one, and sets the variant **Add to bag** adds.
  - The chapter's name, version and release date, when the chapter has a version and a date.
  - Spec rows, read from the product's `custom.specs` metafield.
- **Window tilt.** The window tilts gently with the cursor.
- **Launch glow.** A soft glow behind the window, in the product's chapter color, else the page's button color. With JavaScript it moves slowly and has a pause button.

With reduced motion, with **Theme settings > Motion > Motion** set to **Off**, or without JavaScript, the headline shows sharp and the glow stays still.

With no product, the window shows a placeholder photo, name and price, with **Add to bag** disabled.

In the Estampa style, a product from a drop that has not opened yet shows how many were made and when the drop opens in place of **Add to bag**.

## Settings

- **Headline.** Default: `A short headline for what is new`.
- **Link line text.** A short line above the headline.
- **Link line link.**
- **Supporting line.** Default: `One or two lines on the product and why it is worth a look.`
- **First button label.**
- **First button link.**
- **Second button label.**
- **Second button link.**
- **Product.** The product in the window.
- **Window note.** Shown after the chapter's place and time. Only the time is live, so write something that stays true all day.
- **Window tilt.** Default: on.
- **Launch glow.** Default: on.

## What it needs

| Metafield | Owner | Type | Shown as | Without it |
|---|---|---|---|---|
| `custom.chapter` | Product | Collection | The product's chapter | The first of its collections that is a chapter |
| `custom.chapter_ground`, `custom.chapter_ink` | Collection | Color | Make the collection a chapter; the glow takes the ground | The glow takes the button color |
| `custom.chapter_name` | Collection | Single line text | The chapter in the title bar | The collection title |
| `custom.chapter_version` | Collection | Single line text | The version, for example `v3.0` | Left out |
| `custom.chapter_released` | Collection | Date | The release date, after the version | The version and date row is left out |
| `custom.chapter_line` | Collection | Single line text | The line in the title bar | Left out |
| `custom.chapter_timezone` | Collection | Single line text (IANA time zone) | The local time in the title bar | No time |
| `custom.specs` | Product | Multi-line text | Spec rows | Left out |

`custom.specs` takes one spec per line, written `Label: value`. End a line with `| ` and a number from 0 to 100 to draw a bar of that length, for example `Weight: 420 g | 60`.

Estampa drops read `custom.drop_state`, `custom.drop_opens_at` (collection) and `custom.edition_size` (product). See [Drop screens](../drops/).
