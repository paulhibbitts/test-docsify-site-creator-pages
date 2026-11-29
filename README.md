# My Open Guide

A guide made with [Docsify Site Creator](https://docsify-site-creator.hibbittsdesign.org/), shown by [Docsify-This](https://docsify-this.net).

## View it

1. Make sure this repository is public.
2. Open the guide with Docsify-This: [My Open Guide](https://docsify-this.net/?basePath=https://raw.githubusercontent.com/paulhibbitts/test-docsify-site-creator-pages/main&homepage=home.md&sidebar=true&loadSidebar=_sidebar.md&loadNavbar=_navbar.md&loadFooter=_footer.md&pagination=true&searchbox=true&dark-mode=auto&name=My%20Open%20Guide)
3. Share that link with your readers, or add it to your LMS.

## Change its settings

The settings in its Docsify-This link:

```
basePath=https://raw.githubusercontent.com/paulhibbitts/test-docsify-site-creator-pages/main
homepage=home.md
sidebar=true
loadSidebar=_sidebar.md
loadNavbar=_navbar.md
loadFooter=_footer.md
pagination=true
searchbox=true
dark-mode=auto
name=My%20Open%20Guide
```

To change them, such as its fonts or colours, [open it in the Docsify-This Web Page Builder](https://docsify-this.net/?advanced=true&url-field=https://github.com/paulhibbitts/test-docsify-site-creator-pages/blob/main/home.md&sidebar=true&loadSidebar=true&loadNavbar=true&loadFooter=true&pagination=true&searchbox=true&dark-mode=auto&name=My%20Open%20Guide) with these settings filled in, then choose **Publish as a Web Page** for its new link.

## Edit it

Each page is a Markdown file. `home.md` is the cover, and each section has a folder with `README.md` (its overview) and a file per page. The sidebar is `_sidebar.md`.

To change a page, open its `.md` file in this repository, choose the pencil (**Edit**), then **Commit changes** – the guide updates within a few minutes.

To add a page later, add its Markdown file to its section's folder, then a line for it in `_sidebar.md`. A new section is a new folder with its own `README.md`, a card on the cover (`home.md`) and its lines in `_sidebar.md`.

The cover (`images/cover.jpg`) is a placeholder to replace with your own, keeping the same name. For a portrait cover, such as a book cover, change `<div class="guide-cover">` in `home.md` to `<div class="guide-cover guide-cover-portrait">`, so it shows whole.
