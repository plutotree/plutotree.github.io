---
title: Experience Using Scoop as a Windows Package Manager
date: 2024-01-17 18:00:00 +0800
tags: [scoop]
categories: [Software]
slug: use-scoop-as-windows-package-manager-experience
---

Anyone who has used `Homebrew` on a Mac knows how convenient software installation can be. Windows has long lacked a package manager that convenient. `Chocolatey` is only a convenient installer and is still quite far from a package manager. `WinGet` can count as a package manager, except that it currently supports relatively few apps. I had heard of [`Scoop`](https://scoop.sh) before, and my impression was that it supported relatively few programs. After trying it recently, I found that the number of supported programs is already quite broad. Common development tools go without saying, and mainstream software, including some Chinese software, can be found in the official buckets. Software the official buckets do not support can also be installed through third-party buckets. I currently have 59 programs installed through Scoop.

![image-20240117194514171](https://pic-1251468582.file.myqcloud.com/pic/2024/01/17/767a1a.png)

## Scoop usage examples

1. Install Scoop

   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
   ```

2. Install software from `main`

   ```powershell
   scoop install go
   scoop install nodejs
   ```

3. Install software from `extras` (also officially maintained, with looser requirements than `main`)

   ```powershell
   scoop bucket add extras
   scoop install extras/apifox
   ```

4. Install third-party software (this is my own bucket)

   ```powershell
   scoop bucket add plutotree https://github.com/plutotree/scoop-bucket
   scoop install plutotree/qqmusic
   ```

5. Install fonts

   ```powershell
   scoop bucket add nerd-fonts
   scoop install hack-nf
   ```

6. Update all software

   ```powershell
   scoop update
   scoop update *
   ```

The install flow is similar to Homebrew on a Mac. Scoop uses JSON to maintain software information, the same approach as older Homebrew. Scoop does have an advantage: most software can support automatic updates, and the official project also provides a GitHub Action component that periodically checks for new versions and automatically updates the manifest.

## Scoop usage notes

1. Install into a custom directory

   ```powershell
   [environment]::setEnvironmentVariable('SCOOP', 'E:\Scoop', 'User')
   $env:SCOOP='E:\Scoop' # If you skip this line, you can reopen the window instead
   iex (new-object net.webclient).downloadstring('https://get.scoop.sh')
   ```

2. Add commonly used buckets. You can refer to the official [bucket list](https://github.com/ScoopInstaller/Scoop?tab=readme-ov-file#known-application-buckets) (fairly high quality). I currently only added extras and nerd-fonts.

   ```powershell
   scoop bucket add extras
   scoop bucket add nerd-fonts
   ```

3. Install the officially recommended download accelerator aria2

   ```powershell
   scoop install aria2
   ```

4. Uninstall programs you no longer need from Control Panel, then install and manage them through Scoop.

- Search: `scoop search xx`
- Install: `scoop install xx`
- Uninstall: `scoop uninstall xx`
- Upgrade: `scoop update; scoop update xx`
- View cache (downloaded installers): `scoop cache`
- Delete cache: `scoop cache rm xx` (`*` means all software)
- List installed software: `scoop list`
- Remove old versions of software: `scoop cleanup xx` (`*` means all software)
- Remove old versions and also clean the cache: `scoop cleanup -k xx` (`*` means all software)

### Which software is not a good fit

Portable software is a better fit, while software tightly coupled to the system is not, especially software that needs administrator privileges to install. Although Scoop also supports installing with admin privileges, updates and uninstalls would likewise need admin privileges. I do not think that is necessary, and it would be more troublesome to maintain.

Among the software currently on my computer, the main items not managed by Scoop are:

1. System drivers and vendor management tools, such as Nvidia and HP management tools;
2. Microsoft development tools and runtime dependencies, such as `Microsoft Visual C++ xx Redistributables` and `Microsoft Windows Desktop Runtime`;
3. Some built-in Microsoft Store apps, such as themes, Microsoft To Do, Paint, and the 3D Viewer;
4. Software tightly coupled to the system or inconvenient to migrate, such as the Adobe suite, Office, iTunes, and input methods;
5. Platform software that needs its own update management, such as Steam and Epic, which I still need to look into;
6. Professional software, or software used internally;
7. Some software I have not yet migrated, such as TortoiseSVN, QQ, and Weiyun.

### Finding software

You can search with the `scoop search` command, but I recommend searching on the [official site](https://scoop.sh). Pay attention to whether the `Official bucket only` option is enabled. In general, it is better to install official packages and trusted third-party ones. Personally, I currently keep third-party packages within my own bucket.

![image-20240117195631058](https://pic-1251468582.file.myqcloud.com/pic/2024/01/17/fb9b29.png)

When you cannot find something officially, you can expand to third-party buckets. After finding it, you can modify it and add it to your own bucket. Third-party bucket quality is not necessarily guaranteed, so finally check the manifest contents and whether it downloads from the official site. Some third-party buckets maintain cracked software; I recommend not using those. Also pay attention to a bucket's star count, since more stars is at least somewhat more trustworthy. This [site](https://rasa.github.io/scoop-directory/by-stars) provides a bucket list ranked by star count and is also worth checking. Quite a few of them are buckets maintained by Chinese developers.

![image-20240117200008573](https://pic-1251468582.file.myqcloud.com/pic/2024/01/17/6b538b.png)

## Maintaining your own bucket

1. Create your own bucket
   - Create a new repository on GitHub directly from the [Bucket template](https://github.com/ScoopInstaller/BucketTemplate);
   - Follow the instructions, change the repository settings, and enable read/write permissions;
   - Replace the placeholders in a few files and specify the repository name;
2. Maintain manifests for your own software
   - Write the app manifests yourself, reuse third-party ones directly, or modify them on that basis;
3. Add your bucket: `scoop bucket add BUCKET_NAME YOUR_BUCKET_GIT_ADDRESS`
4. Install your software: `scoop install BUCKET_NAME/APP_NAME`

## App manifests

This is probably the most complex part of Scoop. The official docs provide a basic introduction, but for something more useful you should look at existing manifests. Let's look at a few examples.

### Cos-Browser

```json
{
  "version": "2.11.13",
  "description": "A visualization interface tool provided by Tencent Cloud COS, view, transfer, and manage COS resources easily",
  "homepage": "https://github.com/tencentyun/cosbrowser",
  "license": "Freeware",
  "url": "https://cos5.cloud.tencent.com/cosbrowser/cosbrowser-setup-2.11.13.exe#/dl.7z",
  "hash": "sha512:0063411445cc4a2af098b71780525ec2e190f396934d1b910fbd62aea897ce99a0b2099a848d15df871e7f774aa7334be6acd2c4c4de2e9d0ae8cce05830940f",
  "architecture": {
    "64bit": {
      "pre_install": "Expand-7zipArchive \"$dir\\`$PLUGINSDIR\\app-64.7z\" \"$dir\""
    },
    "32bit": {
      "pre_install": "Expand-7zipArchive \"$dir\\`$PLUGINSDIR\\app-32.7z\" \"$dir\""
    }
  },
  "post_install": "Remove-Item \"$dir\\`$*\" -Force -Recurse",
  "shortcuts": [
    ["cosbrowser.exe", "COSBrowser", "--user-data-dir=\"$dir\\UserData\""]
  ],
  "persist": "UserData",
  "checkver": {
    "url": "https://cos5.cloud.tencent.com/cosbrowser/latest.yml",
    "regex": "version: ([\\d.]+)"
  },
  "autoupdate": {
    "url": "https://cos5.cloud.tencent.com/cosbrowser/cosbrowser-setup-$version.exe#/dl.7z",
    "hash": {
      "url": "$baseurl/latest.yml",
      "regex": "sha512: $base64"
    }
  }
}
```

Looking at the overall flow:

1. Download the specified URL, then verify the hash after download;
2. The URL ends with `#/dl.7z`, so after a successful check it is extracted directly with 7-Zip;
3. Run the `pre_install` script. Here it uses `Expand-7zipArchive` to extract;
4. Run the `install` script. This app leaves it empty;
5. Create shortcuts. Note that the `--user-data-dir` argument is specified, so it will not use the system `AppData` directory. I suspect this argument exists for Electron apps, while apps built with other frameworks would not support it.
6. Run the `post_install` script. Here it mainly deletes some unused files;
7. `persist` specifies directories that need to persist. Scoop will create a link for you, and they will not be deleted on uninstall;
8. checkver is used to detect whether there is a new version, and autoupdate is used to download and update the manifest when there is a new version. The details of these two parts are more complex; see the [official docs](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifest-Autoupdate).

### Evernote

```json
{
  "version": "10.71.2",
  "description": "[Evernote] Use it for note taking, project planning and organize everything",
  "homepage": "https://evernote.com",
  "license": "Freeware",
  "url": "https://win.desktop.evernote.com/builds/Evernote-latest.exe#/dl.zip",
  "hash": "7e3b3565651b6ddeaa9dfb86502951917d996b09ebd32f2ce11509325d3bcce1",
  "architecture": {
    "64bit": {
      "pre_install": "Expand-7zipArchive \"$dir\\`$PLUGINSDIR\\app-64.7z\" \"$dir\""
    },
    "32bit": {
      "pre_install": "Expand-7zipArchive \"$dir\\`$PLUGINSDIR\\app-32.7z\" \"$dir\""
    }
  },
  "post_install": "Remove-Item \"$dir\\`$*\" -Force -Recurse",
  "shortcuts": [["Evernote.exe", "Evernote"]],
  "checkver": {
    "url": "https://evernote.com/release-notes",
    "regex": "Version.*?([\\d.]+)"
  },
  "autoupdate": {
    "url": "https://win.desktop.evernote.com/builds/Evernote-latest.exe#/dl.zip"
  }
}
```

This is basically similar to the Cos-Browser manifest, but autoupdate here does not specify how to obtain the hash. The official project simply does not provide it. In that case you can only compute the hash after the file finishes downloading. In theory the download could fail while the manifest is wrong, and that can only be fixed manually after it is discovered.

### QQ Music

```json
{
  "##": "QQ音乐",
  "version": "20.05.0",
  "description": "[QQ音乐] 千万正版音乐海量无损曲库新歌热歌天天畅听的高品质音乐平台",
  "homepage": "https://y.qq.com",
  "license": "Freeware",
  "url": "https://dldir1.qq.com/music/clntupate/QQMusic_YQQWinPCDL.exe#/dl.7z",
  "hash": "4c35742f11a011e8aff31987966e29b014fcdabfd6f50240125c8252f86188b2",
  "post_install": "Copy-Item \"$dir\\QQMusic.tpc\" \"$dir\\instok\"",
  "checkver": {
    "url": "https://y.qq.com/download/download.html",
    "regex": "Windows PC.*\\:([\\d.]+)"
  },
  "shortcuts": [
    ["QQMusic.exe", "QQ音乐"],
    ["QQMusic.exe", "QQ Music"]
  ],
  "autoupdate": {
    "url": "https://dldir1.qq.com/music/clntupate/QQMusic_YQQWinPCDL.exe#/dl.7z"
  }
}
```

Here we created two shortcuts, QQ Music and `QQ Music`, so it can launch no matter which name is entered. QQ Music also does not provide a way to obtain the hash, so it can only be computed locally after download.

### Additional notes

Tencent Meeting is a bit odd: it cannot be launched directly from the `current` directory and must be launched from the version directory, so the built-in shortcut cannot be used and has to be created manually.

```json
{
  "pre_install": [
    "Rename-Item \"$dir\\`$_*_\" \"$dir\\$version\"",
    "Remove-Item \"$dir\\`$*\",\"$dir\\wemeetapp_new.exe\" -Recurse -Force",
    "startmenu_shortcut -target $(Get-Item \"$dir\\wemeetapp.exe\") -shortcutName \"Tencent Meeting\"",
    "startmenu_shortcut -target $(Get-Item \"$dir\\wemeetapp.exe\") -shortcutName \"腾讯会议\""
  ],
  "pre_uninstall": [
    "if (Get-Process -Name \"wemeetapp\" -Erroraction SilentlyContinue) {Stop-Process -Name \"wemeetapp\"}",
    "if (Test-Path \"$(shortcut_folder)\\Tencent Meeting.lnk\"){Remove-Item \"$(shortcut_folder)\\Tencent Meeting.lnk\" -Force}",
    "if (Test-Path \"$(shortcut_folder)\\腾讯会议.lnk\"){Remove-Item \"$(shortcut_folder)\\腾讯会议.lnk\" -Force}"
  ]
}
```

Some software cannot be extracted directly and is installed through Inno instead. Scoop also provides built-in support for that. You can refer to other software; I will add notes when I run into it.

## Issue log

### GitHub 401 access issue

If you hit a 401 because GitHub API access is restricted, you can set the environment variable `SCOOP_GH_TOKEN` and use your own Access Token. When creating the Access Token you do not need to specify any special permissions; the default permissions are enough.

### Opening a URL from an app cannot launch Chrome

I tried several methods and still hit this with a fairly high probability. In the end I had to stop using Scoop to maintain Chrome. After switching to Chrome's default installer, the problem no longer appeared.

### Everything startup on boot does not work

This mainly happened when using uTools to invoke Everything search: every boot required reindexing. According to uTools, if you use the installed version and it starts on boot, it will not fall back to the built-in portable Everything and trigger reindexing. In the end I also stopped using Scoop to maintain Everything and installed the official installer instead. This issue might also be solvable by changing Everything's configuration.

### Hash mismatch preventing installation

One possibility is that the installer was replaced without changing the version number. Another is that some bug occurred while computing the hash. When running `scoop install`, just add the `-s` flag to skip hash verification.
