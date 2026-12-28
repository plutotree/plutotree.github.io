---
title: Using the RIME Input Method
date: 2021-12-15 17:50:00 +0800
tags: [rime]
slug: using-rime-on-pc
---

## Why Switch Input Methods?

Privacy leaks on the internet have always been a hot topic, such as name, phone number, occupation, and school, and further still home address and family members. Have you ever thought about which data product among so many internet products holds the most of your private data? Many people would choose products such as WeChat, Weibo, and Douyin, because they have our social graph, interests, LBS information, daily routines, and so on. None of that is wrong, but have you considered that the input method we use every day may hold even more information than those products? Most input methods today send the words you type to the cloud for suggestions. Imagine analyzing every word you have typed over the years. How much personal information and social information could be obtained? Even analyzing your personality would not be a problem.

## Choose an Open-Source Input Method

[RIME](https://rime.im/) is arguably the best and most powerful open-source input method, with no close second. On top of a unified backend service, it uses different frontends to support Windows, macOS, Android, and Linux, achieving cross-operating-system and cross-device support. On Windows it is called Weasel (小狼毫), on Mac it is Squirrel (鼠须管), and on Linux it is ibus (中州韵). There is also an Android version. This article only covers installation and usage on Windows and Mac. On iOS, if the input method is not granted network permission, security and privacy protection are reliable.

## Installation and Basic Usage

### Installing Weasel on Windows

1. Download [Weasel](https://rime.im/download/) from the official website;

2. After installation, you need to choose an input schema. You can keep only Luna Pinyin. In the skin selection, you can choose a style you like

   ![image-20230206181740122](https://pic-1251468582.file.myqcloud.com/pic/2023/02/06/742201.png)

3. At this point you can type normally, but the output is Traditional Chinese. Press F4 and choose Simplified Chinese;

   ![image-20230206182144701](https://pic-1251468582.file.myqcloud.com/pic/2023/02/06/7edf8d.png)

4. By default, candidates are selected vertically, which may not match common usage habits. You can open the file `weasel.custom.yaml` in the directory `%APPDATA%\Rime` (create it if it does not exist) and add the following content:

   ```yaml
   patch:
     style:
       horizontal: true
   ```

5. After choosing "Redeploy" in the menu, you can see the effect;

### Installing Squirrel on Mac

1. Install RIME. The installation process requires entering a password

   ```bash
   brew install squirrel --cask
   ```

2. Add the input method. In input method management, add the "Squirrel" input method

   ![image-20211215143151253](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/2ac018.webp)

3. At this point you can type normally, but the output is Traditional Chinese and needs to be switched to Simplified Chinese. While typing, press F4 to switch to Simplified Chinese.

   ![image-20211215143850106](https://pic-1251468582.file.myqcloud.com/pic/2021/12/15/1d8811.png)

4. By default, candidates are selected vertically, which may not match common usage habits. Open the file `squirrel.custom.yaml` in the directory `~/Library/Rime` (create it if it does not exist). The content is as follows:

   ```yaml
   patch:
     style:
       horizontal: true
   ```

5. After choosing redeploy, horizontal candidate selection works

   ![image-20211216175250203](https://pic-1251468582.file.myqcloud.com/pic/2021/12/16/7074b9.png)

## Related Rime References

1. [Clover Pinyin input schema: the best Simplified Chinese Pinyin schema based on open-source Rime!](https://github.com/fkxxyz/rime-cloverpinyin)
2. [Rime configuration: Rime Ice | a long-term maintained Simplified Chinese dictionary](https://github.com/iDvel/rime-ice)
3. [Rime Squirrel configuration files (Luna Pinyin, Flypy Shuangpin, Natural Code Shuangpin)](https://github.com/ssnhd/rime)
4. [Personal Rime (Zhongzhouyun) configuration for full Pinyin and Shuangpin](https://github.com/LufsX/rime)
