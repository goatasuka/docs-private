# Quick Start: Generate an English-Subtitled Yueju Opera Video / 快速开始：生成英文字幕越剧视频

- **Product / 产品**: Yueyun AI Agent ([https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/))<br>
  越韵AI翻译智能体（[https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/)）
- **Platform / 运行平台**: Desktop web browser<br>
  桌面端网页浏览器
- **Intended Reader / 目标读者**: Yueju Opera enthusiasts, cultural promoters, or content creators who want to convert a Chinese-subtitled Yueju Opera video into an English-subtitled video.<br>
  希望将带中文字幕的越剧视频转换为英文字幕视频的越剧爱好者、文化推广者或内容创作者。
- **Expected Result / 预期结果**: You import a Yueju Opera video, run speech recognition and translation, and download a playable `.mp4` video with English subtitles.<br>
  导入越剧视频，执行语音识别与翻译，最终下载带有英文字幕、可正常播放的 `.mp4` 视频。

## Before you start / 开始之前

- **Browser & Service / 浏览器与服务条件**: A desktop web browser with an active internet connection (no account sign-in is required; the web app's built-in Gemini backend quota must be active).<br>
  一台已联网的桌面端网页浏览器（无需注册或登录账号；网页应用内置的 Gemini 后端额度需处于可用状态）。
- **Source Video / 源视频要求**: A local Yueju Opera video file with Chinese lyrics or dialogue:<br>
  本地准备一段包含中文唱词或对白的越剧视频文件：
  - **Supported formats / 支持格式**: `MP4`, `MOV`, `WebM`, or `MKV`
  - **Maximum file size / 最大文件大小**: `500MB`

## Steps / 操作步骤

1. Open [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/) in your desktop web browser.<br>
   在桌面端浏览器中打开 [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/)。
2. Click **`视频翻译模式`** in the top header and confirm that the **`导入戏曲 / 视频文件`** card appears.<br>
   点击顶部导航栏中的 **`视频翻译模式`**，确认页面显示 **`导入戏曲 / 视频文件`** 卡片。
3. Open the **`目标翻译语言`** dropdown menu and select **`自动检测原声 → 英语 (English)`** (or keep **`中英双语互译 (自动识别中/英互译)`** for bilingual subtitles).<br>
   打开 **`目标翻译语言`** 下拉菜单，选择 **`自动检测原声 → 英语 (English)`**（若需中英双语字幕，则保留默认的 **`中英双语互译 (自动识别中/英互译)`**）。
4. Click **`选择视频文件`** (or drag and drop your file into **`点击或拖拽视频文件至此处`**) to load your Yueju Opera video into the workspace.<br>
   点击 **`选择视频文件`**（或将文件直接拖拽至 **`点击或拖拽视频文件至此处`** 区域），将越剧视频加载到工作区中。

![Video Translation Mode target language dropdown and file upload dropzone](assets/video-upload.png)

5. Confirm that the workspace displays **`等待识别与字幕生成`**, then click **`开始识别`** in the top-right toolbar to transcribe the audio track, match the opera knowledge base, and align timestamps. *(Tip: If the server reports peak traffic, click **`切换到备选模型重试`**.)*<br>
   确认工作区状态显示为 **`等待识别与字幕生成`**，然后点击右上角工具栏中的 **`开始识别`**，启动音轨转录、戏曲知识库匹配与时间轴对齐。*（提示：若服务器提示访问高峰，可点击 **`切换到备选模型重试`**。）*
6. After subtitle generation finishes, click the MP4 export button to download the subtitled video to your computer. *(Unresolved check: verify the exact export button label once backend Gemini credits are replenished.)*<br>
   字幕生成完成后，点击 MP4 导出按钮将带字幕的视频下载到电脑本地。*（待核验项：待后端 Gemini 额度补充后，需进一步核实导出按钮的准确文案。）*

## Success check / 结果验证

- Your browser downloads the exported `.mp4` video file to your computer.<br>
  浏览器将导出的 `.mp4` 视频文件下载至本地电脑。
- Open the `.mp4` file in a local media player and confirm that the Yueju Opera video plays with synchronized English subtitles visible on screen.<br>
  使用本地媒体播放器打开该 `.mp4` 文件，确认越剧视频正常播放且画面中显示同步的英文字幕。
