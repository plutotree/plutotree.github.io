---
title: Visualizing Weight-Loss Data
date: 2024-06-16 00:31:00 +0800
tags: [lose weight, life]
categories: [My Life]
featuredImage: https://pic-1251468582.file.myqcloud.com/pic/2025/04/09/j8rOLc.jpg
description: This post records my technical exploration of visualizing weight-loss data. I built dynamic charts with ECharts, used the Wuji platform for cloud spreadsheet editing and API calls, and finally combined GitHub automated deployment to set up a dashboard that can be updated online.
slug: lose-weight-data-visualization
---

<!--more-->

Recently I started a weight-loss journey and made a small bit of progress over the past month. The important part here is not the weight loss itself, but that I needed a way to show my progress clearly. What I mainly wanted was a line chart of weight data. Most health-tracking apps on the market did not seem to meet my needs. Their chart features lacked flexibility in time selection — most apps only support line charts in calendar days, weeks, or months, while what I actually needed was the data change over a range from the start of my weight loss until now.

I decided to make the charts myself. Among many chart libraries, ECharts stood out for being attractive and powerful. After some experimentation, I found it could meet almost all of my needs.

I had imagined being able to read my iPhone health data directly on a web page, but Apple's HealthKit does not seem to be open to the web, so I had to take another route. I chose to export all health data from the phone, process it on the computer, and then export it into a format convenient for the web.

At first I maintained the data as HTML in a git repository. Whenever there was an update, a GitHub workflow would trigger automatically and deploy the update. This approach basically met my needs.

Then I thought putting data in HTML was not a great solution, so I tried separating the data from the HTML and storing it as JSON instead. That way, whenever I needed to update the data, I only had to change the JSON file and did not need to touch the HTML. This did not actually simplify my work, but it sounds more reasonable, doesn't it?

I quickly realized that even JSON still needs to be committed through git, which was not the elegant solution I was after. I wanted to edit the data directly on a web page, so I started exploring different options. In the end I found a perfect solution — [Wuji](https://wujicode.cn). It not only provides a visual spreadsheet editing interface, but also an API for fetching data, and it is completely free. Although I am still unclear about possible usage limits, it already met my needs well.

During deployment I ran into a tricky problem: Wuji's API has a cross-origin access issue. To solve it, I had to set up an nginx server as a relay. That added some complexity, but it finally ensured the data could be transferred and displayed smoothly.

This was purely a tinkering journey, but fortunately both the GitHub pipeline update flow and the Nginx server were already in place, so the workload was not large. In the end, here is my trend chart. I will not post the URL for now.

![image-20240616004024031](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/8ff914.webp)
