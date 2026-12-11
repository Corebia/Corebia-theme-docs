---
title: Blog
layout: default
parent: Sections
nav_order: 118
permalink: /sections/main-blog/
---

# Blog

**Blog** is the main section of a blog page, which the theme calls the journal: the blog title, a row of tags, and the articles.

| | |
|---|---|
| **Where it is** | The **Blog** template, as its first section. You can't add it to any other template. |
| **Made for** | Every style. **Show tag links** applies in {{ site.base_style }} and Estampa; **Featured story large** and **Featured tag** apply in Pliego. |
| **Ships in** | The blog template of every style |

## What it shows

- **The head:** the blog title and the **Intro line**.
- **Tags:** "All" and every tag of the blog, as links. Tags that match a chapter come first, with the chapter's color dot. Choosing a tag opens the blog filtered to that tag.
- **The articles**, newest first. After **Articles per page**, "Newer" and "Older" links move between pages.
- **The closing:** the **Closing line** and a button made of **Closing button label** and **Closing button link**.

Per style:

- **{{ site.base_style }}:** a line of the chapters' colors in the head. Each article is a full-width band in its chapter's colors that wipes in as it comes into view. The newest article on the first page leads, larger.
- **Pliego:** a photo grid. The tags become tabs: "All" and one per tag that is not a chapter's, each with its number of articles (counts show when the blog has at most 50 articles), and the number of stories at the end of the bar. Tabs switch in place. With **Featured story large** on, the lead story opens the first page at two by two, with its text over the photo.
- **Estampa:** an index of drop notes. The title is set very large, its last word in outline when it has two words or more. One row per article, newest first.

With no articles, the page says so; in a tag, it offers a link back to all articles.

## Settings

- **Intro line.** One line under the title. Default: empty.
- **Show tag links.** The row of tags above the stories. The Pliego style shows its tabs instead. Default: on.
- **Articles per page.** From 6 to 24. Default: 12.
- **Featured story large.** Pliego style: the featured story opens the grid at two by two. Default: on.
- **Featured tag.** Its newest story leads. Blank: the newest story. Pliego style only, and shown in the editor only while **Featured story large** is on. On that tag's own tab, its first article leads. The page takes the lead story's chapter color as its accent. Default: empty.
- **Closing line.** Default: empty.
- **Closing button label.** Default: empty.
- **Closing button link.** Default: empty. The button shows only when it has both a label and a link.

## What each style ships

| Style | Settings |
|---|---|
| Default | All defaults |
| {{ site.base_style }} | An intro line, tag links off, a closing line |
| Pliego | An intro line. A **Visit and newsletter** section follows. |
| Estampa | An intro line, tag links off, a closing line, label and link |


## What it needs

| Content | Where you set it | Without it |
|---|---|---|
| Chapter colors | Article tags that match a chapter's collection handle | Articles in the page's colors |
| Pliego featured story | A tag on your articles that matches **Featured tag** | The newest article leads |
