---
title: Next drop signup
layout: default
parent: Sections
nav_order: 14
permalink: /sections/forecast/
---

# Next drop signup

**Next drop signup** closes the home page with an email sign-up for the next drop. Give it a date and it counts toward that moment: before it, it invites visitors to sign up; from it, it says the drop is here and links to the collection.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | {{ site.base_style }}. It works in every style. |
| **Ships in** | The {{ site.base_style }} home page |

## What it shows

- A heading, one line, the drop's date and time, and an email field with a button. The button reads **Sign up** in the {{ site.base_style }} style and **Join the list** in Pliego and Estampa.
- **Before the drop:** **Heading** and **Line**.
- **From the drop:** **Heading from the drop**, **Line from the drop** and a link to **Collection from the drop**.
- **Without a drop date**, or with a date not written as `YYYY-MM-DD`: a plain sign-up with **Heading** and **Line**.

The page switches from the first state to the second in the visitor's browser when the moment passes, so a cached page still shows the right state.

The email is checked before it is sent, and the form sends without leaving the page. The visitor sees `Thanks, you are on the list.` when it works.

## Who signs up

Each sign-up creates or updates a customer in your Shopify admin (**Customers**), with a tag:

- `drop-` followed by the collection's ID, when **Collection from the drop** is set. The newsletter form in the footer uses the same tag, so both lists are one.
- `waitlist`, when no collection is set.

Filter your customers by that tag to email them when the drop opens.

## Settings

- **Color scheme.** Default: **Scheme 2** (dark in the {{ site.base_style }} and Pliego presets, orange in Estampa). The header takes this section's colors while it is under the header.
- **Heading.** Text with bold, italic and links. Default: `The next chapter arrives soon`, with *arrives* in italics.
- **Line.** Default: `A letter before each new chapter.`
- **Drop date.** `YYYY-MM-DD`, in the shop's time zone (**Settings > General** in your Shopify admin). Empty: a plain signup.
- **Drop time.** `HH:MM`, 24-hour. Empty: midnight.
- **Heading from the drop.** Text with bold, italic and links. Default: `The new chapter is here`, with *is here* in italics. Empty: the **Heading** is used.
- **Line from the drop.** Default: `Every piece is in the shop now.`
- **Collection from the drop.** The drop's collection. Sets the customer tag and the link shown from the drop.
