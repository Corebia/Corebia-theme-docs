---
title: Contact page
layout: default
parent: Sections
nav_order: 120
permalink: /sections/main-page-contact/
---

# Contact page

**Contact page** is the main section of the **page.contact** template: a contact form, the ways to reach you, and a list of stockists.

| | |
|---|---|
| **Where it is** | The **page.contact** template, as its first section. You can't add it to any other template. |
| **Made for** | Every style |
| **Ships in** | The contact page template, the same in every style |

To use it, create a page in **Online Store > Pages** and choose **contact** as its template. See [page.contact](../../templates/page.contact/).

## What it shows

- **The head:** the page title, with the page content as an intro.
- **The contact form:** **Name**, **Email** (required) and **Message**, and a **Send** button. Shopify sends each message to your store's email address. After a failed send, the form lists what to fix above the fields and marks each field. After a successful send, the form is replaced by "Thanks for contacting us. We will get back to you as soon as possible." and a **Send another message** link.
- **Beside the form:** the **Email shown on the page**, with a button to copy it; your store address, with **Show the store address** on; and the **Opening hours**.
- **Stockists:** one numbered row per **Stockist** block, with its name (a link when it has one) and place. The list takes the colors of the **Stockists chapter**.

Each part is left out when it has no content.

## Settings

- **Email shown on the page.** The address customers see. It isn't taken from your store settings, because the store's sender address isn't always one you want to show. Default: empty.
- **Show the store address.** Shows the address from **Settings > Store details**. Default: off.
- **Opening hours.** Several lines of text, kept as you type them. Default: empty.
- **Stockists chapter.** A chapter whose colors the stockist list takes. With a collection that isn't a chapter, or none, the list uses the page's colors. Default: none.

## Blocks

### Stockist

No limit. A block without a name is left out.

- **Name.** Default: empty.
- **Place.** For example a city. Default: empty.
- **Link.** Makes the name a link. Default: empty.

## What it needs

The stockists' colors need a chapter: a collection with the `custom.chapter_ground` and `custom.chapter_ink` metafields.
