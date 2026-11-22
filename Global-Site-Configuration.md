Besides the [standard Hugo configuration](https://gohugo.io/configuration/), the theme reads the settings below from your `hugo.toml`. A complete, working file is the configuration of the example site: [`example-site/hugo.toml`](https://github.com/jacksalici/salinger-theme/blob/main/example-site/hugo.toml).

All the parameters are optional, except for the [mandatory configuration](#mandatory-configuration) at the end of this page.

## Basic settings

```toml
baseURL = "https://example.com/"
# Used in the browser tab title ("Page ~ Site title"), as the default footer text,
# in the header when no logo is set, and as the homepage title if content/_index.md has none.
title = "Salinger Theme"
# Name of the theme folder (themes/salinger). Omit it if you install the theme as a Hugo Module.
theme = "salinger"
```

## Site params

```toml
[params]

# <meta name="author">
author = "John Doe"

# Google Analytics 4 measurement ID (optional)
googleAnalytics = "G-12345678"

# true = emoji are displayed with Twemoji images on every device (optional)
twemoji = true

# Custom rich text (HTML allowed) for the 404 page (optional)
text404 = "Sorry, this page does not exist. Go back to the <a href='/'>home</a>."

# Date format, written with Go's reference date (optional, default "January 2, 2006").
# See https://gohugo.io/functions/time/format/
DateFormat = "Jan 2006"

# Logo shown in the header (optional). Paste an inline SVG: it is always displayed at
# 24x24 px, whatever its width/height attributes. Leave out the fill colors of its paths
# to let the logo follow the text color in light and dark mode.
# Without logoSvg, the site title is shown instead.
logoSvg = '''
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960">...</svg>
'''
# Text shown next to the logo (optional)
logoLabel = "Salinger Theme"

# Custom icon for the main menu button (optional). Add class="icon w-7 h-7" to the SVG.
mainMenuSvg = '''
<svg class="icon w-7 h-7" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960">...</svg>
'''

# true = show the color theme selector (auto / light / dark) in the header.
# The choice is saved in the visitor's browser; "auto" follows the operating system.
mainMenuShowThemes = true

# true = show the post covers in grayscale (and darker in dark mode). Default: false.
filterCoverImages = false

# Homepage settings, see the "Homepage Settings" wiki page.
showHeaderOnHomepage = true   # default false: the header is hidden on the homepage
showFooterOnHomepage = true   # default false: the footer is hidden on the homepage
showSocialOnHomepage = true   # default false: show the featured social icons in the homepage hero
showOnlyFeaturedPost = true   # default true: the homepage lists only pages with featured = true
```

## SEO meta tags

```toml
[params.meta]
title = "Salinger Theme for Hugo built with TailwindCSS and DaisyUI"   # <meta name="title">, same on every page
description = "Salinger is a clean, minimalistic theme for Hugo."      # <meta name="description">, same on every page
# <meta name="keywords"> for the pages without tags. Pages with tags use their own tags.
keywords = ["simple", "minimal", "clean", "fast", "blog", "portfolio"]
```

## Footer

```toml
[params.footer]
# Text after "© <current year> - " (HTML allowed). Default: the site title.
copy = 'John Doe. <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/" class="link">Some rights reserved.</a>'
# Replaces the "Made with ♥ and Salinger Theme." line (HTML allowed). I kindly ask you to keep a link to the theme. 🙏
credit = 'Built with <a class="link" href="https://github.com/jacksalici/salinger-theme">Salinger Theme</a>.'
```

## Social links

Social links are shown by the [`socials` shortcode](https://github.com/jacksalici/salinger-theme/wiki/Single-Page-Configuration#shortcodes) and, if `showSocialOnHomepage = true`, in the homepage hero (only the `featured` ones).

```toml
[[params.social]]
name = "github"                                     # accessible label of the link
url = "https://github.com/jacksalici/salinger-theme"
icon = "fa-brands fa-github"                        # Font Awesome 6 (free) icon class
featured = true                                     # true = also shown in the homepage hero

[[params.social]]
name = "email"
url = "mailto:mail@example.com"
icon = "fa-solid fa-envelope"
featured = false
```

Icons can be searched on [Font Awesome](https://fontawesome.com/v6/search?o=r&m=free) (free icons, v6).

## Menus

The theme supports two menus: `main`, opened by the button in the header, and `footer`, opened by the "⋮" button in the footer (the button is shown only when the menu has at least one entry). Entries are sorted by `weight`; the `name` of `main` entries can contain HTML.

```toml
[[menu.main]]
name = "Projects."
url = "/projects/"
weight = 1

[[menu.main]]
name = "Contact me."
url = "mailto:mail@example.com"
weight = 2

[[menu.footer]]
name = "Privacy Policy"
url = "/privacy"
weight = 1
```

## Taxonomies

The page meta (below the title) shows the `categories` of a page as links to `/categories/<name>/`, and its `langs` and `tools` as plain text ("Built under _category_ using _lang_, _tool_."). Declaring the taxonomies creates the corresponding list pages. Note that the `[taxonomies]` table replaces Hugo's defaults, so keep `categories` and `tags` in it.

```toml
[taxonomies]
category = "categories"
lang = "langs"
tags = "tags"
tool = "tools"
```

## Colors

The light (`lit`) and dark (`dim`) color themes are defined in the theme's [`tailwind.config.js`](https://github.com/jacksalici/salinger-theme/blob/main/tailwind.config.js) and are based on the daisyUI themes `corporate` and `business`. To change them, edit that file following the [daisyUI v3 theme documentation](https://v3.daisyui.com/docs/themes/) (they cannot be set from `hugo.toml` for now). The same file sets the fonts (Newsreader, Ubuntu and Ubuntu Mono, loaded from Google Fonts).

## Mandatory configuration

The following configuration **must** be in your `hugo.toml` for the theme to work (Hugo ≥ 0.128.0):

```toml
[module]
[module.hugoVersion]
extended = false
min = "0.128.0"
[[module.mounts]]
source = "assets"
target = "assets"
[[module.mounts]]
disableWatch = true
source = "hugo_stats.json"
target = "assets/notwatching/hugo_stats.json"

[build]
[build.buildStats]
enable = true
[[build.cachebusters]]
source = "assets/notwatching/hugo_stats\\.json"
target = "css"
[[build.cachebusters]]
source = "(postcss|tailwind)\\.config\\.js"
target = "css"
[[build.cachebusters]]
source = "assets/.*\\.(js|ts|jsx|tsx)"
target = "js"
[[build.cachebusters]]
source = "assets/.*\\.(.*)$"
target = "$1"

[markup]
[markup.goldmark]
[markup.goldmark.renderer]
unsafe = true
[markup.highlight]
style = 'base16-snazzy'
```

Why it is needed:

* `[build.buildStats]` makes Hugo write `hugo_stats.json`, the list of the HTML classes used by your pages. Tailwind CSS reads it to generate a stylesheet that contains only the classes you use: **without it the site is rendered without styles**.
* The `hugo_stats.json` mount and the cache busters rebuild the stylesheet when that list (or the Tailwind/PostCSS configuration) changes while `hugo server` is running.
* `unsafe = true` lets you write raw HTML inside Markdown (the example content uses it); `style` is the [syntax highlighting](https://gohugo.io/content-management/syntax-highlighting/) style of code blocks.

If you installed the theme as a [Hugo Module](https://github.com/jacksalici/salinger-theme#alternative-install-as-a-hugo-module), add the import to the same `[module]` table:

```toml
[module]
[[module.imports]]
path = "github.com/jacksalici/salinger-theme/v2"
```

> **Upgrading from v2.1.x?** The previous version of this configuration used `writeStats = true` and mounted `hugo_stats.json` on `assets/watching/hugo_stats.json`. It still works (tested with Hugo 0.170.1), but we recommend replacing it with the block above, which is the one the theme is tested with.
