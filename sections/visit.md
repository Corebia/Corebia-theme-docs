---
title: Visit and newsletter
layout: default
parent: Sections
nav_order: 43
permalink: /sections/visit/
---

# Visit and newsletter

**Visit and newsletter** pairs your shop's address, opening hours and directions with an email sign-up.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | Every style. Each style lays it out differently. |
| **Ships in** | The About page of every style, and the Pliego blog page |

## What it shows

- **Visit:** the heading, the address, the opening hours, the **Next date** (after the word **Next**) and a directions link.
- **Newsletter:** one line, an email field and a button. The email is checked before it is sent, the form sends without leaving the page, and a confirmation replaces the form.

By style:

- **{{ site.base_style }}.** The field shows `you@example.com` as a sample, and the button reads **Sign up** unless you set a **Button label**. The header takes this section's colors while the section is under it.
- **Pliego.** The **Newsletter line** sits under the heading. The button reads **Subscribe** unless you set a **Button label**.
- **Estampa.** The heading on the left. On the right, rows labeled **Where**, **When** and **Next**, and the directions as a filled button. The button reads **Subscribe** unless you set a **Button label**.

Empty parts are left out. The directions link needs both a label and a link. With no heading, no address and the sign-up off, the section shows nothing.

## Who signs up

Each sign-up creates or updates a customer in your Shopify admin (**Customers**) who accepts email marketing, tagged `newsletter`. This is the same tag as the footer's sign-up.

## Settings

- **Heading.** Default: `Visit us`.
- **Address.** Several lines. Default: `Street and number` and `Postcode and city`, on two lines.
- **Opening hours.** Default: `Opening days and hours`.
- **Next date.** Shown after the opening hours with the word **Next**, for example the next drop day. Default: `A date, e.g. 12 June`.
- **Directions label.**
- **Directions link.**
- **Show newsletter signup.** Default: on.
- **Newsletter line.** Default: `One line on what the emails bring.`
- **Button label.** Empty: **Sign up** in the {{ site.base_style }} style, **Subscribe** in the others.
- **Color scheme.** Default: **Scheme 2**.
