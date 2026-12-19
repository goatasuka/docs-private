# Yueyun AI Agent (越韵AI翻译智能体)

![Yueyun AI Agent — Yueju Opera Multimodal Translation Banner](assets/hero-banner.png)

Yueyun AI Agent is a web-based multimodal AI assistant designed for Yueju Opera (越剧) video translation, bilingual subtitle generation, and script appreciation. It helps readers turn Yueju Opera videos containing Chinese lyrics or subtitles into English-subtitled MP4 videos, match authoritative translations from a built-in opera knowledge base, and explore opera literature in multi-turn conversations—all directly in a desktop browser without installation or account registration.

## Project Overview

- **Product**: Yueyun AI Agent ([https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/))
- **Platform**: Desktop web browser (browser-based workflow; conversations and custom API settings are saved locally)
- **Intended Reader**: Yueju Opera enthusiasts, cultural promoters, researchers, and content creators who want to generate English-subtitled Yueju Opera videos or translate opera scripts without professional video-editing or programming skills
- **Core Outcome**: Import a Chinese-subtitled Yueju Opera video (`MP4`, `MOV`, `WebM`, or `MKV`, up to `500MB`) and export a playable `.mp4` video with English or Chinese-English bilingual subtitles

## Interface Preview

| Video Translation Mode (`视频翻译模式`) | AI Chat Mode (`AI 对话模式`) |
| --- | --- |
| ![Video Translation Mode import card](assets/video-upload.png) | ![AI Chat Mode workspace overview](assets/ai-chat-overview.png) |

## Key Capabilities

### 1. Video Translation Mode (`视频翻译模式`)
- **Video Input & Language Options**: Accepts `MP4`, `MOV`, `WebM`, and `MKV` files (max `500MB`). Supports `中英双语互译 (自动识别中/英互译)` (default) as well as translating detected audio into English, Simplified Chinese, Japanese, or Korean.
- **Opera Audio Recognition & Alignment**: Performs multimodal speech/lyric recognition (`智能识别戏词唱腔`), millisecond timestamp alignment (`毫秒级时间轴对齐`), and MP4 export (`完整双语 MP4 导出`).
- **Opera Knowledge Base (`戏曲知识库`)**: Pre-loaded with `《红楼梦·天上掉下个林妹妹》经典译本.xlsx` (10 authoritative bilingual entries by Yang Xianyi & Gladys Yang). Users can add individual entries, import `.xlsx` / `.xls` / `.csv` tables, export data, and verify matches in **`实时命中测试沙盒`**.

### 2. AI Chat Mode (`AI 对话模式`)
- **Opera Knowledge & Script Translation**: Built-in quick prompts for vocal schools, classic aria appreciation, bilingual dialogue conversion, and AI film adaptation.
- **Multimodal Attachments & Context Memory**: Upload, drag and drop, or paste images, audio, video, PDFs, documents, spreadsheets, or code, with **`上下文记忆`** and **`本地自动保存`** under **`历史对话`**.

### 3. Models & Translation Skills
- **Built-in Gemini Models**: 7 models available (`Gemini 3.1 Flash Lite` default, plus `3.1 Flash`, `3.5 Flash-Lite`, `3.5 Flash`, `3.6 Flash`, `3.7 Flash`, and `3.8 Flash`).
- **External OpenAI-Compatible Models (`接入模型`)**: Quick-fill presets for DeepSeek (`deepseek-chat`, `deepseek-reasoner`), OpenAI (`gpt-4o`, `gpt-4o-mini`), and Qwen (`qwen-plus`), stored locally in the browser.
- **Translation Style Presets (`Skill 技能中心`)**: Single-select `.md`/`.txt` rules applied across both chat and video translation, including 4 official presets: `越剧雅韵 · 经典戏曲英译`, `通俗自然 · 国际大众现代译本`, `戏曲学术 · 忠实直译与行当注解`, and `出海社媒 · TikTok/Shorts精炼字幕`.

## Repository Structure

| File / Folder | Purpose |
| --- | --- |
| [README.md](README.md) | Project introduction, feature overview, and documentation navigation |
| [quick-start.md](quick-start.md) | First complete task: generate an English-subtitled Yueju Opera MP4 video |
| [user-guide.md](user-guide.md) | Two extended tasks: AI Chat bilingual translation and Opera Knowledge Base management |
| [faq.md](faq.md) | Frequently asked questions and troubleshooting for Video Translation and AI Chat |
| [index.html](index.html) | Interactive Docs-as-Code web portal for browsing all guides and screenshots |
| [assets/](assets/README.md) | Verified UI screenshots and banner graphics referenced by the guides |

## Guides

- [Quick start](quick-start.md) — Import a Chinese-subtitled Yueju Opera video and produce an English-subtitled MP4.
- [User guide](user-guide.md) — Translate opera lines or uploaded files in AI Chat Mode and manage authoritative translations in the Opera Knowledge Base.
- [FAQ](faq.md) — Answers to common questions on video upload triggers, supported formats, knowledge-base matching, Skills, and API errors.

## Service & Testing Notes

- **Backend Quota Notice**: No user login is required to open the interface, as built-in Gemini requests run through the web app's backend. If the backend prepayment quota is temporarily exhausted, **`AI 对话模式`** can still be used by connecting your own API key via **`接入模型`**.

## Reference

Reference: [GitHub Hello World tutorial](https://docs.github.com/en/get-started/using-github/hello-world). I placed the product overview and verified prerequisites before the numbered steps in my guides and ended each task with an observable success check.
