<p align="center">
  <img src="public/yyc3-family.png" alt="YYC³ Family" width="100%" />
</p>

<h1 align="center">YYC³ AI Baby Application · YYC3-XY UI/UX</h1>

<p align="center"><strong>面向母婴成长与智能陪伴场景的 React 应用</strong></p>

<!-- yyc3:standard-badges -->
<p align="center">
  <a href="https://github.com/YYC-Cube/YYC3-AI-Baby-Application/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/YYC-Cube/YYC3-AI-Baby-Application/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
  <a href="https://github.com/YYC-Cube/YYC3-AI-Baby-Application/actions/workflows/deploy-pages.yml"><img src="https://img.shields.io/github/actions/workflow/status/YYC-Cube/YYC3-AI-Baby-Application/deploy-pages.yml?branch=main&style=flat-square&label=Pages" alt="Pages"></a>
  <a href="https://ai-baby.yyc3.top"><img src="https://img.shields.io/badge/site-ai-baby.yyc3.top-00d4ff?style=flat-square&logo=githubpages&logoColor=white" alt="Live Site"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/YYC-Cube/YYC3-AI-Baby-Application?style=flat-square" alt="License"></a>
  <a href="https://github.com/YYC-Cube/YYC3-AI-Baby-Application"><img src="https://img.shields.io/github/last-commit/YYC-Cube/YYC3-AI-Baby-Application?style=flat-square" alt="Last Commit"></a>
  <a href="https://github.com/YYC-Cube/YYC3-AI-Baby-Application"><img src="https://img.shields.io/github/languages/top/YYC-Cube/YYC3-AI-Baby-Application?style=flat-square" alt="Top Language"></a>
  <a href="https://github.com/YYC-Cube/YYC3-AI-Baby-Application"><img src="https://img.shields.io/github/repo-size/YYC-Cube/YYC3-AI-Baby-Application?style=flat-square" alt="Repo Size"></a>
  <a href="package.json"><img src="https://img.shields.io/badge/version-v0.1.0-blue?style=flat-square" alt="Version"></a>
  <img src="https://img.shields.io/badge/React%2018-61DAFB?style=flat-square&logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/Vite%208-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind%204-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind 4">
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/contributions-welcome-orange?style=flat-square" alt="Contributing"></a>
  <a href="CODE_OF_CONDUCT.md"><img src="https://img.shields.io/badge/code_of_conduct-v2.1-red?style=flat-square" alt="Code of Conduct"></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/security-policy-blueviolet?style=flat-square" alt="Security"></a>
</p>

> **_YYC³_**（YanYuCloudCube™ · 注册商标）
> _言启象限 | 语枢未来_
> **_Words Initiate Quadrants, Language Serves as Core for Future_**
> _万象归元于云枢 | 深栈智启新纪元_
> **_All things converge in cloud pivot; Deep stacks ignite a new era of intelligence_**

基于 React 18 + Vite 8 + TypeScript + Tailwind 4 的 AI Baby 前端应用，集成 MUI / Radix / Ant Design 等组件体系与多页面成长/陪伴体验，通过 GitHub Pages 直接部署构建产物。

## ✨ 特性

- AI Baby 多页面交互界面（`src/`）
- React 18 + Vite 8 + Tailwind 4 + MUI / Radix / Ant Design 组件体系
- Figma Make 配置与资源管线（`.figma/`、`assets/`）
- 独立 `vite.figma.config.ts` 构建配置
- GitHub Pages 应用部署（ai-baby.yyc3.top）

## 🚀 快速开始

```bash
pnpm install --frozen-lockfile
pnpm dev
pnpm build
```

<!-- yyc3:architecture -->
## 🧭 图标可视化架构

```text
┌──────────────────────────────────────────────────────────────┐
│  🎨 页面与交互层    src/ · React 18 页面与组件                   │
├──────────────────────────────────────────────────────────────┤
│  🧩 UI 组件体系     MUI · Radix · Ant Design · Tailwind 4       │
├──────────────────────────────────────────────────────────────┤
│  ⚙️ 构建与资源      Vite 8 · vite.figma.config.ts · assets/      │
├──────────────────────────────────────────────────────────────┤
│  🚀 交付与部署      dist/ 构建 · GitHub Pages（ai-baby）          │
└──────────────────────────────────────────────────────────────┘
```

- **源码**：`src/` 为应用页面与组件；`assets/` 存放静态资源。
- **构建**：`pnpm build`（`vite build --config vite.figma.config.ts`）输出 `dist/`。
- **部署**：`deploy-pages.yml` 构建并发布 `dist/`，自定义域 `ai-baby.yyc3.top`。

<!-- yyc3:dev-docs -->
## 📚 开发文档

| 文档 | 说明 |
| --- | --- |
| [00-项目现状审核报告](docs/yyc3-top-20261224/00-项目现状审核报告.md) | 基线、文档/CI/安全现状审核 |
| [01-任务规划与节点目标](docs/yyc3-top-20261224/01-任务规划与节点目标.md) | 目标、节点与验收标准 |
| [02-执行日志与进度跟踪](docs/yyc3-top-20261224/02-执行日志与进度跟踪.md) | 实施记录与验证证据 |
| [03-总结文档与状态同步](docs/yyc3-top-20261224/03-总结文档与状态同步.md) | 交付总结、残留与交接 |

社区规范：[贡献指南](CONTRIBUTING.md) · [行为准则](CODE_OF_CONDUCT.md) · [安全政策](SECURITY.md) · [许可证](LICENSE)

## 📄 许可证

[MIT](LICENSE) © 2026 YanYuCloudCube™（YYC³）

---

> ***YanYuCloudCube***
> *言启象限 | 语枢未来*
> *Words Initiate Quadrants, Language Serves as Core for Future*
> *万象归元于云枢 | 深栈智启新纪元*
