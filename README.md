# Baird Cheng · 个人主页

AI 产品经理 / Agent 方向的个人主页，基于 [Astrofy](https://github.com/manuelernestog/astrofy)（MIT）主题构建。

线上地址：https://bairdcheng.github.io/

## 内容在哪改

| 想改什么 | 改哪个文件 |
|---|---|
| 站点标题与描述 | `src/config.ts` |
| 首页文案与精选项目 | `src/pages/index.astro` |
| 项目列表 | `src/content/projects/*.md`（每个项目一个文件） |
| 文章 | `src/content/blog/*.md` |
| 侧边栏导航 | `src/components/SideBarMenu.astro` |
| 联系方式 | `src/components/SideBarMenu.astro`、`src/pages/index.astro` |

## 本地预览

```bash
pnpm install
pnpm dev
```

## 部署

推送到 `main` 分支后，GitHub Actions 自动构建并发布到 GitHub Pages（见 `.github/workflows/deploy.yml`）。

## 说明

- 项目源码为私有仓库，本站只做项目复盘，不含任何项目源代码。
- 主题版权见 `LICENSE`。
