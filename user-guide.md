# User guide

## Translate opera lines or uploaded files in AI Chat Mode

### Before you start

- A desktop web browser with an active internet connection.
- Active built-in Gemini service quota, or your own OpenAI-compatible API key (such as DeepSeek or OpenAI) configured via **`接入模型`** in the top toolbar.
- A Yueju Opera script excerpt in Chinese, or a local file (image, audio, video, PDF, or document) to analyze.

### Steps

1. Open [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/) and confirm that **`AI 对话模式`** is active in the top header.
2. *(Optional)* Click **`Skill 技能`** at the bottom-left of the composer, choose a translation style preset in **`Skill 技能中心`** (such as **`越剧雅韵 · 经典戏曲英译`**), and click **`完成`**.
3. Click the paperclip icon (**`上传任意文件 (图片/视频/音频/PDF/文档/表格/代码)`**) to attach your file, or drag and drop it into the composer.

![Upload file button, Skill selector, and message composer in AI Chat Mode](assets/task-1.png)

4. Type your request in **`输入消息，向 AI 提问或探讨... (Enter 发送)`** (for example, `请把越剧唱词“天上掉下个林妹妹”转化为中英双语台词对照`), then press `Enter`.

### Check the result

- The main chat area displays the Chinese-English bilingual translation below your message.
- Under **`历史对话`** in the left sidebar, **`新对话 1`** automatically renames to match your prompt and updates the message count (for example, **`1 条消息`**).

## Add authoritative translations to the opera knowledge base

### Before you start

- You have opened [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/) in a desktop web browser.
- You have one or more Chinese opera lines and their authoritative English translations ready (either as plain text or in an `.xlsx`, `.xls`, or `.csv` spreadsheet).

### Steps

1. Click **`视频翻译模式`** in the top header.
2. On the **`导入戏曲 / 视频文件`** card, locate **`戏曲知识库：已挂载 1 个文件 · 10 条权威台词`** and click **`管理`** to open **`戏曲与台词知识库管理`**.

![Opera Knowledge Base status bar and 管理 button in Video Translation Mode](assets/knowledge-base.png)

3. Add your translation entries using either method:
   - **Add a single line**: Click **`+ 添加词条`** in the right pane, fill in **`中文原台词`** and **`权威英文翻译`**, and click **`保存词条`**.
   - **Import a spreadsheet**: Click **`上传 Excel 知识库`** in the left pane and select your `.xlsx`, `.xls`, or `.csv` file.
4. Enter a Chinese lyric from your added entries into **`实时命中测试沙盒`** (`输入戏词测试，如：天上掉下个林妹妹`) at the bottom-left to test matching, then click **`完成`**.

### Check the result

- **`实时命中测试沙盒`** displays your matched authoritative English translation, and the **`戏曲知识库`** status bar in **`视频翻译模式`** updates its total file or entry count.
