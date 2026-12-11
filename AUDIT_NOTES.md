# Working notes

Internal notes on the state of this documentation and of the theme it documents. Excluded from the built site by `_config.yml`.

Last reconciled against the theme: **2026-12-11**, theme commit `53986a8f` (worktree `plantilla-r6-10`, branch `feature/r6-10-demo-content`). The pass of 2026-12-10 (`2f58beec`) rewrote or deleted every page of the previous theme; the pass of 2026-12-11 compared every section, block and theme setting (label, type, options, range, default, help text, editor visibility) with the schemas at `53986a8f`, labels resolved through `locales/en.default.schema.json`, and brought the pages in line with the names Corondel, Pliego and Estampa.

## How this documentation is kept true

Every reference page documents settings that exist in the theme, with the labels, options, ranges and defaults the merchant sees in the editor. Those labels come from `locales/en.default.schema.json`, resolved from the `t:` keys in `config/settings_schema.json` and each section's `{% schema %}` block. When the theme changes a label, an option or a default, the page is wrong until it is updated. Nothing breaks: the page simply lies.

**Before any Theme Store submission, re-check the reference pages against the theme's schemas.** Requirement 21 asks that the documentation be consistent with the copy in the theme settings.

The pages that describe styles and chapters (`getting-started/styles.md`, `getting-started/chapters.md`, `getting-started/metafields.md`) are read from the theme's Liquid, not from a schema. Re-check them whenever a `metafields.` read, a `settings.style` branch or a listing under `listings/` changes.

## The theme's names are variables

The theme is **Corondel**, and its three presets (styles) are **Corondel**, **Pliego** and **Estampa**. Their internal style keys, `base`, `archivo` and `ruido` (the values of `settings.style`), are never shown to a merchant and are not written on any page. Page bodies write the theme's name and the first style's name through `{{ site.theme_name }}` and `{{ site.base_style }}`, defined in `_config.yml` together with `theme_version`; Pliego and Estampa are written out. Front matter is not processed by Liquid, so titles and descriptions say "the theme". These two, and `{{ site.theme_version }}` on the home page, are the only Liquid outputs page bodies use.

## Theme metadata this site depends on

From `config/settings_schema.json` at `53986a8f`:

```json
{
  "theme_name": "Corondel",
  "theme_version": "1.0.0",
  "theme_author": "Corebia",
  "theme_documentation_url": "https://docs.corebia.com",
  "theme_support_url": "https://docs.corebia.com/support/"
}
```

The changelog and `_config.yml` say **1.0.0**, as the schema does.

`theme_support_url` points at the support index, so `support/index.md` is the page a merchant lands on from their Shopify admin. It has to work as a landing page, not just as a section index.

## The GitHub Pages build is the only gate

There is no CI on this repository and no local Jekyll toolchain, so a template
error is not caught until Pages tries to build. **After every push, check that
the build actually succeeded**, and check the Actions run rather than the Pages API:

```bash
gh run list --repo Corebia/Corebia-theme-docs --limit 3
gh run view <id> --repo Corebia/Corebia-theme-docs --log-failed
```

A failed build leaves the **previous** version serving, so `docs.corebia.com`
answering 200 proves nothing about the commit you just pushed. Confirm by
fetching a string that only exists in the new content.

The Pages API is not a reliable signal on its own: a run that fails leaves
`repos/.../pages/builds/latest` reporting `building` indefinitely.

One failure has already happened this way, and it is worth knowing the shape
of it: a literal Liquid tag written **inside** a `comment` block closes that
block early, and the build dies on the orphaned closing tag. Instructions
written inside a comment must not contain Liquid tags.

## Known gaps

1. **The contact form.** The page is built for the Tally form set in `tally_form_id`; check that the form still has the fields below before each submission.
2. **No screenshots.** Every page is text.
3. **English only.** The theme ships storefront and editor translations in ten languages (en, es, fr, it, de, pt-BR, pt-PT, nl, sv, pl), but this site documents the English editor labels only.
4. **Shopify admin paths are not re-verified per release.** Pages name admin paths such as **Settings > Metafields and metaobjects**; Shopify renames these from time to time.
5. **Feature pages.** `features/` is written from requirement 4 of the Theme Store requirements; the part A pages link only to its index, not to individual feature pages.

## Building the contact form

The embed is already written. `support/contact.md` includes `_includes/contact-form.html`, which renders the Tally iframe as soon as `tally_form_id` is set in `_config.yml`, and an email fallback until then. **A contact email on its own does not satisfy §21.** The requirement is a form.

So going live is one line of YAML: take the id out of the form's share link, `https://tally.so/r/<id>`, and set `tally_form_id` to just that id.

The embed URL is built from Tally's own contract rather than copied from their UI, so the options are fixed in the include: `alignLeft=1`, `hideTitle=1`, `transparentBackground=1`, `dynamicHeight=1`. The last two are the ones that matter. `tally.so/widgets/embed.js` looks for `dynamicHeight=1` before attaching its resizer, without which the form scrolls inside a fixed box, and for `transparentBackground=1` before letting the page's own background show through. To change the options, edit the query string in the include.

If Tally ever changes that contract, their **Share > Embed > Standard embed > Get the code** output is the authority: paste it over the whole `if` branch of the include.

### Fields §21 requires

| Field | Requirement |
|---|---|
| Name | First and last |
| Email address | n/a |
| Store URL | Must show an example, such as `http://www.storename.myshopify.com`. Put it in the field's placeholder or help text |
| Description of problem | Must be a **text area**, not a single-line input |
| File upload | So merchants can attach screenshots |
| Auto-responder | Fires on submit. It exists so merchants don't write again asking whether the message arrived, which Shopify names as the reason |
| Theme name | *"if you offer multiple themes"*. Corebia ships one, so this is **not required** |
| Subject | Conditional: if included, it must populate the email subject line |

So six required fields, and two that don't apply while Corebia sells one theme.

Do **not** ask for budget, phone number or project type. §21 names those as the fields to avoid. That is an agency enquiry form, not a support form.

### Tally setup

1. Build the form with the six fields, and put the example URL in the store URL field's placeholder. §21 asks for the example, not just the field.
2. Use Tally's **File upload** question type for the attachment field.
3. Under **Integrations > Email**, set an auto-reply to the respondent. **This is the auto-responder requirement, and it is the step most likely to be missed**: it is an integration, not a question, so a form that looks complete can still fail this one.
4. Set `tally_form_id` in `_config.yml` to the id from the form's share link. Nothing else needs pasting, because the embed is already written.
5. Push, watch the Pages build, then open `/support/contact/` and submit a test message. Confirm the auto-reply arrives and that the attachment came through.
6. Check it on a phone. The embed asks Tally for dynamic height, so the form should grow rather than scroll inside its own box.

### Where the URL goes afterwards

- **Theme Store listing**, under *Merchant support > Contact and documentation*: the form URL, and `https://docs.corebia.com` for the documentation. This is the link a reviewer checks.
- **`theme_support_url`** in `plantilla/config/settings_schema.json` currently points at `https://docs.corebia.com/support/`, the support hub, which carries a contact button and the FAQ above it. That deflects tickets, and is the reason it is not pointed straight at the form. Either target conforms, since `shopify.dev` only says "a URL where merchants can find support for the theme", so this is a choice rather than a requirement.
- Note that `theme_support_email` and `theme_support_url` are mutually exclusive. Setting both is an error.

## Things the theme does that are worth knowing when writing docs

- **Listings.** `listings/<preset>/templates/*.json` and `listings/<preset>/sections/*.json` (folders `corondel`, `pliego`, `estampa`) replace the root files when a merchant adds that style's preset. Changing **Theme settings > Style** later changes no template: pages keep their sections, and fonts and colors stay (the select is one setting; the preset's fonts and colors are other settings).
- **The Chapters menu is the header's navigation.** `settings.chapter_menu` (default `main-menu`) is the only menu the header reads; a top-level link to a collection with `custom.chapter_ground` and `custom.chapter_ink` is a chapter, numbered in menu order.
- **Many settings work in one or two styles only.** The editor hides them in the other styles (`visible_if` on `settings.style`; 7 theme settings and 29 section settings at `53986a8f`), and resource pickers that cannot take a condition say so in their help text. The pages say which style each one is for. Theme settings: Struck-through sold-out pieces (Estampa), Show free-shipping bar (Corondel), Kit weight bar (Pliego), Automatic carousel on mobile (Corondel), Card to product transition (not Estampa), Quick add (Corondel and Pliego; in Estampa only while struck-through cards are on).
- **Bag note** is on the bag page only, not in the panel.
- **The logo is a Header section setting**, not a theme setting.
- **No theme blocks.** The theme has no `blocks/` folder; app blocks are accepted by the Product and Featured product sections only.
- **No reviews display.** The theme reads no reviews metafield.
- **Help texts use English quotes** (“ ”) in the schema; quote them as the editor shows them.
