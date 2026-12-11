---
title: Gift card
layout: default
parent: Templates
nav_order: 14
permalink: /templates/gift_card/
---

# Gift card

The **gift_card** template is the page a customer opens from the email they get with a gift card. It shows the card, its balance and its code, ready to use in your store or at your shop.

| | |
|---|---|
| **Page** | Each gift card's own private address, sent by Shopify in the gift card email |
| **Template file** | `gift_card.liquid` |
| **Assign it** | Shopify uses it for every gift card. |

This template is not built from sections, so it can't be edited in the theme editor. Its colors and fonts follow your theme settings.

## What it shows

- A link back to your store, with your shop name.
- **The card**, in the colors of the gift card product's chapter, or in your button colors when it has none: "A gift *for you*", the balance, and, when the card was sent to someone, "For *name*", the sender's name and their message.
- **The details:** the initial value when it differs from the balance; "Expires on *date*", or "No expiry".
- **The code**, with a **Copy code** button.
- **A QR code** your staff can scan at checkout in your shop.
- **Add to Apple Wallet**, when Shopify offers a pass for the card.

An expired or disabled card is shown faded, with "This gift card has expired" or "This gift card is no longer active".

## How customers buy a gift card

Create a gift card product in **Products > Gift cards** in your Shopify admin. Its product page uses the [product](../product/) template. Its **Add to bag** form offers **Send as a gift**, where the customer enters the recipient's email, name, a message and a send date. See [Gift cards](../../features/gift-cards/).

## What it needs

For the card to take a chapter's colors, the gift card product must belong to a chapter.
