# 岸线 · Shoreline — 彭德栩的个人博客

一个纯静态、零构建的卡通海景风个人博客，原生 HTML + CSS + JavaScript，Hash 路由，可直接部署到 GitHub Pages。

## 目录结构

```
.
├── index.html                  # 站点入口（所有样式与脚本内联）
├── assets/
│   └── sea-illustration.jpg    # 首屏海景插画
└── README.md
```

## 在线地址

- 仓库：https://github.com/PDxxxxxx/shoreline-blog
- 站点：https://pdxxxxxx.github.io/shoreline-blog/

## 部署到 GitHub Pages（已完成）

1. 把 `index.html`、`assets/`、`README.md` 推送到 `main` 分支根目录。
2. 仓库 **Settings → Pages**：Source 选 **Deploy from a branch**，Branch 选 `main`、目录 `/ (root)`。
3. 等待首次构建完成后访问 Pages 地址。

## 上线前可替换

- [ ] 邮箱：`mailto:2762658079@qq.com` 保持或替换
- [ ] 首屏插画：`index.html` 使用本地 `assets/sea-illustration.jpg`，随仓库一起上传即可
- [ ] `index.html` 头部 `og:url`、`og:image` 补成 Pages 绝对地址（可选）

## 自定义内容

文章和项目都写在 `index.html` 底部 `<script>` 的 `POSTS`、`PROJECTS` 数组里：

- `POSTS`：标题、日期、标签、摘要、正文段落
- `PROJECTS`：名称、简介、正文段落 `body`、技术栈标签，以及项目详情里的图片 `gallery`、视频 `videos`、外链 `links`

新增一篇文章或一个项目，按数组格式补一条即可，无需任何构建工具。

### 项目详情里放图片和视频

项目卡片点击进入详情页（`#/project/<id>`），每个项目支持两类素材：

- **截图画廊 `gallery`**：把图片放到 `assets/projects/<项目名>/`，条目形如
  `{ src:"assets/projects/g1/shot1.jpg", alt:"现场截图", caption:"建图与点位导航" }`
- **演示视频 `videos`**：
  - 本地视频：`{ kind:"video", src:"assets/projects/g1/demo.mp4", title:"演示视频" }`
  - 外链嵌入（B 站 / YouTube 播放器地址）：`{ kind:"embed", src:"https://player.bilibili.com/player.html?bvid=…", title:"演示视频" }`
- **外链按钮 `links`**：`{ label:"代码仓库", href:"https://github.com/…" }`

注意：本地视频建议控制在 10MB 以内；文件过大时优先用外链嵌入或图床 / CDN，避免仓库和 Pages 体积膨胀。

## 优化建议（可选）

- 首屏插画已压缩到约 245KB（1536×1536，JPEG 质量 80），如需更小可再降到 1024px
- GitHub 用户名、邮箱、文章与项目内容按真实信息替换后再公开发布

## 说明

- 无前端框架、无外部 JS 依赖，字体使用系统中文黑体栈
- 路由为 Hash 形式（`#/home`、`#/articles`…），GitHub Pages 不需要额外 404 重定向
- 文章与项目当前为演示数据，上线前替换为真实内容
