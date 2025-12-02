# 个人博客

一个用于记录技术、生活与思考的个人博客仓库。支持使用 Markdown 写作、标签分类与自定义样式，适合作为 GitHub Pages 或任意静态网站托管平台的发布源。

## 特性

- Markdown 写作，支持代码高亮
- 标签与分类（根据站点生成器支持）
- 本地预览与自动构建
- 可扩展主题与自定义样式
- 支持部署到 GitHub Pages/自有服务器/任意静态托管

## 本地运行

本仓库可以基于常见静态站点生成器运行（如 Jekyll、Hexo 或 Hugo）。请根据实际使用的工具选择以下指令：

### 使用 Jekyll

```bash
bundle install
bundle exec jekyll serve
# 访问 http://localhost:4000
```

### 使用 Hexo

```bash
npm install
npx hexo server
# 访问 http://localhost:4000
```

### 使用 Hugo

```bash
hugo server -D
# 访问 http://localhost:1313
```

如果不确定站点生成器，请查看仓库根目录是否存在以下文件以判断：

- Jekyll：`_config.yml`、`_posts/`
- Hexo：`_config.yml`、`source/`
- Hugo：`config.*`、`content/`

## 写作指南

建议在对应的文章目录下（如 Jekyll 的 `_posts/`，Hexo 的 `source/_posts/`，Hugo 的 `content/posts/`）新建 Markdown 文件，命名规范如下：

```
YYYY-MM-DD-文章标题.md
```

文章示例（以 Jekyll Front Matter 为例）：

```yaml
---
title: "示例文章标题"
date: 2025-12-02 10:00:00 +0800
tags: [技术, 随笔]
categories: [Blog]
description: "这是一篇示例文章的摘要"
---

这里是文章正文，支持普通 Markdown 语法、代码块与图片。
```

## 目录结构（示例）

- `_posts/` 或 `source/_posts/` 或 `content/posts/`：文章内容
- `assets/` 或 `static/`：静态资源（图片、样式、脚本）
- `themes/` 或 `layouts/`：主题与布局
- `config`/`_config.yml`：站点配置

实际结构可能因所选生成器不同而略有差异。

## 部署

### 部署到 GitHub Pages

- 将构建产物（如 Jekyll 的 `_site/`、Hexo 的 `public/`、Hugo 的 `public/`）推送到 `gh-pages` 分支或启用 Pages 的自动构建。
- 在 GitHub 仓库的 `Settings → Pages` 中选择发布来源。

### 自托管/其他平台

- 将构建后的静态文件上传到服务器或任意静态托管平台（如 Netlify、Vercel、Cloudflare Pages）。

## 贡献

- 欢迎通过 Issue 或 Pull Request 提出建议与改进。
- 遵循现有目录与配置约定，保持代码与内容风格一致。

## 许可

- 请查看仓库根目录的 `LICENSE` 文件以了解具体许可信息。

---

如需个性化定制（主题、导航、评论系统、搜索等），可在现有生成器的配置与主题中进行调整。
