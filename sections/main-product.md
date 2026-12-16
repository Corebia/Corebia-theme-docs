---
title: Product
layout: default
parent: Sections
nav_order: 116
permalink: /sections/main-product/
---

# Product

**Product** is the main section of every product page: the gallery on one side and, on the other, the information and buy column built from blocks. It is where customers choose a variant and add the piece to the bag.

| | |
|---|---|
| **Where it is** | The **Product** template, as its first section. You can't add it to any other template. |
| **Made for** | Every style. Several settings and two blocks are meant for one style (see below). |
| **Ships in** | The product template of every style |

## What it shows

### The gallery

Every media of the product: photos, videos, YouTube and Vimeo videos, and 3D models. Each photo is shown whole, in its own proportions. The selected variant's image comes first, and changes when the customer picks another variant. See [Variant images](../../features/variant-images/) and [Rich product media](../../features/rich-product-media/).

- From 900 px, the information column stays in view beside the gallery as the page scrolls. Under 900 px, the gallery is a row the customer swipes, with a counter ("1 / 5").
- **{{ site.base_style }}:** a progress track sits under the counter.
- **Pliego:** a breadcrumb ("*Chapter* *version* / *Product*", or "Home / *Product*") above the page. With **Points on the photo** on, the first photo shows the points of the product's `custom.hotspots` metafield and a **Show details** button, which reads **Hide details** while they show.
- **Estampa:** each photo shows the product's `custom.edition_size` as a large number, and the first photo carries a tag such as "Drop 07 · 50 made". With **Cursor effect on the photo** on, the first photo bends and splits its colors near a mouse pointer.
- With **Zoom button on photos** on, each photo has a zoom button: the photo doubles in place, follows the pointer and can be dragged with a finger.

### The information column

In {{ site.base_style }} and Estampa, a product in a chapter opens the column with a link to its chapter: the numeral, the name and, in {{ site.base_style }}, the data line. Then the blocks, in the order you set. A block with nothing to show takes no room.

**{{ site.base_style }} only:** after the blocks, a **Shipping and returns** disclosure links to your shipping and refund policies, when you have written them in **Settings > Policies**. Turn it off with **Show shipping and returns**.

### Colors

- **{{ site.base_style }}:** a product in a chapter paints the page in the chapter's ground and ink. A product in no chapter uses the **Color scheme** setting.
- **Pliego and Estampa:** the section always uses the **Color scheme** setting. In Estampa, the chapter's ground becomes the page's accent color.

### Fixed buy bar

With **Fixed buy bar** on, once the **Add to bag** button scrolls off the top of the screen, a bar slides in at the foot with the chosen variant's photo (the product's when the variant has none), the name, the price and an **Add to bag** button for the same choice. In {{ site.base_style }}, the bar shows the chosen values ("Size M · Ochre"); in Pliego and Estampa it shows the chosen size. In Estampa it also shows while the button is still below the screen. A Estampa piece whose drop hasn't opened has no bar.

### After adding to the bag

- **{{ site.base_style }}:** with **Bag flight** on, a print of the photo flies to the bag in the header. The button reads "In your bag" for a moment.
- **Estampa:** with **Screen on add** on, an "In your bag." screen shows the chosen size and, for a numbered edition, how many are left, with **Keep looking** and **View bag**. The bag drawer stays closed.
- Otherwise the [bag drawer](../cart-drawer/) opens on the new line.

## Settings

- **Color scheme.** When the product is in no chapter. Default: **Scheme 1**. Only {{ site.base_style }} paints a chapter's colors; in Pliego and Estampa this scheme applies to every product.
- **Bag flight.** On add, a print of the photo flies to the bag. {{ site.base_style }} style only. Help text in the editor: "On add, a print of the photo flies to the bag. Needs a Variant picker block." Default: on.
- **Show shipping and returns.** {{ site.base_style }} style only. Default: on.
- **Screen on add.** Estampa style only. Default: on.
- **Fixed buy bar.** Default: on.
- **Cursor effect on the photo.** Estampa style only, with a mouse or pen. It is not shown with reduced motion. Default: on.
- **Zoom button on photos.** Default: on. The default product template, which the {{ site.base_style }} style uses, ships with it off.
- **Points on the photo.** Pliego style only. Default: on.

## Blocks

Each block below can be added once, except **Accordion**, **Text**, **Custom Liquid** and app blocks.

### Title

The product title. No settings.

### Version

Made for Pliego. The product's `custom.version` metafield and, when the product's `custom.changelog` has a line for that version (`date · version: text`), "· Released *date*" ("v3.2 · Released 14 Oct 2026"). Nothing without `custom.version`. No settings. The block is styled in Pliego only.

### Fit diagram

Made for Pliego. A drawn garment with up to three lettered measurements (A, B, C) and a list of them. The measurements are the first three lines of the product's `custom.specs` metafield whose value is a length in cm, such as `Chest: 56 cm`. Lines in mm are fabric figures and are not drawn. Nothing when no line qualifies. No settings. The block is styled in Pliego only.

### Price

The price, with the compare-at price struck through when there is one, "From" when the price varies, and the unit price when the variant has one. Under it, "Taxes included." on a store that shows prices with taxes, and the Shop Pay Installments banner when your store offers it. For a product sold with selling plans, the price follows the chosen plan.

In Estampa, a numbered edition shows how many are left and its grid of cells. While the product's drop is `upcoming`, it shows "N days until *date* · E made" instead.

No settings.

### Variant picker

One row per option. Swatch options show swatches with the chosen name; a size option shows size buttons, with sold-out sizes crossed out but still selectable; other options show buttons, or a dropdown when they have more than 8 values. An option with one value is chosen already and its row is hidden. In {{ site.base_style }} and Pliego, the first option with exactly two values that is neither the size option nor a swatch option (such as Regular / Relaxed) shows as a two-button switch. In Estampa, only such an option named "Fit" does. The page opens with the first available variant chosen in every option.

- **Estampa:** each size button shows how many are left ("3 left", "gone") when stock is tracked.
- **Size guide.** A page linked as "Size guide" under the size option. A gift card never shows it: its amounts are not sizes. Default: none.

The size option is the option whose name holds the word "Size" (or "Talla", "Taille", "Größe", "Taglia", "Maat", "Rozmiar", "Tamanho", "Storlek"), such as "Size" or "Shoe size"; else the only option without swatches; else the last option.

### Quantity

A quantity field. It goes no higher than the stock of a variant whose inventory Shopify tracks with **Continue selling when out of stock** off. Under it, any quantity rule ("Minimum of 2 · Increments of 2"), how many of the variant are already in the bag, and a **Volume pricing** table when the variant has price breaks (B2B). No settings.

### Buy buttons

The **Add to bag** button ("Sold out" or "Unavailable" when it can't be bought) and, when they apply:

- **Purchase options:** for a product sold with selling plans, a one-time purchase (unless the product requires a plan) and each plan, under its group's name.
- **Send as a gift:** for a gift card, the recipient's email, name, message and send date.
- **Accelerated checkout buttons,** such as Shop Pay or Apple Pay, when **Show accelerated checkout buttons** is on.
- **{{ site.base_style }}:** "Free delivery from *amount*" when **Theme settings > Bag > Free shipping from** is set and the product is shipped. A gift card, or any product that needs no shipping, doesn't show it.
- **Estampa, upcoming drop:** in place of the buttons, a countdown to `custom.drop_opens_at` (or "Opening soon"), "Opens *date*" and a **Join the list** email form.

Settings:

- **Show accelerated checkout buttons.** Default: on.

### Pickup

Whether the chosen variant can be picked up at your nearest pickup location, and its ready time, with **Other stores** to see every location. Nothing when no location offers pickup. See [Pickup availability](../../features/pickup-availability/). No settings.

### Vendor

The product's vendor, as a small line. No settings. In Estampa, the **Description** block's spec list stops showing the vendor as "Brand" once this block is in the section.

### Description

The product description, in a **Details** disclosure: closed in {{ site.base_style }}, open in Pliego. In Estampa, the disclosure starts with a spec list: the `Material:` line of `custom.specs`, each option and its values, **Edition** (`custom.edition_size`), **Type** and **Brand**. Its text is styled like a journal article's. No settings.

### Accordion

A disclosure with your own content, such as care or shipping. It shows only when it has a heading and either content or a page with content.

- **Heading.** Default: "Accordion heading".
- **Content.** Rich text, styled like a journal article's. Default: a line saying what to add ("Add details shoppers look for, such as materials, care or delivery. You can also pick a page to show its content here.").
- **Page.** A page whose content shows after the text. Default: none.

### Text

- **Text.** One line of plain text. Default: "Add a short line, such as where the piece is made."

### Custom Liquid

- **Liquid.** Your own Liquid or HTML code. Default: empty.

### Apps

Blocks from your installed apps, such as product reviews.

## What each style ships

| Style | Blocks |
|---|---|
| {{ site.base_style }} and default | Title, Price, Variant picker, Quantity, Buy buttons, Pickup, Description, Accordion "Materials and care", Accordion "Delivery" |
| Pliego | Title, Version, Price, Variant picker, Fit diagram, Quantity, Buy buttons, Pickup, Description, Accordion "Materials and care", Accordion "Shipping and returns" |
| Estampa | Title, Price, Variant picker, Quantity, Buy buttons, Pickup, Description, Accordion "Materials and care", Accordion "Shipping and returns" |

Every style ships two accordions with text that says what to write in them; edit or remove them in the editor. See the [product template](../../templates/product/) for the sections under this one.

## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| Chapter link and colors | The product in a chapter: the product metafield `custom.chapter` (collection reference), or a collection with `custom.chapter_ground` and `custom.chapter_ink` | No chapter link; the color scheme applies |
| Version (Pliego) | Product metafield `custom.version` (single line text); a `custom.changelog` line for that version gives the date | No version line; no line for the version, no date |
| Fit diagram, Estampa material | Product metafield `custom.specs` (multi-line text, one `Label: value` per line) | No diagram, no material line |
| Points on the photo (Pliego) | Product metafield `custom.hotspots` (JSON), see below | No points |
| Estampa editions | Product metafield `custom.edition_size` (integer), inventory tracked, **Continue selling when out of stock** off | No edition count |
| Estampa drop state | The chapter's `custom.drop_state` (`upcoming`, `open` or `closed`) and `custom.drop_opens_at` (date and time) | The piece is on sale as usual |
| Estampa drop number | The chapter's `custom.chapter_numeral` | The roman numeral |
| Pickup | A location with local pickup on, in **Settings > Shipping and delivery** | No pickup line |
| Installments banner | Shop Pay Installments, in **Settings > Payments** | No banner |

### Points on the photo

`custom.hotspots` is a JSON list. Each point has `x` and `y` (0 to 100, the percent across and down the photo), a `label` and an optional `text`:

{% raw %}
```json
[
  { "x": 30, "y": 42, "label": "Taped seams", "text": "Fully sealed" },
  { "x": 70, "y": 20, "label": "Hood" }
]
```
{% endraw %}

Points with no label or a position outside 0 to 100 are skipped.
