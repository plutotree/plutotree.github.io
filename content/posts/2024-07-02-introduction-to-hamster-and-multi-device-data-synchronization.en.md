---
title: "Continuing with Rime: Hamster Input Method on iOS and Multi-Device Data Sync"
date: 2024-07-02 00:31:00 +0800
tags: [rime]
featuredImage: https://pic-1251468582.file.myqcloud.com/pic/2025/04/08/5fef0a.jpg
description: I have been using the Rime input method on Windows and Mac for a while. Recently, as Hamster Input Method became more stable and complete, I finally switched to the Rime family on iPhone as well. Facing a new input method, I started thinking about the choice between shape-based and phonetic codes. In practice, how do you configure and automatically sync data across PC, Mac, and iPhone? Let's continue the Rime tinkering journey.
lightgallery: true
slug: introduction-to-hamster-and-multi-device-data-synchronization
---

<!--more-->

## First look at Hamster Input Method

I have been using the Rime input method on Windows and Mac for a while, but [iRime](https://apps.apple.com/cn/app/id1142623977) on the phone was incomplete and updated infrequently. iOS turns off network permission, which is a safeguard for input-method privacy. Until I recently came across [Hamster Input Method](https://apps.apple.com/cn/app/id6446617683), I found the features already quite complete. It not only includes excellent input schemes such as Rime Ice, but also provides a complete solution for data sync and dictionary updates. This pushed me to finish the last piece of unifying RIME across platforms.

## Getting started with Hamster Input Method

For users who do not want to dig into configuration details, Hamster Input Method is quite beginner-friendly. I chose to keep the 26-key layout so I could migrate my computer configuration seamlessly and avoid relearning a 9-key layout. Having gotten used to T9 input since the Nokia era, I could type quickly with one-handed touch typing, but now it is time to change. Hamster Input Method's swipe settings — up, down, left, and right — greatly expand what a single key can input, making shortcut input extremely convenient. We can easily add numbers and a large set of punctuation marks on a 26-key letter keyboard. Shortcut input (phone numbers, email addresses, license plates, and so on) is really convenient. Compared with the v-mode I used on the computer before, this swipe is just one flick and done. In addition, we can add many system commands such as copy, paste, and cut, as well as switching input schemes.

![image-20240702012911714](https://pic-1251468582.file.myqcloud.com/pic/2024/07/02/389af8.png)

For keyboard configuration, the official docs still need work. Be sure to distinguish characters and symbols; only symbols support Rime processing. Also make sure the "Process with Rime" option is checked.

![image-20240702014340221](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/02bdab.webp)

Aside from keyboard configuration, the other settings are exactly the same as on the PC and can basically reuse the PC configuration. After packing the PC configuration and sending it to the phone, importing it into Hamster Input Method is enough for it to take effect.

## Missing Wubi input

I saw quite a few people in groups still fond of Wubi 86, and I remembered that I was among the earliest generation of Wubi users, until pinyin input methods improved their association features, especially after online suggestion words were introduced. On typing speed for common phrases, Wubi was already at a disadvantage, and I gradually switched to Sogou Pinyin.

Thinking about it, I have not used Wubi for 8 years, which seems a bit of a pity. I started tinkering with Wubi input again, first using Wubi as a reverse lookup. I first wanted to find a Simplified Chinese Wubi single-character code table. Someone recommended [WubiLex](https://github.com/aardio/wubi-lex), which is quite useful and comes with a large Wubi dictionary. I started with Microsoft Wubi's single characters, then found many characters were not supported, such as 羴. Since it was going to be a reverse-lookup dictionary, the dictionary had to be complete. Later I used WubiLex's built-in Wubi single-character table, which looks fairly complete. Now Wubi can be used to reverse-lookup characters I do not recognize, and I can also switch over and type with it when I miss it. I thought Wubi typing was carved into my bones, but I have actually forgotten the rule for the last stroke a bit. Time really does make people forget.

## Talking about Shuangpin again

While researching Wubi, I also looked at other shape-based input methods. The one many people currently recommend is Flypy (Xiaohe Yin-Xing), but I am no longer very interested in new shape-based input. During the process I saw someone say, "Shuangpin is the input method with the highest return on investment. A few hours is enough to get familiar, a few days is enough to catch up to your original pinyin speed, and it benefits you for a lifetime." In theory, Shuangpin can significantly reduce keystrokes and input error rates. Should I spend time learning Shuangpin? I recommend this article: [Making Shuangpin no longer an input method only for a few people](https://sspai.com/post/42667).

There are many Shuangpin schemes. The main difference is whether they use the `;` key. Sogou and Microsoft Shuangpin use `;` to input `ing`, while Ziranma and Xiaohe do not use `;`. I prefer the latter. Xiaohe made some improvements on top of Ziranma, even though many of those improvements involve the author's own factors. I spent about ten minutes on typing practice and found I remembered nothing, but I downloaded a key-layout image and put it on the desktop, and I will still try later. I also recommend this [online Shuangpin practice](https://api.ihint.me/shuang/) site, which provides online practice for various Shuangpin schemes, plus a mini program.

![image-20240702224244991](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/182267.webp "Online Shuangpin practice")

I also found a [Shuangpin scheme evaluation](https://macroxue.github.io/shuangpin/eval.html) tool. It estimates typing time based on the fingers, positions, and process of keystrokes, scores the scheme, and provides optimization suggestions. In theory, we could design the most efficient Shuangpin input method from the data. ![image-20240702225206097](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/ac2f2a.webp "Shuangpin scheme evaluation tool")

After comparing different Shuangpin schemes, I found that the differences among mainstream schemes are not large, from 114.9 to 123.6, less than 10%. Looking at the data simply, compared with full pinyin there is probably about a 20%–30% speed gain. But "Flying Cat" and "Shuffled optimization" are far ahead in score. Why is that?

| Shuangpin scheme | Score |
| -------- | ----- |
| Pinyin Jiajia | 123.6 |
| National Standard Shuangpin | 119.9 |
| Xiaohe Shuangpin | 118.8 |
| Microsoft     | 117.9 |
| Ziranma   | 116.6 |
| Unispim     | 126.5 |
| Intelligent ABC | 114.9 |
| Daniu     | 131   |
| Flying Cat     | 174.5 |
| Full pinyin     | 93.3  |
| Shuffled optimization | 182.2 |

Let's first look at the key-layout images for "Flying Cat" and "Shuffled optimization." Can you see the obvious difference from other Shuangpin input methods? Their initials are shuffled, so you not only need to remember the finals, you also have to relearn the initials. With that, input speed can rise another 30% over other Shuangpin methods. "Flying Cat" also has another feature: some pinyin can be entered with multiple keys, the so-called "flying keys." For example, `sh` can be entered with either `N` or `A`; you use whichever finger is more convenient, a bit like pressing `Shift`. If you type a letter with your left hand, you press the right `Shift` with your right hand, and vice versa. I estimate quite a few people do not follow this basic typing convention. Personally I still follow it most of the time.

![image-20240702230905969](https://pic-1251468582.file.myqcloud.com/pic/2024/07/02/72561e.png "Flying Cat key layout")

![image-20240702230921266](https://pic-1251468582.file.myqcloud.com/pic/2024/07/02/cd486b.png "Shuffled optimization key layout")

There is very little material about "Flying Cat" online. [This post](https://tieba.baidu.com/p/4676554242?pn=1) is the original the author published in 2016. The keys really were computed by a program, but there has been little new content since. There is no other material on GitHub either, only [this one](https://github.com/zebats/flying-cat-rime?tab=readme-ov-file) that describes Flying Cat configuration in Rime. Below are screenshots from the author's article.

![img](https://pic-1251468582.file.myqcloud.com/pic/2024/07/02/d4ce20.jpg)

![img](https://pic-1251468582.file.myqcloud.com/pic/2024/07/02/abd4a7.jpg)

![img](https://pic-1251468582.file.myqcloud.com/pic/2024/07/02/091564.jpg)

## Multi-device data sync

The data we need to sync can be divided into several kinds:

1. Configuration yaml files;
2. Dictionary yaml files;
3. User input dictionaries, saved in userdb format;

Let's first look at the sync approach for the first two kinds. The source of this data is maintained in a Git repository.

```mermaid
graph LR

A["Git repository"]
B["iPhone local data directory"]
C["Mac local data directory"]
D["iCloud data directory"]
E["Windows local data directory"]

A--script-->C
A--script-->D--Hamster Deploy-->B
A--script-->E
```

Now look at the sync approach for user dictionaries. The source of this data is the local data on each input device. After a sync, each device writes its own data to a specified directory on the Weiyun sync drive, and also reads other devices' user dictionaries and merges them.

```mermaid
graph TB

A["Weiyun sync drive"]
B["Mac"]
C["iPhone"]
D["Windows"]
E["iCloud sync directory"]

A<--sync-->B
A<--sync-->D
C<--sync-->E<--dictionaries-->A
```

The related script operations on Mac and Windows are maintained in uTools' shortcut command plugin, with scheduled execution enabled. On the phone, they run on a schedule through iPhone Shortcuts. The source dictionaries are updated on a schedule through GitHub Workflow, so the whole flow no longer needs manual intervention.
