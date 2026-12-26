# User guide / 用户指南

## Translate opera lines or uploaded files in AI Chat Mode / 在 AI 对话模式中翻译戏词或上传文件

### Before you start / 开始之前

- A desktop web browser with an active internet connection.<br>
  一台已联网的桌面端网页浏览器。
- Active built-in Gemini service quota, or your own OpenAI-compatible API key (such as DeepSeek or OpenAI) configured via **`接入模型`** in the top toolbar.<br>
  可用的内置 Gemini 服务额度，或已通过顶部工具栏 **`接入模型`** 配置好个人的 OpenAI 兼容 API Key（如 DeepSeek 或 OpenAI）。
- A Yueju Opera script excerpt in Chinese, or a local file (image, audio, video, PDF, or document) to analyze.<br>
  一段中文越剧剧本节选，或一份待分析的本地文件（图片、音频、视频、PDF 或文档）。

### Steps / 操作步骤

1. Open [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/) and confirm that **`AI 对话模式`** is active in the top header.<br>
   打开 [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/)，确认顶部导航栏当前已处于 **`AI 对话模式`**。
2. *(Optional)* Click **`Skill 技能`** at the bottom-left of the composer, choose a translation style preset in **`Skill 技能中心`** (such as **`越剧雅韵 · 经典戏曲英译`**), and click **`完成`**.<br>
   *（可选）*点击输入框左下角的 **`Skill 技能`**，在 **`Skill 技能中心`** 中选择一套翻译风格预设（例如 **`越剧雅韵 · 经典戏曲英译`**），然后点击 **`完成`**。
3. Click the paperclip icon (**`上传任意文件 (图片/视频/音频/PDF/文档/表格/代码)`**) to attach your file, or drag and drop it into the composer.<br>
   点击回形针图标（**`上传任意文件 (图片/视频/音频/PDF/文档/表格/代码)`**）添加附件，或直接将文件拖拽到输入框中。

![Upload file button, Skill selector, and message composer in AI Chat Mode](assets/task-1.png)

4. Type your request in **`输入消息，向 AI 提问或探讨... (Enter 发送)`** (for example, `请把越剧唱词“天上掉下个林妹妹”转化为中英双语台词对照`), then press `Enter`.<br>
   在 **`输入消息，向 AI 提问或探讨... (Enter 发送)`** 输入框中键入你的需求（例如：`请把越剧唱词“天上掉下个林妹妹”转化为中英双语台词对照`），随后按 `Enter` 发送。

### Check the result / 结果验证

- The main chat area displays the Chinese-English bilingual translation below your message.<br>
  主对话区在你的消息下方输出中英双语对照译文。
- Under **`历史对话`** in the left sidebar, **`新对话 1`** automatically renames to match your prompt and updates the message count (for example, **`1 条消息`**).<br>
  左侧边栏 **`历史对话`** 下的 **`新对话 1`** 会自动根据提问内容重命名，并更新消息数量（例如显示 **`1 条消息`**）。

## Add authoritative translations to the opera knowledge base / 向戏曲知识库添加权威译本

### Before you start / 开始之前

- You have opened [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/) in a desktop web browser.<br>
  已在桌面端网页浏览器中打开 [https://yueyuntranslate.ai.studio/](https://yueyuntranslate.ai.studio/)。
- You have one or more Chinese opera lines and their authoritative English translations ready (either as plain text or in an `.xlsx`, `.xls`, or `.csv` spreadsheet).<br>
  已准备好一条或多条中文戏词及其权威英文译文（纯文本形式，或整理好的 `.xlsx`、`.xls`、`.csv` 表格文件）。

### Steps / 操作步骤

1. Click **`视频翻译模式`** in the top header.<br>
   点击顶部导航栏中的 **`视频翻译模式`**。
2. On the **`导入戏曲 / 视频文件`** card, locate **`戏曲知识库：已挂载 1 个文件 · 10 条权威台词`** and click **`管理`** to open **`戏曲与台词知识库管理`**.<br>
   在 **`导入戏曲 / 视频文件`** 卡片上找到 **`戏曲知识库：已挂载 1 个文件 · 10 条权威台词`** 状态栏，点击 **`管理`** 打开 **`戏曲与台词知识库管理`** 窗口。

![Opera Knowledge Base status bar and 管理 button in Video Translation Mode](assets/knowledge-base.png)

3. Add your translation entries using either method:<br>
   使用以下任一方式添加译文词条：
   - **Add a single line / 添加单条词条**: Click **`+ 添加词条`** in the right pane, fill in **`中文原台词`** and **`权威英文翻译`**, and click **`保存词条`**.<br>
     点击右侧面板的 **`+ 添加词条`**，填写 **`中文原台词`** 与 **`权威英文翻译`**，然后点击 **`保存词条`**。
   - **Import a spreadsheet / 批量导入表格**: Click **`上传 Excel 知识库`** in the left pane and select your `.xlsx`, `.xls`, or `.csv` file.<br>
     点击左侧面板的 **`上传 Excel 知识库`**，选择你的 `.xlsx`、`.xls` 或 `.csv` 文件。
4. Enter a Chinese lyric from your added entries into **`实时命中测试沙盒`** (`输入戏词测试，如：天上掉下个林妹妹`) at the bottom-left to test matching, then click **`完成`**.<br>
   在左下角的 **`实时命中测试沙盒`**（`输入戏词测试，如：天上掉下个林妹妹`）中输入你刚添加的中文唱词进行命中测试，确认无误后点击 **`完成`**。

### Check the result / 结果验证

- **`实时命中测试沙盒`** displays your matched authoritative English translation, and the **`戏曲知识库`** status bar in **`视频翻译模式`** updates its total file or entry count.<br>
  **`实时命中测试沙盒`** 会显示匹配到的权威英文译文，同时 **`视频翻译模式`** 中的 **`戏曲知识库`** 状态栏会同步更新已挂载的文件数或词条总数。
