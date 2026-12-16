---
title: Header
layout: default
parent: Sections
nav_order: 101
permalink: /sections/header/
---

# Header

The **Header** is the bar at the top of every page: your logo or shop name, the main navigation, search, the customer account and the bag. It also holds the menu panel that opens from the menu button.

| | |
|---|---|
| **Where it is** | The **Header** group, on every page. You can't remove it or add a second one. |
| **Made for** | Every style. Several settings apply to one style only (see [Settings](#settings)). |
| **Ships in** | The header group of every style |

## What it shows

The links of the bar and of the menu panel come from the menu chosen in **Theme settings > Chapters > Chapters menu** (by default, **Main menu**). The header has no menu setting of its own. A top-level link that points to a chapter (a collection with the `custom.chapter_ground` and `custom.chapter_ink` metafields) is shown as a chapter, numbered I, II, III in menu order. Other links are plain links. Menus can nest up to three levels.

When the links don't fit in one row, the bar first shows the chapter numerals without the names, and then the menu button only. On phones and tablets the menu button is always shown.

### In the {{ site.base_style }} style

- The bar is fixed at the top of the page. From 900 px it shows the logo on the left, the navigation in the center, and the data line, search, account and bag on the right.
- **Chapter colors.** The bar takes the colors of the chapter under it as the page scrolls, and goes back to the page's own colors where there is none. On a page without a chapter, the data line shows the **Header line where the page has no chapter** setting.
- **Data line.** On a chapter page, the line shows the chapter's `custom.chapter_line` and, when the chapter has a `custom.chapter_timezone`, the local time there.
- **Chapter preview.** From 900 px, pointing at or focusing a chapter link shows a preview under it: the collection image, the data line, the number of pieces and the local time.
- **Menu panel.** A full-screen panel. Each chapter is a band in its colors, with its numeral, name, data line, local time and collection image. Your other links and the **Account** link sit under the bands. With no chapter in the menu, the panel lists all links as one column.

### In the Pliego style

- The bar is sticky and always shown. It shows the logo (without one, a small drawn mark and your shop name), the top-level links as plain text (a link with sublinks has an arrow that opens them in a dropdown), the search button with its `Ctrl K` hint, the account and the bag. Chapter colors and the data line are not used.
- **Mega menu.** From 900 px, pointing at a chapter link, or pressing the down arrow on it, opens a panel under the bar with the chapter's name, data line, `custom.chapter_version` (when set), a **View all** link and the chapter's first four products with photo and price.
- **Command bar.** The search button opens the command bar (see [Command bar results](../command-search/)). `Ctrl K` and `⌘K` open it too.
- **Menu panel.** A sheet with your logo as its title, a search entry, every link of the menu with its sublinks, the account and the country and language selectors. Chapters show their collection image and version.

### In the Estampa style

- The bar is sticky and always shown on one row: the logo, the top-level links as plain text with each chapter's numeral raised after its name, the **Drops** menu button (only when the links don't fit), **Search** as a word (on phones, under 560 px wide, a magnifier), **Account** and the bag with its count. The bag is outlined when it is empty and filled when it isn't.
- Each chapter's numeral is its `custom.chapter_numeral` metafield, or the roman numeral when it is empty.
- **Transparent header.** On the home page, the bar sits over the top of the page, clear over the photo, and turns solid after 100 px of scroll.
- **Drop clock.** With a drop collection chosen, the bar counts down to the drop's opening (see [Drop collection](#settings)).
- **Menu panel.** It covers the screen: a search row that opens the [search panel](../search-panel/), every link of the menu with each drop's state, then the account.

### In every style

- **Search** opens the [search panel](../search-panel/) (in Pliego, the command bar when it is on). Without JavaScript it is a link to the search page.
- **Bag** shows the number of items and opens the [bag drawer](../cart-drawer/). Without JavaScript it is a link to the bag page.
- **Account.** When customer accounts are on in your Shopify admin (**Settings > Customer accounts**), the header shows Shopify's account button, on phones and on desktop. Signed out, it opens sign-in; signed in, it opens the menu chosen in **Account menu**.
- **Country and language.** The menu panel holds the country and language selectors. Each one shows only when your store has more than one country or language.
- On phones (under 560 px) a shop name longer than the room the controls leave is cut with an ellipsis.

## Settings

A note at the top says the navigation is chosen in **Theme settings > Chapters > Chapters menu**.

- **Logo.** An image shown instead of your shop name, in the bar and as the title of the menu panel. Empty: your shop name as text.
- **Logo width.** From 60 px to 240 px, in steps of 10 px. Default: 120 px. Help text in the editor: "The logo is never taller than 48 px, so a square or tall logo stays narrower than this."
- **Account menu.** The menu Shopify's account button opens for a signed-in customer. Default: **Customer account main menu**.
- **Chapter ink in the header.** {{ site.base_style }} style only. On, the bar follows the colors of the chapter under it and swaps the data line as you scroll. Off, the bar keeps the first color scheme of **Theme settings > Colors**. Default: on.
- **Header line where the page has no chapter.** {{ site.base_style }} style only. The data line on pages without a chapter, and over the grid of a chapter's collection page. Empty: no line. Default: empty.
- **Command bar.** Pliego style only. On, the search button opens the command bar. Off, it opens the search panel. Default: on.
- **Photos in the mobile menu.** Pliego style only. On, chapters in the menu panel show their collection image. Default: on.
- **Chapter preview in the menu.** {{ site.base_style }} style only. On, pointing at a chapter link shows its preview. Default: on.
- **Transparent header over the photo.** Estampa style only. Help text in the editor: "Home page only." Default: on.
- **Drop collection.** Estampa style only (help text in the editor: "Used in the Estampa style only."). The collection the drop clock counts down to. With one chosen, the newsletter form in the footer also tags each sign-up with `drop-` followed by the collection's ID, so you can find who signed up for that drop. Default: none.
- **Drop clock.** Estampa style only. On, from 1201 px wide and on every page except the home page, when the menu links leave room for it on the same row (a longer menu needs a wider screen: about 1450 px with six links), the bar shows "*Name* opens in" and a countdown to the drop collection's `custom.drop_opens_at`. It shows only while that date is in the future. Default: on.

## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| The navigation | **Theme settings > Chapters > Chapters menu**, and the menu itself in **Content > Menus** | No links in the bar |
| Chapter colors, numerals, previews | Collection metafields `custom.chapter_ground` and `custom.chapter_ink` (type **Color**) | Links show as plain links |
| Data line | Collection metafield `custom.chapter_line` (single line text) | No line |
| Local time | Collection metafield `custom.chapter_timezone` (single line text, an IANA time zone such as `Europe/Lisbon`) | No time |
| Estampa numerals | Collection metafield `custom.chapter_numeral` (single line text) | The roman numeral |
| Pliego version | Collection metafields `custom.chapter_version` (single line text) and `custom.chapter_released` (date) | No version line |
| Estampa drop clock | Collection metafield `custom.drop_opens_at` (date and time) on the **Drop collection** | No clock |
| Account button | **Settings > Customer accounts** in your Shopify admin | No account button |

See [Getting started](../../getting-started/) for how to set up chapters and their metafields.
