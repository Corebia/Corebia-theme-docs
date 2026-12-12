---
title: FAQ
layout: default
parent: Support
nav_order: 3
permalink: /support/faq/
---

# Frequently asked questions

## Setting up

### Where do I change the logo?

In the theme editor, select the **Header** section and upload your logo in **Logo**. **Logo width** sets its size. Without a logo, the header shows your store name. See [Header](../../sections/header/).

### Where do I set the main menu?

The header shows the menu chosen in **Theme settings > Chapters > Chapters menu**, which is your main menu by default. Edit its links in **Online Store > Navigation**. See [Chapters](../../theme-settings/chapters/).

### Why doesn't my header show chapter numbers or colors?

Because none of your menu's links is a chapter yet. A chapter is a collection with the metafields `custom.chapter_ground` and `custom.chapter_ink`, linked at the top level of the Chapters menu. See [Chapters](../../getting-started/chapters/). In the Pliego style, the header never shows numbers or chapter colors.

### My home page shows only a heading. What's missing?

Chapters. The home page sections of the {{ site.base_style }} style, such as Chapter cover, list the chapters of your Chapters menu. With no chapter, they show their heading and line only. See [Chapters](../../getting-started/chapters/).

### Can I change the style after installing?

Yes, in **Theme settings > Style**. The whole store switches at once, but your pages keep their sections and your fonts and colors stay as they are. Try it on a duplicate first. See [The three styles](../../getting-started/styles/#changing-the-style-later).

### How do I change colors and fonts?

In **Theme settings > Colors** and **Theme settings > Typography**. A chapter's pages use the chapter's own colors, set with its metafields. See [Colors](../../theme-settings/colors/) and [Typography](../../theme-settings/typography/).

### Why do photos appear in two colors before showing in color?

That is the **Image reveal** setting in **Theme settings > Motion**. Choose **None** to show photos as they are. See [Motion](../../theme-settings/motion/).

### How do I turn off animations?

Set **Theme settings > Motion > Motion** to **Off**. Visitors whose device asks for reduced motion always get the store without animations. See [Motion](../../theme-settings/motion/).

### Do I need to create metafields?

Only for the features that use them: chapters, drops, editions, specs, versions and the products of a story. The store works without any. [Metafields](../../getting-started/metafields/) lists each one, with its type and what it shows.

## Products and the bag

### Why don't my product cards have a quick add button?

It depends on the style. Pliego shows it on every card when **Theme settings > Product cards > Quick add** is on. {{ site.base_style }} shows it only in three places: the products at the end of an article, a chapter's opening scene and the bag page's suggestions. Estampa never shows it; its cards list sizes instead. See [Product cards](../../theme-settings/product-cards/).

### Why doesn't the free shipping bar show?

Check these, in order:

1. **Theme settings > Bag > Free shipping from** is above 0.
2. The visitor's bag is in your store's currency. The bar hides in other currencies, because the amount is not converted.
3. In the {{ site.base_style }} style, **Show free-shipping bar** is on. Off, {{ site.base_style }} shows no bar.

See [Bag](../../theme-settings/bag/).

### How do I offer gift wrap?

Create a product for the gift wrap, with its price, and choose it in **Theme settings > Bag > Gift wrap product**. The bag then shows a **Gift wrap** checkbox. See [Bag](../../theme-settings/bag/#gift-wrap-product).

### Why doesn't "N of E left" show on my products?

The edition count, in the Estampa style, needs two things: the product's `custom.edition_size` metafield, and real stock, meaning every variant is tracked by Shopify and does not continue selling when out of stock. See [Metafields](../../getting-started/metafields/#drops-estampa).

### My drop's countdown ended, but the buy buttons don't show. Why?

A drop does not open by itself. Change the collection's `custom.drop_state` metafield from `upcoming` to `open` when the drop opens. See [Metafields](../../getting-started/metafields/#drops-estampa).

### How do I show color swatches?

Use Shopify's option swatches: connect the product's color option to the **Color** category metafield and give each color a swatch. See [Metafields](../../getting-started/metafields/#color-swatches).

### Does the theme support subscriptions?

Yes. When a product has selling plans, the product page shows its purchase options and the bag shows the chosen plan. Create the plans with a subscription app, such as Shopify Subscriptions.

### Does the theme show product reviews?

The theme has no reviews display of its own. A reviews app that offers an app block can add it to the **Product** and **Featured product** sections, the two sections that accept app blocks.

### Which languages does the theme ship?

English, Spanish, French, Italian, German, Portuguese (Brazil), Portuguese (Portugal), Dutch, Swedish and Polish, for both the storefront and the editor. Add languages and currencies in **Settings > Languages** and **Settings > Markets**; the selectors show in the footer and the mobile menu when there is more than one to choose from.

## Updates and customizations

### How do I update the theme when a new version is released?

From **Online Store > Themes**, update the theme when Shopify shows that a new version is available. The new version is added to your library as a copy. Test it, re-apply any code changes, then publish it. See [Duplicate your theme](../../customization/duplicating-your-theme/#updating-to-a-new-version).

### Do I lose my customizations when I update?

Theme settings and section settings carry over in Shopify's update. Code edits do not: you re-apply them on the new version. See [Custom code](../../customization/custom-code/).

### Can I use the theme on another store?

A theme bought on the Shopify Theme Store is licensed to one store. For another store, buy another license. See [Shopify Help: Themes](https://help.shopify.com/manual/online-store/themes).

### How do I change the theme beyond what the editor allows?

Hire a Shopify Partner. The [Shopify Partner Directory](https://www.shopify.com/partners/directory) lists developers who can extend {{ site.theme_name }}. See [Custom code](../../customization/custom-code/).

## Support

### How long does support take to reply?

Within 2 business days. Most requests are answered the next business day, and issues that block checkout or take the store offline are handled immediately. See [Support policy](../support-policy/).

### How do I report a bug?

Use the [contact form](../contact/) and include your store URL, your style, the page, what you expected and what happened, the steps to get there, and a screenshot. The more detail, the faster we can fix it.

### How do I get a refund?

Themes bought on the Shopify Theme Store are refunded by Shopify, not by Corebia. Contact [Shopify Support](https://help.shopify.com/support).
