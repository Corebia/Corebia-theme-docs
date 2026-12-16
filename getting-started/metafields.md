---
title: Metafields
layout: default
parent: Getting started
nav_order: 5
permalink: /getting-started/metafields/
---

# Metafields

Much of what {{ site.theme_name }} shows comes from **metafields**: extra fields you add to your collections, products and blog posts in the Shopify admin. This page lists every metafield the theme reads, grouped by feature, with what it shows and what the store shows without it.

Every metafield is in the `custom` namespace. The theme reads it only when its namespace, key and type match the tables below.

{: .note }
> No metafield is needed for the store to work. Without them, the store sells as usual: collections are plain collections, and the parts that depend on a metafield are left out.

## How to add a metafield

Each metafield needs a **definition** first, then a value on each item.

1. In your Shopify admin, go to **Settings > Metafields and metaobjects**.
2. Choose the owner: **Collections**, **Products** or **Blog posts**.
3. Click **Add definition**.
4. Enter a **Name** you will recognize, for example "Chapter ground".
5. In **Namespace and key**, enter the exact identifier from the tables below, for example `custom.chapter_ground`.
6. Click **Select type** and choose the type from the tables below.
7. Click **Save**.

To fill in a value, open the collection, product or blog post in your admin. The field shows in its **Metafields** section.

Shopify's guide is [Metafields](https://help.shopify.com/en/manual/custom-data/metafields).

## Chapters

On **collections**. The first two make a collection a chapter; the rest are optional. See [Chapters](../chapters/) for the whole picture.

| Key | Type | What it does | Without it |
|---|---|---|---|
| `custom.chapter_ground` | Color | The chapter's background color. **Required** for a chapter. | The collection is not a chapter. |
| `custom.chapter_ink` | Color | The chapter's text color, read on its ground. **Required** for a chapter. If it does not reach a contrast of 4.5:1 on the ground, the theme uses a color that does. | The collection is not a chapter. |
| `custom.chapter_name` | Single line text | The name the theme shows for the chapter. | The collection's title. |
| `custom.chapter_line` | Single line text | The chapter's "data line", a short line such as the place. The theme shows the place's live time beside it, so leave out readings such as a temperature. It shows in the {{ site.base_style }} header, the menu, the home page's Chapter cover strips, the chapter's collection page and wherever the theme introduces the chapter. | No line. |
| `custom.chapter_timezone` | Single line text | A time zone name such as `Europe/Madrid` or `America/New_York`. The visitor's browser shows the current time there, next to the data line. A UTC offset such as `+01:00` is not accepted. | No time. |
| `custom.chapter_scene` | Single line text | How the [Chapter](../../sections/chapter/) section opens this chapter when its **Scene** is **Chapter's scene**: `still`, `window`, `sand`, `current` or `zoom`. | `still`. |
| `custom.chapter_product` | Product | A product whose photo stands for the chapter when the collection has no image: in {{ site.base_style }}, the collection page's opening and the chapter doors; in Pliego, the system photo in the collection grid. | The first product's photo. |

## Products in a chapter

On **products**.

| Key | Type | What it does | Without it |
|---|---|---|---|
| `custom.chapter` | Collection | The chapter the product belongs to. Use it when a product is in more than one chapter collection. | The first of the product's collections that is a chapter. |

## Drops (Estampa)

The Estampa style tells chapters as **drops**: limited releases that open on a date. These metafields have an effect in Estampa only.

On **collections**:

| Key | Type | What it does | Without it |
|---|---|---|---|
| `custom.drop_state` | Single line text | `upcoming`, `open` or `closed`. **Upcoming**: the drop's products show their edition and opening date, and the product page shows the opening and a **Join the list** form in place of the buy buttons. **Open**: "On now". **Closed**: the drop leaves the Drop screens section and joins its list of past drops, "Every drop so far". | The drop is treated as on sale, with no state line. |
| `custom.drop_opens_at` | Date and time | When the drop opens. Drives the countdowns: the header's drop clock (for the drop chosen as the Header's **Drop collection**), the Drop screens section, the product page and the cards ("opens dd.mm"). For a closed drop, it is the date in the list of past drops. | "Opening soon" with no date, and no countdown. |
| `custom.chapter_numeral` | Single line text | The drop's own number, such as `08`. Shown in the Estampa header, menu, search, drop pages, product photo tag and bag lines. | The chapter's roman numeral from its place in the Chapters menu. |

On **products**:

| Key | Type | What it does | Without it |
|---|---|---|---|
| `custom.edition_size` | Integer | How many pieces of the product exist. The theme shows "N of E left" on cards, the product page, the bag and the Drop screens section, and "E made" while the drop is upcoming. | No edition count. |

{: .important }
> **"N of E left" needs real stock.** The count shows only when every variant of the product is tracked by Shopify and does not continue selling when out of stock. The count never reads more than the edition size.

{: .warning }
> **A drop does not open by itself.** When the opening date passes, the countdown ends, but the drop stays **upcoming** until you change `custom.drop_state` to `open`. Also, the theme only hides the buy buttons of an upcoming drop: it does not stop the product from being sold. If a product must not sell before the drop, keep it unavailable until then.

## Specs and versions

On **products**. Used mostly by the Pliego style.

| Key | Type | What it does | Without it |
|---|---|---|---|
| `custom.specs` | Multi-line text | The product's specifications, one per line, written `Label: value`. To draw a bar, end the line with a vertical bar (&#124;) and a whole number from 0 to 100, for example: Water resistance: 10,000 mm &#124; 80. Shown in the Spec sheet section, the Launch banner section's product window, the Fit diagram block (lines whose value is a length in cm, such as Chest: 56 cm; lines in mm are fabric figures and are not drawn) and Pliego's search results. A line starting `Material:` also shows in Estampa's product details and in the collection's index view. | Those parts are left out. |
| `custom.version` | Single line text | The product's version, such as `v3.2`. Shown by the product page's **Version** block, Pliego's bag lines and the Pliego journal's "Shipped in". | No version line. |
| `custom.previous_version` | Product | The product this one replaces. The Spec sheet section then offers a comparison with it. | No comparison. |
| `custom.changelog` | Multi-line text | One change per line, written `date · text`. Shown by the Product changelog section as a timeline. In Pliego, a line written `date · version: text` for the product's `custom.version` also gives the date after the version on the product page. | The section shows nothing. |
| `custom.hotspots` | JSON | Points on the product's main photo, in Pliego, when the Product section's **Points on the photo** is on. Format: `[{"x": 40, "y": 30, "label": "Hood", "text": "Fits over a helmet"}]`, where `x` and `y` are percentages across and down the photo and `text` is optional. | No points. |

On **collections**, for Pliego:

| Key | Type | What it does | Without it |
|---|---|---|---|
| `custom.chapter_version` | Single line text | The chapter's version, such as `3.0`. Shown in Pliego's mega menu, menu, product breadcrumb and the Collection tabs and Launch banner sections. | No version. |
| `custom.chapter_released` | Date | When the chapter's version was released. Shown in the Archivo menu sheet and the Collection tabs section. In the Launch banner section's product window, the version and date show only when both are set. | No date. |

## Articles

On **blog posts**.

| Key | Type | What it does | Without it |
|---|---|---|---|
| `custom.products` | List of products | The products in the story. Shown at the end of the article: "In this story" product cards in {{ site.base_style }}, "Shipped in" and "What we wore" in Pliego, the photos of up to three products in Estampa. | Nothing after the story. |

An article joins a chapter through its tags: the first tag that matches a chapter collection's handle. See [Chapters](../chapters/#articles).

## Color swatches

Swatches on product cards and the product page do not use a `custom` metafield. They come from Shopify's own option swatches: connect the product's color option to the **Color** category metafield and give each color its swatch color or image. See [Shopify Help: Variants](https://help.shopify.com/en/manual/products/variants). Options without swatches show as buttons or a list.

## Related

- [Chapters](../chapters/)
- [The three styles](../styles/)
