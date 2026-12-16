---
title: The three styles
layout: default
parent: Getting started
nav_order: 3
permalink: /getting-started/styles/
---

# The three styles

{{ site.theme_name }} comes in three styles: **{{ site.base_style }}**, **Pliego** and **Estampa**. They share the same sections, settings and [chapters](../chapters/), but each has its own header, footer, product cards, bag and home page, and many sections look and behave differently in each.

You choose the style in **Theme settings > Style**. See [Style](../../theme-settings/style/).

## The styles at a glance

| | {{ site.base_style }} | Pliego | Estampa |
|---|---|---|---|
| Chapters are | Chapters, each with its own colors | Systems, with versions and release dates | Drops, limited releases that open on a date |
| Chapter pages | Painted in the chapter's ground and ink | Keep their color scheme | Keep the first color scheme, with the chapter's ground as accent |
| Header | Numbered chapter links; takes the colors of the chapter on screen, with its data line and local time; full-screen menu of chapter bands | Plain links with a mega menu per chapter; a command bar for search (Ctrl K or ⌘K) | Links with each drop's number; a drop clock counting down to the drop you choose; clear over the top of the home page |
| Product cards | Photo develops on the chapter's seam when **Image reveal** isn't **None**; quick add only in a few places | Weight line; an **Add** button on the photo | Stock per size, "N of E left", sold-out cards struck through |
| Bag | Free shipping bar in the colors of each line's chapter; gift wrap in the panel | Free shipping bar; total weight of the bag | One summary with the total on the checkout button |
| Preset fonts | Syne and Instrument Serif | Geist and Geist Mono | Unbounded and Schibsted Grotesk |

## What each style ships on its pages

When you add the theme from a style's listing on the Shopify Theme Store, your pages arrive with that style's sections:

| Page | {{ site.base_style }} | Pliego | Estampa |
|---|---|---|---|
| Home page | Chapter cover, Statement, four Chapter sections, Product index, Next drop signup | Launch banner, Figures, Collection tabs, Fabric details, Layers by weather, Release grid, Changelog | Drop screens |
| Product page | Product, Chapter strip, Complete the look, Related products, Next chapter | Product, Spec sheet, Product changelog, Complete the look, Related products | Product, More of the drop, Complete the look, Related products |
| Collection page | Collection, Next chapter | Collection | Collection |
| About page | Page, Weather chart, Photos with figures, Making steps, Visit and newsletter | Page, Wide image, Figures, Address and hours, Making steps, Places, Visit and newsletter | Page, Photo strip, Closed edition, Making steps, Figures, Visit and newsletter |
| Blog | Blog | Blog | Blog |
| Bag page | Bag | Bag, Empty bag products | Bag |

Every style's pages carry the same header group (announcement bar, header, bag drawer and search panel) and footer. Each template is described under [Templates](../../templates/).

A section made for one style can be added in the others, but it looks and works as designed only in its own style. Each section's page under [Sections](../../sections/) says which style it is meant for.

## Changing the style later

Changing **Theme settings > Style** switches the look and behavior of the whole store at once. It does not change:

- **Your sections.** The pages keep the sections they have. After switching, you may want to replace the home page's sections with the ones the new style ships, listed above.
- **Your fonts and colors.** They stay as they are. Set them to suit the new style in [Typography](../../theme-settings/typography/) and [Colors](../../theme-settings/colors/).

Work on a duplicate of your theme and preview it before you publish. See [Duplicate your theme](../../customization/duplicating-your-theme/).

## Settings that apply to one style

Some theme settings have an effect in one style only:

| Setting | Style |
|---|---|
| **Theme settings > Product cards > Struck-through sold-out pieces** | Estampa |
| **Theme settings > Bag > Show free-shipping bar** | {{ site.base_style }} |
| **Theme settings > Bag > Kit weight bar** | Pliego |
| **Theme settings > Motion > Automatic carousel on mobile** | {{ site.base_style }} (the Chapter cover section's carousel) |
| **Theme settings > Motion > Card to product transition** | {{ site.base_style }} and Pliego |
| **Theme settings > Product cards > Quick add** | Pliego everywhere; {{ site.base_style }} in three places; never in Estampa |

Sections have settings like these too; their pages say so.

## Related

- [Chapters](../chapters/)
- [Metafields](../metafields/)
