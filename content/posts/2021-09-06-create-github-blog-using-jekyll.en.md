---
title: Using Jekyll on GitHub Pages
date: 2021-09-06 15:30:00 +0800
tags: [jekyll]
slug: create-github-blog-using-jekyll
---

There are already many articles on using Jekyll with GitHub Pages. This note only outlines the overall flow:

- Clone the Git repository
- Edit Markdown locally
- Start Jekyll locally and check the posts
- Commit with Git
- Wait for the site to update

1. Choose a Jekyll template, or use this site directly (remember to delete the `_posts` and `raw` directories)

   ```bash
   git clone "https://github.com/plutotree/plutotree.github.io.git"
   cd plutotree.github.io
   ```

2. Install the required dependencies and start Jekyll

   ```bash
   # Install Ruby instead of using the bundled version
   brew install ruby@2.7
   export PATH="/opt/homebrew/opt/ruby@2.7/bin:$PATH" >> ~/.zshrc
   source ~/.zshrc

   # Use Bundler to manage gems
   gem install bundler
   bundle install

   # Start Jekyll
   bundle exec jekyll serve
   ```

- Why Ruby 2.7

  According to [GitHub Pages dependency versions](https://pages.github.com/versions/), the supported Ruby version is 2.7.3.
