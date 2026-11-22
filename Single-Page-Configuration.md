## Front matter

Besides the [standard Hugo front matter](https://gohugo.io/content-management/front-matter/) (`slug`, `aliases`, `weight`, ...), the theme uses the following fields. All of them are optional.

```yaml
---
title: "Math Typesetting"

# Shown below the title, and in the lists (homepage, sections, categories) instead of the title.
description: "Writing math using KaTeX."

# The page meta shows "Published on <date>, updated on <lastmod>." (the second part only if
# lastmod is later than date). The lists show lastmod, or date if lastmod is missing.
date: 2023-07-01
lastmod: 2023-07-15

draft: false

# true = the page is listed on the homepage (when showOnlyFeaturedPost is true, the default).
featured: true

# Image shown next to the page in the lists (homepage, sections, categories).
# A full URL, or a path to a file of your static folder (e.g. "/images/cover.jpg").
cover: "https://images.pexels.com/photos/3768126/pexels-photo-3768126.jpeg?w=1260"

# true = show a collapsible table of contents at the beginning of the page.
toc: true

# true = load KaTeX on this page to render math (see "Math" below).
math: true

# true = hide the whole hero of the page (title, description and meta).
hideTitle: false
# true = keep title and description, but hide the meta (dates, categories, link).
hideMeta: false

# Taxonomy terms (declared in hugo.toml). The page meta shows
# "Built under <categories> using <langs>, <tools>."; categories link to their page.
categories: ["Salinger Theme"]
langs: ["Go"]
tools: ["Hugo"]
# Used for <meta name="keywords"> (pages without tags use params.meta.keywords).
tags: ["hugo", "theme"]

# External link shown in the page meta, e.g. the website of a project.
link: "https://www.example.com"
# Text of the link. Default: "Go to the <section> page."
linkText: "Example link"
---
```

The format of the dates is set by the `DateFormat` [site param](https://github.com/jacksalici/salinger-theme/wiki/Global-Site-Configuration#site-params).

## Math

Set `math: true` in the front matter of each page that contains math (there is no site-wide option). The theme then loads [KaTeX](https://katex.org/), which renders:

* block math between `$$` lines:

    ```markdown
    $$
    \varphi = 1+\frac{1} {1+\frac{1} {1+\cdots} }
    $$
    ```

* inline math between `\\(` and `\\)`. The backslashes must be doubled because Markdown removes a single backslash before a parenthesis:

    ```markdown
    The golden ratio is \\(\varphi = \frac{1+\sqrt5}{2}\\).
    ```

See the [list of supported functions](https://katex.org/docs/supported.html).

## Shortcodes

The theme provides three [shortcodes](https://gohugo.io/content-management/shortcodes/) to use in your Markdown content:

| Shortcode | Result |
| --- | --- |
| `{{< link href="https://example.com" txt="Visit the website" >}}` | A full-width button that links to `href`, with the text `txt` and an external-link icon. |
| `{{< socials >}}` | All the social links of the site (not only the featured ones), as configured in [Social links](https://github.com/jacksalici/salinger-theme/wiki/Global-Site-Configuration#social-links). |
| `{{< toc >}}` | The table of contents of the page, at the position of the shortcode. Use it instead of `toc: true` if you want a plain, always visible table of contents. |
