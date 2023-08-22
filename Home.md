__Salinger__ is a _clean, minimalistic, mobile-first, blazing-fast, fancy_ and _lightweight_ theme for the [Hugo framework](https://gohugo.io).
Born as the theme for [my website (demo)](http://jacksalici.com), it has been completely rebuilt using __Tailwind__ and __DaisyUI__.  

![Screenshot of the homepage](https://github.com/jacksalici/salinger-theme/blob/main/images/tn.jpg)

![LICENSE](https://img.shields.io/badge/license-MIT-blue.svg)
![GitHub tag (with filter)](https://img.shields.io/github/v/tag/jacksalici/salinger-theme?color=yellow)
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/jacksalici/salinger-theme/main)

## TOC

### Front Matter
* [Single Page Configuration](https://github.com/jacksalici/salinger-theme/wiki/Single-Page-Configuration)
* [Global Page Configuration](https://github.com/jacksalici/salinger-theme/wiki/Global-Site-Configuration)

### Layouts
* [Home Page Settings](https://github.com/jacksalici/salinger-theme/wiki/Homepage-Settings)


## Install the theme

0. **Prerequisites**: Please, check to have installed a recent version of _hugo_, _git_, and _npm_.

1. Add the repository to your Hugo Project repository as a submodule: 

    ```bash
    git submodule add https://github.com/jacksalici/salinger-theme.git themes/salinger
    ```

2. Configure your `hugo.toml`. I suggest copying the demo file present in the __example site__ folder. Please note that **some parameters are mandatory** for the theme to work properly.

3. Install the dependencies in the theme folder and the main folder.

    ```bash
    cd themes/salinger
    npm install
    cd ../..
    hugo mod npm pack 
    npm install
    ```

4. You can build your site with `hugo server` and admire the result at `http://localhost:1313/`.

### Update your installation

If you want to get the latest update of the `Salinger` theme please execute this command:

```bash
git submodule update --remote --merge
```

_Please note that during the development of the new version (Jul 23) a rebase has been made and the commit history is not so clean. If you came from the legacy version, updating it can be a bit annoying. I suggest [removing completely](https://gist.github.com/myusuf3/7f645819ded92bda6677) the submodule and adding it again._
