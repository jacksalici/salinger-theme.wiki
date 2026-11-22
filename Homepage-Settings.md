## Structure

The homepage is built automatically from your content. From top to bottom it contains:

### 1. Header

The header (logo and menus) is **hidden on the homepage by default**. To show it, set in `hugo.toml`:

```toml
[params]
showHeaderOnHomepage = true
```

Logo, label and menus are configured in the [global site params](https://github.com/jacksalici/salinger-theme/wiki/Global-Site-Configuration).

### 2. Hero

Title and description are taken from the front matter of `content/_index.md`. If the file has no title, the site `title` is used.

```yaml
---
title: "Hi there, this is Salinger theme."
description: "A clean, minimalistic, mobile-first, blazing-fast, powerful theme for Hugo made with Tailwind and DaisyUI."
---
```

### 3. Social links

The `featured` social links are shown in the hero when `showSocialOnHomepage = true` (default `false`). The links are configured in the [global site params](https://github.com/jacksalici/salinger-theme/wiki/Global-Site-Configuration#social-links).

### 4. List of sections

The theme lists, one after the other, the sections of your site (the folders directly under `content/`, e.g. `content/blog/`). Each section shows:

* its title, taken from the front matter of the section's `_index.md` (e.g. `content/blog/_index.md`). Without it, Hugo generates a title from the folder name;
* a "See all (N)" badge that links to the section page, where N is the number of pages in the section;
* the list of its pages, each with categories, date, description (or title, if there is no description) and cover image. See [Single Page Configuration](https://github.com/jacksalici/salinger-theme/wiki/Single-Page-Configuration).

__By default, only the featured pages are listed__: a page is featured when its front matter contains `featured: true`. To list all the pages of every section, set:

```toml
[params]
showOnlyFeaturedPost = false
```

The order of the sections is controlled by the `weight` in the front matter of their `_index.md` (lower weight first):

```yaml
---
title: "Featured guides 🤖"
weight: 10
---
```

### 5. Content

The Markdown content of `content/_index.md` (below its front matter) is displayed after the list of sections.

### 6. Footer

Like the header, the footer is **hidden on the homepage by default**. To show it:

```toml
[params]
showFooterOnHomepage = true
```

Footer text and menu are configured in the [global site params](https://github.com/jacksalici/salinger-theme/wiki/Global-Site-Configuration#footer).
