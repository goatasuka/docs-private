# Frequently Asked Questions (FAQ) / 常见问题（FAQ）

Common questions and verified troubleshooting notes for using **Yueyun AI Agent** ([https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/)).

使用 **越韵AI翻译智能体（Yueyun AI Agent）**（[https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/)）时的常见问题与经实测验证的排查说明。

## 1. Do I need an account or local installation to use Yueyun AI Agent? / 使用越韵AI翻译智能体需要注册账号或安装本地软件吗？

No. You can open [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/) directly in a desktop web browser without signing up or installing software. Your conversation history (**`历史对话`**) and any custom third-party API settings are saved locally in your browser (**`本地自动保存`**).

不需要。你可以直接在桌面端网页浏览器中打开 [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/)，无需注册账号或安装任何软件。你的历史对话记录（**`历史对话`**）以及自定义的第三方 API 配置均会自动保存在本地浏览器中（**`本地自动保存`**）。

## 2. Why didn't my video start translating immediately after I uploaded it? / 为什么上传视频后没有立即开始翻译？

Selecting or dropping a video file only loads it into the **`视频翻译模式`** workspace, where the status reads **`等待识别与字幕生成`**. To start audio transcription, knowledge-base matching, and timestamp alignment, click **`开始识别`** in the top-right toolbar.

选择或拖拽视频文件仅会将其加载到 **`视频翻译模式`** 工作区，此时状态显示为 **`等待识别与字幕生成`**。如需启动音频转录、戏曲知识库匹配与时间轴对齐，请手动点击右上角工具栏中的 **`开始识别`**。

## 3. What video formats and file sizes are supported in Video Translation Mode? / 视频翻译模式支持哪些视频格式与文件大小？

**`视频翻译模式`** accepts **`MP4`**, **`MOV`**, **`WebM`**, and **`MKV`** files up to **`500MB`**. You can set **`目标翻译语言`** to **`自动检测原声 → 英语 (English)`** for English subtitles or keep the default **`中英双语互译 (自动识别中/英互译)`** for bilingual subtitles—either before or after loading your video.

**`视频翻译模式`** 支持 **`MP4`**、**`MOV`**、**`WebM`** 与 **`MKV`** 格式，单个文件最大 **`500MB`**。你可以在加载视频前或加载视频后，将 **`目标翻译语言`** 设置为 **`自动检测原声 → 英语 (English)`** 以生成英文字幕，或保留默认的 **`中英双语互译 (自动识别中/英互译)`** 以生成中英双语字幕。

## 4. What should I do if I see a peak-traffic notice or a prepayment credit (`402 RESOURCE_EXHAUSTED`) error? / 遇到高峰期提示或预付费额度耗尽（`402 RESOURCE_EXHAUSTED`）报错怎么办？

- **Peak traffic in Video Translation Mode / 视频翻译模式遇到访问高峰**: Click **`切换到备选模型重试`** next to the error banner (this switches from **`Gemini 3.1 Flash Lite`** to **`Gemini 3.1 Flash`** and retries), or switch models manually via the **`当前模型`** menu.<br>
  点击报错横幅旁的 **`切换到备选模型重试`**（系统将自动从 **`Gemini 3.1 Flash Lite`** 切换至 **`Gemini 3.1 Flash`** 并重试），或通过 **`当前模型`** 菜单手动切换模型。
- **Built-in Gemini credit depletion (`402 RESOURCE_EXHAUSTED`) / 内置 Gemini 额度耗尽（`402 RESOURCE_EXHAUSTED`）**: Built-in Gemini requests rely on the web app's server-side quota. While waiting for server credits to be replenished, you can still use **`AI 对话模式`** by clicking **`接入模型`** and connecting your own OpenAI-compatible API key (such as DeepSeek, OpenAI, or Qwen).<br>
  内置 Gemini 请求依赖网页应用服务端的共享额度。在等待服务端额度补充期间，你仍可点击 **`接入模型`** 并接入自己的 OpenAI 兼容 API Key（如 DeepSeek、OpenAI 或通义千问 Qwen），继续使用 **`AI 对话模式`**。

## 5. How can I ensure classic Yueju Opera lyrics use authoritative English translations? / 如何确保经典越剧唱词采用权威英文译本？

In **`视频翻译模式`**, click **`管理`** on the **`戏曲知识库`** bar to open **`戏曲与台词知识库管理`**. The workspace comes pre-mounted with `《红楼梦·天上掉下个林妹妹》经典译本.xlsx` (10 authoritative bilingual entries by Yang Xianyi & Gladys Yang). You can click **`+ 添加词条`** or **`上传 Excel 知识库`** (`.xlsx`, `.xls`, `.csv`), then verify matches with **`实时命中测试沙盒`**.

在 **`视频翻译模式`** 中，点击 **`戏曲知识库`** 状态栏上的 **`管理`** 打开 **`戏曲与台词知识库管理`**。工作区已默认挂载 `《红楼梦·天上掉下个林妹妹》经典译本.xlsx`（包含杨宪益、戴乃迭的 10 条权威中英对照词条）。你可以点击 **`+ 添加词条`** 或 **`上传 Excel 知识库`**（支持 `.xlsx`、`.xls`、`.csv`），随后在 **`实时命中测试沙盒`** 中验证匹配结果。

## 6. Can I adjust the translation style for different audiences? / 可以针对不同受众调整翻译风格吗？

Yes. Click **`Skill 技能`** at the bottom-left of the **`AI 对话模式`** composer to open **`Skill 技能中心`**. You can select one of the four official presets—**`越剧雅韵 · 经典戏曲英译`**, **`通俗自然 · 国际大众现代译本`**, **`戏曲学术 · 忠实直译与行当注解`**, or **`出海社媒 · TikTok/Shorts精炼字幕`**—or upload your own `.md` / `.txt` skill file. The active Skill applies across both **`AI 对话模式`** and **`视频翻译模式`**.

可以。点击 **`AI 对话模式`** 输入框左下角的 **`Skill 技能`** 打开 **`Skill 技能中心`**。你可以从四套官方预设中任选其一——**`越剧雅韵 · 经典戏曲英译`**、**`通俗自然 · 国际大众现代译本`**、**`戏曲学术 · 忠实直译与行当注解`** 或 **`出海社媒 · TikTok/Shorts精炼字幕`**——也可以上传自定义的 `.md` / `.txt` 技能规则文件。当前启用的 Skill 会同时应用于 **`AI 对话模式`** 与 **`视频翻译模式`**。

## 7. What if I find errors about API connection? / 如果遇到 API 连接错误怎么办？

Alright,u good

没问题，一切正常（原文注：`Alright,u good`）。
