> 🌐 [[简体中文|Home]] · [[繁體中文|Home-zh-TW]] · **English**

# Tsukuyomi (月詠) - Help

Welcome to the **Tsukuyomi** help wiki! It has the full user guides, developer docs, and release notes.

> 🌙 **Tsukuyomi (月詠)** is a modern tool for translating novels with AI models such as GPT, Claude, and Gemini: any source language into Simplified Chinese, Traditional Chinese, or English, with dedicated support for Japanese web novels and light novels.

---

## 📚 User guides

### User guides

- **[[Quick start|front-page-en-US]]** - Quick start: interface and target language, model configuration, book creation and import, translation, editing, terms, characters, memories, and sync
- **[[External Agent / MCP|agent-mcp-guide-en-US]]** - Connect Claude Code, Pi, Antigravity, and browser WebMCP agents to manage books and translate chapters
- **[[Home page|library-guide-en-US]]** - Desktop, tablet, and mobile home layouts: continue reading, workbench metrics, quick actions, and recent edits
- **[[Book library|books-page-guide-en-US]]** - Search, sorting, batch actions, and book management
- **[[AI model configuration|ai-models-guide-en-US]]** - Configure and manage AI models and choose task defaults
- **[[Chat assistant|chat-assistant-guide-en-US]]** - Assistant behavior, useful requests, and keeping personality out of translated prose
- **[[AI import workbench|import-guide-en-US]]** - URL and file imports, tags and metadata, batch extraction and chapter splitting, draft organization, update recipes, partial imports, pause and resume, and undo conditions
- **[[System bar and navigation|toolbar-guide-en-US]]** - Desktop system bar and left icon rail; compact tablet and mobile bars; task center (including background embeddings), sync, Tsukuyomi assistant, and message history
- **[[Application settings|settings-guide-en-US]]** - General, display, network, scraping, embeddings, translation, synchronization, and backup settings
- **[[Local embeddings|local-embedding-en-US]]** - Install and manage local embeddings, memory search, chapter search, background embeddings in the task center, and troubleshooting

### Book details

- **[[Book details overview|book-details-overview-en-US]]** - Book metadata, reading, workspace navigation, and translation settings
- **[[Chapter management|book-details-chapters-en-US]]** - Volumes, chapters, updates, ordering, and chapter operations
- **[[Paragraph editing|book-details-editing-en-US]]** - Edit original paragraphs and translation versions, split and merge, and undo
- **[[Translation workflow|book-details-translation-en-US]]** - AI translation, polishing, and proofreading; the task queue, task center, and batch start
- **[[Terminology management|book-details-terminology-en-US]]** - Create, edit, import, and use terminology to keep translations consistent
- **[[Character settings|book-details-characters-en-US]]** - Character names, aliases, descriptions, speech styles, and translated names
- **[[Story memories|book-details-memory-en-US]]** - Create and manage shared story memories, search, preview, and AI reference usage

### 📋 Release notes

Recent releases:

- **[[v0.21.1|RELEASE_NOTES_v0.21.1]]** - Stabilize local embedding queue and rebuild flow: dual-signature chapter cache reuses vectors in place across translation, chapter title, and target-language edits; narrower edit maintenance and single-transaction inspection stop empty-chapter and single-segment memory loops; strict in-flight/failed count conservation, per-kind ETA, and multi-tab coordination; task center shows scanning and live session progress, and the memory panel banner tracks memory jobs only
- **[[v0.21.0|RELEASE_NOTES_v0.21.0]]** - Memory relevance now takes the stronger of semantic and literal evidence, recorded source spellings always surface their memories, and recall works on chapter text without embeddings; external agents get byte-bounded chunks, next-chunk-on-submit and post-submit checks; manual edits and agents share one set of validation rules; security hardening for the desktop app, scrapers, the MCP server and Gist sync; fixes such as tablet toolbar popovers closing immediately
- **[[v0.20.0|RELEASE_NOTES_v0.20.0]]** - Whole-chapter tasks now run through a global queue managed in the task center, with batch start and a concurrency setting; new External Agent workspace (MCP / WebMCP); AI import is now a three-step Source → Organize → Import flow; the assistant moved to the top bar with a new desk pet, plus unified page headers, buttons, and settings; model information is looked up in the latest online catalog; dependency security advisories cleared
- **[[v0.19.2|RELEASE_NOTES_v0.19.2]]** - Desktop moves to Electron 45 to resolve security advisories (macOS 13+ now required); fixes Narou multi-page contents misdetecting the next page, extra blank lines in forewords/afterwords and AI import HTML (#137), and intermittent desktop fetch failures; vue-i18n and other dependency security updates
- **[[v0.19.1|RELEASE_NOTES_v0.19.1]]** - Fixes the endless retry loop when source alignment validation rejected short lines such as 「はい」 (#135); the check now tolerates full-width/half-width, ellipsis, emoji-variant and letter-case differences in symbol-only, emoji, kaomoji and short English paragraphs

[All release notes](https://github.com/rozx/Tsukuyomi/releases)

---

## 🛠️ Developer docs

- **[[Build troubleshooting|BUILD_TROUBLESHOOTING]]** - Diagnosing and fixing build problems
- **[[Theme guide|THEME_GUIDE]]** - Developing custom themes
- **[[Translation guide|TRANSLATION_GUIDE]]** - Contributing translations to Tsukuyomi

> Release note bodies and developer docs are available in Simplified Chinese only.

---

## 🔗 Links

- [GitHub repository](https://github.com/rozx/Tsukuyomi)
- [Issues](https://github.com/rozx/Tsukuyomi/issues)
- [Discussions](https://github.com/rozx/Tsukuyomi/discussions)
- [Releases](https://github.com/rozx/Tsukuyomi/releases)

---

> 💡 **Tip**: use the sidebar on the right to jump between documents.
