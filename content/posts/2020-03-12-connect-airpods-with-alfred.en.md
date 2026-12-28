---
title: Connecting AirPods with Alfred
date: 2020-03-02 00:10:00 +0800
tags: [alfred]
slug: connect-airpods-with-alfred
---

## Steps

1. Install the Bluetooth client [BluetoothConnector](https://github.com/lapfelix/BluetoothConnector):

   ```bash
   brew install bluetoothconnector
   ```

2. Find the Bluetooth address of the AirPods: hold the `option` key, click the Bluetooth icon at the top, and find AirPods (they need to be connected first). The address information appears on the right (it seems you cannot copy it, so write it down manually)

   ![image-20200312014254798](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/2cedca.webp)

3. Create an Alfred workflow:

   - Open the Alfred settings page, select the Workflow option, click the plus button at the bottom left, and choose `Blank Workflow`

     ![image-20200312020649941](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/4d1781.webp)

   - Choose a name, description, and category. You can import an AirPods image (you can download this AirPods [large image](https://www.apple.com/v/airpods/ag/images/overview/hero__gb4d3fd8jnu6_large_2x.jpg)), then click `Save`

     ![image-20200312021125185](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/3d471f.png)

   - Right-click below the newly created workflow, choose Inputs - Keywords, enter the keyword `airpods`, make sure to select `No Argument`, and click `Save`

     ![image-20200312021419665](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/0724be.webp)

     ![image-20200312021850603](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/8ff3b6.webp)

   - Drag from the right side of the trigger you just created, and choose `Actions` - `Run Script`

     ![image-20200312022344161](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/c377cd.webp)

   - Enter the script `/usr/local/bin/BluetoothConnector XX-XX-XX-XX-XX-XX --notify` and save. By the way, a full path is used here. At first I specified the command name directly, but Alfred said it could not be found. This is probably a PATH environment variable issue, but I did not see `echo $PATH` output in the Alfred logs. I will look into the cause when I have time.

     ![image-20200312022854483](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/a0a0c6.webp)

4. After triggering Alfred, type airpods to connect, and you will receive a system notification;

5. If they are already connected, typing airpods again will trigger a disconnect, and you will receive a system notification;

## References

- [Easily connect your AirPods to your Mac with Alfred Workflows](https://gary.mcad.am/easily-connect-your-airpods-to-your-mac-with-alfred-workflows-feea1b2fce78)
