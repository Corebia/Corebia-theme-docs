---
title: Motion
layout: default
parent: Theme settings
nav_order: 5
permalink: /theme-settings/motion/
---

# Motion

These settings decide how much the store moves: page transitions, how photos appear, and the home page carousel.

To open them, go to **Theme settings > Motion**.

{: .note }
> A visitor whose device asks for reduced motion always gets the store with motion off, whatever you choose here.

## Settings

### Motion

Options: **Full**, **Soft**, **Off**. Default: **Full**.

- **Full.** Every animation runs at its full length.
- **Soft.** Animations are shorter. A chapter's opening scene, which plays as the visitor scrolls, shows its final frame instead, and the screens of the Drop screens section follow one another instead of stacking.
- **Off.** No animations, no page transitions, and photos show as they are, without the reveal below.

The {{ site.base_style }} style moves only in a few places: hover and press, panels and the bag drawer, the **Add** button filling, the product flying to the bag, the page fade, the card photo growing into the product photo, the article's reading line, and each chapter's ground arriving on its seam in the home page's chapters and the product's Chapter strip. Everything else shows in its final state, and photos show as they are unless you choose an **Image reveal** below.

### Card to product transition

A checkbox. Default: on. The editor hides it while **Theme settings > Style** is Estampa.

When a visitor clicks a product card, the card's photo grows into the product page's main photo. It works in the {{ site.base_style }} and Pliego styles, with **Motion** not set to **Off**, in browsers that support page transitions (Chrome 126 and later, Safari 18.2 and later). Off, following a card shows no transition at all. Estampa does not use it.

### Image reveal

Options: **Two inks to color**, **Black and white to color**, **Blur to sharp**, **None**. Default: **None**.

How a photo appears when it scrolls into view. It first shows as a print, then the color photo arrives across a seam:

- **Two inks to color.** The print is in two colors: the chapter's ground and ink, or the first color scheme's background and text when there is no chapter.
- **Black and white to color.** The print is in grayscale.
- **Blur to sharp.** The print is blurred.
- **None.** Photos show as they are.

The first large photo of a page always shows at once, so the page loads fast. Small photos, such as those in the bag, the menu and search results, also show as they are.

### Automatic carousel on mobile

A checkbox. Default: on. Help text in the editor: "In the “Chapter cover” section, the chapters advance by themselves below 900 px. Off, or with reduced motion, the visitor moves through them." The editor shows it only while **Theme settings > Style** is {{ site.base_style }}.

This applies to the [Chapter cover](../../sections/cover/) section in the {{ site.base_style }} style. On screens narrower than 900 px, the section shows its chapters one at a time, each for 3.6 seconds, with a pause button. Off, the visitor moves through them with the progress bars.

### Seam direction

Options: **Horizontal**, **Vertical**, **Diagonal**, **Straight, leaning**. Default: **Straight, leaning**. Help text in the editor: "“Straight, leaning” draws the seam with its line as the photo develops; “Horizontal”, “Vertical” and “Diagonal” are plain wipes."

Shown only when **Image reveal** is not **None**. The direction in which the color photo crosses the print. In the {{ site.base_style }} style, product cards of products that belong to a chapter use that chapter's own seam shape; the setting applies to everything else.

## Motion in each style's preset

| Preset | Motion | Image reveal | Seam direction |
|---|---|---|---|
| {{ site.base_style }} | Full | None | Straight, leaning |
| Pliego | Full | Black and white to color | Vertical |
| Estampa | Full | Two inks to color | Horizontal |

## Related

- [Colors](../colors/)
- [Chapters](../../getting-started/chapters/)
