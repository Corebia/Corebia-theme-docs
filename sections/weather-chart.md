---
title: Weather chart
layout: default
parent: Sections
nav_order: 40
permalink: /sections/weather-chart/
---

# Weather chart

**Weather chart** shows a row of places written like a weather report: a temperature, the place's name, its coordinates and wind, and a photo. Use it to show where your pieces are shot or made.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | {{ site.base_style }}. It works in every style. |
| **Ships in** | The {{ site.base_style }} About page |

## What it shows

One cell per **Place** block, each on its own color scheme:

- A line drawn in the block's **Line shape**. In Pliego and Estampa the lines draw in one after another when a quarter of the chart is on screen. In {{ site.base_style }}, with reduced motion, with **Theme settings > Motion > Motion** set to **Off**, or without JavaScript, they show already drawn.
- The **Label**, preceded by the numeral of the chapter in the same place of your Chapters menu (the first place takes the first chapter's numeral, and so on) when there is one.
- The temperature, the place name, the coordinates and the wind. These are your own text. The section never reads live weather.
- The photo, which reveals along the same shape as the line, following **Theme settings > Motion > Image reveal**. A place with no photo shows a placeholder image.

A place with a **Link** is a link, when it also has a place name or a temperature.

A block with no place name, no temperature and no photo is left out. With none left, the section shows nothing.

## Settings

- **Heading.** Read by screen readers, not shown. Default: `Temperature and wind by place`.
- **Color scheme.** Default: **Scheme 1**.

## Blocks

### Place

Up to 6 per section. New sections start with two places, `A place` and `Another place`.

- **Place name.** Default: `A place`.
- **Temperature (your text).** For example `14°`. Default: `00°C`.
- **Coordinates.** Default: `00° N, 00° E`.
- **Wind (your text).** Default: `Wind 00 km/h`.
- **Label.** Default: `A label`.
- **Line shape.** **Horizon**, **Dune**, **Wave** or **Stitch**. Default: **Horizon**.
- **Color scheme.** The cell's colors. Default: **Scheme 1**.
- **Image.**
- **Link.**
