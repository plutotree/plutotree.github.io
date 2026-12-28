---
title: Using Baidu Analytics in Jekyll
date: 2019-02-01 15:30:00 +0800
tags: [jekyll]
slug: using-baidu-analytics-in-jekyll
---

> Tencent Analytics has been shut down. See the last section for adding Baidu Analytics.

## Steps

Adding Tencent Analytics is very simple and takes only 2 steps:

1. Create a project on [Tencent Analytics](https://ta.qq.com/) to get a snippet of code like this:

   ```javascript
   <script
     type="text/javascript"
     src="http://tajs.qq.com/stats?sId=66171907"
     charset="UTF-8"
   ></script>
   ```

2. Add a line at the end of `_includes/footer.html` (if the file does not exist, you can copy it from the template) and paste the code above. After that, the site can collect analytics as usual;

[Baidu Analytics](https://tongji.baidu.com) works in a similar way. If you want to include it in the header, you can put it in `_includes/head.html`.

Local debugging will also report analytics. If you do not want that, you need to add a condition. Here we use the `jekyll.environment` variable. When GitHub Pages publishes the site, this variable is set to `production`. Locally, if the variable is not set, the script is not included. Note that the `%` in the code needs the corresponding `{` and `}` (they are not added directly here because Jekyll would process them automatically)

```javascript
%- if jekyll.environment == 'production' -%
  <script type="text/javascript" src="http://tajs.qq.com/stats?sId=66171907" charset="UTF-8"></script>
%- endif -%
```

If you want to verify this temporarily while debugging, you can specify the environment variable and run something like this:

```bash
JEKYLL_ENV=production bundle exec jekyll serve
```

Going further, you can also add a configuration option to control whether Tencent Analytics or Baidu Analytics is enabled. Add a line `tencent_analytics: 1` in `_config.yml`, then change the condition in `_includes/footer.html` to

```javascript
%- if jekyll.environment == 'production' and site.tencent_analytics == 1 -%
```

## Update

Tencent Analytics was scheduled to shut down on December 31, 2020, and the Tencent Mobile Analytics mentioned here was also scheduled to shut down in March 2021, so Tencent Analytics had to be abandoned.

![image-20201203214147198](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/49ed9a.png)

The only option left was to switch to [Baidu Analytics](https://tongji.baidu.com/sc-web). The Baidu Analytics JS looks a bit complicated, so just copy it for now.

```javascript
<script>
var _hmt = _hmt || [];
(function() {
  var hm = document.createElement("script");
  hm.src = "https://hm.baidu.com/hm.js?xxxxxx";
  var s = document.getElementsByTagName("script")[0];
  s.parentNode.insertBefore(hm, s);
})();
</script>

```
