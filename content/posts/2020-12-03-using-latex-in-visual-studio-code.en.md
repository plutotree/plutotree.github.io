---
title: Using LaTeX in Visual Studio Code
date: 2020-12-03 18:30:00 +0800
tags: [latex, vscode]
slug: using-latex-in-visual-studio-code
---

## About LaTeX

[`LaTeX`](https://zh.wikipedia.org/wiki/LaTeX) is a typesetting system based on TeX. TeX was written by [Donald Knuth](https://zh.wikipedia.org/wiki/%E9%AB%98%E5%BE%B7%E7%BA%B3) when he was publishing *The Art of Computer Programming*, because the typesetting software available at the time could not meet his requirements (that is just how capable people work). `LaTeX` is very well suited to producing high-quality technical papers and is widely used in academia. Journals usually provide `LaTeX` templates, and for engineering graduate students it is basically a required skill. As a markup language, `LaTeX` follows the basic idea of separating presentation from content, which is somewhat similar to Markdown today.

Let's look at an example of the result

![image-20201203195703950](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/724e0b.png)

The corresponding code is as follows (it does not look too bad, right?)

```latex
\documentclass{article}
\usepackage[UTF8]{ctex}
\usepackage{amsfonts}
\usepackage{pgfplots}
\pgfplotsset{compat=1.14}

\begin{document}
    \title{Using LaTeX in Visual Studio Code}
    \author{PlutoTree}
    \maketitle

    Here is a formula:

    $$ \int x^{\mu}\mathrm{d}x=\frac{x^{\mu +1}}{\mu +1}+C, \left({\mu \neq -1}\right) $$

    Here is a function plot:

    \begin{center}
        \begin{tikzpicture}
            \begin{axis}[xlabel=$x$,ylabel={$f(x)$},legend pos=outer north east,axis lines=left]
                \addplot[color=red,domain=-3:3,samples=100]{exp(-x^2/2)};
                \addplot[color=blue,domain=-3:3,samples=100]{exp(-x^2/3)};
                \addplot[color=orange,domain=-3:3,samples=100]{exp(-x^2/4)};
                \legend{$\exp(-x^2/2)$,$\exp(-x^2/3)$,$\exp(-x^2/4)$}
            \end{axis}
        \end{tikzpicture}
    \end{center}
\end{document}
```

If you are interested in `LaTeX`, you can look up related materials. For now, let's get back to the main topic. If I have time, I will also write articles about using `LaTeX`.

## Installing TeX Live

The latest version at the moment is `TeX Live 2020`. You can download the online installer from the [official website](https://www.tug.org/texlive/), but it is more recommended to download the full ISO installer directly. You can click this [link](http://mirror.ctan.org/systems/texlive/Images/texlive2020.iso) to download it; this address automatically selects a suitable mirror. If the download is very slow, you can also choose a mirror manually from the addresses below, or use a download tool such as Thunder:

- Tsinghua University (Beijing): <https://mirrors.tuna.tsinghua.edu.cn/CTAN/systems/texlive/Images/texlive2020.iso>
- Beijing Jiaotong University (Beijing): <https://mirror.bjtu.edu.cn/ctan/systems/texlive/Images/texlive2020.iso>
- Shanghai Jiao Tong University (Shanghai): <https://mirrors.sjtug.sjtu.edu.cn/ctan/systems/texlive/Images/texlive2020.iso>
- University of Science and Technology of China (Hefei): <https://mirrors.ustc.edu.cn/CTAN/systems/texlive/Images/texlive2020.iso>
- Chongqing University (Chongqing): <https://mirrors.cqu.edu.cn/CTAN/systems/texlive/Images/texlive2020.iso>
- Tencent Cloud: <https://mirrors.cloud.tencent.com/CTAN/systems/texlive/Images/texlive2020.iso>

After downloading, you can open the ISO directly in File Explorer (supported on Windows 10, using a virtual drive), or open it with an archive tool and extract it. Whichever method you use, keep the ISO file or the extracted files so that you can install packages later.

Double-click `install-tl-windows.bat` to run it

![image-20201203205630699](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/dc45e7.png)

Click `Advanced`, change the default installation path, and then click Install

![image-20201203205818216](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/25c3de.png)

The installer is large, so please wait patiently

![image-20201203205928065](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/58d3d3.png)

After installation, you can open the `TeXworks editor` directly to edit `tex` files and compile them to `pdf`. If you can live with the unattractive `TeXworks` interface, you can actually stop reading here. Besides `Visual Studio Code`, you can also use any text editor you like, including `vim`, `emacs`, and `notepad++`. After configuring syntax highlighting and shortcut commands, they can all work normally.

![image-20201203200900391](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/b61eb4.png)

## Configuring Visual Studio Code

Installing `Visual Studio Code` will not be covered here. Just install the extensions `LaTeX Workshop` and `LaTeX Utilities`

![image-20201203165405193](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/281094.png)

After installation, click the settings option of the `LaTeX Workshop` extension

![image-20201203201257832](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/8c4677.png)

Search for `tools`, then choose to edit in `settings.json` (this will insert the default configuration)

![image-20201203201359586](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/c0743f.png)

Add the following parameters at the front, and do not forget the trailing comma

```json
        {
            "name": "xelatex",
            "command": "xelatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-output-directory=%OUTDIR%",
                "%DOCFILE%"
            ],
            "env": {}
        },
```

![image-20201203201816560](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/faef01.png)

Go back to the extension settings page. There is a `Recipes` configuration description above. Likewise, click to edit in `settings.json` (this will insert the default configuration), add the following parameters at the front, and again do not forget the trailing comma

```json
        {
            "name": "xelatex",
            "tools": [
                "xelatex"
            ]
        },
```

![image-20201203201909440](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/b3b213.png)

## Usage

Open a folder, create a new tex file, paste the earlier code into it, click the arrow in the upper right to compile, or use the shortcut `Ctrl+Alt+B`. After it succeeds, you can click `View LaTeX PDF` on the left. By default, a browser will open to view it.

![image-20201203202813198](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/68579a.png)

You can also look at the directory where the file is located. Besides the generated `pdf` file, you will find some other files.

![image-20201203203020259](https://pic-1251468582.file.myqcloud.com/pic/2021/11/04/826905.png)

## References

1. [TeX Live Download and Installation Guide](https://liam.page/texlive/)
2. [Writing LaTeX with VSCode](https://zhuanlan.zhihu.com/p/38178015)
3. [Setting Up a LaTeX Environment in 2020](https://zhuanlan.zhihu.com/p/58811994)
