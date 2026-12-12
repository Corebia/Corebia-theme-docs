---
title: Sections
layout: default
nav_order: 4
has_children: true
permalink: /sections/
---

# Sections

Sections are the parts a page is built from. In the theme editor, open a page and choose **Add section** to add one, then drag sections to reorder them. Many sections take blocks, which you add, reorder and remove inside the section.

When you select a section or block in the editor, the preview brings it into view and keeps it there: tabs, steps, questions, drop screens, the search panel and the bag drawer open while they are selected. Some sections that have nothing to show on your store, such as Next chapter or Spec sheet, show a line in the editor saying what they need.

{{ site.theme_name }} has three styles, chosen in **Theme settings > Style**. Every section works in every style, but many were drawn for one of them and look or behave differently in the others. The **Made for** column says which style a section was drawn for. Each section's page says what changes between styles.

Many sections read your chapters: collections with the `custom.chapter_ground` and `custom.chapter_ink` metafields, linked in the menu chosen in **Theme settings > Chapters > Chapters menu**. Each section's page says which metafields it reads and what it shows without them.

## All sections

The **Where** column says where you can add the section:

- **Any page:** any template that takes sections.
- **Product pages only**, **Cart page only** and the like: the editor offers the section only on those templates.
- **Header group** and **Footer group:** the areas above and below every page.
- **A template's name:** the main section of that template. It can't be added to other pages.
- **Not added directly:** the theme shows the section itself, usually inside another section, and it does not appear in the editor.

| Section (name in the editor) | What it is for | Made for | Where |
|---|---|---|---|
| [Announcement bar](announcement-bar/) | A short message above the header | Every style | Header group |
| [Header](header/) | Logo, chapter menu, search, account and bag | Every style | Header group |
| [Bag drawer](cart-drawer/) | The bag that slides in from the side | Every style | Header group |
| [Search panel](search-panel/) | The search that opens from the header | Every style | Header group |
| [Footer](footer/) | Newsletter, menus, policies and payment icons at the foot of every page | Every style | Footer group |
| [Bag drawer lines](cart-drawer-body/) | The lines and totals inside the bag drawer | Every style | Not added directly |
| [Empty bag products](cart-popular/) | Products to show under an empty bag | Pliego | Cart page only |
| [Bag suggestions](cart-suggestions/) | Products from the chapters of the pieces in the bag | Every style | Cart page only |
| [Command bar results](command-search/) | The results of the Pliego command bar | Pliego | Not added directly |
| [Predictive search results](predictive-search/) | The results the search panel shows as the visitor types | Every style | Not added directly |
| [Search groups](search-groups/) | The chapter and journal groups of the search page | Every style | Not added directly |
| [Search panel: this season](search-season/) | Four products in the search panel before the visitor types | {{ site.base_style }} | Not added directly |
| [Page not found](main-404/) | The 404 page | Every style | 404 template |
| [Article](main-article/) | A blog post | Every style | Article template |
| [Blog](main-blog/) | The list of a blog's posts | Every style | Blog template |
| [Bag](main-cart/) | The bag page | Every style | Cart template |
| [Collection](main-collection/) | A collection page with its products and filters | Every style | Collection template |
| [Collections list page](main-list-collections/) | The page that lists all collections | Every style | Collections list template |
| [Contact page](main-page-contact/) | A page with a contact form | Every style | Contact page template |
| [Page](main-page/) | A page's title and content | Every style | Page templates |
| [Password page](main-password/) | The page shown while the store is password protected | Every style | Password template |
| [Product](main-product/) | The product page: media, price, options and buy buttons | Every style | Product template |
| [Search results](main-search/) | The search page | Every style | Search template |
| [Chapter cover](cover/) | The home page's opening: a heading and one strip per chapter | {{ site.base_style }} | Any page |
| [Statement](manifesto/) | One paragraph whose words light up as the visitor scrolls | {{ site.base_style }} | Any page |
| [Chapter](chapter/) | One chapter's scene, with pieces to add to the bag | Every style | Any page |
| [Product index](index/) | Every piece as product cards, filtered by chapter | {{ site.base_style }} | Any page |
| [Next drop signup](forecast/) | An email sign-up for the next drop, with its date | {{ site.base_style }} | Any page |
| [Chapter strip](chapter-strip/) | A link back to the product's chapter | {{ site.base_style }} | Product pages only |
| [Next chapter](next-chapter/) | A link to the next chapter in the menu | Every style | Product and collection pages |
| [Complete the look](complete-the-look/) | Complementary pieces and one button to add them all | Every style | Product pages only |
| [Related products](related-products/) | Up to four related products | Every style | Product pages only |
| [The making](product-making/) | The product's photo closing in on a detail, with steps | Every style | Product pages only |
| [Pickup availability](pickup-availability/) | The in-store pickup line of the product page | Every style | Not added directly |
| [Weather chart](weather-chart/) | Places written as a weather report | {{ site.base_style }} | Any page |
| [Photos with figures](workroom/) | Two photos, a heading and figures | {{ site.base_style }} | Any page |
| [Making steps](making-steps/) | How a piece is made, in up to four steps | Every style | Any page |
| [Visit and newsletter](visit/) | Address, opening hours and an email sign-up | Every style | Any page |
| [Launch banner](launch/) | The home page's opening: a headline and a product window | Pliego | Any page |
| [Layers by weather](conditions/) | Layers to wear for the weather the visitor sets | Pliego | Any page, once |
| [Collection tabs](systems/) | Collections as tabs, each with its version and fabric list | Pliego | Any page |
| [Fabric details](fabric/) | A fabric explained in a grid of cells | Pliego | Any page |
| [Figures](measured/) | Three or four figures that roll up to their value | Pliego, Estampa | Any page |
| [Release grid](release/) | A collection's products, with an optional kit card | Pliego | Any page |
| [Changelog](changelog/) | What changed, one note per row | Pliego | Any page |
| [Address and hours](studio/) | Your studio, with a live "open now" line | Pliego | Any page |
| [Places](places/) | The places where your pieces are made | Pliego | Any page |
| [Wide image](image-banner/) | One image across the page | Every style | Any page |
| [Spec sheet](spec-sheet/) | The product's specifications, compared with its previous version | Pliego | Product pages only |
| [Product changelog](product-changelog/) | The product's own history as a timeline | Pliego | Product pages only |
| [Drop screens](drops/) | Full-screen drops with their state, countdown and sign-up | Estampa | Any page |
| [Photo strip](photo-strip/) | Up to three photos side by side | Estampa | Any page |
| [Closed edition](edition-story/) | A piece made in a fixed number, with how many are left | Estampa | Any page |
| [More of the drop](more-of-the-drop/) | Other pieces from the product's drop | Estampa | Product pages only |
| [Collection list](collection-list/) | Chosen collections as bands | Every style | Any page |
| [Featured collection](featured-collection/) | A collection's first four products | Every style | Any page |
| [Featured product](featured-product/) | One product, ready to buy, on any page | Every style | Any page |
| [FAQ](faq/) | Questions and answers that open and close | Every style | Any page |
| [Image with text](image-with-text/) | An image beside a heading, a line and a button | Every style | Any page |
| [Multicolumn](multicolumn/) | Up to four short numbered columns | Every style | Any page |
| [Text](text/) | A large heading and one line | Every style | Any page |
| [Video](video/) | A video that loads when the visitor presses play | Every style | Any page |
| [Custom Liquid](custom-liquid/) | Your own Liquid or HTML code | Every style | Any page |

## Sections each style starts with

Each style's preset starts the theme's pages with these sections. You can add, remove and reorder them afterwards.

| Page | {{ site.base_style }} | Pliego | Estampa |
|---|---|---|---|
| Home | Chapter cover, Statement, Chapter (four times), Product index, Next drop signup | Launch banner, Figures, Collection tabs, Fabric details, Layers by weather, Release grid, Changelog | Drop screens |
| Product | Product, Chapter strip, Complete the look, Related products, Next chapter | Product, Spec sheet, Product changelog, Complete the look, Related products | Product, More of the drop, Complete the look, Related products |
| Collection | Collection, Next chapter | Collection | Collection |
| About page | Page, Weather chart, Photos with figures, Making steps, Visit and newsletter | Page, Wide image, Figures, Address and hours, Making steps, Places, Visit and newsletter | Page, Photo strip, Closed edition, Making steps, Figures, Visit and newsletter |
| Blog | Blog | Blog, Visit and newsletter | Blog |
| Cart | Bag | Bag, Empty bag products | Bag |
