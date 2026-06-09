<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  <img src="https://img.shields.io/badge/dependencies-zero-orange" alt="Zero Dependencies">
  <img src="https://img.shields.io/badge/platform-browser%20%7C%20desktop%20%7C%20mobile-purple" alt="Platform">
</p>

<h1 align="center">📚 MarkVault-Pro</h1>

<p align="center">
  <b>Lightweight Browser-Based Markdown Knowledge Base Manager</b><br>
  零依赖 · 本地优先 · 开箱即用
</p>

<p align="center">
  <a href="#-简体中文">简体中文</a> ·
  <a href="#-繁體中文">繁體中文</a> ·
  <a href="#-english">English</a>
</p>

---

<a name="-简体中文"></a>

# 🎉 简体中文

## 📖 项目介绍

**MarkVault-Pro** 是一款零依赖的轻量级浏览器端 Markdown 知识库管理器。它解决了现有知识库工具普遍存在的**安装繁琐、依赖复杂、云端锁定**三大痛点，让用户只需打开一个 HTML 文件即可拥有完整的知识库管理体验。

### 💡 灵感来源

灵感来源于 GitHub Trending 上的热门知识库管理项目（如 Tolaria），但 MarkVault-Pro 走了一条完全不同的技术路线——**零依赖、纯浏览器端、本地优先**，无需安装任何运行时环境，无需注册账号，数据完全由用户掌控。

### 🌟 自研差异化亮点

- **零依赖单文件**：整个应用打包在一个 HTML 文件中，无需 npm、无需构建工具，双击即可运行
- **本地优先**：所有数据存储在浏览器 IndexedDB 中，无需服务器、无需网络连接
- **自研 Markdown 解析器**：内置轻量级解析引擎，支持标题、粗体、斜体、链接、代码块、表格等完整语法
- **中文优化**：界面文案全中文，搜索支持中文分词，快捷键符合中文用户习惯

---

## ✨ 核心特性

| 特性 | 描述 |
|------|------|
| 📝 **实时编辑预览** | 左右分栏布局，编辑器输入即时渲染预览，所见即所得 |
| 📂 **文件夹管理** | 树形结构，支持多级嵌套、展开/折叠、拖拽排序 |
| 🏷️ **标签系统** | 为笔记添加多个标签，按标签筛选，显示使用次数统计 |
| 🔍 **全文搜索** | 搜索标题和内容，高亮匹配关键词，显示上下文预览 |
| 💾 **本地持久化** | IndexedDB 完整 CRUD，数据完全保存在本地浏览器 |
| 📤 **导入导出** | 支持 `.md`/`.txt` 文件导入，整个知识库 JSON 导出 |
| 🌙 **暗色模式** | CSS 变量驱动，一键切换，主题偏好自动记忆 |
| ⌨️ **快捷键** | `Ctrl+N/S/F/B/P/D` 六组快捷键，高效操作 |
| 📊 **笔记元数据** | 创建时间、修改时间、字数统计、行数统计 |
| 🖱️ **右键菜单** | 文件夹/笔记右键操作（新建、重命名、复制、删除） |
| ↔️ **拖拽分隔条** | 编辑器与预览面板宽度可自由拖拽调整 |
| 📑 **多标签页** | 同时打开多篇笔记，标签页快速切换 |
| 💾 **自动保存** | 编辑后 1.5 秒自动保存，页面关闭前保存 |
| 📱 **响应式设计** | 适配桌面端、平板和手机等多种屏幕尺寸 |

---

## 🚀 快速开始

### 环境要求

- 任何现代浏览器（Chrome 80+、Firefox 78+、Safari 14+、Edge 80+）
- 无需 Node.js、无需 Python、无需任何运行时环境

### 安装步骤

**方式一：直接使用（推荐）**

```bash
# 克隆仓库
git clone https://github.com/gitstq/MarkVault-Pro.git

# 在浏览器中打开
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

**方式二：下载使用**

```bash
# 直接下载 index.html 文件
wget https://raw.githubusercontent.com/gitstq/MarkVault-Pro/main/index.html
# 在浏览器中打开即可
```

### 一键运行

只需在浏览器中打开 `index.html`，即可开始使用。无需任何配置！

---

## 📖 详细使用指南

### 创建第一个笔记

1. 打开 `index.html`
2. 点击左侧面板的 **「+」** 按钮或按 `Ctrl+N` 新建笔记
3. 在编辑器中输入 Markdown 内容
4. 右侧面板实时预览渲染效果
5. 按 `Ctrl+S` 手动保存（或等待自动保存）

### 文件夹管理

- 点击左侧面板顶部的 **「新建文件夹」** 按钮创建文件夹
- 右键点击文件夹可进行 **重命名、复制、删除** 操作
- 拖拽笔记到文件夹中进行分类

### 标签管理

- 在编辑器下方点击 **「添加标签」** 输入标签名
- 点击左侧面板的 **「标签」** 查看所有标签
- 点击标签名筛选包含该标签的所有笔记

### 搜索笔记

- 按 `Ctrl+F` 或点击搜索图标
- 输入关键词搜索笔记标题和内容
- 搜索结果高亮显示匹配文本

### 导入导出

- **导入**：点击工具栏的导入按钮，选择 `.md` 或 `.txt` 文件
- **导出**：点击工具栏的导出按钮，将整个知识库导出为 JSON 文件

---

## 💡 设计思路与迭代规划

### 设计理念

MarkVault-Pro 遵循 **「简单即力量」** 的设计哲学：

1. **零安装**：不依赖任何外部库或框架，降低使用门槛
2. **本地优先**：数据不上传到任何服务器，保护用户隐私
3. **渐进增强**：核心功能完备，未来可按需扩展

### 技术选型原因

| 选择 | 原因 |
|------|------|
| 原生 JavaScript | 零依赖，加载速度快，无框架版本兼容问题 |
| IndexedDB | 浏览器原生 API，支持大容量结构化数据存储 |
| CSS 变量 | 主题切换无闪烁，维护成本低 |
| 自研 MD 解析器 | 避免引入外部依赖，体积可控 |

### 后续迭代计划

- [ ] 📌 笔记链接（WikiLinks 双向链接）
- [ ] 📊 知识图谱可视化
- [ ] 🔐 笔记加密（AES-256）
- [ ] 📱 PWA 离线支持
- [ ] 🎨 自定义主题配色
- [ ] 📋 笔记模板系统
- [ ] 🔔 浏览器通知提醒

---

## 📦 部署指南

### 本地使用

直接在浏览器中打开 `index.html` 即可。

### 部署到静态网站

将 `index.html` 上传到任何静态网站托管服务：

```bash
# GitHub Pages
git push origin main

# Vercel
vercel deploy

# Netlify
netlify deploy --prod --dir=.
```

### 兼容环境

| 浏览器 | 最低版本 |
|--------|---------|
| Chrome | 80+ |
| Firefox | 78+ |
| Safari | 14+ |
| Edge | 80+ |

---

## 🤝 贡献指南

欢迎贡献代码！请遵循以下规范：

### 提交规范

使用 Angular 提交规范：

```
feat: 新增功能
fix: 修复问题
docs: 文档更新
style: 代码格式调整
refactor: 代码重构
perf: 性能优化
test: 测试相关
chore: 构建/工具链相关
```

### Issue 反馈

1. 在 [Issues](https://github.com/gitstq/MarkVault-Pro/issues) 页面创建新 Issue
2. 描述问题复现步骤
3. 附上浏览器版本和截图

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源。

---

<a name="-繁體中文"></a>

# 🎉 繁體中文

## 📖 專案介紹

**MarkVault-Pro** 是一款零依賴的輕量級瀏覽器端 Markdown 知識庫管理器。它解決了現有知識庫工具普遍存在的**安裝繁瑣、依賴複雜、雲端鎖定**三大痛點，讓使用者只需開啟一個 HTML 檔案即可擁有完整的知識庫管理體驗。

### 💡 靈感來源

靈感來源於 GitHub Trending 上的熱門知識庫管理專案（如 Tolaria），但 MarkVault-Pro 走了一條完全不同的技術路線——**零依賴、純瀏覽器端、本地優先**，無需安裝任何執行環境，無需註冊帳號，資料完全由使用者掌控。

### 🌟 自研差異化亮點

- **零依賴單檔案**：整個應用程式打包在一個 HTML 檔案中，無需 npm、無需建置工具，雙擊即可執行
- **本地優先**：所有資料儲存在瀏覽器 IndexedDB 中，無需伺服器、無需網路連線
- **自研 Markdown 解析器**：內建輕量級解析引擎，支援標題、粗體、斜體、連結、程式碼區塊、表格等完整語法
- **中文優化**：介面文案全中文，搜尋支援中文分詞，快捷鍵符合中文使用者習慣

---

## ✨ 核心特性

| 特性 | 描述 |
|------|------|
| 📝 **即時編輯預覽** | 左右分欄佈局，編輯器輸入即時渲染預覽，所見即所得 |
| 📂 **資料夾管理** | 樹狀結構，支援多級巢狀、展開/折疊、拖曳排序 |
| 🏷️ **標籤系統** | 為筆記新增多個標籤，按標籤篩選，顯示使用次數統計 |
| 🔍 **全文搜尋** | 搜尋標題和內容，高亮顯示匹配關鍵詞，顯示上下文預覽 |
| 💾 **本地持久化** | IndexedDB 完整 CRUD，資料完全儲存在本地瀏覽器 |
| 📤 **匯入匯出** | 支援 `.md`/`.txt` 檔案匯入，整個知識庫 JSON 匯出 |
| 🌙 **暗色模式** | CSS 變數驅動，一鍵切換，主題偏好自動記憶 |
| ⌨️ **快捷鍵** | `Ctrl+N/S/F/B/P/D` 六組快捷鍵，高效操作 |
| 📊 **筆記元資料** | 建立時間、修改時間、字數統計、行數統計 |
| 🖱️ **右鍵選單** | 資料夾/筆記右鍵操作（新建、重新命名、複製、刪除） |
| ↔️ **拖曳分隔條** | 編輯器與預覽面板寬度可自由拖曳調整 |
| 📑 **多分頁** | 同時開啟多篇筆記，分頁快速切換 |
| 💾 **自動儲存** | 編輯後 1.5 秒自動儲存，頁面關閉前儲存 |
| 📱 **響應式設計** | 適配桌面端、平板和手機等多種螢幕尺寸 |

---

## 🚀 快速開始

### 環境需求

- 任何現代瀏覽器（Chrome 80+、Firefox 78+、Safari 14+、Edge 80+）
- 無需 Node.js、無需 Python、無需任何執行環境

### 安裝步驟

**方式一：直接使用（推薦）**

```bash
# 克隆倉庫
git clone https://github.com/gitstq/MarkVault-Pro.git

# 在瀏覽器中開啟
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

**方式二：下載使用**

```bash
# 直接下載 index.html 檔案
wget https://raw.githubusercontent.com/gitstq/MarkVault-Pro/main/index.html
# 在瀏覽器中開啟即可
```

### 一鍵執行

只需在瀏覽器中開啟 `index.html`，即可開始使用。無需任何設定！

---

## 📖 詳細使用指南

### 建立第一篇筆記

1. 開啟 `index.html`
2. 點選左側面板的 **「+」** 按鈕或按 `Ctrl+N` 新建筆記
3. 在編輯器中輸入 Markdown 內容
4. 右側面板即時預覽渲染效果
5. 按 `Ctrl+S` 手動儲存（或等待自動儲存）

### 資料夾管理

- 點選左側面板頂部的 **「新建資料夾」** 按鈕建立資料夾
- 右鍵點選資料夾可進行 **重新命名、複製、刪除** 操作
- 拖曳筆記到資料夾中進行分類

### 標籤管理

- 在編輯器下方點選 **「新增標籤」** 輸入標籤名稱
- 點選左側面板的 **「標籤」** 查看所有標籤
- 點選標籤名稱篩選包含該標籤的所有筆記

### 搜尋筆記

- 按 `Ctrl+F` 或點選搜尋圖示
- 輸入關鍵詞搜尋筆記標題和內容
- 搜尋結果高亮顯示匹配文字

### 匯入匯出

- **匯入**：點選工具列的匯入按鈕，選擇 `.md` 或 `.txt` 檔案
- **匯出**：點選工具列的匯出按鈕，將整個知識庫匯出為 JSON 檔案

---

## 💡 設計思路與迭代規劃

### 設計理念

MarkVault-Pro 遵循 **「簡單即力量」** 的設計哲學：

1. **零安裝**：不依賴任何外部函式庫或框架，降低使用門檻
2. **本地優先**：資料不上傳到任何伺服器，保護使用者隱私
3. **漸進增強**：核心功能完備，未來可按需擴展

### 技術選型原因

| 選擇 | 原因 |
|------|------|
| 原生 JavaScript | 零依賴，載入速度快，無框架版本相容問題 |
| IndexedDB | 瀏覽器原生 API，支援大容量結構化資料儲存 |
| CSS 變數 | 主題切換無閃爍，維護成本低 |
| 自研 MD 解析器 | 避免引入外部依賴，體積可控 |

### 後續迭代計畫

- [ ] 📌 筆記連結（WikiLinks 雙向連結）
- [ ] 📊 知識圖譜視覺化
- [ ] 🔐 筆記加密（AES-256）
- [ ] 📱 PWA 離線支援
- [ ] 🎨 自訂主題配色
- [ ] 📋 筆記範本系統
- [ ] 🔔 瀏覽器通知提醒

---

## 📦 部署指南

### 本地使用

直接在瀏覽器中開啟 `index.html` 即可。

### 部署到靜態網站

將 `index.html` 上傳到任何靜態網站託管服務：

```bash
# GitHub Pages
git push origin main

# Vercel
vercel deploy

# Netlify
netlify deploy --prod --dir=.
```

### 相容環境

| 瀏覽器 | 最低版本 |
|--------|---------|
| Chrome | 80+ |
| Firefox | 78+ |
| Safari | 14+ |
| Edge | 80+ |

---

## 🤝 貢獻指南

歡迎貢獻程式碼！請遵循以下規範：

### 提交規範

使用 Angular 提交規範：

```
feat: 新增功能
fix: 修復問題
docs: 文件更新
style: 程式碼格式調整
refactor: 程式碼重構
perf: 效能優化
test: 測試相關
chore: 建置/工具鏈相關
```

### Issue 回饋

1. 在 [Issues](https://github.com/gitstq/MarkVault-Pro/issues) 頁面建立新 Issue
2. 描述問題重現步驟
3. 附上瀏覽器版本和截圖

---

## 📄 開源協議

本專案基於 [MIT License](LICENSE) 開源。

---

<a name="-english"></a>

# 🎉 English

## 📖 Introduction

**MarkVault-Pro** is a zero-dependency, lightweight browser-based Markdown knowledge base manager. It addresses three major pain points common in existing knowledge base tools: **complex installation, heavy dependencies, and cloud lock-in** — allowing users to have a complete knowledge base management experience by simply opening a single HTML file.

### 💡 Inspiration

Inspired by trending knowledge base management projects on GitHub (such as Tolaria), MarkVault-Pro takes a fundamentally different technical approach — **zero dependencies, pure browser-side, local-first**. No runtime environments to install, no accounts to register, and your data stays entirely under your control.

### 🌟 Differentiation Highlights

- **Zero-dependency single file**: The entire application is packaged in one HTML file — no npm, no build tools, just double-click to run
- **Local-first**: All data is stored in the browser's IndexedDB — no server, no internet connection required
- **Custom Markdown parser**: Built-in lightweight parsing engine supporting headings, bold, italic, links, code blocks, tables, and more
- **Chinese-optimized**: Full Chinese UI, Chinese-friendly search, and keyboard shortcuts tailored for Chinese users

---

## ✨ Core Features

| Feature | Description |
|---------|-------------|
| 📝 **Live Edit & Preview** | Split-pane layout with real-time Markdown rendering — what you see is what you get |
| 📂 **Folder Management** | Tree structure with multi-level nesting, expand/collapse, and drag-to-sort |
| 🏷️ **Tag System** | Add multiple tags to notes, filter by tags, and view usage statistics |
| 🔍 **Full-Text Search** | Search titles and content with highlighted keyword matching and context preview |
| 💾 **Local Persistence** | Full IndexedDB CRUD — all data stored locally in your browser |
| 📤 **Import & Export** | Import `.md`/`.txt` files, export entire knowledge base as JSON |
| 🌙 **Dark Mode** | CSS variable-driven theme switching with preference memory |
| ⌨️ **Keyboard Shortcuts** | Six shortcut combinations: `Ctrl+N/S/F/B/P/D` for efficient workflow |
| 📊 **Note Metadata** | Creation time, modification time, word count, and line count |
| 🖱️ **Context Menu** | Right-click operations for folders and notes (create, rename, copy, delete) |
| ↔️ **Resizable Panes** | Freely drag the divider to adjust editor and preview panel widths |
| 📑 **Multi-Tab Support** | Open multiple notes simultaneously with quick tab switching |
| 💾 **Auto-Save** | Auto-saves 1.5 seconds after editing, with beforeunload protection |
| 📱 **Responsive Design** | Adapts to desktop, tablet, and mobile screen sizes |

---

## 🚀 Quick Start

### Requirements

- Any modern browser (Chrome 80+, Firefox 78+, Safari 14+, Edge 80+)
- No Node.js, no Python, no runtime environment needed

### Installation

**Option 1: Direct Use (Recommended)**

```bash
# Clone the repository
git clone https://github.com/gitstq/MarkVault-Pro.git

# Open in browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

**Option 2: Download & Use**

```bash
# Download the index.html file directly
wget https://raw.githubusercontent.com/gitstq/MarkVault-Pro/main/index.html
# Open in your browser and you're good to go
```

### One-Click Run

Simply open `index.html` in your browser — that's it. No configuration needed!

---

## 📖 Detailed Usage Guide

### Creating Your First Note

1. Open `index.html`
2. Click the **「+」** button in the left panel or press `Ctrl+N` to create a new note
3. Type Markdown content in the editor
4. See the real-time rendered preview in the right panel
5. Press `Ctrl+S` to save manually (or wait for auto-save)

### Folder Management

- Click the **「New Folder」** button at the top of the left panel to create folders
- Right-click a folder to **rename, copy, or delete** it
- Drag notes into folders to organize them

### Tag Management

- Click **「Add Tag」** below the editor to assign tags
- Click **「Tags」** in the left panel to view all tags
- Click a tag name to filter notes containing that tag

### Search

- Press `Ctrl+F` or click the search icon
- Enter keywords to search note titles and content
- Search results highlight matching text

### Import & Export

- **Import**: Click the import button in the toolbar and select `.md` or `.txt` files
- **Export**: Click the export button to download the entire knowledge base as a JSON file

---

## 💡 Design Philosophy & Roadmap

### Design Principles

MarkVault-Pro follows the philosophy of **「Simplicity is Power」**:

1. **Zero Installation**: No external libraries or frameworks — minimal barrier to entry
2. **Local-First**: Data never leaves your browser — your privacy is protected
3. **Progressive Enhancement**: Complete core features with room for future expansion

### Technology Choices

| Choice | Rationale |
|--------|-----------|
| Vanilla JavaScript | Zero dependencies, fast loading, no framework version conflicts |
| IndexedDB | Native browser API for large-capacity structured data storage |
| CSS Variables | Flicker-free theme switching with low maintenance cost |
| Custom MD Parser | No external dependencies, controlled bundle size |

### Roadmap

- [ ] 📌 WikiLinks (bidirectional note linking)
- [ ] 📊 Knowledge graph visualization
- [ ] 🔐 Note encryption (AES-256)
- [ ] 📱 PWA offline support
- [ ] 🎨 Custom theme colors
- [ ] 📋 Note template system
- [ ] 🔔 Browser notifications

---

## 📦 Deployment Guide

### Local Usage

Simply open `index.html` in your browser.

### Deploy to Static Hosting

Upload `index.html` to any static hosting service:

```bash
# GitHub Pages
git push origin main

# Vercel
vercel deploy

# Netlify
netlify deploy --prod --dir=.
```

### Compatible Environments

| Browser | Minimum Version |
|---------|----------------|
| Chrome | 80+ |
| Firefox | 78+ |
| Safari | 14+ |
| Edge | 80+ |

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

### Commit Convention

Using Angular commit convention:

```
feat: new feature
fix: bug fix
docs: documentation update
style: code formatting
refactor: code refactoring
perf: performance optimization
test: test related
chore: build/tooling related
```

### Issue Reporting

1. Create a new issue at [Issues](https://github.com/gitstq/MarkVault-Pro/issues)
2. Describe the steps to reproduce
3. Include browser version and screenshots

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/gitstq">gitstq</a>
</p>
