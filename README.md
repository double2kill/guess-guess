# guess-guess

猜词游戏助手。

准备工作：先打开游戏页面 <https://xiaoce.fun/guessword>。

![游戏页面](images/Guess_Word_UI.png)

## 怎么用

1. 把 [`prompts/guess-word-assistant.md`](prompts/guess-word-assistant.md) 丢进任意 AI chat，例如：
   - 国内：[DeepSeek](https://chat.deepseek.com)、[Kimi](https://kimi.com)、[通义千问](https://tongyi.aliyun.com)、[豆包](https://www.doubao.com)、[腾讯元宝](https://yuanbao.tencent.com)
   - 国外：[ChatGPT](https://chatgpt.com)、[Claude](https://claude.ai)、[Gemini](https://gemini.google.com)
2. 打开 <https://xiaoce.fun/guessword>
3. 按 F12（Mac 按 `Cmd + Option + J`），切到「Console」标签
4. 粘贴 AI 给出的脚本，回车运行，等它自动猜完
5. 控制台出现 `COPY_ME` 后，整段复制回这个 chat
6. 之后每轮复制 AI 给的一行 `guessWord([...])`，粘贴到控制台运行，重复第 5 步，直到出现「X是正确的答案！」

## 流程示意

| 步骤 | 截图 |
| --- | --- |
| 复制 AI 给的脚本 | ![复制脚本](images/Chat_Script.png) |
| 回到[游戏页面](https://xiaoce.fun/guessword)，F12 打开控制台，粘贴 AI 给的脚本 | ![F12 粘贴](images/F12_Paste.png) |
| 控制台输出的 `COPY_ME` 结果 | ![COPY_ME](images/Copy_Me.png) |
| 把 `COPY_ME` 结果贴回 chat | ![贴回 chat](images/Chat_With_Copy_Me.png) |
| 第二轮：复制 AI 给的一行 `guessWord([...])` | ![复制第二轮](images/Chat_Script_Round2.png) |
| 第二轮：粘贴到控制台运行，输出新的 `COPY_ME` | ![第二轮粘贴](images/F12_Paste_Round2.png) |
| 重复以上步骤 | - |
| 猜中：`COPY_ME` 结果里出现 100 分，即为答案 | ![猜中](images/Guess_Success.png) |
