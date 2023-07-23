
# Page config

```markdown
---
# the title that appears on the single page
title: "example title"

# optional: if provided appears on the home page instead of the title
description: "this is and example description longer that the title."


date: 2021-03-17T22:00:00Z
slug: "website-page-cool"

# optional: to display toc on bigger screens (toc on smartphones isn't supported yet)
toc: true
---
```

# Taxonomy  


E.g.: you want use the categories and tags taxonomies.

In the config file:

```toml
[taxonomies]
	tag = "tags"
	category = "categories"
```

In each article:

```markdown
categories: ["cat1"]
tags: ["tag1", "..."]
```