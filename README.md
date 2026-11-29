# LokiXBlog

长安大学《Linux 基础及应用》课程大作业：用 Hugo + PaperMod 搭建的个人博客。

- 线上地址：<https://lokiggo.github.io/>
- 主题：[PaperMod](https://github.com/adityatelange/hugo-PaperMod)（git submodule 引入）

## 本地运行

环境：Hugo ≥ 0.158（本项目用 0.170.1）、Git

```bash
# 第一次克隆要带 submodules，否则 themes/PaperMod 是空的
git clone --recurse-submodules https://github.com/LoKiGGo/LoKiGGo.github.io.git
cd LoKiGGo.github.io

hugo server -D
# 打开 http://localhost:1313/
```

## 目录结构

```text
content/          文章与页面
  posts/          文章（mainSections 指向这里）
  about.md        关于页
  search.md       搜索页（layout: search）
  archives.md     归档页（layout: archives）
  formulas.md     公式速查（自定义页面，不进菜单）
layouts/          覆盖主题的模板
  _partials/extend_head.html    按 math: true 加载 MathJax
  _partials/extend_footer.html  背景图轮换
  _shortcodes/avatar.html       头像（走 Hugo 图片处理）
  archives.html                 归档模板（中文月份）
assets/           Hugo 处理的资源（会被压缩）
  css/extended/custom.css       自定义样式
  images/                       头像与背景原图
static/vendor/mathjax/          MathJax 本体（本地，不依赖 CDN）
hugo.toml         站点配置
```

## 部署

推送到 `main` 分支后，GitHub Actions 会自动：

1. `actions/checkout` 带 `submodules: recursive` 拉取 PaperMod 主题
2. `peaceiris/actions-hugo` 安装 Hugo 0.170.1
3. `hugo --minify --gc` 构建
4. `peaceiris/actions-gh-pages` 把 `public/` 推到 `gh-pages` 分支

GitHub Pages 从 `gh-pages` 分支发布。

## 遇到的问题与解决办法

**1. 首页列不出文章**

PaperMod 靠 `mainSections` 过滤首页列表，且只认 `content/posts/` 目录。文章放在 `content/` 根目录时，它照样生成独立页面、也进搜索索引，但首页看不到——最难查的那种"看起来都正常"。

**2. 搜索框能用但搜不出结果**

搜索依赖首页输出的 `index.json`，`[outputs] home` 里漏掉 `"JSON"`，`/index.json` 就 404。检查方法：浏览器直接访问 `/index.json`。

**3. 改了自定义样式，页面没变化**

Hugo 只写不删，`public/assets/css/` 里会同时留着新旧两个带哈希的 `stylesheet.*.css`。构建前先 `rm -rf public` 再 `hugo`。

**4. `jsonify` 塞进 `<script>` 后被二次转义**

写背景轮换时用 `<script type="application/json">{{ $urls | jsonify }}</script>`，Hugo 在 JS 上下文里又转义了一层，`JSON.parse` 拿到的是字符串而不是数组。改成直接拼 JS 数组字面量 `window.__BG_IMAGES__ = ["…"]`。

**5. 公式里的中文会掉字**

MathJax 的 SVG 输出下，`\text{中文}` 渲染异常。中文说明一律写在公式外面。

**6. `languageCode` 在 Hugo 0.158 后废弃**

构建会打 `WARN deprecated`，改用 `locale`。

**7. 主题版本与 Hugo 版本不匹配会报 `found no layout file`**

PaperMod 新版模板目录是 `layouts/_partials/`，要求 Hugo ≥ 0.146。装完先 `hugo version` 确认。

## 参考

- Hugo 文档：<https://gohugo.io/documentation/>
- PaperMod 文档：<https://github.com/adityatelange/hugo-PaperMod/wiki>
