---
title: Article
layout: default
parent: Templates
nav_order: 8
permalink: /templates/article/
---

# Article

The **article** template is the page of a blog article: its head, its content, the products it features, the next story and the comments.

| | |
|---|---|
| **Page** | Every blog article (`/blogs/.../...`) |
| **Template file** | `article.json` |
| **Assign it** | Every article uses it unless you choose another template in the article's **Theme template** field. |

## Sections in each style

| Style | Sections |
|---|---|
| Every style | [Article](../../sections/main-article/) |

Each style draws the article differently: see [Article](../../sections/main-article/).

## What it needs

- **Chapter colors:** tag the article with the name of a chapter, so that the tag matches the chapter's collection handle.
- **Featured products:** the article metafield `custom.products` (a list of product references).
