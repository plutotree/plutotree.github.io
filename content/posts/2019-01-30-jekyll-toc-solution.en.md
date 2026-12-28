---
title: Several Ways to Auto-Generate a Table of Contents in Jekyll
date: 2019-01-30 13:00:00 +0800
tags: [jekyll]
slug: jekyll-toc-solution
---

Jekyll's `kramdown` does not support the `[TOC]` way of auto-generating a table of contents. As far as I know, there are several approaches:

1. Add the following tag in the body. The advantage of this approach is that no extra configuration is needed, and GitHub Pages supports it by default. The disadvantage is that the format does not look elegant, it does not comply with the [markdownlint](https://github.com/DavidAnson/markdownlint) spec, and it causes a pile of lint warnings under the markdownlint plugin in Visual Studio Code;

   ```markdown
   - TOC
     {:toc}
   ```

2. Use the [`jekyll-toc` plugin](https://github.com/toshimaru/jekyll-toc). This approach is more elegant and does not break the Markdown source file. The disadvantage is that GitHub Pages does not support custom plugins;

   - Add a line `gem 'jekyll-toc'` in the site's `Gemfile`, then run `bundle install`
   - Add the plugin in the site's `_config.yml`:

     ```markdown
     plugins:

     - jekyll-toc
     ```

   - Add `toc: true` in the front matter of your Markdown file;

3. Use the [jekyll-toc](https://github.com/allejo/jekyll-toc) solution. This is currently the recommended approach under GitHub Pages;

   - Download the `toc.html` file and put it in the `_includes` directory;
   - In the `html` used under `_layouts`, add a line `% include toc.html html=content %` before `content` (need to add `{ }` before and after)
