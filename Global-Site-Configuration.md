
# Global Config

Besides to [Hugo Global config](https://gohugo.io/content-management/front-matter/) there are some more variables that can be used in `hugo.toml`. Please note that an example of the config file is present in the _example-site_ folder.

## Site Params

```toml
baseURL = "https://example.com/"
title = "Salinger Theme"
theme = "salinger"

[params]

# True if the header must appears also in the homepage (default: True)
showHeaderOnHomepage = true

# Google Analytics G-Tag (optional)
googleAnalytics = "G-XX00000"

# True if you want to use Twemoji (optional)
twemoji = true

# Optional text for 404 text.
text404 = "Some text"

# Font Awesome 6 id. Optional, FA4 will be used without any ID provided.
fontawesomekitcode = "123456789"




[params]

author = "John Doe"
description = "I'm a computer engineering student based in Modena, Italy. I like developing and designing random stuffs."
keywords = [ "Portfolio", "developer", "coding", "maker"]

# Google Analytics Tag (optional)
googleAnalytics = "G-12345678"

# True if you want to use Twemoji (optional)
twemoji = true

# Custom rich text for 404 page (optional)
text404 = ""

# Date format (optional)
DateFormat = "Jan 2006"

# If you want a custom icon for the hamburger menu, please put the svg here. 
# Please use 'class="icon w-7 h-7"'!
mainMenuSvg = '''
<svg class="icon w-7 h-7"/>...</svg>
'''
# Insert here your logo svg and the label (optional)
logoSvg = '''
'''
logoLabel = "Salinger Theme"


# display a theme selector in the navBar
mainMenuShowThemes = true

# Homepage settings
showFooterOnHomepage = true # display the footer in the homepage
showHeaderOnHomepage = true # display the navbar/header in the homepage
showSocialOnHomepage = true # display the social icons in the homepage hero
showOnlyFeaturedPost = true # if true, only post with featured = true in the front-matter are displayed in the homepage for each section.

[params.footer]
# Footer copy text. I kindly ask you to leave a link to this theme, but actually the credit can also be changed using the "credit" param.
copy = 'John Doe. <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/" class="link">Some rights reserved.</a>'

# Taxonomies present in the website. These are the ones supported in the meta. (note that are completely optional.)
[taxonomies]
category = "categories"
lang = "langs"
tags = "tags"
tool = "tools"

# Permalinks, of the website (not )
[permalinks]
  '/' = '/:slug/'
  'projects' = '/:slug/'

[[params.social]]
name = "github"
url = "https://github.com/jacksalici/salinger-theme"
icon = "fa-brands fa-github"
featured = true

[Menu]
[[menu.main]]
name = "Projects."
url = "/projects/"
weight = 1

[[menu.main]]
name = "Contact me."
url = "mailto:mail@mail.com"
weight = 2


[[menu.footer]]
name = "Privacy Policy"
url = "/privacy"
weight= 1 
```

## Social links

Social links can be add in the homepage by writing them directly on `hugo.toml`. To deactivate all the links from the homepage you can set the param `showSocialOnHomepage` as false.

```toml
[[params.social]]
name = "email"
icon = "fa fa-envelope" # name of FA icon
featured = true # set True to display the icon in the homepage
```

## Menus

The theme supports 2 menu: the first, `main`, in the navbar and second one in the footer. 

```toml
[Menu]

[[Menu.Main]]
name = "Projects."
url = "/projects/"
weight = 1

[[menu.footer]]
name = "Privacy Policy"
url = "/privacy"
weight= 1 
``` 

## Mandatory configuration
The following configs has to be put in the `hugo.toml` file in order to allow the theme to work properly.

```toml
[module]
[module.hugoVersion]
extended = false
min = "0.112.0"
[[module.mounts]]
source = "assets"
target = "assets"
[[module.mounts]]
source = "hugo_stats.json"
target = "assets/watching/hugo_stats.json"

[build]
writeStats = true
[[build.cachebusters]]
source = "assets/watching/hugo_stats\\.json"
target = "styles\\.css"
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