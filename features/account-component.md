---
title: Account component
layout: default
parent: Features
nav_order: 22
permalink: /features/account-component/
---

# Account component

Customers can sign in and reach their account from the header, on every page.

## How it works in this theme

- The header shows Shopify's account button, on phones and on desktop, in every style. Signed out, it opens Shopify's sign-in. Signed in, it opens a menu with the links of the **Account menu** you choose, such as orders and profile.
- **{{ site.base_style }}** shows it as an icon; **Pliego** as a small boxed icon; **Estampa** as the word "Account".
- The menu panel of each style and the {{ site.base_style }} footer also have an **Account** link.
- Account pages (orders, addresses, profile) are Shopify's customer account pages, hosted by Shopify.

## Where to configure it

1. Turn on customer accounts in **Settings > Customer accounts** in your Shopify admin.
2. In the theme editor, open the **Header** section and choose the **Account menu**. Default: **Customer account main menu**.

Without customer accounts, the header shows no account button.
