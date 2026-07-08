# IMD 个人博客主页

这是一个可直接发布的静态首页版本，适合作为后续 Astro 博客项目的视觉和信息架构起点。

当前首页已包含个人身份定位、IMD 数据清洗产品说明、金融风控准入评分卡清洗案例、技术笔记入口和日常感想入口。

## 本地预览

直接在浏览器中打开 `index.html`，或者在当前目录运行：

```bash
python3 -m http.server 4321
```

然后访问 `http://localhost:4321`。

## 发布方式

可以直接把整个 `blog-homepage` 目录发布到 GitHub Pages、Cloudflare Pages、Netlify 或任意静态网站托管服务。

## 后续建议

- 当前已使用真实邮箱 `kyriefeng609@gmail.com`，后续可以继续增加 GitHub、RSS 链接。
- 迁移到 Astro 时，可以保留当前首页结构，把技术笔记和日常感想改为 Markdown / MDX 内容集合。
- 后续新增页面建议优先做 `/product`、`/blog`、`/notes`、`/about`。
