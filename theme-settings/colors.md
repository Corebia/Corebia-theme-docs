---
title: Colors
layout: default
parent: Theme settings
nav_order: 1
permalink: /theme-settings/colors/
---

# Colors

{{ site.theme_name }} uses Shopify's **color schemes**. A scheme is a set of four colors. Sections that have a **Color scheme** setting choose one of them, so you change a color once here and every section that uses that scheme follows.

To open them, go to **Theme settings > Colors**.

## The colors in a scheme

| Setting | What it colors |
|---|---|
| **Background** | The fill of the page or section. |
| **Text** | Text, links and icons. Secondary buttons use it for their label and border. |
| **Button** | The fill and border of solid buttons. |
| **Button label** | The text on solid buttons. |

The theme works out two more colors from each scheme, so you don't set them:

- **Muted text**, for secondary lines such as dates and counts: the text color mixed into the background, pulled back toward the text color until it reads at a contrast of at least 4.5:1.
- **Rules**, the thin lines between rows: a light mix of the text color into the background.

## The first scheme

The first scheme in the list colors the whole page: the body of every page, and the header when **Chapter ink in the header** is off in the [Header](../../sections/header/) section. If you reorder schemes, the one you move to the top takes over.

## Schemes in each style

Each style's preset ships six schemes:

| Scheme | {{ site.base_style }} | Pliego | Estampa |
|---|---|---|---|
| 1 | `#F2F0EB` background, `#141312` text | `#FFFFFF` background, `#111111` text | `#0C0C0B` background, `#F1F0EA` text |
| 2 | `#141312` background, `#F2F0EB` text | `#111111` background, `#FFFFFF` text | `#FF5B1F` background, `#0C0C0B` text |
| 3 | `#1E4FA8` background, `#F6C21C` text | `#F4F4F4` background, `#111111` text | `#C6F21A` background, `#0C0C0B` text |
| 4 | `#F2D3BC` background, `#A3123F` text | `#FFFFFF` background, `#555555` text | `#FF5FA8` background, `#0C0C0B` text |
| 5 | `#86C6D3` background, `#0E1A1E` text | `#FFFFFF` background, `#111111` text | `#3CE6DC` background, `#0C0C0B` text |
| 6 | `#BBC3B5` background, `#4A2C17` text | `#555555` background, `#FFFFFF` text | `#F1F0EA` background, `#0C0C0B` text |

In every scheme the button is the text color and the button label is the background color, except Pliego's scheme 4, where the button is `#111111` and its label `#FFFFFF`.

You can add, rename and delete schemes in the editor.

## Chapter colors come first

A page that belongs to a [chapter](../../getting-started/chapters/) takes its colors from the chapter:

- In {{ site.base_style }}, a chapter's collection page and the pages of its products are painted in the chapter's ground and ink.
- In Estampa, those pages keep the first scheme and use the chapter's ground as their accent color.
- In Pliego, those pages keep their scheme.

When a chapter's ink does not reach a contrast of 4.5:1 on its ground, the theme uses the first scheme's text or background color instead, whichever reads better, and black or white if neither does.

## Colors in photos

With **Image reveal** set to **Two inks to color** in [Motion](../motion/), a photo first appears printed in two colors. In a chapter, those are the chapter's ground and ink. Elsewhere they are the first scheme's background and text.

## Related

- [Style](../style/)
- [Chapters](../../getting-started/chapters/)
