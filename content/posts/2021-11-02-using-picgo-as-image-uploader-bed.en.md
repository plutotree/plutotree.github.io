---
title: "Markdown Image Hosting in Practice: Typora + PicGo-core + Tencent Cloud COS"
date: 2021-11-02 19:58:28 +0800
tags: [picgo, markdown, cos, typora]
slug: using-picgo-as-image-uploader-bed
---

## Introduction

Markdown has become the de facto standard for technical documentation, and Typora, as a Markdown editor, is recommended and liked by more and more people. We often need to insert images in Markdown, but Markdown is just a plain text file, so images can only exist as external links. These links can use local relative paths or network URLs. When using network URLs, we need a place to maintain and store the images. That is what we call an "image host."

I had never considered using an image host before. Images were maintained together with the Markdown files in Git. The main reasons were:

1. Markdown files and images form a whole, which can be understood as a project, so the project content itself is inseparable;
2. Access to images can follow the Markdown files, and a unified access authentication policy can be applied when needed;
3. It is convenient to manage all images in an article, and unused images can be deleted directly;

In practice, I ran into more and more inconveniences:

1. GitHub is slow to access in mainland China. Text is not affected much, but downloading a large number of images takes a long time and hurts the experience;
2. It is inconvenient to share Markdown files directly with others. You need to export PDF or package them for sharing;
3. In a GitHub repository, a large number of images also slows down Git repository export;
4. When storing images locally, image paths differ across scenarios, which makes unified management inconvenient;
5. Dynamic image scaling is not convenient;

After weighing the trade-offs, I decided to embrace an "image host." Typora natively supports image upload tools such as iPic, uPic, and PicGo. I chose PicGo, which was developed by a Chinese developer. Also, because I have been using Tencent Cloud servers, I naturally chose Tencent Cloud COS as the cloud storage for the image host.

## Tencent Cloud

### Object Storage

1. Create a bucket in the [Object Storage console](https://console.cloud.tencent.com/cos5/bucket). Choose the region, enter the bucket name, and set access permission to "Public Read, Private Write"

   ![image-20211103181029412](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/5a3994.png)

2. Click the bucket name to enter the management page. Under "Domain and Transfer Management" on the left, enable the default CDN acceleration domain. Here you need to understand the concepts of CDN and origin

   ![image-20211103181539258](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/4320b5.png)

3. Go back to the file list page. You can run an upload test on the page. Click "Details" to view the specific file information. Each object has two access URLs: one is the origin domain, and the other is the acceleration domain. We generally choose the acceleration domain.

   ![image-20211103181734118](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/2142aa.png)

### Cloud Infinite

Another important benefit of using an image host is dynamic image processing, from simple operations such as scaling and cropping to more complex ones such as Gaussian blur and watermarks. This requires Tencent's [Cloud Infinite](https://console.cloud.tencent.com/ci). In Cloud Infinite bucket management, just choose to bind the bucket.

![image-20211103182342325](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/fc984c.png)

Click the bucket name to enter the management page. You will find that there is also domain management here. Online image processing is supported only when accessing through this domain. This domain itself also supports CDN acceleration. We will use this domain uniformly for user access.

![image-20211103182312319](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/752d6c.png)

### Access Authorization

Create a new user in [Access Management in the Tencent Cloud console](https://console.cloud.tencent.com/cam/user/userType). You can use "Quick Create" directly. Change the access method to "Programmatic Access," clear the user permissions, and clear the accepted message types. Use a clear username, such as `picgo-upload`. After creation succeeds, you can see the sub-account ID, as well as the SecretId and SecretKey. Record this information, as we will need it later.

![image-20211103183050087](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/426baa.png)

Go back to the [Object Storage console](https://console.cloud.tencent.com/cos5/bucket), choose "Authorization Management," select the bucket, and then modify "User Permissions" to add permissions for the sub-account. You can check data read and data write.

![image-20211103183428148](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/1c889d.png)

That completes the work on Tencent Cloud. One thing I have not discussed is cost. It is still worth understanding, but this article skips it.

## PicGo

[PicGo](https://github.com/Molunerfinn/PicGo) is an open-source, cross-platform image upload tool that can conveniently upload to various image hosts and cloud storage servers. You can use the GUI application, or you can use its core command-line component, [PicGo-Core](https://picgo.github.io/PicGo-Core-Doc/). I recommend using PicGo-Core directly. Combined with [plugin capabilities](https://github.com/PicGo/Awesome-PicGo), it is enough for our needs.

```bash
# If npm is not installed, install it first
# brew install node
# Install picgo
npm install picgo -g
# Install picgo plugins
picgo install autocopy
picgo install rename-file
```

After installing PicGo and the plugins, you need to configure them. There are also two ways to do this. One is [interactive command-line input](https://picgo.github.io/PicGo-Core-Doc/zh/guide/config.html#%E8%87%AA%E5%8A%A8%E7%94%9F%E6%88%90), and the other, which is recommended, is to edit the configuration file directly. On Windows the configuration file is at `%HOMEPATH%\.picgo\config.json`. On Mac it is at `~/.picgo/config.json`.

```json
{
  "picBed": {
    "current": "tcyun",
    "tcyun": {
      "secretId": "SecretId of the sub-account",
      "secretKey": "SecretKey of the sub-account",
      "bucket": "Bucket name",
      "appId": "",
      "area": "COS region, similar to ap-shanghai",
      "path": "",
      "customUrl": "Cloud Infinite URL",
      "version": "v5"
    },
    "uploader": "tcyun",
    "transformer": "path"
  },
  "picgoPlugins": {
    "picgo-plugin-rename-file": true,
    "picgo-plugin-autocopy": true
  },
  "picgo-plugin-rename-file": {
    "format": "pic/{y}/{m}/{d}/{rand:6}"
  }
}
```

Edit the fields according to the comments above. For the specific parameters of the rename plugin, see [here](https://github.com/liuwave/picgo-plugin-rename-file). After configuration, you can run `picgo upload xxx.png` to verify that image upload and plugin configuration are working. Here `xxx.png` can be a local file or a network URL. If the upload succeeds, you will see the full URL, and the URL will also be written to the clipboard. You can open it in a browser to verify.

![image-20211103191206334](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/80da56.png)

For example, this URL <https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/80da56.png> follows the link rule configured by the rename-file plugin.

## Typora

Open Preferences, check the options as needed, and then click "Validate Image Upload Options" to confirm that upload works.

![image-20211103191432287](https://pic-1251468582.file.myqcloud.com/pic/2021/11/03/30c0b7.png)

Note that the `PicGo-Core` option is not available on macOS. You need to choose `Custom Command` and enter the command manually. You also need to enter the full path of the command (I only realized this after trying three times). The command I configured is as follows:

```bash
/opt/homebrew/bin/node /opt/homebrew/bin/picgo upload
```

![image-20211103191923824](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/d45196.webp)

That is it. You can now insert images into articles easily. During use, you will notice that converting a local image to a network image takes some time, and the local URL is replaced only after the upload succeeds. If you accidentally modify or delete the related content in the meantime, the later URL replacement will fail. Fortunately, we used the autocopy plugin, so the correct URL is already on the clipboard. Just press Ctrl+V.

## Batch Upload Local Images from Historical Articles

I do not want old articles to keep using local images while only new articles use network images. This kind of batch work should of course be left to a program. Node might be the more ideal approach, because PicGo can be called directly as an API. But I only thought of that after I had already written the script in Python. Without further ado, here is the code. Just save and run it:

```python
import os
import re
import pyperclip

def Upload(img):
    # Upload with picgo; the autocopy plugin must be installed
    pyperclip.copy("")
    ret = os.system('picgo upload ./{}'.format(img))
    if ret != 0:
        print('Image [{}] upload failed'.format(img))
        return img
    new_img = pyperclip.paste().rstrip('\n')
    if not new_img:
        print('Image [{}] seems to have failed to upload'.format(img))
        return img
    print('Image [{}] uploaded successfully ->[{}]'.format(img, new_img))
    return new_img

def Process(root, file):
    content = ''
    print('process file:{}/{}'.format(root, file))
    inf = open('{}/{}'.format(root, file), 'r')
    for line in inf.readlines():
        result = re.finditer('!\[([^]]*)\]\(([^)]*)\)', line)
        update = False
        new_line = ''
        last_pos = 0
        for r in result:
            img = r.group(2)
            if not (img.startswith('http://') or img.startswith('https://')):
                update = True
                new_line += line[last_pos : r.start(2)]
                last_pos = r.end(2)
                new_line += Upload(img)
        new_line += line[last_pos:]
        if update:
            content += new_line
        else:
            content += line
    inf.close()

    outf = open('{}/{}'.format(root, file), 'w')
    outf.write(content)
    outf.close()

if __name__ == '__main__':
    for root, dirs, files in os.walk('./_posts/'):
        for file in files:
            if file.endswith(".md") or file.endswith(".markdown"):
                Process(root, file)

```
