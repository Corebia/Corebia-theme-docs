# Theme documentation

This repository hosts the public documentation for Corebia's Shopify theme. The site is built with [Jekyll](https://jekyllrb.com/) and the [Just the Docs](https://just-the-docs.com/) remote theme, and is served via GitHub Pages at [docs.corebia.com](https://docs.corebia.com).

## What this is

The site at `docs.corebia.com` is the URL in the theme's `theme_documentation_url` and on its Shopify Theme Store listing. Merchants who install the theme land here to learn how to configure the theme, customize sections, and contact support.

## How it is served

1. Commits to the `main` branch trigger a GitHub Pages build.
2. GitHub Pages renders the Markdown files in this repo using the `_config.yml` configuration.
3. The built site is published at [docs.corebia.com](https://docs.corebia.com) (custom domain configured via `CNAME`).

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

The site is then available at `http://localhost:4000`.

## Repository layout

- `index.md`: Landing page.
- `getting-started/`: Installation, first steps, the three styles, chapters and metafields.
- `theme-settings/`: One page per group of the theme settings.
- `sections/`: One page per storefront section.
- `templates/`: One page per page template.
- `features/`: Documentation for Shopify Theme Store mandatory features.
- `customization/`: Guidance for code edits and custom modifications.
- `support/`: Support policy, contact instructions, FAQ.
- `changelog.md`: Theme version history.

## Editing

Content lives in plain Markdown with [Just the Docs front matter](https://just-the-docs.com/docs/navigation-structure/). Each page declares its position in the navigation tree via `nav_order` and `parent`.

The theme is called Corondel, and so is its first style; the other two styles are Pliego and Estampa. Page bodies write the first two names through `{{ site.theme_name }}` and `{{ site.base_style }}`, defined in `_config.yml` with `theme_version`, so they change in one place. Front matter is not processed by Liquid, so titles and descriptions say "the theme".

There is no local Jekyll in the usual workflow and a failed GitHub Pages build silently keeps the old site; see `AUDIT_NOTES.md` for the build hazards.

## Reporting issues with the docs

For issues with the documentation itself (typos, broken links, unclear instructions), open an issue on this repository. For issues with the theme, see [Contact support](https://docs.corebia.com/support/contact/).
