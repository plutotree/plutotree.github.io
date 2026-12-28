---
title: Generating AI Images of Women with Stable Diffusion
date: 2023-03-14 20:00:00 +0800
tags: [AI]
categories: [AI]
slug: using-stable-diffusion-web-to-generate-ai-girl
---

Stable Diffusion has been hugely popular lately, and Xiaohongshu is full of AI images of women, so I decided to join in.

## Installing Stable Diffusion web UI

You first need `python 3.10` and `git` installed (they should already be on a programmer's machine). Then follow these steps:

1. Clone the git repository: `git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git`
2. Run the script: `webui-user.bat`. Downloading `pytorch` in this step can take a while, so just wait patiently.
3. When it finishes, it will prompt you to visit <http://127.0.0.1:7860/> to try it.
4. You can enter some simple tags to see the results. Separate multiple tags with `,`. Only English is supported. For unfamiliar tags, see this [site](https://tags.novelai.dev/).

At this point you will find the results are not as good as expected, especially the generated "beautiful woman" images, which can look all over the place.

## Using the ChilloutMix model

1. Download the ChilloutMix model from [civitai](https://civitai.com/models/6424). The model is large, so wait patiently.

2. After downloading, put it in `stable-diffusion-webui\models\Stable-diffusion`.

3. Refresh the page, and you should be able to select the model in the upper left.

   ![image-20230314200940381](https://pic-1251468582.file.myqcloud.com/pic/2023/03/14/88c2ac.png)

## Using a LoRA plugin

1. Download the LoRA plugin from [civitai](https://civitai.com/models/4503/amber-genshin-impact-lora).

2. After downloading, put it in `stable-diffusion-webui\extensions\sd-webui-additional-networks\models\lora`.

3. Switch to `Extensions`, choose `Load From`, search for `Kohya-ss Additional Networks`, and click `Install`

4. Switch to `Settings` and choose `Reload UI`

## Start playing

1. Pick an image you like in [ChilloutMix](https://civitai.com/models/6424/chilloutmix), for example [this one](https://civitai.com/gallery/249318?reviewId=41236), and copy the tag information on the right.

2. See the generated result

   ![image-20230314202031188](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/dd80ec.webp)

Looking closely, you can spot a fairly large problem: the fingers still show all kinds of strange artifacts.
