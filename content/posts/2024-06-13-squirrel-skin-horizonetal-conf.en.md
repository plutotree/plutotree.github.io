---
title: Squirrel Candidate Layout After the Horizontal Option Change
date: 2024-06-13 00:30:00 +0800
tags: [rime, squirrel]
slug: squirrel-skin-horizonetal-conf
---

After a recent Squirrel upgrade, the candidate list became vertical. I had not changed any local settings, so the new version likely dropped compatibility with `style/horizontal`. The release notes confirmed that. This note records how the two layout options look in different combinations. In most cases, setting `candidate_list_layout: linear` is enough.

- candidate_list_layout: linear
- text_orientation: vertical

![261fde](https://pic-1251468582.file.myqcloud.com/pic/2024/06/13/261fde.png)

- candidate_list_layout: linear
- text_orientation: horizontal

![1ce68f](https://pic-1251468582.file.myqcloud.com/pic/2024/06/13/1ce68f.png)

- candidate_list_layout: stacked
- text_orientation: horizontal

![d459fa](https://pic-1251468582.file.myqcloud.com/pic/2024/06/13/d459fa.png)

- candidate_list_layout: stacked
- text_orientation: vertical

![f74978](https://pic-1251468582.file.myqcloud.com/pic/2024/06/13/f74978.png)
