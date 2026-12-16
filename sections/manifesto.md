---
title: Statement
layout: default
parent: Sections
nav_order: 11
permalink: /sections/manifesto/
---

# Statement

**Statement** is one paragraph in large type. In Pliego and Estampa, as the visitor scrolls, the section holds on screen and the words light up one after another. Words in italics take the colors of your chapters.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | {{ site.base_style }}. It works in every style. |
| **Ships in** | The {{ site.base_style }} home page |

## What it shows

- **The text, word by word.** In Pliego and Estampa the section stays pinned for about three screens of scrolling while the words light up. Where the browser can't drive this from the scroll, or **Theme settings > Motion > Motion** is not **Full**, or the visitor asks for reduced motion, the paragraph reads whole and does not pin. In {{ site.base_style }} it always reads whole and does not pin.
- **Italic runs in chapter colors.** Each run of italic text takes the next chapter of the Chapters menu, in order, and starts again from the first when there are more runs than chapters. In the {{ site.base_style }} style the run is written in the chapter's ink over a band of the chapter's ground. In Pliego and Estampa it is written in a chapter color that keeps a readable contrast on the page.

With no chapters, italics keep the text color. With empty text, the section shows nothing.

## Settings

- **Text.** Text with bold, italic and links. Default: `One or two sentences, set large, with an italic word where you want the stress.`, with *italic* and *stress* in italics.

The section has no color scheme setting.

## What it needs

The italic colors come from the chapters in **Theme settings > Chapters > Chapters menu**: collections with `custom.chapter_ground` and `custom.chapter_ink` (type **Color**).
