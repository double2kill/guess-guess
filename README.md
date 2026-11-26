# guess-guess

猜词游戏助手。

准备工作：先打开游戏页面 <https://xiaoce.fun/guessword>。

## 怎么用

1. 把 [`prompts/guess-word-assistant.md`](prompts/guess-word-assistant.md) 丢进 AI chat
2. 打开 <https://xiaoce.fun/guessword>
3. 按 F12（Mac 按 `Cmd + Option + J`），切到「Console」标签
4. 粘贴 AI 给出的脚本，回车运行，等它自动猜完
5. 控制台出现 `COPY_ME` 后，整段复制回这个 chat
6. 之后每轮把 AI 给的一行 `guessWord([...])` 粘贴到控制台运行，重复第 5 步，直到出现「X是正确的答案！」
