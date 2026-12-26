# Yueyun AI Agent (越韵AI翻译智能体)

![Yueyun AI Agent — Yueju Opera Multimodal Translation Banner](assets/hero-banner.png)

Yueyun AI Agent is a web-based multimodal AI assistant designed for Yueju Opera (越剧) video translation, bilingual subtitle generation, and script appreciation. It helps readers turn Yueju Opera videos containing Chinese lyrics or subtitles into English-subtitled MP4 videos, match authoritative translations from a built-in opera knowledge base, and explore opera literature in multi-turn conversations—all directly in a desktop browser without installation or account registration.

越韵AI翻译智能体（Yueyun AI Agent）是一款面向越剧（Yueju Opera）视频翻译、双语字幕生成与剧本赏析的网页端多模态 AI 助手。它可以帮助用户将包含中文唱词或字幕的越剧视频转化为英文字幕 MP4 视频，从内置戏曲知识库中匹配权威译本，并通过多轮对话探索越剧文献——全部操作均可直接在桌面端浏览器中完成，无需安装本地软件或注册账号。

## Project Overview / 项目概述

- **Product / 产品**: Yueyun AI Agent ([https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/))<br>
  越韵AI翻译智能体（[https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/)）
- **Platform / 运行平台**: Desktop web browser (browser-based workflow; conversations and custom API settings are saved locally)<br>
  桌面端网页浏览器（纯网页工作流；历史对话与自定义 API 设置均保存在本地浏览器中）
- **Intended Reader / 目标读者**: Yueju Opera enthusiasts, cultural promoters, researchers, and content creators who want to generate English-subtitled Yueju Opera videos or translate opera scripts without professional video-editing or programming skills<br>
  希望在不具备专业视频剪辑或编程技能的情况下，生成英文字幕越剧视频或翻译戏曲剧本的越剧爱好者、文化推广者、研究者及内容创作者
- **Core Outcome / 核心成果**: Import a Chinese-subtitled Yueju Opera video (`MP4`, `MOV`, `WebM`, or `MKV`, up to `500MB`) and export a playable `.mp4` video with English or Chinese-English bilingual subtitles<br>
  导入带中文字幕的越剧视频（支持 `MP4`、`MOV`、`WebM` 或 `MKV`，最大 `500MB`），导出可播放的英文字幕或中英双语字幕 `.mp4` 视频

## Interface Preview / 界面预览

| Video Translation Mode (`视频翻译模式`) | AI Chat Mode (`AI 对话模式`) |
| --- | --- |
| ![Video Translation Mode import card](assets/video-upload.png) | ![AI Chat Mode workspace overview](assets/ai-chat-overview.png) |

## Key Capabilities / 核心功能

### 1. Video Translation Mode (`视频翻译模式`)
- **Video Input & Language Options / 视频输入与语言选项**: Accepts `MP4`, `MOV`, `WebM`, and `MKV` files (max `500MB`). Supports `中英双语互译 (自动识别中/英互译)` (default) as well as translating detected audio into English, Simplified Chinese, Japanese, or Korean.<br>
  支持导入 `MP4`、`MOV`、`WebM` 和 `MKV` 格式文件（最大 `500MB`）。默认支持 `中英双语互译 (自动识别中/英互译)`，同时支持将识别到的原声翻译为英语、简体中文、日语或韩语。
- **Opera Audio Recognition & Alignment / 戏曲音频识别与时间轴对齐**: Performs multimodal speech/lyric recognition (`智能识别戏词唱腔`), millisecond timestamp alignment (`毫秒级时间轴对齐`), and MP4 export (`完整双语 MP4 导出`).<br>
  提供多模态语音与唱词识别（`智能识别戏词唱腔`）、毫秒级时间戳对齐（`毫秒级时间轴对齐`）以及完整双语 MP4 视频导出（`完整双语 MP4 导出`）。
- **Opera Knowledge Base (`戏曲知识库`)**: Pre-loaded with `《红楼梦·天上掉下个林妹妹》经典译本.xlsx` (10 authoritative bilingual entries by Yang Xianyi & Gladys Yang). Users can add individual entries, import `.xlsx` / `.xls` / `.csv` tables, export data, and verify matches in **`实时命中测试沙盒`**.<br>
  预置《红楼梦·天上掉下个林妹妹》经典译本.xlsx（收录杨宪益、戴乃迭伉俪的 10 条权威中英对照词条）。用户可手动添加单条词条、批量导入 `.xlsx` / `.xls` / `.csv` 表格、导出知识库数据，并在 **`实时命中测试沙盒`** 中验证命中效果。

### 2. AI Chat Mode (`AI 对话模式`)
- **Opera Knowledge & Script Translation / 戏曲知识与剧本翻译**: Built-in quick prompts for vocal schools, classic aria appreciation, bilingual dialogue conversion, and AI film adaptation.<br>
  内置越剧流派解析、经典唱段赏析、中英双语台词转换与 AI 影视改编等快捷提示词。
- **Multimodal Attachments & Context Memory / 多模态附件与上下文记忆**: Upload, drag and drop, or paste images, audio, video, PDFs, documents, spreadsheets, or code, with **`上下文记忆`** and **`本地自动保存`** under **`历史对话`**.<br>
  支持通过上传、拖拽或粘贴的方式添加图片、音频、视频、PDF、文档、表格或代码文件，并在 **`历史对话`** 中提供 **`上下文记忆`** 与 **`本地自动保存`** 功能。

### 3. Models & Translation Skills / 模型与翻译技能
- **Built-in Gemini Models / 内置 Gemini 模型**: 7 models available (`Gemini 3.1 Flash Lite` default, plus `3.1 Flash`, `3.5 Flash-Lite`, `3.5 Flash`, `3.6 Flash`, `3.7 Flash`, and `3.8 Flash`).<br>
  内置 7 款可选模型（默认为 `Gemini 3.1 Flash Lite`，另提供 `3.1 Flash`、`3.5 Flash-Lite`、`3.5 Flash`、`3.6 Flash`、`3.7 Flash` 与 `3.8 Flash`）。
- **External OpenAI-Compatible Models (`接入模型`)**: Quick-fill presets for DeepSeek (`deepseek-chat`, `deepseek-reasoner`), OpenAI (`gpt-4o`, `gpt-4o-mini`), and Qwen (`qwen-plus`), stored locally in the browser.<br>
  支持一键填充 DeepSeek（`deepseek-chat`、`deepseek-reasoner`）、OpenAI（`gpt-4o`、`gpt-4o-mini`）与通义千问 Qwen（`qwen-plus`）等 OpenAI 兼容接口预设，相关配置仅保存在本地浏览器中。
- **Translation Style Presets (`Skill 技能中心`)**: Single-select `.md`/`.txt` rules applied across both chat and video translation, including 4 official presets: `越剧雅韵 · 经典戏曲英译`, `通俗自然 · 国际大众现代译本`, `戏曲学术 · 忠实直译与行当注解`, and `出海社媒 · TikTok/Shorts精炼字幕`.<br>
  支持单选 `.md`/`.txt` 翻译风格规则并同时作用于对话模式与视频翻译模式，内置 4 套官方预设：`越剧雅韵 · 经典戏曲英译`、`通俗自然 · 国际大众现代译本`、`戏曲学术 · 忠实直译与行当注解`、`出海社媒 · TikTok/Shorts精炼字幕`。

## Repository Structure / 仓库结构

| File / Folder（文件 / 目录） | Purpose（用途） |
| --- | --- |
| [README.md](README.md) | Project introduction, feature overview, and documentation navigation<br>项目简介、功能概览与文档导航 |
| [quick-start.md](quick-start.md) | First complete task: generate an English-subtitled Yueju Opera MP4 video<br>首个完整核心任务：生成英文字幕越剧 MP4 视频 |
| [user-guide.md](user-guide.md) | Two extended tasks: AI Chat bilingual translation and Opera Knowledge Base management<br>两项进阶任务：AI 对话双语翻译与戏曲知识库管理 |
| [faq.md](faq.md) | Frequently asked questions and troubleshooting for Video Translation and AI Chat<br>视频翻译与 AI 对话模式的常见问题及排查指南 |
| [index.html](index.html) | Interactive Docs-as-Code web portal for browsing all guides and screenshots<br>交互式文档即代码（Docs-as-Code）网页门户，用于浏览全部指南与截图 |
| [assets/](assets/README.md) | Verified UI screenshots and banner graphics referenced by the guides<br>指南所引用的实测界面截图与横幅素材 |

## Guides / 文档指南

- [Quick start](quick-start.md) — Import a Chinese-subtitled Yueju Opera video and produce an English-subtitled MP4.<br>
  [快速开始](quick-start.md) — 导入带中文字幕的越剧视频，生成英文字幕 MP4 视频。
- [User guide](user-guide.md) — Translate opera lines or uploaded files in AI Chat Mode and manage authoritative translations in the Opera Knowledge Base.<br>
  [用户指南](user-guide.md) — 在 AI 对话模式中翻译戏词或上传文件，并在戏曲知识库中管理权威译本。
- [FAQ](faq.md) — Answers to common questions on video upload triggers, supported formats, knowledge-base matching, Skills, and API errors.<br>
  [常见问题](faq.md) — 解答视频上传后的识别触发方式、支持格式、知识库匹配、Skill 技能及 API 报错等常见问题。

## Service & Testing Notes / 服务与测试说明

- **Backend Quota Notice / 后端额度说明**: No user login is required to open the interface, as built-in Gemini requests run through the web app's backend. If the backend prepayment quota is temporarily exhausted, **`AI 对话模式`** can still be used by connecting your own API key via **`接入模型`**.<br>
  打开界面无需登录账号，内置 Gemini 请求通过网页应用后端转发。若后端预付费额度暂时耗尽，仍可通过 **`接入模型`** 绑定个人 API Key 继续使用 **`AI 对话模式`**。

## Reference / 参考资料

Reference: [GitHub Hello World tutorial](https://docs.github.com/en/get-started/using-github/hello-world). I placed the product overview and verified prerequisites before the numbered steps in my guides and ended each task with an observable success check.

参考：[GitHub Hello World 教程](https://docs.github.com/en/get-started/using-github/hello-world)。本指南在编号操作步骤前先列出产品概述与经验证的前提条件，并在每项任务结尾设置可观测的成功验证检查项。
