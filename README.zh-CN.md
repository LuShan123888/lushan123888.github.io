<div align="center">

# lushan.tech · MyProjects

**[LuShan123888](https://github.com/LuShan123888) 的个人开源项目聚合与展示主页，托管在 GitHub Pages（[lushan.tech](https://lushan.tech/)）。**

<p>
  <a href="https://lushan.tech/"><img src="https://img.shields.io/badge/访问主页-lushan.tech-1976D2?style=for-the-badge&logo=githubpages&logoColor=white" alt="访问主页" /></a>
  <img src="https://img.shields.io/badge/Vue-2.6_%2B_Vuetify-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue 2 + Vuetify" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="MIT License" />
</p>

<p>
  <a href="./README.md">English</a> · <strong>简体中文</strong> · <a href="https://lushan.tech/">打开 lushan.tech</a>
</p>

</div>

---

## 已收录项目

| 项目 | 分类 | 在线站点 | GitHub 仓库 |
| :--- | :--- | :--- | :--- |
| **SplitStack** | macOS 双栈分屏窗口管理器 | [lushan.tech/SplitStack](https://lushan.tech/SplitStack/) | [LuShan123888/SplitStack](https://github.com/LuShan123888/SplitStack) |
| **BobWordbook** | Bob 查词同步插件与 Go 助手 | [lushan.tech/BobWordbook](https://lushan.tech/BobWordbook/) | [LuShan123888/BobWordbook](https://github.com/LuShan123888/BobWordbook) |
| **VideoCaptions** | B站/YouTube 字幕 CLI 与 MCP | [lushan.tech/VideoCaptions](https://lushan.tech/VideoCaptions/) | [LuShan123888/VideoCaptions](https://github.com/LuShan123888/VideoCaptions) |
| **SyncSkills** | AI Agent Skill 生命周期管理器 | [lushan.tech/SyncSkills](https://lushan.tech/SyncSkills/) | [LuShan123888/SyncSkills](https://github.com/LuShan123888/SyncSkills) |
| **TallyFrontend** | 云记贝前端与零后端 Demo 预览 | [tally.lushan.tech](https://tally.lushan.tech/) | [LuShan123888/TallyFrontend](https://github.com/LuShan123888/TallyFrontend) |
| **TallyBackend** | 云记贝 Spring Boot 后端服务 | [tally.lushan.tech](https://tally.lushan.tech/) | [LuShan123888/TallyBackend](https://github.com/LuShan123888/TallyBackend) |
| **SoftwareMagic** | 个人编程知识库（800+ 篇笔记） | [softwaremagic.lushan.tech](https://softwaremagic.lushan.tech/) | [LuShan123888/SoftwareMagic](https://github.com/LuShan123888/SoftwareMagic) |

---

## 本地开发与部署

```bash
git clone https://github.com/LuShan123888/lushan123888.github.io.git
cd lushan123888.github.io

npm install --legacy-peer-deps

# 启动本地预览（http://localhost:8000）
NODE_OPTIONS=--openssl-legacy-provider npm run serve

# 构建生产产物并部署到 GitHub Pages（gh-pages 分支）
NODE_OPTIONS=--openssl-legacy-provider npm run build
npm run deploy
```

> **说明**：本仓库名称须保持为 `lushan123888.github.io`，这是 GitHub User Pages 绑定根域名 `https://lushan.tech/` 及子路径 `https://lushan.tech/<Repo>/` 的硬性要求。

## 许可证

MIT © [LuShan123888](https://github.com/LuShan123888)
