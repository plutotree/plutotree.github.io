---
title: An Introduction to Source Han Fonts
date: 2020-12-04 18:30:00 +0800
tags: [fonts]
slug: source-hans-font-intro
---

Source Han fonts are open-source fonts jointly developed by Adobe and Google, licensed under the SIL Open Font License 1.1, and free for commercial use. Each font family provides 7 weights, and they are designed specifically for Chinese, Japanese, and Korean, or more specifically for mainland China, Hong Kong, Taiwan, Korea, and Japan. There are three families: [Source Han Serif](https://github.com/adobe-fonts/source-han-serif), [Source Han Sans](https://github.com/adobe-fonts/source-han-sans), and [Source Han Mono](https://github.com/adobe-fonts/source-han-mono).

![image-20201204191346712](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/d7b86e.png)

[Adobe](https://github.com/adobe-fonts) and [Google](https://www.google.com/get/noto/help/cjk/) use different naming schemes. I prefer Adobe's naming. Installation here is fairly complicated. There are multiple font formats: OTF, OTC, Super OTC, and Subset OTF, and you also need to distinguish multiple regions. You can refer to the [documentation](https://github.com/adobe-fonts/source-han-sans/raw/release/SourceHanSansReadMe.pdf) on GitHub. Super OTC includes the most complete set of variants, but in general we only need the version with the `SC` suffix. When displaying Simplified Chinese, Traditional Chinese, Japanese, and Korean, there are actually no missing characters. The reason there are so many complicated versions is that different regions write the same character differently. This is true not only for Taiwan and Hong Kong, but Japan also has so-called Japanese-made kanji.

- [Download Source Han Serif Simplified Chinese](https://github.com/adobe-fonts/source-han-serif/releases/download/2.002R/09_SourceHanSerifSC.zip)
- [Download Source Han Sans Simplified Chinese](https://github.com/adobe-fonts/source-han-sans/releases/download/2.004R/SourceHanSansSC.zip)
- [Source Han Mono](https://github.com/adobe-fonts/source-han-mono/releases/download/1.002/SourceHanMono.ttc)

The most convenient installation method is to use scoop. Just run:

```powershell
scoop bucket add nerd-fonts
scoop install nerd-fonts/Source-Han-Serif-SC   
scoop install nerd-fonts/Source-Han-Sans-SC   
scoop install nerd-fonts/Source-Han-Mono-SC  
```

| Chinese name | Adobe English name | Google English name |
| ------------ | ------------------ | ------------------- |
| Source Han Serif | Source Han Serif | Noto Serif CJK     |
| Source Han Sans  | Source Han Sans  | Noto Sans CJK      |
| Source Han Mono  | Source Han Mono  | Noto Sans Mono CJK |

When using the font, note that the referenced font name is **Source Han Sans SC** (**SC** is the abbreviation for Simplified Chinese, corresponding to the common writing style in mainland China). If you use **Source Han Sans**, the Japanese font will be used. The included characters may be incomplete, and some character forms will also differ from the writing we normally use.

- **SC**: Simplified Chinese (China)
- **TC**: Traditional Chinese (Taiwan)
- **HC**: Traditional Chinese (Hong Kong)
- **None**: Japan
- **K**=Korean
