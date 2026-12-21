<script>
const images = {
  background: "/static/images/background.jpg"
}
const icons = {
  backDark: "/static/icons/back-dark.png",
  backLight: "/static/icons/back-light.png",
  favicon: "/static/icons/favicon.png"
};
const tab = {
  data: [
    {
      title: "桌面与 AI 工具",
      icon: "mdi-rocket-launch-outline",
      cards: [
        {
          title: "SplitStack",
          describe: "macOS 双栈分屏窗口管理器 — 120fps GPU 平移切换、新窗口智能落对侧与液态玻璃 Cmd+Tab 接管（无需关闭 SIP）",
          img: "/static/images/showcase/splitstack.svg",
          link: "https://lushan.tech/SplitStack/",
          github: "https://github.com/LuShan123888/SplitStack",
        },
        {
          title: "BobWordbook",
          describe: "Bob 翻译查词同步插件 — 划词自动同步至扇贝生词本与本地 Markdown（Schema v3 + Go Helper）",
          img: "/static/images/showcase/bobwordbook.svg",
          link: "https://lushan.tech/BobWordbook/",
          github: "https://github.com/LuShan123888/BobWordbook",
        },
        {
          title: "VideoCaptions",
          describe: "B站、YouTube 与本地视频字幕提取工具 — 原生字幕 API + Apple Silicon MLX Whisper ASR，支持 CLI 与 MCP Server",
          img: "/static/images/showcase/videocaptions.svg",
          link: "https://lushan.tech/VideoCaptions/",
          github: "https://github.com/LuShan123888/VideoCaptions",
        },
        {
          title: "SyncSkills",
          describe: "面向自建 AI Agent Skill 的 Git + Symlink 生命周期管理器，支持多 Agent 同步、只读 dry-run 与哈希防漂移",
          img: "/static/images/showcase/syncskills.svg",
          link: "https://lushan.tech/SyncSkills/",
          github: "https://github.com/LuShan123888/SyncSkills",
        },
      ],
    },
    {
      title: "Web 与全栈",
      icon: "mdi-layers-triple-outline",
      cards: [
        {
          title: "云记贝 · TallyFrontend",
          describe: "基于 Vue 2 + Vuetify 的个人记账 Web 应用、管理后台与 UniApp 小程序，内置零后端浏览器本地 Demo 模式可直接体验",
          img: "/static/images/showcase/tallyfrontend.svg",
          link: "https://tally.lushan.tech/",
          github: "https://github.com/LuShan123888/TallyFrontend",
        },
        {
          title: "云记贝后端 · TallyBackend",
          describe: "云记贝 Spring Boot 后端服务 — JWT RBAC、MyBatis-Plus、MySQL、Redis、Sentinel、Druid、EasyExcel 与 OCR 识图记账",
          img: "/static/images/showcase/tallybackend.svg",
          link: "https://tally.lushan.tech/",
          github: "https://github.com/LuShan123888/TallyBackend",
        },
        {
          title: "MyProjects",
          describe: "个人开源项目聚合与展示主页（https://lushan.tech）",
          img: "/static/images/myprojects.jpg",
          link: "https://lushan.tech/",
          github: "https://github.com/LuShan123888/lushan123888.github.io",
        },
        {
          title: "Resume",
          describe: "基于 Vue 构建的在线个人简历站点",
          img: "/static/images/resume.jpg",
          contain: true,
          bg: "#F8FAFC",
          link: "https://resume.lushan.tech",
          github: null,
        },
      ],
    },
    {
      title: "知识库与归档",
      icon: "mdi-book-open-page-variant-outline",
      cards: [
        {
          title: "SoftwareMagic",
          describe: "基于 Hexo + Fluid 构建的个人编程与计算机科学知识库，收录 800+ 篇覆盖后端、语言、算法、网络与 DevOps 的笔记",
          img: "/static/images/showcase/softwaremagic.svg",
          link: "https://softwaremagic.lushan.tech/",
          github: "https://github.com/LuShan123888/SoftwareMagic",
        },
        {
          title: '"光光爱"微信小程序后台管理系统',
          describe:
              '“光光爱”是利用互联网平台优势解决用餐浪费和小额捐赠的微信小程序，包含光盘打卡、公益宣传、排行榜、爱心捐赠、商城兑换等功能。',
          img: "/static/images/gms.jpg",
          link: null,
          github: null,
        },
      ],
    },
  ]
}

export default {
  images,
  icons,
  tab
};
</script>
