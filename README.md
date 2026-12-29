# Principia

**Principia** 是一款面向 **Windows 10 / 11 x64 和 macOS 11.0+（Apple Silicon）** 的轻量级个人科研与学术写作桌面工作台，基于 **Tauri 2 + Rust 原生异步内核 + React 19 + KaTeX** 构建，提供深黑与浅色两套主题。Windows 使用 NSIS 安装程序，macOS 使用 arm64 DMG，均支持在应用内检查更新、下载并校验安装包。

Principia 围绕真实科研全流程组织为 **五大独立且可联动的工作台**，所有长耗时任务均支持跨工作台后台并发运行、状态保持与进程树一键停止（Windows Job Object 或 Unix 进程组）。

---

## 五大核心工作台

### 1. 论文项目工作台（Paper Studio）
- **三舱标准工程结构**：统一管理论文源码（`paper/`）、实验脚本与日志（`experiments/`）和中文发明专利（`patents/`）。
- **实时阅读与编译联动**：自动发现本机 TeX Live（默认 `pdflatex → bibtex → pdflatex*2` 四步组合，可选 5 种配方），通过内存协议实现无文件锁 PDF 实时刷新与 **PDF 双击 SyncTeX 反向跳转源码行**；Markdown 文档提供轻量实时渲染对照视图。
- **内嵌论文架构绘图（Studio Draw.io）**：在论文编辑右侧直接内嵌网页端 `draw.io`（`embed.diagrams.net`，严格最小 CSP 隔离），面向论文主图与架构流程图提供切页持久保活画布、`.principia/` 隔离存储与不可变多版本分支、双版滑动对比与印刷栏宽/最小字号/灰度预检、多本机 CLI 人机乒乓 AI 绘图与局部精修，以及 100% 本地无头浏览器矢量 PDF 1.4/1.5 发布（3× PNG 兜底）与一键复制/光标插入 `\includegraphics`。
- **结构脉络与写作护栏**：自动提炼文章结构脉络（版本升级自动清理过期 AI 缓存且完整保留手动规划节点、批注与源码锁）并支持与正文滚动联动、零污染双栏划词翻译、公式/符号全链路 KaTeX 渲染、十大质量门禁雷达（支持逐条忽略误报）。
- **双异构模型背靠背盲审与首席仲裁**：支持调用两款不同的本机已安装 CLI 模型在物理隔离只读沙箱中并行背靠背盲审，再经匿名化（`Reviewer Alpha / Beta`）首席仲裁汇总为「双方共识必改硬伤」「双方实质分歧（支持作者拍板留痕）」与「单方独见待核实」，同一套双盲引擎同步接入**项目标书/申报表模拟函评**与**从零探索路线证伪体检**。
- **投稿后修回闭环（Rebuttal / Major Revision）**：支持粘贴或导入 `.txt / .md / .pdf` 审稿意见及从交叉盲审一键转入共识硬伤，自动做原子级拆解与跨审稿人共性聚类；支持关联 `experiments/` 实测证据、一键派发 Studio 最小 `<principia-diff>` 定点改稿并自动回填采纳溯源；支持 `latexdiff` + 纯 Rust `similar` 蓝色高亮修订稿隔离编译（不污染主稿预览），并在零 Token 引用/占位符一致性门禁核验后导出 `.md / .tex / .docx` 逐条回复信（`Response to Reviewers`）。
- **实验与专利闭环**：支持本机及远端 SSH `tmux` 实验调度与 `nvitop` 级 GPU/CPU/磁盘实时态势监控；内置无外链依赖的中文发明专利“五书合一”原生 `.docx`（含可编辑 OMML 公式）导出器。

### 2. 从零方向探索工作台（From-Zero Exploration）
- **由浅入深、通俗且专业**：从已有成果盘点与个人算力/时间限制访谈起步，按 **「1. 直白理解 → 2. 核心公式与符号白话解释 → 3. 常见误区」** 生成前置共学资料。
- **三大原创破题透镜与尾部反常抽取**：支持默认「三源正交」或单选聚焦 **① 质疑隐含前提**（审视默认假设失效边界与底层机制）、**② 专挖反常信号**（针对挂载 `.pdf` / `.tex` / 笔记定向截取 `Limitations`、`Appendix`、失败案例与消融异常，从数据反常倒推真问题）、**③ 工程痛点转化**（剥离具体业务与系统外壳，升维为可迁移科学问题）。
- **无锚定偏见的分支对比**：多维度正交发散候选路线，为每个分支标注来源机制、**侧重关键词** 与 **一句话直白思路**，并将详情拆分为「第一层 · 直白主线」与「第二层 · 专业支撑与最小实验验证」。
- **分源定制最小可证伪探针**：按分支来源自动匹配生成 50–150 行轻量级验证脚本（边界反例探针 / 反常复现与混杂隔离探针 / 脱敏最小受控仿真探针），支持实测证伪、失败边界归档，以及一键立项或衍生至标书工作台。

### 3. 项目标书工作台（Proposal Studio）
- **双交付模式统一覆盖**：
  - **五阶段正式标书 / 可研报告**：通知与破题 → 系统工程思维导图与技术路线框图（可导出 `.drawio` / `.svg`）→ 刚性官方提纲章节精写 → 系统工程与模拟函评核查 → 经费/团队配套与多格式导出（Word / LaTeX / Markdown）。
  - **四阶段申报表 / 指南储备库模式**：通知与策划 → 按表逐栏精填 → 全锁门禁与字数/经费红线核查 → 原表无损回填导出与现场痛点调研提纲 / 一键升格完整标书。
- **两段式渐进写作**：阶段一采用 **通俗直白、结构完整的分点提纲** 搭配侧重关键词与一句话主旨，4 列横向对比并支持主代理破题验收 + 子代理并行细化与发散追加；选定进入第 2/3 步后自动升格为规范申报题目与正式申报行文。
- **可控精修与并发编辑**：点击「AI 精修本栏」先输入修改意见或指向性再启动；单栏精修及右侧只读协同对话期间，其余栏位与左侧正文全程可编辑、可锁定、可保存；AI 精修/撰稿自动读取近期协同对话结论；进入第 3 步核查前强制校验所有栏位已锁定。
- **原表无损回填导出**：保留原 `.xlsx` / `.docx` 模板标题、表头、合并单元格及填写说明样式，同时自动净化数据行误继承的红字/斜体提示字体，启用自动换行、分栏对齐与动态自适应行高/列宽。

### 4. 独立审稿工作台（Independent Review）
- 无需新建项目即可拖入外部 `.pdf` / `.tex` 稿件进入多稿件书架，右侧紧邻「原文阅读」视图负责逐字研读与划词交互。
- **剥去包装、拆解本质与分层助读**：不再机械切分繁琐的逐段逐句翻译卡片，而是生成**术语去魅还原表**（把自造修辞与宏大命名还原为大白话基础操作及相对经典的实际差异）、**必要专业概念助读**（为何需要 + 直白直观类比）与**核心公式先总后分伴读**（原位 KaTeX 渲染、逐项物理/几何角色与符号维度边界）；版本范式升级时自动清除不兼容的旧版解析缓存（原稿、批注与对话完整保留），一键按新范式重拆。
- **五维硬账核查与批注联动**：顶部「硬账速览」交叉核查理论上界 / 代理误差 / 下游任务效用、局部模块开销与端到端分母、同配置极简强基线净差及测试期先验假设；支持章节要点、审稿疑点与主张一键归入 `+ 不足 / + 待核实 / + 追问作者` 三类批注并联动 `p.X` 原页跳回，配合 4 节合批提速、单节重析与隔离问答。

### 5. 科研周报与闪念胶囊
- **本周科研周报**：只读深扫本机多智能体会话（Codex / Antigravity / Claude Code / OpenCode / OMP / Pi / DSH / Orca）及软件内五大原生工作台与 Git 提交的尾段真实产出，自动提取涉及的 `《论文/专利原题》`、刊物年份与核心结论并按主次权重分级；内置多分类预设与历史周报高频小标题学习，遵循「一项独立实质工作一段」自由增删排序分类大块，支持将实验与架构配图自由拖拽穿插至正文任意位置（支持双图并排、宽度缩放与图注）并按 1:1 位置导出标准中文学术 Word（`.docx`）；提供单段/单块/全文未锁定三档物理隔离定向润色（绝不重刷全文或复活已删内容）、清空防误覆盖与 30 步撤销重做，并可从历次手改前后对比中自动浓缩个人专属周报写作风格画像。
- **后台长任务系统通知与闪念胶囊（`Ctrl+Shift+I`）**：窗口切到后台且长耗时任务（≥ 8 秒）完成时支持发送系统原生桌面通知（可在设置开关）；闪念胶囊支持顶部按钮或全局快捷键唤起，区分 **全局 / 当前项目** 两个维度随时速记与回看。

---

## 本机多智能体 CLI 协同与隔离机制

- **广泛 CLI 生态探测与管理**：内置 19 款主流命令行智能体探测与模型/思考强度解析（Claude Code、OpenAI Codex、OpenCode、Google Gemini、Qwen Code、DeepSeek、Oh My Pi、Pi Coding Agent、Kimi Code、Aider、GitHub Copilot、Cline、Kilo Code、Devin、MiMo Code、xAI Grok、Augment Code、CodeBuddy、Antigravity 等），业务界面仅展示本机已安装项，设置中心支持查看未安装项、版本检测与一键安装/更新，并支持 OpenAI 兼容 API 兜底。
- **严格隔离的只读沙箱与对话上下文**：
  - 论文、探索、标书、审稿四大子系统的对话历史各自独立持久化（分别存放在项目库、`.exploration/exploration.json`、`.principia/proposal.json` 与审稿书架 `<review_id>/chat.json`），拥有独立任务队列、独立 `isolated_sandbox/<subsystem>` 工作目录，且只读侧边对话统一采用无状态单轮调用（`resume_session_id = None`），不同工作台、不同项目/稿件及不同探索分支之间互不串线。
  - 标书与探索的侧边协同对话坚持只读探讨原则（不直接篡改左侧正文或栏位），仅在当前上下文的 AI 精修、撰稿或发散时按阶段与锚点精准过滤后注入参考。

---

## 首次安装、同步与自动更新

从[公开更新通道](https://github.com/YZK-mini/principia-releases/releases/latest)下载与电脑匹配的**一个**安装包及 `SHA256SUMS.txt`。

| 系统 | 安装包 |
| --- | --- |
| Windows 10 / 11 x64 | `Principia_<版本>_x64-setup.exe` |
| macOS 11+ · Apple Silicon（M 系列） | `Principia_<版本>_arm64.dmg` |

Mac 用户可在「 → 关于本机」查看芯片或处理器。当前版本仅支持 Apple Silicon（M 系列）Mac，Intel Mac 已停止提供新版本安装包，可继续使用当前已安装版本。

在下载目录执行 `shasum -a 256 Principia_*_arm64.dmg`，与清单中同名文件的值对照。更新前先保存工作并退出旧版，打开镜像后将 Principia 拖入「应用程序」。

macOS 版默认采用 ad-hoc 签名，未经过 Apple 公证。若系统阻止首次打开，请先确认来源和哈希，在「系统设置 → 隐私与安全性」中允许打开。仅对已确认可信的应用，也可在终端执行 `xattr -cr /Applications/Principia.app` 清除扩展属性。请将 Safari 更新至系统可用的最新版本，建议 WebKit 16.4 或更高版本。

- **极简初始化引导**：首次安装提供必要的本机环境、外观、智能体探测与 GitHub 仓库配置引导。
- **GitHub 私有仓库备份**：支持私有仓库连接诊断、大文件拦截（`>45MB`）、定时与关窗自动同步（禁用 `--force`）。
- 使用**软件内自动更新**时，Windows 自动选择 x64 NSIS，Apple Silicon Mac 仅接受与发行版本精确匹配的 `Principia_<版本>_arm64.dmg`。两端均支持 `SHA256SUMS.txt` 和 GitHub 资产摘要。macOS 校验 UDIF 和 SHA-256 后挂载磁盘映像，使用者退出当前应用并拖放替换。

---

## 常用快捷键

macOS 将下表的 `Ctrl` 换成 `⌘`，例如全局闪念胶囊为 `⌘⇧I`。

| 快捷键 | 功能 |
|---|---|
| `Ctrl+1` / `Ctrl+2` / `Ctrl+3` / `Ctrl+4` | 切换论文工作台四大视图：`脉络` / `执笔` / `实验` / `审校` |
| `Ctrl+\` 或 `F11`（`Esc` 逐层退出） | 切入 / 退出无框专注模式（Zen Mode） |
| `Ctrl+S` | 保存当前源码、章节草稿或申报表条目 |
| `Ctrl+Shift+I` | 打开 / 收起闪念胶囊（全局 / 项目双视图） |

---

## Windows 与 macOS 本地开发

### 环境要求
- **Windows 10 (1809+ / 22H2)** 或 **Windows 11**（内置 WebView2 Runtime、`ConPTY` 与 OpenSSH）
- Apple Silicon Mac 开发机需安装 Xcode Command Line Tools。可运行 `brew install git gh uv poppler ghostscript` 和 `brew install --cask mactex-no-gui`。绘图矢量导出需安装 Chrome、Edge 或 draw.io Desktop。设置可直接选择 `/Applications/draw.io.app`。
- **Node.js 20+** 与对应版本的 **pnpm**（Node 20 使用 pnpm 10）
- **Rust stable**。Windows 使用 `x86_64-pc-windows-msvc` 与 Visual Studio C++ Build Tools
- **TeX Live 2024+**（LaTeX 编译与 SyncTeX 所需）

### 常用命令

```powershell
# 安装前端依赖
pnpm install --frozen-lockfile

# 启动前后端热重载开发模式
pnpm tauri dev

# 前端严格类型检查、单元测试与生产构建
pnpm exec tsc --noEmit --incremental false
pnpm test
pnpm build

# Rust 全目标检查与后端单元测试
cargo check --manifest-path src-tauri/Cargo.toml --all-targets
cargo test --manifest-path src-tauri/Cargo.toml --lib

# 打包 Windows NSIS 安装包
pnpm tauri build --bundles nsis

# 在 Apple Silicon Mac 制作 arm64 安装包
rustup target add aarch64-apple-darwin
bash scripts/build-macos.sh aarch64-apple-darwin

# 发版后在 Windows 使用 PowerShell 7 清理过期缓存
pnpm run clean:cache
```

默认的 ad-hoc 构建使用系统自带的 `hdiutil` 生成 UDZO 镜像。应用保留高清图标，挂载卷使用系统默认图标。配置 Developer ID 后由 Tauri 完成镜像制作和签名。

## 双端同步发版

1. 同步修改 `package.json`、`src-tauri/tauri.conf.json`、`src-tauri/Cargo.toml`、`Cargo.lock`。内嵌专利工具版本直接读取 Cargo 包版本。完成编译检查、单元测试和前端构建后，提交并推送 `main`。发版机运行 Rust 单元测试时使用 `cargo test --manifest-path src-tauri/Cargo.toml --lib -- --skip public_web_redirect_manifest`，跳过本机联网更新测试。
2. 执行 `gh workflow run macos-build.yml -R YZK-mini/principia --ref main`，通过 `gh run list -w macos-build.yml` 找到对应提交，再执行 `gh run watch <run-id> --exit-status`。工作流在 macos-15 Apple Silicon 上构建并挂载 DMG，检查签名、版本及唯一的 arm64 架构，启动应用验证 10 秒。DMG 和单行 `SHA256SUMS-macos.txt` 保留 14 天。
3. Windows 在同一个干净提交运行 `./scripts/stage-release.ps1 -RunId <run-id>`。脚本核对成功运行的提交，构建 NSIS、下载对应 Artifact，校验格式与散列，再按 Windows、Apple Silicon 的顺序生成两行清单。任何源码、文档或锁文件变更都需要重新验证。
4. 记下构建提交 SHA。将 `dist-installer/SHA256SUMS.txt` 作为唯一变更另行提交，执行 `git tag -a v<版本> <构建提交SHA> -m "Principia v<版本>"` 和 `git push origin main refs/tags/v<版本>`。标签指向实际构建源码，清单是后续提交。标签工作流会独立复验并上传 Artifact，避免覆盖已校验的发布包。
5. 在 `YZK-mini/principia` 与 `YZK-mini/principia-releases` 同步发布。两个仓库的 Release 标题统一使用 `Principia v<版本号>`，更新内容只写在正文中。逐一指定 `Principia_<版本>_x64-setup.exe`、`Principia_<版本>_arm64.dmg` 和 `SHA256SUMS.txt` 三个附件，避免通配符带入旧包。设置为 Latest，核对双仓发布版本、附件名称、字节数和 SHA-256，确认公开 latest 指向新版本。发版后执行 `pnpm run clean:cache`。无需操作本机已安装的应用，也无需在本机测试更新、下载或安装。

接入 [Developer ID 签名与公证](https://v2.tauri.app/distribute/sign/macos/) 时，可在源码仓库配置 Actions Secrets `APPLE_CERTIFICATE`、`APPLE_CERTIFICATE_PASSWORD`、`APPLE_SIGNING_IDENTITY`、`APPLE_ID`、`APPLE_PASSWORD`、`APPLE_TEAM_ID`。请勿将证书或凭据写入仓库。
