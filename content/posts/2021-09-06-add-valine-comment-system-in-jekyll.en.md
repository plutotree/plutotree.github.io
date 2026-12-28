---
title: Using the Valine Comment System in Jekyll
date: 2021-09-06 17:30:00 +0800
tags: [jekyll, valine]
slug: add-valine-comment-system-in-jekyll
---

> I recently found that comments could not be displayed, with a message that AV-related definitions could not be found. I removed `av-min.js` and the `AV` field definitions. It seems the new version changed the implementation and now references `av-min.js` internally.

How can a blog go without a comment system? I had never found one I was satisfied with: some were blocked in China, some lacked updates and maintenance, some were too complicated, and so on. Today I found a comment system that looks pretty good: [Valine](https://valine.js.org/), a fast, simple, and efficient backend-free comment system whose storage is based on LeanCloud. The official [docs](https://valine.js.org/jekyll.html) provide a Jekyll example, which I imported directly.

First follow the instructions [here](https://valine.js.org/quickstart.html#%E8%8E%B7%E5%8F%96APP-ID-%E5%92%8C-APP-Key) to register on LeanCloud and create a new application. By the way, regulation is strict now: real-name registration is required, and you also need to scan with Alipay for verification.

Then just modify the Jekyll content (the content below is copied from the author's blog; you can also define variables according to your own habits):

1. Modify `default.html` and add the following content before `footer.html`

   ```html
   {% if site.data.social.valine_comment.enable and page.comments == true %}
   <div id="comments"></div>
   {% endif %} {% include scripts.html %}
   ```

2. Modify `_includes/head.html` and add the following content in a suitable place

   ```html
   <!-- Valine Comment -->
   {% if site.data.social.valine_comment.enable and page.comments == true %}
   <script src="//unpkg.com/valine/dist/Valine.min.js"></script>
   {% endif %}
   ```

3. Add a new file `valine_comments.html` under `_includes`

   ```html
   <script>
     new Valine({
       el: "#comments",
       app_id: "Your LeanCloud Appid",
       app_key: "Your Leancloud Appkey",
       placeholder: "{{ site.data.social.valine_comment.placeholder }}",
     });
   </script>
   ```

4. Add a new file `scripts.html` under `_includes` (you need to manually add `%` after `{` and before `}`)

   ```html
   { if page.comments }{ include valine_comments.html }{ endif }
   ```

5. Add a new file `social.yml` under `_data`

   ```yaml
   valine_comment:
     enable: true
     leancloud_appid: Your Leancloud Appid
     leancloud_appkey: Your Leancloud appkey
     placeholder: just go go
   ```

6. Add `comments: true` to the front matter of your posts

I also found another comment system based on Valine called [Waline](https://github.com/walinejs/waline). It has a complete set of features; I can look into it later when I have time.
