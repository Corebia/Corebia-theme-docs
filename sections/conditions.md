---
title: Layers by weather
layout: default
parent: Sections
nav_order: 51
permalink: /sections/conditions/
---

# Layers by weather

**Layers by weather** helps visitors dress for the weather. They set a temperature, a wind speed and a rain level, and the section recommends layers from your products, with their total weight and price and one button to add them all to the bag.

| | |
|---|---|
| **Where you can add it** | Any page, once per page |
| **Made for** | Pliego. It works in every style. |
| **Ships in** | The Pliego home page |

## What it shows

- **Controls:** a temperature slider (−15 to 25 °C, starting at 9 °C), a wind slider (0 to 60 km/h, starting at 18 km/h) and a rain choice (**None**, **Light**, **Heavy**). Above them, one button per **Preset** block sets all three at once.
- **Feels like:** an estimate worked out from temperature and wind. It is a calculation, not a forecast. The section never reads live weather.
- **The layers:** the products of every **Rule** block that matches the controls, each product once, with each rule's **Role** before its layers. The number of layers, their total weight in grams and their total price update as the controls move.
- **Add all to bag.** Adds every shown layer. A layer with several variants has a size choice (in Pliego, a product with two or more options shows one row per color with its sizes); if a size is missing, the button names the layers that need one and adds nothing.

The weight is each product's first available variant's weight, so fill in variant weights in your Shopify admin for the total to be right.

With no blocks, the controls show over an empty list (`No layers for these conditions.`). While no **Rule** block has a product, a matching rule shows a sample layer with its **Role**, and there is no total and no **Add all to bag**.

New sections start with two **Preset** blocks (the default one and `Cold`: −5 °C, wind 30 km/h, no rain) and two **Rule** blocks (`A first layer` for any conditions, and `A layer below 5 °C` up to 5 °C), with no products. Add your products to the rules.

The section is the page's `#conditions` anchor: a link to `#conditions` scrolls to it. This is why a page can hold only one.

## Settings

- **Heading.** Default: `What to wear today`.
- **Line.** Default: `Pick the conditions; the layers for them show below.`

## Blocks

Up to 50 blocks in all.

### Preset

A named weather that sets the controls.

- **Name.** The button's text, for example `Rainy morning`. Default: `Mild`.
- **Temperature.** −15 to 25 °C, in steps of 1. Default: 9 °C.
- **Wind (km/h).** 0 to 60, in steps of 1. Default: 18.
- **Rain.** **None**, **Light** or **Heavy**. Default: **Light**.

### Rule

The products to recommend for a range of conditions. A rule matches when the temperature and wind fall within its ranges and the rain matches.

- **Temperature from.** −15 to 25 °C. Default: −15 °C.
- **Temperature up to.** −15 to 25 °C. Default: 25 °C.
- **Wind from (km/h).** 0 to 60. Default: 0.
- **Wind up to (km/h).** 0 to 60. Default: 60.
- **Rain.** **Any**, **None**, **Light** or **Heavy**. Default: **Any**.
- **Role.** Shown before each layer of this rule, such as `Inner layer` or `Shell`. New rules start without one.
- **Product.** One product.
- **Products.** Up to 50 more products.
