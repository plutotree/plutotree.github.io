---
title: Getting Started with R Markdown on Windows
date: 2022-02-20 19:30:00 +0800
tags: [rmarkdown]
slug: using-rmarkdown-on-windows
---

## R Basics in Practice

- Installation is fairly simple. Download from the [official website](https://cran.r-project.org/) and run the installer. You can choose only x64;

- Use `R Gui` to run R commands:

  - Run `R Gui`

  - Try running commands:

    ```R
    print('hello world!')

    sqrt(2)
    [1] 1.414214
    > plot(1:10,sqrt(1:10))
    ```

  - Check the result:

    ![image-20220221205209820](https://pic-1251468582.file.myqcloud.com/pic/2022/02/22/5233f3.png)

- Run from the command line:

  - Set the environment variable by adding `C:\Program Files\R\R-4.1.2\bin\x64` to `PATH`;
  - Specify statements on the command line
    - Run `rscript.exe -e "sqrt(1:10)"`. You can see that the command line prints the output directly
    - Run `rscript.exe -e "plot(1:10,sqrt(1:10))"`. This time there is no window output, and an `Rplots.pdf` file is generated in the current directory;
  - Run a file
    - Run `rscript.exe "demo.r"`

- Run a specified file from the command line:

  - Use any editor to create the file `demo.r` with the following content

    ```R
    print("hello world!")
    sqrt(1:10)
    ```

  - Run `rscript.exe "demo.r"`

## R Markdown in Practice

### Install R Markdown

Start `R gui`, then run `install.packages("rmarkdown")`. After it runs, you will be asked to choose a download mirror;

### Write an R Markdown File

Use any editor to create the file `demo.rmd` with the following content. It is essentially a Markdown file with embedded R statements, which is where the name R Markdown comes from

````markdown
---
title: "Rmarkdown demo"
output: html_document
---

## Plotting Examples

### Function Curve

```{r}
curve(sin(x), 0, 2*pi)
```

### Bar Chart

```{r}
barplot(c("Male"=48,"Female"=38), main="Number of Male and Female Students")
```

### Scatter Plot

```{r}
plot(1:100, sqrt(1:100))
```

## Summary Statistics

```{r}
data <- read.csv("taxsamp.csv")
knitr::kable(table(data[['征收方式']]))
knitr::kable((table(data[['征收方式']], data[['申报渠道']])))
summary(data[['营业额']])
```
````

### Compile the R Markdown File

Run this statement on the command line: `Rscript.exe -e "library('rmarkdown');render('demo.rmd')"`. You can see a compilation process. Along the way, `demo.knit.md` is generated, and finally `demo.html` is generated

![image-20220222210347215](https://pic-1251468582.file.myqcloud.com/pic/2022/02/22/7d0352.png)

### View the HTML File

Open the generated `demo.html`. The result looks like this:

![image-20220222210531697](https://pic-1251468582.file.myqcloud.com/pic/2022/02/22/503338.png)

## Recommended Tutorials

- [R Language Tutorial by Li Dongfeng](https://www.math.pku.edu.cn/teachers/lidf/docs/Rbook/html/_Rbook/index.html)
- [Zhuang Shanshan's R Language Handbook](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzI1NjUwMjQxMQ==&action=getalbum&album_id=1684900703049138178&scene=173&from_msgid=2247491318&from_itemidx=1&count=3&nolastread=1#wechat_redirect)
- [bookdown: Authoring Books and Technical Documents with R Markdown](https://bookdown.org/yihui/bookdown/about-the-author.html)
