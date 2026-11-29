---
title: "在 WSL 里用 Hugo + PaperMod 搭一个博客（从装环境到跑起来）"
date: 2026-11-26T22:40:00+08:00
draft: false
summary: "记录用 Hugo 静态站点生成器搭本博客的全过程：WSL2 里装 Hugo 0.170.1、用 hugo new site 建站、以 git submodule 引入 PaperMod 主题、配置 hugo.toml 的六大菜单与 JSON 输出，最后 hugo server 跑起来，并列出五个真实的踩坑点。"
categories: ["博客搭建"]
tags: ["Hugo", "PaperMod", "WSL", "GitHub Pages"]
---

选 Hugo 的理由很实在：它是单个二进制文件，不需要装 Node.js 或 Python 运行时；生成速度按毫秒算；主题生态里有 PaperMod 这种开箱即用的干净风格。对一台只跑着 WSL 的笔记本来说，没有比这更省事的方案了。

这篇按我实际操作顺序记一遍，包含命令、配置和四个踩过的坑。

## 一、环境

- Windows 11 + WSL2，发行版 Ubuntu 26.04 LTS
- Hugo 0.170.1（非 extended 版，PaperMod 用不到 SCSS 编译）
- Git 2.53.0

## 二、安装 Hugo

Ubuntu 软件源里的 Hugo 版本通常比较旧，直接下官方 deb 包更省事：

```bash
cd ~/Downloads
# 从 github.com/gohugoio/hugo/releases 下载 hugo_0.170.1_linux-amd64.deb，然后：
sudo dpkg -i hugo_0.170.1_linux-amd64.deb
```

验证：

```bash
hugo version
```

```text
hugo v0.170.1-c8b03de9564cf846a3986e879727d638bb96ab33 linux/amd64 BuildDate=2026-11-17T16:38:13Z VendorInfo=gohugoio
```

命令能跑、版本号能打出来，环境这一步就算过了。`which hugo` 应该返回 `/usr/local/bin/hugo`。

## 三、创建站点

```bash
cd ~/MyBlog
hugo new site LokiXBlog
cd LokiXBlog
```

生成出来是这样一个骨架：

```text
LokiXBlog/
├── archetypes/     # 新建文章时的模板
├── assets/         # 需要 Hugo 处理的资源
├── content/        # 文章正文，最重要的目录
├── data/
├── i18n/
├── layouts/        # 自定义模板，会覆盖主题
├── static/         # 原样拷贝的文件（图片放这里）
├── themes/         # 主题
└── hugo.toml       # 全站配置
```

## 四、用 submodule 引入 PaperMod

这一步有个要求：**必须用 `git submodule`，不能直接 `git clone` 或下载 zip 解压进去**。因为主题是一个独立仓库，submodule 能让主仓库记住"我用的是主题仓库的哪个提交"，换台机器 `git clone --recursive` 就能完整还原。

```bash
git init
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

成功后根目录会多出一个 `.gitmodules` 文件：

```ini
[submodule "themes/PaperMod"]
	path = themes/PaperMod
	url = https://github.com/adityatelange/hugo-PaperMod.git
```

`.gitmodules` 和 `themes/PaperMod` 目录同时存在，才说明 submodule 加对了。如果之前已经用 `git clone` 把主题放进去了，得先删掉 `themes/PaperMod`（连它里面的 `.git` 一起），再执行上面这条命令。

## 五、配置 hugo.toml

Hugo 0.110 之后的配置文件叫 `hugo.toml`（以前叫 `config.toml`），两种名字都能识别，但别同时存在。

最小可用配置长这样：

```toml
baseURL = 'http://localhost:1313/'
locale = 'zh-cn'
defaultContentLanguage = 'zh'
hasCJKLanguage = true
title = 'LokiX 的博客'
theme = 'PaperMod'

# 首页文章列表从 content/posts/ 取
mainSections = ["posts"]

# 搜索功能的前提：首页额外输出 JSON 索引
[outputs]
  home = ["HTML", "RSS", "JSON"]
```

然后是六个菜单项，`weight` 决定排列顺序：

```toml
[menu]
  [[menu.main]]
    name = "首页"
    url = "/"
    weight = 10
  [[menu.main]]
    name = "关于"
    url = "/about/"
    weight = 20
  [[menu.main]]
    name = "标签"
    url = "/tags/"
    weight = 30
  [[menu.main]]
    name = "分类"
    url = "/categories/"
    weight = 40
  [[menu.main]]
    name = "归档"
    url = "/archives/"
    weight = 50
  [[menu.main]]
    name = "搜索"
    url = "/search/"
    weight = 60
```

菜单里的 `url` 都是**页面必须真实存在**的路径。只配菜单不建页面，点进去就是 404，这一点很容易在检查时翻车。

## 六、本地跑起来

```bash
hugo server -D
```

`-D` 表示把 `draft: true` 的草稿也一起渲染出来，写文章时方便预览。终端会输出：

```text
Web Server is available at http://localhost:1313/ (bind address 127.0.0.1)
```

浏览器打开 `http://localhost:1313/` 就能看到站点。改了配置或文章，Hugo 会自动重建并刷新页面，不用手动重启。

## 七、五个真实的坑

**1. `baseURL` 忘了改**

`hugo new site` 生成的是 `baseURL = 'https://example.org/'`。本地预览看不出问题，但一旦部署到 GitHub Pages，所有绝对链接和 RSS 都会指向 `example.org`。做线上部署前必须改成 `https://<用户名>.github.io/<仓库名>/`。

**2. 文章写了三篇，首页只显示两篇**

首页列表按 `mainSections = ["posts"]` 过滤，只收 `content/posts/` 目录里的文章。要是有一篇 md 直接扔在 `content/` 根目录，它会照样生成独立页面、照样进 `index.json`——于是**搜索能搜到它，首页却看不到它**。这种"看起来一切正常"的错位最难查。所以所有文章统一放 `content/posts/` 下。

**3. 搜索框能显示但搜不出东西**

搜索靠的是首页输出的 `index.json`。`[outputs] home` 里漏掉 `"JSON"`，`/index.json` 就是 404，搜索页自然永远返回空结果。检查方法只有一条：浏览器直接访问 `http://localhost:1313/index.json`，能看到一大段 JSON 才对。

**4. 构建时冒出 languageCode 的废弃警告**

```text
WARN deprecated: project config key languageCode was deprecated in Hugo v0.158.0
```

网上大部分教程还写着 `languageCode = 'zh-cn'`，在 Hugo 0.158 之后这个键被 `locale` 取代了。把 `languageCode` 删掉、只留 `locale = 'zh-cn'` 就行，功能没有区别。

**5. 主题版本和 Hugo 版本不匹配**

PaperMod 前段时间把模板目录从 `layouts/partials/` 迁到了 `layouts/_partials/`，这是 Hugo 0.146 引入的新约定。如果 Hugo 版本太老，主题会报 `found no layout file` 之类的错。所以装完 Hugo 第一件事是确认版本，别用两年前 apt 里的老版本。

## 八、接下来

站点骨架搭好之后，还需要补：

- `content/posts/` 里的实际文章（首页列表就靠它）
- `content/about.md` 关于页，放姓名、专业和个人照片
- `content/search.md` 搜索页，必须带 `layout: "search"`
- `.gitignore` 排除 `public/`，避免把构建产物提交上去
- GitHub 仓库 + Actions 工作流，让 GitHub Pages 自动部署

本篇的配置和文章都已经在本地跑通，下一步就是把它们推到线上。
