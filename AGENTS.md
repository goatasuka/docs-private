# AGENTS.md — Repository Guidance for Yueyun AI Agent Docs / 越韵AI翻译智能体文档仓库协作规范

## Project Context / 项目背景
- **Product / 产品**: Yueyun AI Agent (`越韵AI翻译智能体`, [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/))
- **Platform / 运行平台**: Desktop web browser (no account registration or local software installation required)<br>
  桌面端网页浏览器（无需注册账号或安装本地软件）
- **Language / 语言规范**: Write all documentation prose in English (with Chinese translations paired inline for bilingual reading); quote exact UI labels in their original Chinese/bilingual text wrapped in backticks (e.g., **`视频翻译模式`**, **`开始识别`**, **`戏曲知识库`**).<br>
  文档正文使用英文撰写，并在原文中配对补充中文译文以提供中英对照阅读；所有界面控件标签必须原样引用中文/双语文案并用反引号包裹（例如 **`视频翻译模式`**、**`开始识别`**、**`戏曲知识库`**）。

## Repository Files / 仓库文件说明
- `README.md` — Project overview, verified capabilities, interface preview, repository layout, guide links, and method reference.<br>
  项目概述、经验证的核心能力、界面预览、仓库结构、指南导航与方法参考。
- `quick-start.md` — One complete core task: import a Chinese-subtitled Yueju Opera video and generate an English-subtitled `.mp4`.<br>
  一项完整核心任务：导入带中文字幕的越剧视频并生成英文字幕 `.mp4`。
- `user-guide.md` — Two extended tasks: AI Chat bilingual translation (`AI 对话模式`) and Opera Knowledge Base management (`戏曲与台词知识库管理`).<br>
  两项进阶任务：AI 对话双语翻译（`AI 对话模式`）与戏曲知识库管理（`戏曲与台词知识库管理`）。
- `faq.md` — Verified troubleshooting answers (added via PR).<br>
  经验证的常见问题与排查解答（通过 PR 新增）。
- `index.html` — Interactive documentation portal linking all Markdown guides and `assets/*.png`.<br>
  交互式文档门户页面，整合所有 Markdown 指南与 `assets/*.png` 截图资源。
- `assets/` — Verified UI screenshots and banner graphics (`hero-banner.png`, `video-upload.png`, `ai-chat-overview.png`, `task-1.png`, `knowledge-base.png`).<br>
  经验证的界面截图与横幅素材（`hero-banner.png`、`video-upload.png`、`ai-chat-overview.png`、`task-1.png`、`knowledge-base.png`）。

## Editing Constraints for AI Agents / AI 代理编辑约束
1. **Preserve product facts and verified UI labels / 保留产品事实与已验证的界面标签**: Never invent or rename UI controls, URLs, file size limits (`500MB`), or supported formats (`MP4`, `MOV`, `WebM`, `MKV`; `.xlsx`, `.xls`, `.csv`; `.md`, `.txt`).<br>
   严禁编造或擅自修改界面控件名、URL、文件大小限制（`500MB`）或支持的文件格式（`MP4`、`MOV`、`WebM`、`MKV`；`.xlsx`、`.xls`、`.csv`；`.md`、`.txt`）。
2. **Keep paths and links intact / 保持路径与链接完整**: Do not rename files, break relative links between `README.md` and guides, or alter `assets/*.png` paths without checking exact case sensitivity.<br>
   请勿重命名文件、破坏 `README.md` 与各指南之间的相对链接，或在未核对大小写的情况下改动 `assets/*.png` 路径。
3. **Stay honest about unverified steps / 如实标注未验证步骤**: If a step could not be executed live, label it explicitly as unresolved or not tested rather than guessing button labels.<br>
   若某一步骤无法在实机环境中执行，必须明确标注为“待核验”或“未测试”，切勿凭空猜测按钮文案。
4. **Show diff before applying / 合并前展示变更差异**: Keep edits scoped to the requested section and present changes for human review before merging into `main`.<br>
   将修改控制在请求范围内，并在合并至 `main` 分支前呈现变更内容供人工审阅。

## Validation Gates / 验证关卡
Before accepting any documentation update, verify and classify checks using:<br>
在采纳任何文档更新前，请按以下标准核验并分类记录检查结果：
- **PASS / 通过**: Directly observed in the live app (`https://yueyuntranslate.ai.studio/`) or rendered repository files.<br>
  已在实机应用（`https://yueyuntranslate.ai.studio/`）或渲染后的仓库文档中直接观测并验证通过。
- **FAIL / 失败**: Tested live and reproduced an error (record the exact HTTP status or UI message).<br>
  已进行实机测试并复现错误（需准确记录 HTTP 状态码或界面提示信息）。
- **NOT-TESTED / 未测试**: Blocked by external dependencies or intentionally out of scope; must be recorded explicitly.<br>
  因外部依赖受阻或有意划出本次范围而未测试，必须明确记录。
