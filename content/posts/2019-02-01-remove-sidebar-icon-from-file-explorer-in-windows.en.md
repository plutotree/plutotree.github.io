---
title: Remove Sidebar Icons from File Explorer in Windows
date: 2019-02-01 15:30:00 +0800
tags: [windows]
slug: remove-sidebar-icon-from-file-explorer-in-windows
---

Windows 10 File Explorer has quite a few unused icons on the left side. People who like a clean setup especially want to clear these icons out.

![1549007376153](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/0b0d31.png)

The following first explains how to remove the three icons above: `OneDrive`, `Dropbox`, and `Creative Cloud Files`, and then explains how to remove icons from This PC.

## Remove the OneDrive Icon

1. Press `Win+R`, type `regedit`, and open Registry Editor;

2. Go to the following address (you can copy it directly into the address bar)

   ```bash
   HKEY_CLASSES_ROOT\CLSID\{018D5C66-4533-4307-9B53-224DE2ED1FE6}
   ```

3. Set the `System.IsPinnedToNameSpaceTree` value on the right to 0

   ![1549008970481](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/a30ad4.png)

4. Open a new File Explorer window and check whether the OneDrive icon has disappeared;

If you are using a 64-bit version of Windows, you can still see OneDrive in the `Save` dialog when running 32-bit programs.

![1549009483968](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/83d49e.png)

You can go to the following address in Registry Editor:

```bash
HKEY_CLASSES_ROOT\Wow6432Node\CLSID\{018D5C66-4533-4307-9B53-224DE2ED1FE6}
```

Change the `System.IsPinnedToNameSpaceTree` value on the right to 0. Reopen the `Save` dialog, and you will find that the OneDrive icon is gone.

If you need to restore it, set the value from the previous steps back to 1.

## Remove the Dropbox Icon

1. Press `Win+R`, type `regedit`, and open Registry Editor;

2. Go to the following address

   ```bash
   HKEY_CURRENT_USER\Software\Classes\CLSID\{E31EA727-12ED-4702-820C-4B6445F28E1A}\ShellFolder
   ```

3. Change the `Attributes` value on the right from `f080004d` to `f090004d`

4. Go to the following address

   ```bash
   HKEY_CURRENT_USER\Software\Classes\WOW6432Node\CLSID\{E31EA727-12ED-4702-820C-4B6445F28E1A}\ShellFolder
   ```

5. Change the `Attributes` value on the right from `f080004d` to `f090004d`
6. This change takes effect only after you [restart the `explorer` process](https://www.winhelponline.com/blog/exit-explorer-restart-windows-10-8/) or sign out and sign back in. You can also restart the system.

## Remove the Creative Cloud Files Icon

1. Press `Win+R`, type `regedit`, and open Registry Editor;

2. Press `Ctrl+F` to search, type `Creative Cloud Files`, and find the item under `\HKEY_CLASSES_ROOT\CLSID`

   ![1549012475286](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/f0e4e3.png)

3. Change the `System.IsPinnedToNameSpaceTree` value on the right from `1` to `0`;

4. This change takes effect only after you [restart the `explorer` process](https://www.winhelponline.com/blog/exit-explorer-restart-windows-10-8/) or sign out and sign back in. You can also restart the system.

After the three operations above, the left sidebar looks much cleaner. If there are icons from other programs, you can remove them in a similar way.

![1549012686611](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/9f3e82.png)

## Remove Application Icons from This PC

First confirm whether the application itself provides a way to remove the icon. If it does not, then consider doing it manually. You can first try right-clicking and deleting to see whether that works. The following uses deleting `Weiyun Sync Assistant` as an example.

1. Press `Win+R`, type `regedit`, and open Registry Editor;

2. Go to the following address

   ```bash
   HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\MyComputer\NameSpace
   ```

3. Check the items here one by one. You can use the information on the right to determine whether an item is `Weiyun Sync Assistant`;

4. After you find it, delete that item;

5. Open a new File Explorer window and check whether the change has taken effect;

## Remove 3D Objects from This PC

1. Press `Win+R`, type `regedit`, and open Registry Editor;

2. Go to the following address

   ```bash
   HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\MyComputer\NameSpace\{0DB7E03F-FC29-4DC6-9020-FF41B59E513A}
   ```

3. Right-click the item and delete it

4. Go to the following address (this step is not needed on 32-bit Windows)

   ```bash
   HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Explorer\MyComputer\NameSpace\{0DB7E03F-FC29-4DC6-9020-FF41B59E513A}
   ```

5. Right-click the item and delete it;

6. The steps above should take effect immediately;

## Quick Access

If you do not need Quick Access to show recent folders and files, you can turn it off directly in the settings.

1. Open Folder Options

   ![1549018401493](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/0a99da.png)

2. Under Privacy, uncheck the options that show recently used files and folders;

   ![1549018096295](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/b3ea05.png)

3. If you do not like the default of opening Quick Access, you can also change the default open location to This PC

   ![1549018130947](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/210175.png)
