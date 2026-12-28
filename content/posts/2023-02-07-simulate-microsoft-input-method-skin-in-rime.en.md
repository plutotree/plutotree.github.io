---
title: A Weasel Skin That Closely Imitates the Microsoft Input Method
date: 2023-02-07 17:30:00 +0800
tags: [rime, weasel]
slug: simulate-microsoft-input-method-skin-in-rime
---

For an input method, the skin is very important. Setting one that feels comfortable can improve the typing experience quite a bit. After all, most of us are not designers, so we can simply borrow the skin look of a mature input method. Here we use Microsoft Pinyin as the reference. As the built-in input method on Windows, Microsoft's design quality is still trustworthy.

## Effect Comparison

First, look at the effect. This is the Microsoft Pinyin input method built into Windows

![image-20230207152007275](https://pic-1251468582.file.myqcloud.com/pic/2023/02/07/210a5e.png)

This is the Weasel imitation. It should be about 99% similar.

![image-20230207160021058](https://pic-1251468582.file.myqcloud.com/pic/2023/02/07/5d9de1.png)

## Skin Color Settings

The [official site](https://github.com/rime/home/wiki/CustomizationGuide#%E4%B8%80%E4%BE%8B%E5%AE%9A%E8%A3%BD%E5%B0%8F%E7%8B%BC%E6%AF%AB%E9%85%8D%E8%89%B2%E6%96%B9%E6%A1%88) gives a fairly clear explanation of color style configuration, and also provides a convenient [online tool](https://bennyyip.github.io/Rime-See-Me/) for generating the configuration. We just need to use a color picker to get the related colors from Microsoft Pinyin and fill them in (the built-in Paint tool works).

![img](https://pic-1251468582.file.myqcloud.com/pic/2023/02/07/f711c9)

![image-20230207160813197](https://pic-1251468582.file.myqcloud.com/pic/2023/02/07/aa4b39.png)

Just fill the related content into the configuration file `weasel.custom.yaml`.

## Style Settings

This part may be a bit more complicated, so I will not introduce it in detail here. Combined with the skin settings, the content of `weasel.custom.yaml` now looks like this:

```yaml
patch:
  preset_color_schemes:
    microsoft_sim:
      name: 仿微软输入法
      author: plutotree
      back_color: 0xF4F4F4
      border_color: 0xDCDCDC
      text_color: 0x000000
      hilited_text_color: 0xF4F4F4
      hilited_back_color: 0xFFD8A6
      hilited_candidate_text_color: 0x000000
      hilited_candidate_back_color: 0xFFD8A6
      candidate_text_color: 0x000000
      comment_text_color: 0x888888

  style:
    color_scheme: microsoft_sim
    label_format: "%s"
    font_face: "微软雅黑"
    font_point: 14
    horizontal: true
    inline_preedit: true
    layout:
      min_width: 160
      min_height: 0
      border_width: 1
      border_height: 1
      margin_x: 12
      margin_y: 12
      spacing: 10
      candidate_spacing: 24
      hilite_spacing: 8
      hilite_padding: 12
      round_corner: 0
```

In addition, the number of candidates is set in the file `default.custom.yaml`. If you want to change it to 7, the same as Microsoft Pinyin, you can fill it in like this.

```yaml
patch:
  menu:
    page_size: 7
```

One thing to note is that the `patch` field content must be merged with the existing content. You cannot add a new `patch` field.
