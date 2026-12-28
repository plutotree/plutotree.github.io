---
title: Changing Fonts in Typora
date: 2024-01-22 18:00:00 +0800
tags: [typora]
slug: modify-typora-font
---

I have been using Typora since its early beta versions, and more people now treat it as the best Markdown editor. By default, though, it uses SimSun on Windows, which does not look great. We can switch to a better-looking font. The Chinese punctuation in Microsoft YaHei is what I dislike most, and it is even hard to tell some marks apart. I prefer Source Han Sans.

![image-20240122190421116](https://pic-1251468582.file.myqcloud.com/pic/2024/01/22/c47fcf.png)

Open the theme folder from Typora's settings page, then create an `xx.user.css` file (`xx` is your theme name). For example, if the theme is GitHub, create `github.user.css` with the following content:

```css
body {
    font-family: "Source Han Sans SC", "Microsoft Yahei";
}

header, .context-menu, .megamenu-content, footer{
    font-family: "Source Han Sans SC", "Microsoft Yahei";
}

.md-fences, tt, code {
    font-family: Consolas;
}

```

This changes the body font to Source Han Sans and Microsoft YaHei, and the code font to `Consolas`. For an introduction to Source Han fonts, see the earlier [article](/2020-12-04/source-hans-font-intro.html). Restart Typora, or switch to another theme and back, for the change to take effect. I recently installed Windows 11 and switched common apps to dark mode, so Typora now uses the official Night theme.

One more note: you can get the real `font-family` name from a font inspection tool. The Windows font settings page shows the Chinese family name, which did not work in my tests.
