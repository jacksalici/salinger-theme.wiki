__Salinger__ is a _clean, minimalistic, mobile-first, blazing-fast, fancy_ and _lightweight_ theme for the [Hugo framework](https://gohugo.io), built with __Tailwind CSS__ and __daisyUI__. A demo is available on [the example site](https://salinger-hugo-theme.netlify.app).

![Screenshot of the homepage](https://raw.githubusercontent.com/jacksalici/salinger-theme/main/images/tn.jpg)

![LICENSE](https://img.shields.io/badge/license-MIT-blue.svg)
![GitHub tag (with filter)](https://img.shields.io/github/v/tag/jacksalici/salinger-theme?color=white)
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/jacksalici/salinger-theme/main)

> **v2.2.0 (November 2026):** the theme works again with recent Hugo versions and requires **Hugo ≥ 0.128.0** (tested with 0.128.0 and 0.170.1). Coming from v2.1.x? Read [Upgrading from v2.1.x](https://github.com/jacksalici/salinger-theme#upgrading-from-v21x).

## Contents

### Getting started
* [Installation](#installation) (on this page)
* [Update the theme](#update-the-theme) (on this page)

### Configuration
* [Global Site Configuration](https://github.com/jacksalici/salinger-theme/wiki/Global-Site-Configuration): `hugo.toml` parameters, menus, social links, taxonomies, colors and the **mandatory** build configuration.
* [Single Page Configuration](https://github.com/jacksalici/salinger-theme/wiki/Single-Page-Configuration): front matter of pages and posts, math, [shortcodes](https://github.com/jacksalici/salinger-theme/wiki/Single-Page-Configuration#shortcodes).

### Layouts
* [Homepage Settings](https://github.com/jacksalici/salinger-theme/wiki/Homepage-Settings): how the homepage is built and how to customise it.

## Installation

### Requirements

| Tool | Version |
| --- | --- |
| [Hugo](https://gohugo.io/installation/) | **≥ 0.128.0**. The standard edition is enough, the _extended_ one is not required. |
| [Node.js](https://nodejs.org/) and npm | Node **≥ 18**. Hugo uses it to build the stylesheet with PostCSS and Tailwind CSS. |
| [Git](https://git-scm.com/) | Any recent version. |
| [Go](https://go.dev/dl/) | Only if you install the theme as a [Hugo Module](https://github.com/jacksalici/salinger-theme#alternative-install-as-a-hugo-module). |

The theme uses **Tailwind CSS v3** and **daisyUI v3**: install exactly the versions shown below (`tailwindcss@3`, `daisyui@3`). Tailwind CSS v4 and daisyUI v5 are not supported yet.

### Steps

```bash
# 1. Create a site (skip if you already have one)
hugo new site my-site
cd my-site
git init

# 2. Add the theme as a Git submodule (the folder must be themes/salinger)
git submodule add https://github.com/jacksalici/salinger-theme.git themes/salinger

# 3. Start from the example configuration (this overwrites hugo.toml:
#    with an existing site, merge the file into your configuration instead)
cp themes/salinger/example-site/hugo.toml hugo.toml

# 4. Install the Node.js dependencies in the site root, NOT in themes/salinger
npm install --save-dev tailwindcss@3 daisyui@3 @tailwindcss/typography postcss postcss-cli@11 autoprefixer

# 5. Create a post and start the server (new content is a draft, hence --buildDrafts)
hugo new content blog/my-first-post.md
hugo server --buildDrafts
```

Then open <http://localhost:1313/>.

Your `hugo.toml` **must** contain `theme = "salinger"` and the [mandatory build configuration](https://github.com/jacksalici/salinger-theme/wiki/Global-Site-Configuration#mandatory-configuration): without it the site is rendered without styles.

The [README](https://github.com/jacksalici/salinger-theme#install-the-theme-in-your-site-%EF%B8%8F) explains every step in detail and also covers installing as a Hugo Module, deploying (e.g. on Netlify) and [troubleshooting](https://github.com/jacksalici/salinger-theme#troubleshooting-) of the most common errors.

### Preview the example site

```bash
git clone https://github.com/jacksalici/salinger-theme.git salinger
cd salinger
npm install
npm run example     # same as: cd example-site && hugo server -t ../..
```

## Update the theme

```bash
git submodule update --remote --merge themes/salinger
```

If you installed the theme as a Hugo Module, run `hugo mod get -u github.com/jacksalici/salinger-theme/v2` instead. After updating, check the [requirements](#requirements): if they changed, rerun the `npm install` command of step 4.

_Please note that during the development of the new major version (v2.x.x - Jul 23) a rebase has been made and the commit history is not so clean. If you came from the legacy version, updating it can be a bit annoying. I suggest [removing completely](https://gist.github.com/myusuf3/7f645819ded92bda6677) the submodule and adding it again._
