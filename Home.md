> 🌐 **简体中文** · [[繁體中文|Home-zh-TW]] · [[English|Home-en-US]]

# Tsukuyomi (月詠) - 帮助文档

欢迎来到 **Tsukuyomi** 的帮助文档 Wiki！这里包含了完整的使用指南、开发文档和发布说明。

> 🌙 **Tsukuyomi (月詠)** 是一个利用 AI 模型（如 GPT、Claude、Gemini）翻译小说的现代化工具：原文不限语言，可译为简体中文、繁體中文或 English，对日文网络小说与轻小说有专门支持。

---

## 📚 用户帮助文档

### 使用指南

- **[[快速开始|front-page]]** - 快速开始：界面与书籍目标语言、模型配置、建书与导入、翻译编辑、术语角色记忆和数据同步
- **[[外部 Agent / MCP 接入|agent-mcp-guide]]** - 连接 Claude Code、Pi、Antigravity 与浏览器 WebMCP，使用外部 Agent 额度操控书库与翻译小说
- **[[主页介绍|library-guide]]** - 主页桌面 / 平板 / 移动三变体说明：继续阅读 hero、Workbench Metrics、快捷操作、最近编辑
- **[[书籍列表页|books-page-guide]]** - 书籍列表页功能详解、搜索排序、批量操作和管理技巧
- **[[AI 模型配置|ai-models-guide]]** - AI 模型的配置、管理和最佳实践指南
- **[[月詠 · 聊天助手|chat-assistant-guide]]** - 月詠人格、聊天助手功能详解、使用技巧、译文纯净度保证
- **[[AI 导入工作台|import-guide]]** - 网址与文件导入、标签与元信息、批量提取与拆章、草稿整理、更新配方、部分导入、暂停恢复及撤销条件
- **[[系统栏与导航|toolbar-guide]]** - 桌面 sysbar + 左栏图标轨道、平板 / 移动端紧凑 sysbar、任务中心（含后台向量化）/ 同步 / 月詠助手 / 消息历史入口完整说明
- **[[设置说明|settings-guide]]** - 设置页各选项卡详解：AI 模型、代理设置、网站映射与 Firecrawl 回退、API Keys、同步等
- **[[本地嵌入|local-embedding]]** - 本地嵌入引擎完整说明：bekko-embedding-v1-a25m 模型（384 维 mean pooling）、Web Worker 推理与 WebGPU/WASM 后端、任务中心后台向量化区、长文分段嵌入、模型版本与 stale 重算、同步 sync gate、故障排查

### 书籍详情页

- **[[书籍详情页概览|book-details-overview]]** - 书籍详情页桌面 / 平板 / 移动布局，BOOK 卡 + 可折叠 SETTINGS + 目录、三种编辑模式、搜索快捷键、AI 上下文检索
- **[[章节管理|book-details-chapters]]** - 卷和章节的创建、编辑、删除、排序和组织管理
- **[[内容编辑|book-details-editing]]** - 编辑模式、段落编辑、撤销重做、搜索替换等功能详解
- **[[AI 翻译功能|book-details-translation]]** - AI 翻译、润色、校对，任务队列、任务中心与批量启动的使用方法
- **[[术语管理|book-details-terminology]]** - 术语库的创建、管理和使用,确保翻译一致性
- **[[角色设定管理|book-details-characters]]** - 角色信息的管理和使用,提升 AI 翻译准确性
- **[[记忆管理|book-details-memory]]** - 记忆库的创建和管理,为 AI 提供丰富的上下文信息

### 📋 更新日志

查看最近的版本更新：

- **[[v0.21.1|RELEASE_NOTES_v0.21.1]]** - 修复本地向量化频繁重算与队列计数不准：章节缓存引入双签名，改译文、改章名或切目标语言原地复用向量；精准收敛编辑维护范围，空章节与长单段记忆不再循环重算；队列补齐进行中/失败计数守恒、分类型剩余时间估算与多标签页协调；任务中心显示扫描态与实时会话进度，记忆面板横幅仅按记忆维度展示
- **[[v0.21.0|RELEASE_NOTES_v0.21.0]]** - 记忆相关度改为取语义与字面证据中较强的一项，原文写法一出现就带出，无嵌入时也按正文召回；外部 Agent 取块按响应字节收口、提交可带回下一块并做机械校验；手动编辑与 Agent 共用一套校验；桌面版、爬虫、MCP 服务与 Gist 同步安全加固；修复平板工具栏弹层闪退等问题
- **[[v0.20.0|RELEASE_NOTES_v0.20.0]]** - 整章任务改为全局队列，顶部任务中心统一管理并支持批量启动与并发设置；新增外部 Agent 工作台（MCP / WebMCP）；AI 导入改为「来源 → 整理 → 导入」三步引导；月詠入口移到顶部栏、新增月詠桌宠，统一页头、按钮与设置页；模型资料在线查询最新目录；依赖安全告警清零
- **[[v0.19.2|RELEASE_NOTES_v0.19.2]]** - 桌面版升级到 Electron 45 修复安全公告（macOS 版需 13+）；修复なろう多页目录误判下一页、前言后记多余空行与 AI 导入 HTML 多余空段落（#137），桌面版连续抓取偶发失败；vue-i18n 等依赖安全更新
- **[[v0.19.1|RELEASE_NOTES_v0.19.1]]** - 修复「はい」等短台词在开启原文校验时被反复拒绝导致翻译死循环（#135）；纯符号、emoji、颜文字与英文短句的原文校验容忍全半角、省略号、emoji 变体与大小写差异

[查看所有更新日志](https://github.com/rozx/Tsukuyomi/releases)

---

## 🛠️ 开发者文档

- **[[构建故障排查|BUILD_TROUBLESHOOTING]]** - 构建问题诊断和解决方案
- **[[主题指南|THEME_GUIDE]]** - 自定义主题开发指南
- **[[翻译指南|TRANSLATION_GUIDE]]** - 为 Tsukuyomi 贡献翻译

---

## 🔗 相关链接

- [GitHub 仓库](https://github.com/rozx/Tsukuyomi)
- [问题反馈](https://github.com/rozx/Tsukuyomi/issues)
- [讨论区](https://github.com/rozx/Tsukuyomi/discussions)
- [发布页面](https://github.com/rozx/Tsukuyomi/releases)

---

> 💡 **提示**: 使用右侧的侧边栏快速导航到各个文档章节。
