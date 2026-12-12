---
title: Article
layout: default
parent: Sections
nav_order: 117
permalink: /sections/main-article/
---

# Article

**Article** is the main section of a blog article page: the head, the article's content, the products it features, the next story and the comments. Each style tells the article in its own way.

| | |
|---|---|
| **Where it is** | The **Article** template, as its first section. You can't add it to any other template. |
| **Made for** | Every style. **Reading progress line** applies in {{ site.base_style }} and Pliego; **Drop at the end of the note** applies in Estampa. |
| **Ships in** | The article template, the same in every style |

## The article's chapter

An article belongs to a chapter through its tags: its chapter is the one whose collection handle matches the first of its tags that matches a chapter. For example, an article tagged `Sky` belongs to the chapter whose collection handle is `sky`. The chapter gives the article its colors.

## What it shows

### {{ site.base_style }}

- **The head**, in the chapter's colors: a breadcrumb (the journal, then the chapter), the title across the full width, a meta line (date, the chapter's data line, reading time), the excerpt as a lead, and the featured image. With a chapter and an image, the head's color wipes in over the page as it opens.
- **A reading line** under the header that follows the reading, with **Reading progress line** on.
- **The content**, with a large first letter. Photos in the content are laid out from how you place them in the editor: a photo alone in its paragraph runs the full width; two photos in one paragraph sit side by side, the second lower; a photo aligned right takes the right half. Photos develop as they come into view (**Theme settings > Motion > Image reveal**).
- **Figure** and **Condition** blocks (see [Blocks](#blocks)).
- **In this story:** the products in the article's `custom.products` metafield, as product cards with quick add.
- A line back to all stories, and **the next story** (the older article; after the oldest, the newest) as a band in its chapter's colors.

### Pliego

- A breadcrumb to the journal and the article's kind (its first tag that is not a chapter's).
- A centered head: the kind, date and reading time, the title, the excerpt, the author's initials and name, and a copy-link button. Then the featured image.
- **A reading line** in the accent color, with **Reading progress line** on. The accent is the chapter's ground, else the button color.
- The content in one column, then the **Figure** and **Condition** blocks.
- **Shipped in:** the first product of `custom.products`, with its `custom.version` when set. **What we wore:** every product of `custom.products`, as cards with quick add.
- The next story.

### Estampa

- The head on the first color scheme with the drop's accent: back to the journal, the drop's number, the title, the excerpt, the meta line and the featured image.
- The content in one column, then the **Figure** and **Condition** blocks.
- The photos of up to three products of `custom.products`.
- With **Drop at the end of the note** on, the article's drop: what is left and **Shop the drop**, or **Join the list** while the drop is upcoming.
- The next note (the older article; after the oldest, the newest).

### In every style

**Comments**, 10 a page, with the comment form, when the blog accepts comments (**Content > Blog posts > Manage blogs** in your Shopify admin). A commenter's email is never shown.

## Settings

- *{{ site.base_style }} style: a photo alone in its paragraph bleeds the full width; two photos in one paragraph sit side by side, the second lower; a photo aligned right takes the right half.* (A note in the editor; it has no setting.)
- **Reading progress line.** {{ site.base_style }} and Pliego styles. Not shown with reduced motion. Default: on.
- **Drop at the end of the note.** Estampa style: the article's drop (its tag's collection) closes the page, with what is left or Join the list. Default: on.

## Blocks

Up to 8 blocks, in any mix.

### Figure

A number with a label. All Figure blocks make one row of figures after the content.

- **Value.** The figure, such as `12` or `3.2 kg`. Default: empty. A block without a value is left out.
- **Label.** A short line under it. Default: empty.

### Condition

A cell of the conditions log: what the day was like where the story happened. All Condition blocks make one log under a "Conditions" heading. The log sits after the content's first paragraph when the content starts with one, else above the content.

- **Label.** For example a day. Default: empty.
- **Place.** Default: empty.
- **Conditions.** For example `14 °C · wind 22 km/h`. Default: empty.

A block with none of the three is left out.

## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| Chapter colors | A tag on the article that matches a chapter's collection handle | The page's own colors |
| Products in the story | Article metafield `custom.products` (list of product references) | No products |
| Pliego version | Product metafield `custom.version` | The product name alone |
| Featured image | The article's image | A typographic head |
| Estampa drop | The chapter's `custom.drop_state` and `custom.drop_opens_at` | No drop at the end |
