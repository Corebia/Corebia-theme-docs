---
title: Page
layout: default
parent: Sections
nav_order: 119
permalink: /sections/main-page/
---

# Page

**Page** is the main section of a page made in **Online Store > Pages**: its title and its content. It opens the default page template and the **about** page template.

| | |
|---|---|
| **Where it is** | The **Page** and **page.about** templates, as their first section. You can't add it to any other template. |
| **Made for** | Every style |
| **Ships in** | The page template and the about page template of every style |

## What it shows

The page title, or the **Heading** setting, then the page content. A page with no content shows the title only. You can add sections under it.

With **Layout** set to **Title beside the text**, the title is large on the left and the content sits on the right in plain body text, over a soft glow in the button color. Per style:

- **{{ site.base_style }}:** the title's lines rise into place one after another, and the content reads as one line beside them.
- **Pliego:** the title's words come up one after another, and the glow is a slowly moving mesh with a pause button. Without JavaScript, the glow is still.
- **Estampa:** a title of two words or more shows its last word in outline, in both layouts.

Motion is left out with reduced motion or with **Theme settings > Motion > Motion** set to **Off**.

## Settings

- **Heading.** Shown instead of the page title, one line per row. Blank: the page title. Default: empty.
- **Layout.** **Title above the text** or **Title beside the text**. Default: **Title above the text**.

## What each style ships

| Template | Style | Settings |
|---|---|---|
| Page | Every style | Defaults |
| page.about | Default | Defaults |
| page.about | {{ site.base_style }} | **Title beside the text**, heading "A few words" / "about the shop." |
| page.about | Pliego, Estampa | **Title beside the text** |

## What it needs

Nothing beyond the page itself.
