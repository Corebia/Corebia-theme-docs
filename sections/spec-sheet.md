---
title: Spec sheet
layout: default
parent: Sections
nav_order: 60
permalink: /sections/spec-sheet/
---

# Spec sheet

**Spec sheet** shows a product's specifications as a table of labels and values, read from a product metafield. When the product has a previous version, a switch compares the two side by side.

| | |
|---|---|
| **Where you can add it** | Product pages only |
| **Made for** | Pliego. It works in every style. |
| **Ships in** | The Pliego product page |

## What it shows

- The **Heading**, then a table with one row per line of the product's `custom.specs` metafield.
- **The comparison**, when the product's `custom.previous_version` metafield points to another product. A **Compare with** switch, followed by the previous version's name, adds a column with that product's value for the same label and marks what changed. A **Weight** row compares the selected variant's weight with the previous product's variant that has the same options (else its first variant), each in the unit its variant's weight was entered in.

Without `custom.specs`, the section shows nothing on your store. In the theme editor it shows its heading and a line that names the metafield, so you can see where it is. Without `custom.previous_version`, there is no switch and no comparison.

## Settings

The settings open with a note: "Rows come from the product metafield custom.specs, one “Label: value” per line. A product without it shows nothing here."

- **Heading.** Default: `Spec sheet`.
- **Compared spec sheet.** Whether the comparison starts switched on. Help text in the editor: "Only for a product with the metafield custom.previous_version." Default: on.
- **Color scheme.** Default: **Scheme 1**.

## What it needs

| Metafield | Owner | Type | Used for |
|---|---|---|---|
| `custom.specs` | Product | Multi-line text | The rows |
| `custom.previous_version` | Product | Product (a product reference) | The product to compare with |
| `custom.version` | Product | Single line text | The column heading for each version, for example `3.1`. Without it, the product title |

Write `custom.specs` with one spec per line, as `Label: value`, for example:

```
Weight: 420 g
Waterproofing: 20,000 mm
Fabric: 3-layer nylon
```

A line may end with `|` and a number from 0 to 100 (for example `Breathability: high | 80`). Other sections, such as [Launch banner](../launch/), draw that number as a bar; the spec sheet ignores it.

Rows are compared by label, so write the labels the same way on both products. Variant weights come from each variant's **Weight** field in your Shopify admin.
