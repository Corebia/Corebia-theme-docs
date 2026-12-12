---
title: Footer
layout: default
parent: Sections
nav_order: 103
permalink: /sections/footer/
---

# Footer

The **Footer** closes every page: your menus, a newsletter form, the country and language selectors, Follow on Shop, social links, payment icons and the legal line.

| | |
|---|---|
| **Where it is** | The **Footer** group, on every page. You can't remove it or add a second one. |
| **Made for** | Every style. **Tagline** applies in {{ site.base_style }} and Pliego; **Large phrase** and **Accent color** apply in Estampa only. |
| **Ships in** | The footer group of every style (see [What each style ships](#what-each-style-ships)) |

## What it shows

From top to bottom:

1. **Estampa only:** the **Large phrase**, set very large across the page.
2. **{{ site.base_style }} and Pliego:** a first column with your logo (or your shop name) and the **Tagline**.
3. **The blocks**, in the order you set: newsletter, link lists and text.
4. **A utility row:** the country and language selectors, your social links as icons, and the Follow on Shop button.
5. **{{ site.base_style }} only:** an **Account** link, when customer accounts are on.
6. **Payment icons**, from the payment methods active in your store.
7. **The chapter colors strip:** one pair of color cells per chapter in **Theme settings > Chapters > Chapters menu**.
8. **The legal line:** "© *year* *shop name*", the **Text after the copyright**, and links to your privacy policy and terms of service. Other policies are not listed here.
9. **{{ site.base_style }} only:** your logo, or your shop name, very large and cropped at the foot of the page.

Each part is left out when it has nothing to show.

### Social links

The social icons come from **Theme settings > Social media**: Instagram, TikTok, Facebook, X, Pinterest and YouTube. Only the networks with a link show. See [Social media](../../theme-settings/social-media/).

## Settings

- **Color scheme.** The footer's colors. Default: **Scheme 1**.
- **Logo.** An image for the first column ({{ site.base_style }} and Pliego) and the large name at the foot ({{ site.base_style }}). Empty: your shop name as text.
- **Tagline.** A line under the shop name in the first column. {{ site.base_style }} and Pliego styles. Default: empty.
- **Text after the copyright.** A short text after "© *year* *shop name*". Default: empty.
- **Large phrase.** Estampa style only. A phrase set very large at the top of the footer. Default: `a phrase, set large.`
- **Accent color.** Estampa style only. The accent of the footer's blocks. Default: `#FF5B1F`.
- **Show country and language.** Shows the country and language selectors. Each selector shows only when your store has more than one country or language. Default: on.
- **Show Follow on Shop.** Shows Shop's **Follow** button. See [Follow on Shop](../../features/follow-on-shop/). Default: on.
- **Show payment icons.** Default: on. The footer group of every style ships with it off.
- **Show chapter colors strip.** Default: on. The Estampa footer ships with it off.

## Blocks

The footer holds up to 6 blocks.

### Newsletter

Limit: 1. An email field and a button (**Subscribe**; in Estampa, **Join the list**). Sign-ups become customers tagged `newsletter`, with email marketing consent, in **Customers** in your Shopify admin. After a sign-up the form shows "Thanks, you are subscribed." In Estampa, with a **Drop collection** chosen in the [header](../header/), sign-ups also get the tag `drop-` followed by that collection's ID.

- **Heading.** Shown above the field. In Pliego the heading is not shown above the field: it becomes the field's placeholder. Default: empty.
- **Supporting line.** One line under the heading. Default: empty.

### Link list

Limit: 3. A list of links from one menu.

- **Heading.** Shown above the links. In Pliego, with a heading, the block is one column of the menu's top-level links. Leave it empty to show a nested menu as one column per top-level item, with its sublinks. Default: empty.
- **Menu.** The menu to list. Default: **Footer**. Outside that Pliego case, only the menu's top-level links are listed.

### Text

No limit. A heading and a short text.

- **Heading.** Default: empty.
- **Text.** Rich text. Default: empty.

## What each style ships

| Style | Blocks | Settings changed |
|---|---|---|
| Default footer group | Newsletter ("Stay in the loop"), Link list "Help" (**Footer** menu) | Payment icons off |
| {{ site.base_style }} | Link list "Shop" (**Main menu**), Link list "Help" (**Footer** menu) | Tagline, payment icons off |
| Pliego | Newsletter ("Email for the changelog"), Link list "Systems" (**Main menu**), Link list "Support" (**Footer** menu) | Payment icons off |
| Estampa | Newsletter ("Join the list for the next drop"), two Link lists (**Main menu**, **Footer** menu) | Payment icons off, chapter colors strip off |

The {{ site.base_style }} footer has no newsletter block. Its home page collects emails in the **Next drop signup** section instead. You can add a Newsletter block to the footer at any time.

## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| Social icons | **Theme settings > Social media** | No icons |
| Policy links | **Settings > Policies** in your Shopify admin | No policy links |
| Chapter colors strip | Chapters in **Theme settings > Chapters > Chapters menu** | No strip |
| Follow on Shop | Shop Pay active, and the Shop channel installed | No button |
