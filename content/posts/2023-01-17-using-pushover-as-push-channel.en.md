---
title: Switching from Pushbullet to Pushover as a Notification Tool
date: 2023-01-17 16:30:00 +0800
tags: [pushover, pushbullet]
slug: using-pushover-as-push-channel
---

## Background

I used to use Pushbullet as a message push service, and occasionally as a cross-platform sharing tool. A few days ago I found that my Bitwarden site suddenly stopped working properly. I thought I still needed to add automatic page monitoring and message push. That was when I discovered that Pushbullet does not support iOS (I had switched back to an iPhone as my main phone a few months earlier). Was this not pushing me away from Pushbullet? After a rough search, besides Pushover there did not seem to be many good options.

## Pushbullet vs. Pushover

### Supported Platforms

|         | Pushbullet | Pushover |
| ------- | ---------- | -------- |
| iOS     | -          | Supported |
| Android | Supported  | Supported |
| Browser | Supported  | Supported |
| Windows | Supported  | -        |

### Cost Comparison

- Pushover:
  - Offers a 30-day trial, after which usage requires payment;
  - For individual users, 5 USD per platform (one-time fee), with no limit on the number of devices;
- Pushbullet
  - Provides 500 free messages per month; beyond that you need to upgrade to Pro;
  - Subscription-based, 4.99 USD per month (3.33 USD per month if billed annually);

### Other Notes

- Pushover provides fairly rich push-related options, including custom icons, custom sounds, URL redirects, and priority settings;
- Pushbullet provides channel-based push, and channels can be opened for other users to subscribe to. Pushbullet also provides **file sending**, information sharing between devices, SMS copying, and similar capabilities;

### Summary

- Pushover is a fairly pure message push service. Its capability is mainly this, and only this. If you need to send message alerts to your phone, it should be the best choice;
- Pushbullet does not support iOS, which is actually a bit surprising. Native Windows support can be missing, but how can it not support iPhone?
- Besides sending messages, Pushbullet's sharing between devices is very useful. For a while I treated it as my preferred product for transferring text and files between my phone (Android) and computer (Mac). Of course, if you use an iPhone and a Mac, AirDrop is naturally the default.
- Pushbullet's channel and subscription capabilities also provide a community-like feature. You can run your own channel, keep growing followers, and then send ads.

## Similar Software in China

Based on comments on the Zhihu post ["Are there any message push apps in China similar to Pushover and PushBullet?"](https://www.zhihu.com/question/36023349), I looked into some of the products mentioned there.

### [ServerChan](https://sct.ftqq.com/)

The first version depended on WeChat messages. The second version can support multiple channels. Enterprise WeChat and [PushDeer](https://github.com/easychen/pushdeer) are recommended. Besides complete message push capabilities, PushDeer can also support a self-hosted server. ServerChan is currently in operation and growing well, and it has started building its own push ecosystem. The following is copied from the official website.

- [ServerChan Turbo](https://sct.ftqq.com/): an online service that supports multiple channels such as Enterprise WeChat, WeChat Official Accounts, DingTalk, and Feishu group bots. No setup is required, and there is a free daily quota
- [WecomChan](https://github.com/easychen/wecomchan): a message push function and online service solution that pushes messages to WeChat through Enterprise WeChat. It is open source and free, and can be self-hosted. It supports multiple languages.
- [PushDeer](https://github.com/easychen/pushdeer): an open-source push solution that can be self-hosted and does not require installing an app. It also provides a fallback that uses an installed app for older systems or systems without Quick Apps. It can serve as a ServerChan channel, and all software and plugins that support ServerChan can integrate PushDeer directly.

Free users can send only 5 messages a day, and only the title is shown (basically not very usable). The paid price is 8 CNY per month or 39 CNY per year (about 3.5 CNY per month). Still, the capabilities and roadmap look decent. If I have time, I will try it in depth and compare PushDeer with Pushover.

### [MiaoTixing](https://miaotixing.com/)

The previously recommended approach was based on WeChat Official Account message replies, which required the user to send a message within 48 hours. I do not think that is practical. Template messages can solve this to some extent, but there have also been rumors recently that WeChat template messages would be taken offline. It also supports SMS and phone call alerts (paid, of course). I see that it now also supports Android app and iMessage alerts. I have not looked into the details, but the website looks really ugly, which makes one doubt how well it can work.

[ServerFan](https://letserver.run/)

Its introduction is "the server sends notification messages to WeChat, or you control your server with WeChat." From that sentence you can also see that the positioning is actually different. Its starting point should be controlling a server through WeChat, so an agent must be installed on the server. I will not go into detail here.
