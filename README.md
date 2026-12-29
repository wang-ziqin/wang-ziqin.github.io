# Ziqin Wang · 个人主页

[English](https://wang-ziqin.github.io/) · [中文](https://wang-ziqin.github.io/zh.html) · [X](https://x.com/theunscalable)

首页采用 [Minimal Light](https://github.com/yaoyao-liu/minimal-light/tree/3786d5d480d2cfb1e384ae83bf43752998d78f80) 的双栏布局和 Crimson Pro 字体。英文入口是 `index.md`，中文入口是 `zh.md`。姓名、学校、头像、GitHub 和 X 链接在 `_config.yml` 中设置。博客和论文共用 Blog & Publications 栏目，暂时没有内容时只显示标题。

## 写一篇博客

在 `_posts/` 新建一个 Markdown 文件，例如 `2026-12-30-gripper-notes.md`。文件名由日期和简短的网址名称组成。每篇文章使用不同的网址名称。

```markdown
---
title: 夹爪的开度是怎么测的？
lang: zh-CN
description: 从两根夹指的位置算出指尖之间的距离。
topic: 机器人
---

从一把直尺说起。
```

保存后重新构建。首页显示最新三篇，全部文章在归档中按年份排列。只写一种语言的文章也会显示在两版首页上，并标出语言。可以省去封面。如果有图，放在 `assets/images/`，在文首增加 `image: assets/images/文件名` 和 `image_alt: 图片说明` 即可。

要提供译文，两篇使用相同的 `translation_key` 和日期，分别设置 `lang: en` 与 `lang: zh-CN`。中文版的文件名可在结尾加 `-zh`。两版文章可以直接切换。

如果暂时不想展示某一篇，在对应文件的开头设置 `published: false`。隐藏文章只影响生成的网站，公开仓库中的源文件依然可见。

## 添加论文

把 `_data/publications.yml` 中的空列表 `[]` 换成论文条目。每条记录填写标题 `title`，可选字段包括作者 `authors`、发表信息 `venue` 和论文网址 `url`。中英文主页共用这份列表。

## 本地预览

使用 Ruby 3.3 或更新版和 Bundler。在项目目录运行以下命令，第一次使用时会将所需依赖安装到本项目的 `vendor/bundle/`。

```sh
sh _scripts/build
python3 -m http.server 8764 --bind 127.0.0.1 --directory _site
```

打开 [英文主页](http://127.0.0.1:8764/) 或 [中文主页](http://127.0.0.1:8764/zh.html)。也可以直接打开 `_site/index.html`。修改源文件后运行 `sh _scripts/build`，刷新即可。直接编辑 `_site` 的改动会在下次构建时丢失。

## 发布

本网站使用 `wang-ziqin/wang-ziqin.github.io` 仓库。推送到 `main` 的源码由 GitHub Pages 使用 Jekyll 构建。构建结果见 [网站部署记录](https://github.com/wang-ziqin/wang-ziqin.github.io/actions)。参考 [GitHub Pages 文档](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-content-to-your-github-pages-site-using-jekyll)。

## 素材

- 布局和基础样式改编自 Yaoyao Liu 的 Minimal Light，CC0 许可见 `assets/css/minimal-light-license.txt`。
- [Crimson Pro](https://fontsource.org/fonts/crimson-pro) 以 WOFF2 格式存放在本站，许可见 `assets/fonts/OFL.txt`。
- [Octicons](https://github.com/primer/octicons) 的 GitHub 和书本图标使用 MIT 许可，见 `assets/images/octicons-license.txt`。
- 姓名和学校取自 [公开 GitHub 资料](https://github.com/wang-ziqin)。网站头像单独存放在 `assets/images/profile.jpg`。
