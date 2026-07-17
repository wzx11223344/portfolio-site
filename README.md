# Portfolio Site

个人作品展示站，现代极简风格，单页 HTML 响应式设计。支持暗色/亮色双主题切换。

## 预览

![Preview](./preview.png)

## 特性

- 暗色/亮色双主题（CSS 变量 + JS 一键切换）
- 全屏响应式（手机/平板/桌面）
- 打字机效果标题
- 滚动驱动动画（Intersection Observer）
- 流畅滚动 + 视差效果
- 技能标签云 + 进度条
- 项目作品网格布局
- 联系表单
- SEO 基础优化（Open Graph / Meta Tags）
- Lighthouse 评分 > 90

## 技术栈

- HTML5 + CSS3 + Vanilla JS (自包含单文件)
- Font Awesome 6 (图标)
- Google Fonts - Inter & JetBrains Mono (字体)
- GitHub Actions (自动部署)

## 部署到 GitHub Pages

### 方式一：自动部署（推荐）

1. 将本仓库推送到 GitHub
2. 仓库 Settings → Pages → Source 选择 **GitHub Actions**
3. 推送 `main` 分支，GitHub Actions 自动部署到 `gh-pages` 分支
4. 访问 `https://<你的用户名>.github.io/<仓库名>/`

### 方式二：手动部署

直接将 `index.html` 上传到 GitHub Pages 或任何静态托管服务。

## 自定义指南

### 修改个人信息

在 `index.html` 中搜索以下标记并替换：

| 标记 | 说明 |
|------|------|
| `YOUR_NAME` | 你的姓名 |
| `YOUR_TITLE` | 你的头衔/职位 |
| `YOUR_TAGLINE` | 一句话介绍 |
| `YOUR_AVATAR_URL` | 头像图片 URL |
| `GITHUB_URL` | GitHub 链接 |
| `LINKEDIN_URL` | LinkedIn 链接 |
| `EMAIL_ADDRESS` | 邮箱地址 |

### 修改项目作品

在 `index.html` 中找到 `projects` 数组（约 355 行），按格式添加或修改项目卡片。

### 修改技能

在 `index.html` 中找到 `skills` 数组（约 380 行），调整技能名称、分类和熟练度百分比。

### 主题色

修改 `:root` 和 `[data-theme="dark"]` / `[data-theme="light"]` 中的 CSS 变量即可更换品牌色。

## 文件结构

```
portfolio-site/
├── index.html                 # 作品集主页面（自包含单文件）
├── README.md                  # 本文件
└── .github/workflows/         # GitHub Actions 工作流
    └── deploy.yml             # GitHub Pages 自动部署
```

## License

MIT
