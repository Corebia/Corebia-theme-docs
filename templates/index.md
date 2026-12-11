---
title: Templates
layout: default
nav_order: 5
has_children: true
permalink: /templates/
---

# Templates

A **template** decides which sections a kind of page is built from. {{ site.theme_name }} has a template for each kind of page Shopify serves, plus an **about** page template and a **contact** page template. Every template except the gift card page is a JSON template: in the theme editor you can add, remove and reorder its sections.

To edit a template, open the theme editor and choose the page type from the menu at the top of the editor.

## The templates each style ships

The theme ships a set of templates for each style. When you add the theme with a style, you get that style's templates. Where a style has no template of its own for a page, it uses the theme's default one. Changing **Theme settings > Style** later changes how every section looks, but doesn't replace the sections in your templates.

| Template | Page | Default | {{ site.base_style }} | Pliego | Estampa |
|---|---|---|---|---|---|
| [index](index/) | Home page | Yes | Own | Own | Own |
| [product](product/) | Product pages | Yes | Default | Own | Own |
| [collection](collection/) | Collection pages | Yes | Own | Own | Own |
| [list-collections](list-collections/) | All collections (`/collections`) | Yes | Default | Default | Default |
| [search](search/) | Search results | Yes | Default | Default | Default |
| [cart](cart/) | Bag page | Yes | Own | Own | Default |
| [blog](blog/) | Blog (journal) | Yes | Own | Own | Own |
| [article](article/) | Blog article | Yes | Default | Default | Default |
| [page](page/) | Pages | Yes | Default | Default | Default |
| [page.about](page.about/) | An about page | Yes | Own | Own | Own |
| [page.contact](page.contact/) | A contact page | Yes | Default | Default | Default |
| [404](404/) | Page not found | Yes | Default | Default | Default |
| [password](password/) | Password page | Yes | Default | Default | Default |
| [gift_card](gift_card/) | Gift card | Yes | Default | Default | Default |

"Own" means the style ships its own version of the template; "Default" means it uses the theme's default one.

Each style also ships its own header and footer groups: see [Header](../sections/header/) and [Footer](../sections/footer/).

## Assigning a template

Products, collections and pages use their default template. To use another template for one page, such as the **about** or **contact** page template:

1. In your Shopify admin, open the page (or product, or collection).
2. In **Theme template**, choose the template.
3. Save.

To make a new template of your own, choose **Create template** from the page menu at the top of the theme editor.

## Customer account pages

The theme has no customer account templates. Customers sign in and manage their orders on Shopify's customer account pages, which Shopify hosts and styles. The header shows Shopify's account button: see [Account component](../features/account-component/).
