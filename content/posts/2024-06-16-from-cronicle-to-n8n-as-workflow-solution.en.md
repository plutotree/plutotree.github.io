---
title: "From Cronicle to n8n: Practicing Automated Workflows"
date: 2024-06-16 01:00:00 +0800
tags: [cronicle, n8n]
featuredImage: https://pic-1251468582.file.myqcloud.com/pic/2025/04/09/Zqor7I.jpg
description: By deploying Cronicle I got visual management of scheduled jobs and used its API to build automated flows. Combined with the n8n workflow platform, GitHub Webhooks can trigger sync jobs, so the blog and repositories can update automatically. With n8n, we can explore even more automated workflows.
slug: from-cronicle-to-n8n-as-workflow-solution
---

<!--more-->

I recently started tinkering with my servers again, focusing on a few unsatisfactory parts of the data update flow:

1. Git repository sync: the Guangzhou and Hong Kong servers run git pull every minute via crontab;
2. Blog sync: a crontab job on the server runs git fetch, compares the diff, and then triggers the build;
3. Cronicle deployment: the Guangzhou server had no Cronicle, so scheduled scripts depended on crontab and execution status could not be viewed in a page.

### Deploying Cronicle

To simplify scheduled-job management on the Guangzhou server, I deployed [Cronicle](https://cronicle.net/). There were quite a few steps, but thanks to earlier experience I finished in about ten minutes:

1. Apply for and configure a domain, and set up CNAME forwarding;
2. Configure Nginx and apply for an HTTPS certificate;
3. Install Cronicle (without Docker, directly via a curl command);
4. Edit the config file, following the Hong Kong server;
5. Start Cronicle;
6. Configure jobs on the page, such as process monitoring scripts;

During deployment I found that Cronicle supports remote access via API, which is exactly the feature I had been hoping for. Deploying an agent on the machine to forward commands has security risks, and a custom configuration page would need extra maintenance, so Cronicle's API met my needs well.

### Deploying n8n

With Cronicle's API, we have the basis for triggering sync updates from a GitHub push webhook. Next, we need a suitable service to receive webhook requests and call our API endpoints cleanly. At that point I thought of continuous integration (CI). I had tried services such as Jijianyun, but they usually charge per execution and are not cheap. After some searching, I found that [n8n](https://n8n.io/) is recommended by many people. Its plugin ecosystem is solid, and it can integrate mainstream services conveniently.

Deploying n8n is relatively simple:

1. Apply for a domain and configure CNAME forwarding;
2. Configure Nginx and apply for an HTTPS certificate;
3. Deploy n8n with Docker;

### Syncing git repositories with n8n

Configuring the pipeline took some time. I could not find a direct example to follow, so I had to explore step by step.

Step 1: Add a `GitHub Trigger` node. After configuring the token, I only saw a `Test step` button. After clicking it, n8n can automatically configure GitHub's Webhook settings. n8n distinguishes test and production webhook URLs. Note that the production URL still needs to be configured manually on the GitHub page.

Step 2: Add an `HTTP request` node to call Cronicle's API.

A simple test showed the flow could run, but this pipeline did not parse the API response. So the third step is to add a `Code` node, check the error code, and throw an exception when it is not 0.

```javascript
code=$input.item.json.code

if (code !== 0) {
  throw new Error(`HTTP request failed with code ${code}`)
}

return $input.item;
```

The overall pipeline configuration contains only three kinds of nodes:

![image-20240616012923132](https://pic-1251468582.file.myqcloud.com/pic/2024/06/16/deb5cb.png)

### Syncing the blog

With the git repository sync experience, solving blog sync is actually fairly simple. One side note: n8n's notifications are not elegant. There is no place to configure success and failure messages uniformly. For now, each pipeline needs to be configured separately.

![image-20240616013153943](https://pic-1251468582.file.myqcloud.com/pic/2024/06/16/27e707.png)

I will move more jobs onto n8n later. This is only a start.
