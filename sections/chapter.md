---
title: Chapter
layout: default
parent: Sections
nav_order: 12
permalink: /sections/chapter/
---

# Chapter

**Chapter** gives one chapter a full scene on the page: its photo, its name and its line, animated by scroll, followed by pieces the visitor can add to the bag without leaving the page. Add one Chapter section per chapter you want to show.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | Every style. The layout differs by style (see below). |
| **Ships in** | The {{ site.base_style }} home page, four times |

## What it shows

### The scene

Every Chapter section opens with a scene: the chapter's photo with its name and line, on the chapter's colors. The **Scene** setting picks how it moves:

- **Still.** The photo with the chapter name and line over it.
- **Window.** The chapter name is cut out of the chapter's ground like a window onto the photo. Scrolling opens the window until the photo fills the frame, then the name and line appear.
- **Sand.** The letters of the chapter name settle from scattered into the word over the photo, then the line appears.
- **Current.** The chapter name and line beside a row of the photo and up to 12 of the chapter's products as product cards. With more than 12 products, the row ends with a **See the whole chapter** button. A chapter with no products shows **Still** instead.
- **Zoom.** The photo closes in on its focal point while a magnification readout counts up. With a **Detail photo**, the zoom ends on it.
- **Chapter's scene.** Uses the scene saved in the collection's `custom.chapter_scene` metafield (`still`, `window`, `sand`, `current` or `zoom`). Without it, **Still**.

Where the browser can't drive the scene from the scroll, where **Theme settings > Motion > Motion** is **Soft** or **Off**, or where the visitor asks for reduced motion, every scene shows its final frame: the photo with the name and line.

The photo is the collection's image. **Zoom** closes in on the image's focal point, which you can set on the image in your Shopify admin; without one it closes in on the center.

### {{ site.base_style }} style

The scene is the whole section. Above the chapter name, a line shows the chapter's line and its local time. Under the name sits the **Story**. Late in the scene, the first of the **Pieces** fades in with an **Add** button that opens its sizes, and a link to all the chapter's pieces.

- **Seam** sets the shape along which the chapter's ground wipes in as the scene comes up the screen.
- **Composition** lays out the photo and text from 900 px wide. On smaller screens the scene is one column.

A **Still** scene in this style doesn't hold on screen: it shows its final frame as it scrolls in.

**Panel photo**, **Heading** and **Point** blocks are not shown in this style.

### Pliego and Estampa styles

After the scene comes the chapter body, on the chapter's colors:

- The **Story**, one line.
- A panel with the **Panel photo**, the **Heading**, the **Pieces** and a link to the chapter.
- **One size choice for all the pieces.** When the pieces have a size option with two or more values, one row of sizes sits above them. Each piece's **Add** adds that piece in the chosen size and opens the bag. This works without JavaScript.
- **Versions.** When the first piece has an option with exactly two values that is not its size or color (for example a fabric weight), those two values appear as a switch above the pieces. Pieces with the same option follow the switch, with their own prices.
- **Points.** Each **Point** block puts a numbered button on the panel photo. A button opens a card with the product's photo, name, price and **Add**. Points need a **Panel photo**.

**Seam** and **Composition** have no effect in these styles.

Any part you leave empty is left out. With nothing to show, the body is left out and only the scene remains.

## Settings

- **Collection.** The chapter. Without one, the section shows a still placeholder image with the heading `Chapter` and the **Story** line, and no scrolling scene.
- **Color scheme.** Used when the collection is not a chapter (it has no `custom.chapter_ground` and `custom.chapter_ink`). Default: **Scheme 1**.
- **Scene.** **Chapter's scene**, **Still**, **Window**, **Sand**, **Current** or **Zoom**. Default: **Chapter's scene**.
- **Seam.** **Horizontal**, **Vertical**, **Diagonal**, **Horizon**, **Dune**, **Wave** or **Stitch**. Default: **Horizontal**. {{ site.base_style }} style only.
- **Composition.** **Photo right, text left**, **Photo left, text right** or **Photo centered, name over it**. Default: **Photo left, text right**. {{ site.base_style }} style only. With **Photo centered, name over it** and no **Heading**, the chapter name is used.
- **Detail photo.** The photo the **Zoom** scene ends on. Used by **Zoom** only.
- **Story.** One line about the chapter. Default: `A line or two on what this chapter holds.`
- **Panel photo.** Pliego and Estampa only.
- **Heading.** The panel's heading. Pliego and Estampa only.
- **Pieces.** Up to 4 products. Empty: the collection's first 3 products.

## Blocks

### Point

Up to 6 per section. Pliego and Estampa only, and only when **Panel photo** is set.

- **Product.** The product the point opens. A point without a product is not shown.
- **Horizontal position.** 0 to 100 %, in steps of 1. Default: 50 %.
- **Vertical position.** 0 to 100 %, in steps of 1. Default: 50 %.

## What it needs

A chapter is a collection with these collection metafields:

| Metafield | Type | Used for | Without it |
|---|---|---|---|
| `custom.chapter_ground` | Color | The chapter's background color | The collection is not a chapter: the section uses its **Color scheme** |
| `custom.chapter_ink` | Color | The chapter's text color. The theme keeps it readable on the ground | As above |
| `custom.chapter_name` | Single line text | The name in the scene | The collection title |
| `custom.chapter_line` | Single line text | The line under the name | No line |
| `custom.chapter_scene` | Single line text: `still`, `window`, `sand`, `current` or `zoom` | The scene when **Scene** is **Chapter's scene** | **Still** |
| `custom.chapter_timezone` | Single line text, an IANA time zone such as `Europe/Madrid` | The local time ({{ site.base_style }} style) | No time |

The chapter's roman numeral before its name ({{ site.base_style }} style) is its place in the Chapters menu. A chapter that is not linked in that menu has no numeral.

## Tips

- Each Chapter section adds a tall scrolling scene. Three or four on a page is plenty.
- The pieces are sold from the section itself, so choose pieces that are in stock.
