---
title: From Alerts to IFTTT
date: 2023-02-14 18:30:00 +0800
tags: [ifttt]
slug: from-monitor-to-ifttt-intro
---

## Starting from Tencent Cloud Alerts

Since I changed the CVM traffic billing mode on Tencent Cloud from "bill by bandwidth" to "bill by traffic," I have always worried that a sudden `DDOS` attack, or even a casually written script, could make my traffic costs surge in a short time. The current bandwidth cap is `10Mbps`. If I were attacked for 7 days, the total traffic would be about `10*86400*7/8=756000` MB (about 756 GB), and the actual cost would be that amount times the traffic unit price. What if I were attacked for 3 months without noticing? I do not have that much money in my account. Service would probably have been stopped already, and then I would have noticed.

To keep losses from growing, we need a complete monitoring system and notification system. Fortunately, the monitoring system Tencent Cloud provides is fairly complete. Besides traditional email, SMS, and phone calls (paid), it also supports Enterprise WeChat, DingTalk, Feishu, and Slack (these are Tencent adapting to their protocols). It can also support WeChat Official Accounts (which can be seen as a special internal privilege of Tencent), as well as custom callback services.

![push_flow1.drawio](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/cd6b7c.svg)

By comparison, Synology's notification system is weaker. It supports email, SMS (third-party), Synology Manager push, and custom callback services. Some website monitoring can only rely on Pushover.

![push_flow2.drawio](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/694702.svg)

There may be various other alert notifications in the future. I wondered whether these could be managed in one place and extended fairly easily.

![push_flow3.drawio](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/e9f65f.svg)

If we take one more step outward, it is not only alerts. It could also be various other events. Ha, that starts to feel a bit like IFTTT.

![push_flow4.drawio](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/4b3b1d.svg)

## The Current State of IFTTT

With that in mind, I searched for the [current state](https://www.jianshu.com/p/a0239b1cd3ff) of `IFTTT` in China, and the result was pretty bleak. Look at these names. They are all knockoffs, but how is it that none of them remain? Most of these articles are still from 2015. In recent years, almost no one even talks about `IFTTT`.

- [If So (如果是)](https://www.ruguoshi.com)
- [If Cloud (如果云)](https://www.ruguoyun.com)
- [If Then (如果就)](https://www.ruguojiu.com)
- [Suppose Then (假如就)](https://www.jiarujiu.com)
- [Once Then (一旦就)](https://yidanjiu.com)

At the same time, I also searched for the development of `IFTTT` overseas and found that [`Integromat`](https://www.integromat.com/) has already come up with new tricks. Look at the flowchart below. After receiving an email, a row is inserted into a spreadsheet, then attachments are processed: images are posted to Facebook, and documents are packed and uploaded to Dropbox.

![img](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/6fd89c.jpg)

I have to say, this is really cool. Does it not look a bit like the pipeline logic popular in DevOps? But what I envy more is the open mindset of overseas software. Almost every major product can provide an open API, whether it is Google's Gmail and Google Docs, or Facebook, Twitter, Instagram, Dropbox, Evernote, Notion, and so on. Whether the product is more than ten years old or newly released in recent years, they all treat an open API as one of the important features.

Looking back at China, Mobile QQ and WeChat brought OAuth into fashion (every product wants to be an entry point, ha). In recent years, with the rise of collaboration platforms such as DingTalk, Enterprise WeChat, and Feishu, the overall situation is much better than before. Although there is still a large gap compared with overseas products, we can still look forward to a few years from now, when internet products truly treat openness as a basic feature from the ground up (if a product does not offer openness, do not launch it, ha!).

## Trying IFTTT with Jijyun

Back to the current state of `IFTTT` in China. After searching around, I found that [Jijyun](https://apps.jijyun.cn/) has inherited the `IFTTT` idea. Look at its interface. From "choose a trigger action" to "execute this action" is its most basic design.

![image-20230214190945114](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/d773b6.png)

And somewhat surprisingly, it supports quite a few apps, claiming 493 of them.

![image-20230214192341974](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/e53466.png)

Of course, limited by the capabilities each app itself opens up, some features cannot be implemented. For example, Xiaohongshu can only support "order"-related trigger conditions, and cannot support conditions such as "people I follow" publishing posts.

![image-20230214193431309](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/12bcbe.png)

But in actual testing, many apps produced various errors and could not be used, including Toutiao, Douyin, Caocao ride-hailing, and others. I had originally wanted to build a fun flow and try it out.

Back to the original question: can we rely on Jijyun to implement a message management center? I first tried it with Tencent Cloud alert notifications, and the whole flow went fairly smoothly.

1. Use a webhook as the trigger condition:

   ![image-20230214194139810](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/209b7b.png)

2. After clicking Next, a webhook URL is generated. Fill that URL into the callback address of the Tencent Cloud alert

   ![image-20230214194233285](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/dd00fc.png)

   ![image-20230214194340309](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/103b84.png)

3. After clicking Next, you can get sample data. At this point you can first configure an alert event on Tencent Cloud that is easy to trigger, such as CPU > 1%. After it is triggered, you can see the sample data here, mainly to make it convenient to choose the corresponding fields later. There is no clearer description of the response format here, but at least standard JSON is supported.

   ![image-20230214194544104](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/87b347.png)

4. Finally we can get to the second step, the action. I tried searching with push as the keyword and only found `pushplus`, so I will give it a try.

   ![image-20230214194749133](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/f73570.png)

5. For the account, just follow the instructions. You need to follow the Official Account and then choose the related token information from the menu. If you need to use customer service messages, there must be a manual action, and it is only valid for 48 hours. Otherwise, template messages are used (with a total send limit; WeChat previously said they would be taken down, and then nothing came of it). Still, this is a unified solution for sending WeChat Official Account messages.

6. Setting the message title and content is fairly foolproof. Just choose the corresponding fields as variables.

   ![image-20230214195246604](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/033b30.png)

7. After saving, you can test the effect. I found that I could receive the message in the WeChat Official Account.

   ![image-20230214195511674](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/ba1d63.png)

Overall, after using it, it still does not feel professional enough. Variable settings are "foolproof," but I did not see more advanced usage. For example, there should be an advanced variable selector, similar to an XPath selector for XML; different branch handling for fields in the response; or even support for simple script logic. At least it is quite far from what I imagined, and the interface design also does not feel very professional.

Finally, I found that the free monthly call quota is only 500 (really a bit low), and the paid price seems fairly high. Of course, I will not become a paying user. Still, as perhaps the only IFTTT-like product in China, people who need it can still give it some support.

![image-20230214195950161](https://pic-1251468582.file.myqcloud.com/pic/2023/02/14/de61a8.png)

Later I will probably still use `IFTTT` for related processing, or building a separate system myself does not seem too hard either. We will see later!
