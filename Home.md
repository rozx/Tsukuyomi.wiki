# Tsukuyomi (月詠) - 帮助文档

欢迎来到 **Tsukuyomi** 的帮助文档 Wiki！这里包含了完整的使用指南、开发文档和发布说明。

> 🌙 **Tsukuyomi (月詠)** 是一个利用 AI 模型（如 GPT、Claude、Gemini）进行日本轻小说翻译的现代化工具。

---

## 📚 用户帮助文档


### 使用指南

- **[[快速开始|front-page]]** - Tsukuyomi 翻译器核心功能介绍和快速入门
- **[[主页介绍|library-guide]]** - 主页桌面 / 平板 / 移动三变体说明：继续阅读 hero、Workbench Metrics、快捷操作、最近编辑
- **[[书籍列表页|books-page-guide]]** - 书籍列表页功能详解、搜索排序、批量操作和管理技巧
- **[[AI 模型配置|ai-models-guide]]** - AI 模型的配置、管理和最佳实践指南
- **[[月詠 · 聊天助手|chat-assistant-guide]]** - 月詠人格、聊天助手功能详解、使用技巧、译文纯净度保证
- **[[系统栏与导航|toolbar-guide]]** - 桌面 sysbar + 图标轨道、平板 / 移动端紧凑 sysbar、AI 思考 / 同步 / 消息历史 / 右栏面板入口完整说明
- **[[设置说明|settings-guide]]** - 设置弹窗功能详解、配置选项和最佳实践
- **[[本地嵌入|local-embedding]]** - 本地嵌入引擎完整说明：gte-multilingual-base 模型（CLS pooling）、WebGPU/WASM 后端、批量嵌入面板、长文分段嵌入、模型版本与 stale 重算、同步 sync gate、故障排查

### 书籍详情页

- **[[书籍详情页概览|book-details-overview]]** - 书籍详情页桌面 / 平板 / 移动布局，BOOK 卡 + 可折叠 SETTINGS + 目录、三种编辑模式、搜索快捷键、AI 上下文检索
- **[[章节管理|book-details-chapters]]** - 卷和章节的创建、编辑、删除、排序和组织管理
- **[[内容编辑|book-details-editing]]** - 编辑模式、段落编辑、撤销重做、搜索替换等功能详解
- **[[AI 翻译功能|book-details-translation]]** - AI 翻译、润色、校对功能的使用方法和最佳实践
- **[[术语管理|book-details-terminology]]** - 术语库的创建、管理和使用,确保翻译一致性
- **[[角色设定管理|book-details-characters]]** - 角色信息的管理和使用,提升 AI 翻译准确性
- **[[记忆管理|book-details-memory]]** - 记忆库的创建和管理,为 AI 提供丰富的上下文信息

### 📋 更新日志

查看最近的版本更新：

- **[[v0.14.3|RELEASE_NOTES_v0.14.3]]** - 思考与输出合并为单一时间线、嵌入模型对齐 GTE 官方 CLS 方案、记忆/章节语义检索重写（绝对置信度 + RRF + 长文分段）、翻译流程 Todo 与 preparing 阶段优化
- **[[v0.14.2|RELEASE_NOTES_v0.14.2]]** - 书籍级翻译设置与本书模型覆盖、检查更新工作区、跨设备同步和修订恢复加固、长对话与翻译持久化可靠性修复
- **[[v0.14.1|RELEASE_NOTES_v0.14.1]]** - 修复虚拟滚动章节顶部多出空白（头部偏移重复计入）、底部导航可达；短章节编辑段落时用弹性留白把上下章导航钉在面板底部，不再被顶动
- **[[v0.14.0|RELEASE_NOTES_v0.14.0]]** - 章节段落虚拟滚动 + 自定义滚动条、全仓代码质量重构与 quality-check:ci 门禁、原文格式化按钮、月詠上下文压缩触发修复、安全与正确性评审加固、依赖大升级
- **[[v0.13.0|RELEASE_NOTES_v0.13.0]]** - 月詠（Tsukuyomi）AI 助手人格化、同步墓碑生命周期 v3 根因重写、章节嵌入抖动修复、角色 / 术语命名规则改进、Todo 跨 chunk 清理与会话 bookId 修复、TDD 强制工作流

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
