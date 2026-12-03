> 🌐 [[简体中文|Home]] · **繁體中文** · [[English|Home-en-US]]

# Tsukuyomi (月詠) - 說明文件

歡迎來到 **Tsukuyomi** 的說明文件 Wiki！這裡包含完整的使用指南、開發文件和發布說明。

> 🌙 **Tsukuyomi (月詠)** 是一個利用 AI 模型（如 GPT、Claude、Gemini）翻譯小說的現代化工具：原文不限語言，可譯為簡體中文、繁體中文或 English，對日文網路小說與輕小說有專門支援。

---

## 📚 使用者說明文件

### 使用指南

- **[[快速開始|front-page-zh-TW]]** - 快速開始：介面與書籍目標語言、模型設定、建立書籍與匯入、翻譯編輯、術語角色記憶和資料同步
- **[[外部 Agent / MCP 接入|agent-mcp-guide-zh-TW]]** - 連接 Claude Code、Pi、Antigravity 與瀏覽器 WebMCP，使用外部 Agent 額度操控書庫與翻譯小說
- **[[主頁介紹|library-guide-zh-TW]]** - 主頁桌面 / 平板 / 移動三變體說明：繼續閱讀 hero、Workbench Metrics、快捷操作、最近編輯
- **[[書籍列表頁|books-page-guide-zh-TW]]** - 書籍列表頁功能詳解、搜索排序、批量操作和管理技巧
- **[[AI 模型配置|ai-models-guide-zh-TW]]** - AI 模型的配置、管理和最佳實踐指南
- **[[月詠 · 聊天助手|chat-assistant-guide-zh-TW]]** - 月詠人格、聊天助手功能詳解、使用技巧、譯文純淨度保證
- **[[AI 導入工作台|import-guide-zh-TW]]** - 網址與文件導入、標籤與元信息、批量提取與拆章、草稿整理、更新配方、部分導入、暫停恢復及撤銷條件
- **[[系統欄與導航|toolbar-guide-zh-TW]]** - 桌面 sysbar + 左欄圖標軌道、平板 / 移動端緊湊 sysbar、任務中心（含背景向量化）/ 同步 / 月詠助手 / 消息歷史入口完整說明
- **[[設定說明|settings-guide-zh-TW]]** - 設定頁各選項卡詳解：AI 模型、代理設定、網站對應與 Firecrawl 備援、API Keys、同步等
- **[[本地嵌入|local-embedding-zh-TW]]** - 本地嵌入引擎完整說明：bekko-embedding-v1-a25m 模型（384 維 mean pooling）、Web Worker 推論與 WebGPU/WASM 後端、任務中心背景向量化區、長文分段嵌入、模型版本與 stale 重算、同步 sync gate、故障排查

### 書籍詳情頁

- **[[書籍詳情頁概覽|book-details-overview-zh-TW]]** - 書籍詳情頁桌面 / 平板 / 移動佈局，BOOK 卡 + 可折疊 SETTINGS + 目錄、三種編輯模式、搜索快捷鍵、AI 上下文檢索
- **[[章節管理|book-details-chapters-zh-TW]]** - 卷和章節的創建、編輯、刪除、排序和組織管理
- **[[內容編輯|book-details-editing-zh-TW]]** - 編輯模式、段落編輯、撤銷重做、搜索替換等功能詳解
- **[[AI 翻譯功能|book-details-translation-zh-TW]]** - AI 翻譯、潤色、校對，任務佇列、任務中心與批次啟動的使用方法
- **[[術語管理|book-details-terminology-zh-TW]]** - 術語庫的創建、管理和使用,確保翻譯一致性
- **[[角色設定管理|book-details-characters-zh-TW]]** - 角色信息的管理和使用,提升 AI 翻譯準確性
- **[[記憶管理|book-details-memory-zh-TW]]** - 記憶庫的創建和管理,為 AI 提供豐富的上下文信息

### 📋 更新紀錄

查看最近的版本更新：

- **[[v0.21.1|RELEASE_NOTES_v0.21.1]]** - 修正本機向量化頻繁重算與佇列計數不準：章節快取引入雙簽章，改譯文、改章名或切目標語言原地重用向量；精準收斂編輯維護範圍，空章節與長單段記憶不再循環重算；佇列補齊進行中／失敗計數守恆、分類型剩餘時間估算與多分頁協調；任務中心顯示掃描態與即時工作階段進度，記憶面板橫幅僅依記憶維度顯示
- **[[v0.21.0|RELEASE_NOTES_v0.21.0]]** - 記憶相關度改為取語意與字面證據中較強的一項，原文寫法一出現就帶出，無嵌入時也按正文召回；外部 Agent 取塊按回應位元組收口、提交可帶回下一塊並做機械校驗；手動編輯與 Agent 共用一套校驗；桌面版、爬蟲、MCP 服務與 Gist 同步安全強化；修正平板工具列彈出層閃退等問題
- **[[v0.20.0|RELEASE_NOTES_v0.20.0]]** - 整章任務改為全域佇列，頂部任務中心統一管理並支援批次啟動與並行設定；新增外部 Agent 工作台（MCP / WebMCP）；AI 匯入改為「來源 → 整理 → 匯入」三步引導；月詠入口移到頂部列、新增月詠桌寵，統一頁首、按鈕與設定頁；模型資料線上查詢最新目錄；相依套件安全告警清零
- **[[v0.19.2|RELEASE_NOTES_v0.19.2]]** - 桌面版升級至 Electron 45 修正安全公告（macOS 版需 13+）；修正なろう多頁目錄誤判下一頁、前言後記多餘空行與 AI 匯入 HTML 多餘空段落（#137），桌面版連續擷取偶發失敗；vue-i18n 等相依套件安全更新
- **[[v0.19.1|RELEASE_NOTES_v0.19.1]]** - 修正「はい」等短台詞在開啟原文驗證時被反覆拒絕導致翻譯無限迴圈（#135）；純符號、emoji、顏文字與英文短句的原文驗證容許全半形、刪節號、emoji 變體與大小寫差異

[查看所有更新紀錄](https://github.com/rozx/Tsukuyomi/releases)

---

## 🛠️ 開發者文件

- **[[建置故障排查|BUILD_TROUBLESHOOTING]]** - 建置問題診斷和解決方案
- **[[主題指南|THEME_GUIDE]]** - 自訂主題開發指南
- **[[翻譯指南|TRANSLATION_GUIDE]]** - 為 Tsukuyomi 貢獻翻譯

> 更新紀錄正文與開發者文件僅提供簡體中文。

---

## 🔗 相關連結

- [GitHub 儲存庫](https://github.com/rozx/Tsukuyomi)
- [問題回報](https://github.com/rozx/Tsukuyomi/issues)
- [討論區](https://github.com/rozx/Tsukuyomi/discussions)
- [發布頁面](https://github.com/rozx/Tsukuyomi/releases)

---

> 💡 **提示**: 使用右側的側邊欄快速導覽到各個文件章節。
