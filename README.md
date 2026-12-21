<div align="center">

# lushan.tech · MyProjects

**Personal open-source project portal for [LuShan123888](https://github.com/LuShan123888), hosted on GitHub Pages at [lushan.tech](https://lushan.tech/).**

<p>
  <a href="https://lushan.tech/"><img src="https://img.shields.io/badge/Live_Portal-lushan.tech-1976D2?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Portal" /></a>
  <img src="https://img.shields.io/badge/Vue-2.6_%2B_Vuetify-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue 2 + Vuetify" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="MIT License" />
</p>

<p>
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a> · <a href="https://lushan.tech/">Open lushan.tech</a>
</p>

</div>

---

## Featured Projects on `lushan.tech`

| Project | Category | Live Site | Repository |
| :--- | :--- | :--- | :--- |
| **SplitStack** | macOS Window Manager | [lushan.tech/SplitStack](https://lushan.tech/SplitStack/) | [LuShan123888/SplitStack](https://github.com/LuShan123888/SplitStack) |
| **BobWordbook** | Bob Plugin & Go Helper | [lushan.tech/BobWordbook](https://lushan.tech/BobWordbook/) | [LuShan123888/BobWordbook](https://github.com/LuShan123888/BobWordbook) |
| **VideoCaptions** | Subtitle CLI & MCP Server | [lushan.tech/VideoCaptions](https://lushan.tech/VideoCaptions/) | [LuShan123888/VideoCaptions](https://github.com/LuShan123888/VideoCaptions) |
| **SyncSkills** | AI Agent Skill Manager | [lushan.tech/SyncSkills](https://lushan.tech/SyncSkills/) | [LuShan123888/SyncSkills](https://github.com/LuShan123888/SyncSkills) |
| **TallyFrontend** | Bookkeeping Web & Demo | [tally.lushan.tech](https://tally.lushan.tech/) | [LuShan123888/TallyFrontend](https://github.com/LuShan123888/TallyFrontend) |
| **TallyBackend** | Spring Boot Bookkeeping API | [tally.lushan.tech](https://tally.lushan.tech/) | [LuShan123888/TallyBackend](https://github.com/LuShan123888/TallyBackend) |
| **SoftwareMagic** | CS Knowledge Base (800+ Notes) | [softwaremagic.lushan.tech](https://softwaremagic.lushan.tech/) | [LuShan123888/SoftwareMagic](https://github.com/LuShan123888/SoftwareMagic) |

---

## Development & Deployment

```bash
git clone https://github.com/LuShan123888/lushan123888.github.io.git
cd lushan123888.github.io

npm install --legacy-peer-deps

# Local preview at http://localhost:8000
NODE_OPTIONS=--openssl-legacy-provider npm run serve

# Production build & publish to GitHub Pages (gh-pages)
NODE_OPTIONS=--openssl-legacy-provider npm run build
npm run deploy
```

> **Note:** Keep this repository named `lushan123888.github.io` so GitHub Pages serves the apex custom domain `https://lushan.tech/` and subpaths `https://lushan.tech/<Repo>/`.

## License

MIT © [LuShan123888](https://github.com/LuShan123888)
