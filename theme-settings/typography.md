---
title: Typography
layout: default
parent: Theme settings
nav_order: 4
permalink: /theme-settings/typography/
---

# Typography

The theme uses three fonts, each with its own role, and one size scale for headings.

To open these settings, go to **Theme settings > Typography**.

## Settings

| Setting | What it sets | Default |
|---|---|---|
| **Display font** | Headings and large display text. | Syne Bold |
| **Body font** | Running text, labels and buttons. | Syne |
| **Voice font** | Short lines in the theme's "voice" and prices. When the font has an italic, prices are set in italic. | Instrument Serif |
| **Type scale** | The size of headings. Options: **Expressive**, **Editorial**, **Calm**. | **Expressive** |

All three are Shopify font pickers. The theme loads only the weights and italics the font family has: when a family has no bold or no italic, the text stays in the weight or style you picked.

### Type scale

- **Expressive.** The largest headings.
- **Editorial.** Medium headings.
- **Calm.** The smallest headings.

Heading sizes grow with the width of the screen between a minimum and a maximum, on every option.

## Fonts in each style

Each style's preset sets its own fonts:

| Preset | Display font | Body font | Voice font | Type scale |
|---|---|---|---|---|
| {{ site.base_style }} | Syne Bold | Syne | Instrument Serif | Expressive |
| Pliego | Geist Medium | Geist | Geist Mono | Editorial |
| Estampa | Unbounded Black | Schibsted Grotesk | Schibsted Grotesk | Expressive |

Two differences come from the style itself, not from the fonts:

- In Pliego, prices use the **Body font**, not the **Voice font**, and labels and buttons use a medium weight.
- In Pliego, **Editorial** uses its own, smaller heading sizes.

Changing [Style](../style/) does not change your fonts.

## Related

- [Colors](../colors/)
- [Style](../style/)
