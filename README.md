# NoteVault · 离线个人知识库

一个**完全离线**、**单文件**的浏览器端个人知识库应用（类 Obsidian）。全部数据保存在浏览器 IndexedDB 中，无云端 API、无后端服务器、无任何外部 CDN 依赖——把 `index.html` 拷到任何一台电脑上双击即可使用。

- **技术形态**：1 个自包含 HTML 文件（HTML + CSS + JavaScript 全部内嵌，UTF-8 编码）
- **界面风格**：Apple 发布会级极简风（玻璃拟态面板 / 大留白 / SF Pro 字体栈 / 轻柔动效）
- **适用场景**：读书笔记、卡片盒笔记法、个人 wiki、长期本地资料库

---

## ✨ 功能总览

| 模块 | 说明 |
|---|---|
| Markdown 编辑器 | 左写右看实时预览（编辑 / 分屏 / 预览三种视图），支持标题、列表、任务清单、表格、代码块、引用等语法 |
| 双向链接 | 正文中写 `[[笔记标题]]` 即建立链接；右侧「Backlinks」面板列出所有引用当前笔记的来源及上下文；重命名笔记时可一键更新全库引用；点击灰色的未创建链接可直接建卡 |
| 全文模糊搜索 | 自研**倒排索引**引擎：tf·idf 打分、前缀匹配、1 字符容错纠错；中文按**二元分词（bigram）**索引，「知识」「搜索引擎」等词可精确命中；支持按标签、创建日期范围过滤；1000+ 篇笔记毫秒级响应 |
| 文件树管理 | 多级文件夹、新建 / 重命名 / 删除；笔记拖拽入文件夹；文件夹拖拽嵌套与**拖拽排序**（上下 1/4 区域为排序、中间为移入）；防循环嵌套 |
| 标签系统 | 每篇笔记可加多个标签；左侧标签栏按数量排序，点选（可多选，AND 逻辑）过滤全库文档 |
| 图谱视图 | Canvas 力导向图展示笔记链接网络：滚轮缩放（以光标为锚点）、拖拽平移、拖拽节点、点击节点打开笔记；虚线幽灵节点表示尚未创建的链接目标；空间网格加速，千级节点依然流畅 |
| 批量导出 | 单篇导出 `.md`（含 YAML front matter，兼容 Obsidian）；全库导出 **ZIP**（保留文件夹结构，自实现 ZIP 格式 + 原生 DEFLATE 压缩，中文文件名不乱码）；单篇导出可打印 **PDF**（浏览器打印对话框中选「另存为 PDF」） |
| 数据备份 | 一键导出全库为 **gzip 压缩 JSON**（`.json.gz`）；导入时自动识别压缩 / 未压缩格式，提供「替换全库」或「合并（冲突保留较新）」两种恢复模式；逐条校验，损坏条目自动跳过并计数提示 |
| 可靠性 | 800ms 防抖自动保存（切换笔记 / Ctrl+S / 标签页隐藏时强制落盘）；损坏记录隔离展示而非崩溃；工具栏实时显示保存状态 |
| 界面 | 三栏布局（文件树+标签 / 编辑器 / 反链+图谱）；深色 / 浅色主题一键切换并记忆；≤920px 自动切换为移动端单栏 + 底部导航 |

**快捷键**：`Ctrl+K` 聚焦搜索 · `Ctrl+S` 立即保存 · `Ctrl+Alt+N` 新建笔记 · 编辑器内 `Tab` 插入缩进

---

## 🚀 启动方式

### 方法一：直接双击（最简单）

1. 下载/克隆本仓库
2. 双击 `index.html`，用 **Chrome 或 Edge** 打开（Firefox / Safari 新版也可）
3. 完成。首次打开会自动创建 3 篇示例笔记

### 方法二：VS Code Live Server（推荐开发调试用）

1. 用 VS Code 打开本项目文件夹
2. 安装扩展 **Live Server**（作者 Ritwick Dey）
3. 右键 `index.html` → **Open with Live Server**
4. 浏览器自动打开 `http://127.0.0.1:5500/index.html`

> ⚠️ **重要**：浏览器按「来源」隔离存储，`file://`（双击）和 `http://127.0.0.1`（Live Server）是**两个独立的数据库**，笔记互不相通。请固定使用一种方式；若要换方式或换电脑，先用应用内 🗄 备份菜单导出 `.json.gz`，再到新环境导入即可无损迁移。

---

## ❓ 常见问题与解决

| 现象 | 原因与解决办法 |
|---|---|
| 打开后一片空白 / 提示无法启动 | 浏览器过旧。需要支持 `CompressionStream` 的现代浏览器：Chrome/Edge 80+、Firefox 113+、Safari 16.4+。按 F12 看控制台报错可进一步定位 |
| 无痕 / 隐私模式下打不开或数据丢失 | 无痕模式禁用或会话级清空 IndexedDB，属正常现象。请在普通窗口使用 |
| 笔记突然全没了 | 多半是清理了浏览器「网站数据 / Cookie」，IndexedDB 会一并清空。**养成定期导出备份的习惯**；数据在备份文件里可随时恢复 |
| 双击打开和 Live Server 打开数据不一样 | 见上方「重要」说明——两种来源是独立数据库，用备份功能迁移 |
| 中文显示乱码 | 文件被以非 UTF-8 编码保存过。用 VS Code 打开 → 右下角编码 → 「通过 UTF-8 重新打开」，另存时选 UTF-8；git 用户建议执行 `git config core.quotepath false` |
| 导出 PDF 没反应 | PDF 走浏览器打印对话框，若被拦截请允许弹窗；在打印对话框「目标打印机」选「另存为 PDF」 |
| 导入备份提示文件损坏 | 备份文件被改动或传输截断。应用会明确提示损坏原因，损坏条目会被跳过而不会污染现有数据；请换一份备份重试 |
| 侧栏出现「corrupted record」警告 | 数据库中存在个别损坏记录（如被第三方工具写坏）。应用已自动隔离，点击「Export raw JSON」可导出原始数据排查，正常笔记不受影响 |
| 想部署成在线网页 | 仓库推到 GitHub 后：Settings → Pages → Branch 选 `main` → 保存，几分钟后可通过 `https://用户名.github.io/仓库名/` 访问（数据仍存在访问者各自的浏览器本地） |

---

## 🎨 UI 设计风格说明

整体采用 **Apple 官网 / Keynote 发布会**的极简设计语言：

- **色彩系统**：浅色模式为苹果标志性米白 `#f5f5f7` + 近黑文字 `#1d1d1f`；深色模式为深空灰 `#161617`。全局唯一的强调色是系统蓝（浅色 `#0071e3` / 深色 `#2997ff`），无任何高饱和霓虹色；页面底层铺一层极淡的低饱和环境色晕，仅为玻璃面板提供漫射素材
- **材质与层次**：三栏均为**半透明磨砂玻璃卡片**（`backdrop-filter: blur + saturate`），细圆角、发丝级描边（8% 透明度）、极轻浮起阴影；模块之间以充足留白和发丝分割线区隔，无装饰性线条与 3D 元素
- **字体**：系统原生 **SF Pro** 字体栈（macOS/iOS 显示 SF Pro，Windows 回退 Segoe UI，中文回退苹方 / 微软雅黑）；辅助信息用 300 细体，正文 400，标题一律 500 中等字重，全局收紧字距，不使用粗黑字体
- **控件**：按主按钮为苹果官网同款**胶囊按钮**，视图切换为 iOS 风**分段控件**（选中段白底微投影），输入框为无边框浅灰填充 + 聚焦柔和光环，图标全部为 1.4px 细线描边风格（类 SF Symbols），无 emoji
- **动效**：统一一条缓动曲线（`cubic-bezier(.32,.08,.24,1)`，280ms）；悬停仅做轻微底色变化，按压 3% 缩小，主按钮悬停 1.5% 放大；弹层为轻柔淡入+4px 上浮，无弹跳、闪烁、夸张特效；尊重系统「减弱动态效果」设置

---

## 🧱 代码结构（二次开发指南）

全部代码在 `index.html` 一个文件内，按模块分区、注释齐全，直接搜索模块名即可定位：

| 模块 | 职责 |
|---|---|
| `Utils` | 防抖（带 flush）、DOM 构建器 `el()`、SVG 图标库 `ICONS`、下载、转义等通用函数 |
| `IndexDBFileSystem` | IndexedDB 持久层：`notes` / `folders` 两个对象仓库的 Promise 封装，事务提交后才 resolve |
| `MarkdownParser` | 手写 Markdown → HTML 渲染器 + `[[双链]]` 提取；全量 HTML 转义与 URL 白名单，防 XSS |
| `SearchIndexEngine` | 倒排索引、增量更新、模糊扩展（前缀 + 单字符编辑距离）、中文 bigram 分词、tf·idf 排序、摘要高亮 |
| `ZipWriter` / `BackupManager` | 自实现 ZIP 写入器（CRC-32 + DEFLATE）；gzip 备份的生成与解析 |
| `LinkGraphRenderer` | Canvas 力导向图：空间网格斥力、弹簧引力、冷却停机、缩放/平移/拖拽/命中检测，主题色实时读取 CSS 变量 |
| `App`（state / link maps / 渲染函数 / wireEvents） | 内存态、双链三张映射表（`linksOf` / `backlinks` / `titleMap`）、文件树与拖拽、搜索 UI、导出、备份、主题与快捷键 |

核心存储设计：**启动时全量载入内存，之后 IndexedDB 只作写穿日志**——个人库体量（几 MB 文本）下这是最简单也最快的架构；输入 800ms 防抖合并写库，标签页隐藏时强制 flush。

修改样式：所有设计变量集中在文件顶部 `<style>` 的 `html[data-theme=light] / [data-theme=dark]` 两组 CSS 变量里，改一处全局生效。

---

## 📦 上传到 GitHub / Gitee

`index.html` 文件末尾附有同样内容的分步教程注释，此处为完整版：

**1. 在 GitHub 新建仓库**：登录 github.com → 右上角 `+` → New repository → 名称填 `notevault` → 不勾选任何初始化选项 → Create repository

**2. 首次上传**（在本项目文件夹内打开终端）：

```bash
git init
git add .
git commit -m "init: NoteVault offline knowledge base"
git branch -M main
git remote add origin https://github.com/你的用户名/notevault.git
git push -u origin main
```

**3. 日常修改后同步**：

```bash
git add .
git commit -m "update: 本次修改说明"
git push
```

**4. 在新电脑上取回并使用**：

```bash
git clone https://github.com/你的用户名/notevault.git
cd notevault
```

然后双击 `index.html` 即可。**注意**：笔记内容存在浏览器里、不在 git 仓库里；跨设备迁移笔记请用应用内「备份 → 导出 / 导入」。

**编码保证**：本仓库所有文本文件均为 UTF-8（`.gitattributes` 已固化换行与编码策略），跨系统 clone 不会出现中文乱码。

---

## 📜 项目原始需求（Original Prompts）

<details>
<summary>第 1 轮 · 功能开发（点击展开英文原文）</summary>

> Act as a senior productivity tool developer, build a fully offline browser-based personal knowledge base web app, similar to Obsidian, all data persist in IndexedDB, no cloud API or backend server.
> Core complex practical features:
> 1. Markdown editor with live preview, support internal [[double bracket]] bidirectional link between notes, backlink panel to show all pages referencing current file
> 2. Full text fuzzy search engine: self-implement inverted index for fast note searching, filter by tags/creation date
> 3. File tree management: create folders, rename/move/delete markdown notes, drag-drop sort folders
> 4. Tag system: add multi tags to each note, tag sidebar to filter all related documents
> 5. Graph view canvas: visualize bidirectional note link network, zoom/pan graph nodes
> 6. Batch export: single or all notes export to Markdown, single note export to printable PDF
> 7. Data backup: export entire knowledge library as compressed JSON file, import backup to restore all notes
> UI layout: three-column layout (left folder tree + tag list, middle markdown editor, right backlink & graph panel), dark/light theme toggle, mobile responsive stacked layout.
> Technical requirements: encapsulate independent modules (IndexDBFileSystem, SearchIndexEngine, LinkGraphRenderer, MarkdownParser); debounce auto-save logic; optimize full-text search performance for 1000+ note files; catch file parsing error, show friendly warning for corrupted notes. Deliver one complete self-contained HTML file with fully commented modular code.

</details>

<details>
<summary>第 2 轮 · Apple 风 UI 重设计（点击展开英文原文）</summary>

> Redesign the entire UI of this web tool, adopt Apple official keynote minimalist design style, eliminate heavy artificial AI exaggerated texture, keep high-end, clean, low-key advanced texture.
> Strictly follow Apple design specifications: color system (pure off-white / deep space gray dark mode, low saturation, no neon); large blank space layout, ultra-fine rounded corners, extremely subtle light shadow; system native SF Pro font with hierarchical weights; ultra-light hover feedback, tiny transparent scaling animation, slow gentle transitions; thin split lines, translucent frosted glass panels, Apple native control styles; reject rough AI-generated style, pursue the delicate, restrained, high-grade minimalist texture of Apple official website. Keep all original functional logic unchanged.

</details>

<details>
<summary>第 3 轮 · GitHub 规范化交付（点击展开英文原文）</summary>

> After finishing the complete web project code, standardize all files for uploading to GitHub/Gitee permanently: split the project into a complete independent folder structure (core html source file and README.md); write detailed README.md (original demand prompt, full function introduction, two startup methods, common error solutions, UI design style description); all CSS and JS embedded into single HTML with no external CDN; fully modular commented code; attach step-by-step GitHub upload tutorial at the end of code; all files use UTF-8 encoding to prevent Chinese garbled characters.

</details>

---

*NoteVault · 单文件 · 离线优先 · 数据永远属于你自己*
