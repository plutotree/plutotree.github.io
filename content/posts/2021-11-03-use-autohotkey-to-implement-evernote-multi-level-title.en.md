---
title: Multi-level Headings in Evernote with AutoHotkey
date: 2021-11-03 11:32:25 +0800
tags: [autohotkey, evernote]
slug: use-autohotkey-to-implement-evernote-multi-level-title
---

I never understood why the international version of Evernote still does not support multi-level headings. That is almost a missing basic feature. Most online solutions use `autohotkey`. The usual helper function looks like this:

![image-20211103193322072](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/baca97.png)

There is no good way to set line spacing here, and the style looks poor. Today I found a [script](https://www.autohotkey.com/boards/viewtopic.php?t=80706) that works directly on the clipboard. Then I realized we can insert HTML tags such as `<h1></h1>` to create headings, because Evernote itself supports those tags.

Here is the AutoHotkey code:

![image-20211103193531372](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/2ac5a0.png)

One issue is that `ClipWait` does not seem to take effect. Without a following `Sleep`, paste can fail randomly. So this approach is not perfect and only barely usable. If you need it, you can [download the script](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/20dd72.ahk).

The result looks like this (the numbers were added manually):

![image-20211103195545338](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/f48336.png)
