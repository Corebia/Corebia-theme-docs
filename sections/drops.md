---
title: Drop screens
layout: default
parent: Sections
nav_order: 70
permalink: /sections/drops/
---

# Drop screens

**Drop screens** turns the home page into a stack of full-screen drops. Each screen is one collection: its number, its name, its photo, its first three pieces, its state (on now, opening soon) and what visitors can do about it (shop it, or ask to be told when it opens). Closed drops move to an archive list at the end.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | Estampa (its whole home page). It works in every style. |
| **Ships in** | The Estampa home page |

## What it shows

### Each drop screen

- The drop's number in outline and its name. When Drop screens is the first section of the page, the first name is the page's main heading.
- The photo: the block's **Photo**, else the collection's image, under a dark veil so text stays readable.
- The drop's first three products as tiles with photo, name, price, and how many are left (`N left`) or, for an upcoming drop, how many were made (`E made`).
- The state, from the collection's `custom.drop_state` metafield:
  - **`open`**: **On now** and **Shop the drop**, a link to the collection. When the drop's lead piece (its first product with an edition size) has real stock, `N of E left` replaces the state, with that piece's edition grid under it when **Edition grid** is on. When the drop has an opening date that has passed, a quiet `out since` and the date shows.
  - **`upcoming`**: **Opening soon** and a **Join the list** email form. With an opening date, a countdown ticks in place of **Opening soon** until the moment comes. A **Pause live updates** button stops the countdown; in the Estampa style it sits in the footer.
  - **`closed`**: no screen. The drop appears in **Every drop so far**, below the stack.
  - **No state** (or any other value): one supporting line instead, the chapter's line, else the number of products, with no button.
- The drop's color is its chapter ground, used for the number, the buttons and the countdown.

### The stack

With **Theme settings > Motion > Motion** on **Full**, each screen sticks at the top for **Pause between drops** of scrolling before the next one rises over it, and the page snaps to each screen. Otherwise the screens follow one another.

With **Drops rail** on, a rail of links (one per screen) shows on wide screens and a counter (for example `2/5`) on narrow ones, while the stack is on screen.

### What's left

A **What's left** block adds one more screen, split in two: on one half, on the **Light color scheme**, a number range, the collection's name, its pieces and **Shop the last pieces**; on the other, the photo. Its number is the block's **Number range**, else the range of numbers of the drops before it. Its color is its collection's chapter ground, else **What's left accent**.

### Every drop so far

Closed drops of the section are listed after the stack in block order, each a row with its number, name, opening date, piece count and status: **Sold out** when nothing is available, else **The last pieces**. Each row links to its collection.

### Placeholders

On a fresh install, when no **Drop** block has a collection, every screen is a placeholder named **Drop**, with a placeholder photo and three placeholder pieces, so you can see the layout before you set up your drops. A **What's left** block without a collection is a placeholder too.

## Who signs up

**Join the list** creates or updates a customer in your Shopify admin (**Customers**) tagged `drop-` followed by the collection's ID. The ID never changes, so the tag stays the same when you rename the collection. Filter customers by this tag to email them when the drop opens.

## Settings

- **Pause between drops.** How far the page scrolls, as a share of the screen's height, while each screen stays in place before the next one covers it. Only with Motion set to Full. 0 to 100 %, in steps of 5. Default: 40 %.
- **Edition grid.** Shows the lead piece's edition grid on open drops: one square per unit made, the ones left filled. Default: on.
- **Light color scheme.** The colors of the **What's left** content half. Default: **Scheme 6**.
- **What's left accent.** The **What's left** screen's color when its collection is not a chapter. Default: `#FF5B1F`.
- **Drops rail.** Default: on.

## Blocks

Up to 12 blocks in all. New sections start with three **Drop** blocks.

### Drop

- **Collection.** Empty takes the collection at this position in the chapter menu: the first **Drop** block takes the first chapter of **Theme settings > Chapters > Chapters menu**, and so on.
- **Photo.** Empty: the collection's image.

### What's left

- **Collection.**
- **Photo.** Empty: the collection's image.
- **Number range.** A short text, for example `01–05`.

## What it needs

Collection metafields:

| Metafield | Type | Used for | Without it |
|---|---|---|---|
| `custom.drop_state` | Single line text: `upcoming`, `open` or `closed` | The drop's state | A supporting line instead of a state |
| `custom.drop_opens_at` | Date and time | The countdown (upcoming), `out since` (open), the date in the archive | No countdown and no date |
| `custom.chapter_ground`, `custom.chapter_ink` | Color | The drop's color. In the Estampa style an `upcoming` drop must also be a chapter, or it shows as a drop with no state | The text color |
| `custom.chapter_name` | Single line text | The drop's name | The collection title |
| `custom.chapter_numeral` | Single line text, for example `08` | The drop's number | Its roman numeral from the Chapters menu |
| `custom.chapter_line` | Single line text | The supporting line when there is no state | The number of products |

Product metafield:

| Metafield | Type | Used for | Without it |
|---|---|---|---|
| `custom.edition_size` | Integer | `E made`, `N of E left` and the edition grid | `N left` only |

`N of E left` and the edition grid show only real stock: every variant of the piece must be tracked by Shopify with **Continue selling when out of stock** off.

In the Estampa style, the theme shows no add-to-bag button for the pieces of an `upcoming` drop: they show how many were made and when the drop opens. Change `custom.drop_state` to `open` when the drop opens.
