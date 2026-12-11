---
title: Complete the look
layout: default
parent: Sections
nav_order: 32
permalink: /sections/complete-the-look/
---

# Complete the look

**Complete the look** suggests up to three pieces that go with the product on the page, with their total and one **Add the look** button that adds them all to the bag.

| | |
|---|---|
| **Where you can add it** | Product pages only |
| **Made for** | Every style |
| **Ships in** | The product page of every style |

## What it shows

- Up to three complementary products that are in stock, as numbered rows with photo, name, price and **Add**. Each is added at its variant's minimum quantity. A product sold only with a subscription is left out.
- **The look:** the total of the pieces, and **Add the look**, which adds every piece at once and opens the bag.
- Beside the list, the chapter's image, else the first piece's photo.
- **Weight bar of the set.** With it on, each row shows its variant's weight in grams, and a bar shows the total weight of the set.

By style:

- **{{ site.base_style }}.** A piece with sizes opens its row of sizes from **Add**. The product on the page is listed too, marked **This piece**. The chapter colors are only on the photo; the list uses the section's color scheme.
- **Pliego and Estampa.** A product in a chapter paints the whole section in the chapter's colors.
- **Estampa.** A piece from a drop that has not opened yet shows how many were made and when the drop opens instead of **Add**. It is left out of the total and of **Add the look**.

With no complementary product in stock, the section shows nothing on your store. In the theme editor it shows its heading and a line that names the Search & Discovery app.

## Settings

The settings open with a note: "Pieces come from the complementary products set for each product in the Search & Discovery app. A product without any in stock shows nothing here."

- **Heading.** Empty: `Complete the look`.
- **Color scheme.** Used when the product is in no chapter, and for the list in the {{ site.base_style }} style. Default: **Scheme 1**.
- **Weight bar of the set.** Default: off.

## What it needs

**Complementary products** come from Shopify's free **Search & Discovery** app. In the app, open **Product recommendations**, choose a product and add its complementary products. A product with none set shows nothing here.

For the weights, fill in each variant's **Weight** in your Shopify admin.

The chapter colors and image come from the product's chapter: its `custom.chapter` metafield, else the first of its collections that has `custom.chapter_ground` and `custom.chapter_ink`.
