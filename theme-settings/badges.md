---
title: Badges
layout: default
parent: Theme settings
nav_order: 7
permalink: /theme-settings/badges/
---

# Badges

A badge is the short label on a product card's photo: **Sold out**, **Sale**, **Last few** or **New**.

To open the setting, go to **Theme settings > Badges**.

## Settings

- **Mark products as new.** Options: **Off**, **7 days**, **14 days**, **30 days**. Default: **14 days**. A product shows the **New** badge for that many days after it was published to your online store. **Off** never shows it.

## Which badge shows

A card shows one badge at most. The theme picks the first that applies, in this order:

1. **Sold out.** No variant can be bought.
2. **Sale.** The price is lower than the compare-at price.
3. **Last few.** Every variant that can be bought has 1 to 5 left. This needs real stock: the variant is tracked by Shopify and does not continue selling when out of stock. An untracked product never shows it.
4. **New.** Published within the days you set above.

In the Estampa style, a product whose drop has not opened yet shows no stock badge (no **Sold out** and no **Last few**). See [Metafields](../../getting-started/metafields/#drops-estampa).

## Related

- [Product cards](../product-cards/)
