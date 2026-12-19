# Frequently Asked Questions (FAQ)

Common questions and verified troubleshooting notes for using **Yueyun AI Agent** ([https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/)).

## 1. Do I need an account or local installation to use Yueyun AI Agent?

No. You can open [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/) directly in a desktop web browser without signing up or installing software. Your conversation history (**`历史对话`**) and any custom third-party API settings are saved locally in your browser (**`本地自动保存`**).

## 2. Why didn't my video start translating immediately after I uploaded it?

Selecting or dropping a video file only loads it into the **`视频翻译模式`** workspace, where the status reads **`等待识别与字幕生成`**. To start audio transcription, knowledge-base matching, and timestamp alignment, click **`开始识别`** in the top-right toolbar.

## 3. What video formats and file sizes are supported in Video Translation Mode?

**`视频翻译模式`** accepts **`MP4`**, **`MOV`**, **`WebM`**, and **`MKV`** files up to **`500MB`**. You can set **`目标翻译语言`** to **`自动检测原声 → 英语 (English)`** for English subtitles or keep the default **`中英双语互译 (自动识别中/英互译)`** for bilingual subtitles—either before or after loading your video.

## 4. What should I do if I see a peak-traffic notice or a prepayment credit (`402 RESOURCE_EXHAUSTED`) error?

- **Peak traffic in Video Translation Mode**: Click **`切换到备选模型重试`** next to the error banner (this switches from **`Gemini 3.1 Flash Lite`** to **`Gemini 3.1 Flash`** and retries), or switch models manually via the **`当前模型`** menu.
- **Built-in Gemini credit depletion (`402 RESOURCE_EXHAUSTED`)**: Built-in Gemini requests rely on the web app's server-side quota. While waiting for server credits to be replenished, you can still use **`AI 对话模式`** by clicking **`接入模型`** and connecting your own OpenAI-compatible API key (such as DeepSeek, OpenAI, or Qwen).

## 5. How can I ensure classic Yueju Opera lyrics use authoritative English translations?

In **`视频翻译模式`**, click **`管理`** on the **`戏曲知识库`** bar to open **`戏曲与台词知识库管理`**. The workspace comes pre-mounted with `《红楼梦·天上掉下个林妹妹》经典译本.xlsx` (10 authoritative bilingual entries by Yang Xianyi & Gladys Yang). You can click **`+ 添加词条`** or **`上传 Excel 知识库`** (`.xlsx`, `.xls`, `.csv`), then verify matches with **`实时命中测试沙盒`**.

## 6. Can I adjust the translation style for different audiences?

Yes. Click **`Skill 技能`** at the bottom-left of the **`AI 对话模式`** composer to open **`Skill 技能中心`**. You can select one of the four official presets—**`越剧雅韵 · 经典戏曲英译`**, **`通俗自然 · 国际大众现代译本`**, **`戏曲学术 · 忠实直译与行当注解`**, or **`出海社媒 · TikTok/Shorts精炼字幕`**—or upload your own `.md` / `.txt` skill file. The active Skill applies across both **`AI 对话模式`** and **`视频翻译模式`**.

## 7. What if I find errors about API connection?

Alright,u good
