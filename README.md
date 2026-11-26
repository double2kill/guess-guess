# guess-guess

猜词游戏助手。

准备工作：先打开游戏页面 <https://xiaoce.fun/guessword>。

## 怎么用

1. 把 [`prompts/guess-word-assistant.md`](prompts/guess-word-assistant.md) 丢进 AI chat
2. 按 AI 指示操作

## 常见问题

### AI 大致会让我做什么？

1. 第一次回复：给出 8 个词和一段较长的脚本。在游戏页控制台粘贴运行，脚本会自动依次猜完这 8 个词。
2. 控制台打印出以 `COPY_ME` 开头的结果，整段复制回 chat。
3. AI 根据结果回复：几个新词和一行 `guessWord([...])`。把这一行粘贴到控制台运行。
4. 重复第 2、3 步，直到页面出现「X是正确的答案！」，AI 会确认答案并停止。

### 怎么打开控制台？

在游戏页面上打开控制台（推荐 Chrome 或 Edge）：

- **Windows**：按 `F12`，或按 `Ctrl + Shift + J`，切到「Console」标签。
- **Mac**：按 `Cmd + Option + J`，切到「Console」标签。
- **Safari**：先在「设置 → 高级」勾选「在菜单栏中显示"开发"菜单」，再按 `Cmd + Option + C`。

粘贴代码后按回车运行。如果提示不允许粘贴，在控制台输入 `allow pasting` 并回车，再粘贴一次。
