---
title: Replacing 7-Zip with Bandizip on Windows
date: 2023-03-02 12:20:00 +0800
tags: [bandizip]
categories: [Software]
slug: bandizip-as-zip-app-on-windows
---

On Windows I have long used 7-Zip as my only archive tool, but extraction has always had a nagging problem: extracting directly into the current folder can dump a pile of loose files, while extracting into a folder with the same name can add an extra, useless directory. The reason is that some archives contain a root folder and some do not. In practice I usually chose the second option, since an extra folder is still better than cleaning up scattered files. The fix is simple: offer so-called "smart extract." It probably takes only a few lines of code, and I never understood why 7-Zip never supported it.

Today I saw a [post](https://www.v2ex.com/t/866229?p=2) complaining that Bandizip's China reseller would not issue a refund, and I started looking for a tool that supports "smart extract." I checked [which compression software is best on Windows](https://www.v2ex.com/t/862733). The most recommended, in order, were 7-Zip (18 votes), WinRAR (16 votes), Bandizip (16 votes), and 360 Zip (8 votes). I have never liked WinRAR historically, so I went with Bandizip.

Here are Bandizip's advantages:

1. Most importantly, it supports smart extract, and you can run it from the first-level context menu, the second-level menu, or a double-click. After smart extract, it can also open the extracted folder and delete the archive.

   ![bandizip](https://pic-1251468582.file.myqcloud.com/pic/2023/03/02/33d78e.gif)

2. It supports previewing files from the context menu, which is also quite useful, though I still folded that into the second-level menu.

   ![bandizip2](https://pic-1251468582.file.myqcloud.com/pic/2023/03/02/9420a5.gif)

3. It offers thorough settings, such as custom archive names, whether deleted archives go to the Recycle Bin, whether context-menu icons are shown, and **support for backing up and importing configuration**, among others.

4. Another important point: Bandizip is not open-source software, and some features require payment. Fortunately it is not a predatory subscription. A one-time payment of $30 or ¥199 unlocks Professional features, including ad removal, in-archive image preview, archive repair, plus a password manager and malware scanning. The last two are not really related to compression; you could also see them as the author being generous and throwing in extra capabilities. I do not need Professional yet, so I will use it for a while and see.

   ![image-20230302121805838](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/69290c.webp)

I also looked into those paid features:

1. Password manager: passwords are stored in the registry. If you set a master password, the stored value is encrypted; if you forget the master password, resetting can only wipe all password data. This is still quite far from a real password manager. The registry is not that reliable, and the official site also says not to rely on the password manager completely.

1. Malware scanning inside archives: at first I thought they had built their own security scanner, and I wondered whether the cost would be too high. After reading the docs I learned that Windows provides a common interface standard, the Antimalware Scan Interface (AMSI), so antivirus capabilities can be inherited by other products. Not only the built-in `Windows Defender` supports `AMSI`, but also `Kaspersky`, `McAfee`, and others. The description I saw said Tencent PC Manager does not support `AMSI`, which is a bit disappointing — domestic products still lack an open mindset.

  ![image-20230302152033900](https://pic-1251468582.file.myqcloud.com/pic/2023/03/02/a61462.png)

1. Password recovery: this is basically brute force, and the official site helpfully provides estimated times.

  ![image-20230302152243495](https://pic-1251468582.file.myqcloud.com/pic/2023/03/02/608d84.png)

1. In-archive image preview: this is quite practical for people who need it; I personally do not seem to.

1. Archive repair: there is no very clear explanation. I suspect it is only simple handling based on the standard file format, since they also would not guarantee the repair success rate.
