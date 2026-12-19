# AGENTS.md — Repository Guidance for Yueyun AI Agent Docs

## Project Context
- **Product**: Yueyun AI Agent (`越韵AI翻译智能体`, [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/))
- **Platform**: Desktop web browser (no account registration or local software installation required)
- **Language**: Write all documentation prose in English; quote exact UI labels in their original Chinese/bilingual text wrapped in backticks (e.g., **`视频翻译模式`**, **`开始识别`**, **`戏曲知识库`**).

## Repository Files
- `README.md` — Project overview, verified capabilities, interface preview, repository layout, guide links, and method reference.
- `quick-start.md` — One complete core task: import a Chinese-subtitled Yueju Opera video and generate an English-subtitled `.mp4`.
- `user-guide.md` — Two extended tasks: AI Chat bilingual translation (`AI 对话模式`) and Opera Knowledge Base management (`戏曲与台词知识库管理`).
- `faq.md` — Verified troubleshooting answers (added via PR).
- `index.html` — Interactive documentation portal linking all Markdown guides and `assets/*.png`.
- `assets/` — Verified UI screenshots and banner graphics (`hero-banner.png`, `video-upload.png`, `ai-chat-overview.png`, `task-1.png`, `knowledge-base.png`).

## Editing Constraints for AI Agents
1. **Preserve product facts and verified UI labels**: Never invent or rename UI controls, URLs, file size limits (`500MB`), or supported formats (`MP4`, `MOV`, `WebM`, `MKV`; `.xlsx`, `.xls`, `.csv`; `.md`, `.txt`).
2. **Keep paths and links intact**: Do not rename files, break relative links between `README.md` and guides, or alter `assets/*.png` paths without checking exact case sensitivity.
3. **Stay honest about unverified steps**: If a step could not be executed live, label it explicitly as unresolved or not tested rather than guessing button labels.
4. **Show diff before applying**: Keep edits scoped to the requested section and present changes for human review before merging into `main`.

## Validation Gates
Before accepting any documentation update, verify and classify checks using:
- **PASS**: Directly observed in the live app (`https://yueyuntranslate.ai.studio/`) or rendered repository files.
- **FAIL**: Tested live and reproduced an error (record the exact HTTP status or UI message).
- **NOT-TESTED**: Blocked by external dependencies or intentionally out of scope; must be recorded explicitly.
