---
title: Product
layout: default
parent: Templates
nav_order: 2
permalink: /templates/product/
---

# Product

The **product** template is the page of each product: the gallery and the buy column, then the sections that help a customer decide and find more.

| | |
|---|---|
| **Page** | Every product page (`/products/...`) |
| **Template file** | `product.json` |
| **Assign it** | Every product uses it unless you choose another template in the product's **Theme template** field. |

## Sections in each style

| Style | Sections, top to bottom |
|---|---|
| Default and {{ site.base_style }} | [Product](../../sections/main-product/), [Chapter strip](../../sections/chapter-strip/), [Complete the look](../../sections/complete-the-look/), [Related products](../../sections/related-products/), [Next chapter](../../sections/next-chapter/) |
| Pliego | [Product](../../sections/main-product/), [Spec sheet](../../sections/spec-sheet/), [Product changelog](../../sections/product-changelog/), [Complete the look](../../sections/complete-the-look/) (heading "Wear it with", with the weight bar), [Related products](../../sections/related-products/) |
| Estampa | [Product](../../sections/main-product/), [Complete the look](../../sections/complete-the-look/) (heading "The fit"), [Related products](../../sections/related-products/). [More of the drop](../../sections/more-of-the-drop/) is not in the template: add it if you want the drop's other pieces instead of, or above, Related products |

The blocks of the **Product** section differ per style too: see [Product](../../sections/main-product/#what-each-style-ships). The default template ships the Product section with **Zoom button on photos** off.

## Sections made for this template

These sections can only be added to product pages: [Chapter strip](../../sections/chapter-strip/), [Complete the look](../../sections/complete-the-look/), [More of the drop](../../sections/more-of-the-drop/), [Next chapter](../../sections/next-chapter/), [Product changelog](../../sections/product-changelog/), [The making](../../sections/product-making/), [Related products](../../sections/related-products/) and [Spec sheet](../../sections/spec-sheet/).

## What it needs

- **Product recommendations.** **Related products** uses Shopify's automatic recommendations. **Complete the look** shows the complementary products you set in the **Search & Discovery** app. See [Related product recommendations](../../features/related-products/) and [Complementary product recommendations](../../features/complementary-products/).
- **Chapters and product metafields.** Many parts of the page come from the product's chapter and from product metafields such as `custom.specs`, `custom.version` and `custom.edition_size`. See [Product](../../sections/main-product/#what-it-needs).
