# My Open Guide

A guide made with [Docsify Site Creator](https://docsify-site-creator.hibbittsdesign.org/), shown by [Docsify-This](https://docsify-this.net).

## View it

1. Make sure this repository is public.
2. Open the guide with Docsify-This: [My Open Guide](https://docsify-this.net/?basePath=https://raw.githubusercontent.com/paulhibbitts/test-docsify-site-creator-pages/main&homepage=home.md&sidebar=true&loadSidebar=_sidebar.md&loadNavbar=_navbar.md&pagination=true&searchbox=true&keep-my-place=true&name=My%20Open%20Guide&edit-link=https://github.com/paulhibbitts/test-docsify-site-creator-pages/blob/main/home.md)
3. Share that link with your readers, or add it to your LMS.

## Change its settings in Docsify-This

The settings in its Docsify-This link:

```
basePath=https://raw.githubusercontent.com/paulhibbitts/test-docsify-site-creator-pages/main
homepage=home.md
sidebar=true
loadSidebar=_sidebar.md
loadNavbar=_navbar.md
pagination=true
searchbox=true
keep-my-place=true
name=My%20Open%20Guide
edit-link=https://github.com/paulhibbitts/test-docsify-site-creator-pages/blob/main/home.md
```

To change them, such as its fonts or colors, [open it in the Docsify-This Web Page Builder](https://docsify-this.net/?advanced=true&url-field=https://github.com/paulhibbitts/test-docsify-site-creator-pages/blob/main/home.md&sidebar=true&loadSidebar=true&loadNavbar=true&pagination=true&searchbox=true&keep-my-place=true&name=My%20Open%20Guide&edit-link-checkbox=true) with these settings filled in, then choose **Publish as a Web Page** for its new link (see [Loading Web Page Builder Configurations](https://docsify-this.net/#/?id=loading-web-page-builder-configurations) for how this works).

## Edit it

Each page is a Markdown file. `home.md` is the cover, and each section has a folder with `README.md` (its overview) and a file per page. The sidebar is `_sidebar.md`.

When you want to change a page, open its `.md` file in this repository, choose the pencil (**Edit**), then **Commit changes** – the guide updates within a few minutes.

New to Markdown? [Learn it in 60 seconds](https://commonmark.org/help/), and keep the [Markdown Guide cheat sheet](https://www.markdownguide.org/cheat-sheet/) handy.

To add a page later, add its Markdown file to its section's folder, then a line for it in `_sidebar.md`. A new section is a new folder with its own `README.md`, a card on the cover (`home.md`) and its lines in `_sidebar.md`.

To show Previous/Next at the end of each page, rather than as a bar at the bottom of phone screens, add `&sticky-pagination=false` to the Docsify-This link.

The cover (`images/cover.jpg`) is a placeholder to replace with your own, keeping the same name. For a portrait cover, such as a book cover, change `<div class="guide-cover">` in `home.md` to `<div class="guide-cover guide-cover-portrait">`, so it shows whole.

To add a license later, create `_footer.md` with your license line, such as `This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).`, then add `&loadFooter=_footer.md` to the Docsify-This link, and copy `_footer.md` into each section's folder.

The same pages can be reused elsewhere, such as inside your LMS. For the first page, use https://docsify-this.net/?basePath=https://raw.githubusercontent.com/paulhibbitts/test-docsify-site-creator-pages/main&homepage=getting-started/why-this-guide.md&max-width=100&hide-credits=true – change `getting-started/why-this-guide` for another page. Add it as a link, or in an `<iframe>` as in [Embedding Docsify-This Pages into Other Platforms](https://docsify-this.net/#/?id=embedding-docsify-this-pages-into-other-platforms).

Outgrowing Docsify? The [Grav Docsify Bridge](https://grav-docsify-bridge.hibbittsdesign.org/) moves this guide to Grav, as an Open Publishing Space site.
