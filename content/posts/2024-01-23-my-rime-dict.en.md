---
title: Notes on My RIME Dictionaries
date: 2024-01-23 18:00:00 +0800
tags: [rime]
featuredImage: https://pic-1251468582.file.myqcloud.com/pic/2025/04/11/BfbxR8.jpg
description: The advantage of an open-source input method is that you can customize your own input scheme, choose the dictionaries you like, and even generate specialized dictionaries programmatically. This article describes the dictionary sources I use and the update workflow.
slug: my-rime-dict
---

<!--more-->

The basic dictionaries I first used came from [ssnhd/rime](https://github.com/ssnhd/rime). Here is its dictionary introduction:

![img](https://pic-1251468582.file.myqcloud.com/pic/2024/01/23/63c9cf)

I mainly used these dictionaries:

- `luna_pinyin.dict.yaml`: the default character table, with some words, 70,000 entries in total;
- `luna_pinyin.sogou.dict.yaml`: sourced from a Sogou dictionary, 1.05 million entries in total;
- `easy_en.dict.yaml`: an English dictionary, 110,000 entries in total;

I also used several dictionaries I maintain myself:

- A stock name list: I pull A-share stock names with the [Tushare](https://tushare.pro/) API and generate a dictionary, 5,000 entries in total;
- My Sogou custom dictionary, exported from Sogou and then manually pruned, 3,000 entries in total;
- A dictionary I maintain by hand, 100 entries in total;

This set of dictionaries had several problems:

1. The dictionaries lacked ongoing updates and maintenance;
2. This million-entry Sogou dictionary was of low quality and was not Sogou's built-in dictionary;
3. It was based on Traditional Chinese, even though that matches RIME's approach;

I recently found two fairly good Simplified Chinese dictionaries: [Clover Pinyin](https://github.com/fkxxyz/rime-cloverpinyin) and [Rime Ice](https://github.com/iDvel/rime-ice). Rime Ice has 6K stars, is updated fairly promptly, and provides fairly complete features. Here is a feature demo:

![demo](https://pic-1251468582.file.myqcloud.com/pic/2024/01/23/92f3d3.webp)

The author also clearly states that he will maintain several dictionaries long term:

- `8105` character table.
- `base` base dictionary.
- `ext` extended dictionary, a small dictionary.
- `tencent` extended dictionary, a large dictionary.
- Emoji

Rime Ice uses a lot of `lua` scripts to implement features. I am not quoting the whole setup here; I only plan to quote the dictionaries. During deployment, though, I found that Weasel stayed in a loading state. After trying things, I found the problem happened when loading the large Tencent dictionary. Searching [GitHub](https://github.com/rime/weasel/issues/953) showed that turning off the `use_preset_vocabulary` setting solves the problem.

The external dictionaries I currently use keep four Chinese dictionaries from Rime Ice:

- `cn_dicts/8105`     # Character table
- `cn_dicts/base`     # Base dictionary
- `cn_dicts/ext`      # Extended dictionary
- `cn_dicts/tencent`  # Tencent dictionary
