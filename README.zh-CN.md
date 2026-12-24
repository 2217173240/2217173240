[EN](./README.md)  ·  **简体中文**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/dark.svg">
  <img width="100%" src="./assets/light.svg" alt="xy3240 — Agent systems and evaluation">
</picture>

嗨，我是 **xy3240** 👋

每次编程智能体说「测试全过了」，我都想多问一句：「你跑的是哪几个？」

我最近在琢磨，智能体是怎么从一大堆代码里找到该看的那几行的，换个任务后还记得什么，以及怎么判断它到底有没有把 bug 修好。

## 最近在做什么

**[CSE v2](https://github.com/2217173240/Coding-Agent-prompt-best-practice)** · 我给编程智能体写了一套重构流程。动手前，先看看谁在依赖这段代码，记下改完以后哪些行为得保持原样。改完了，拿着这份清单一项项验。

**[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)** · 我参与维护 WebGL2 运行时和桌面应用。有一次我发现，桌宠只是想在屏幕上待着，怎么还得把整个编辑器都加载进来？

后来我把编辑器改成按需加载，桌宠启动时需要的 JavaScript 从 1,608 kB 降到了 904 kB，[未压缩体积少了 **43.8%**](https://github.com/Misakago/langcore-live2d-studio/pull/497)。[看看我还改了什么 ↗](https://github.com/Misakago/langcore-live2d-studio/pulls?q=is%3Apr+is%3Amerged+author%3A2217173240)

## 顺手做的小东西

- [微信文章转换工具](https://github.com/2217173240/wechat-article-scraping-skill)，能把公众号文章转成 Markdown、纯文本或 JSON。一个 TypeScript 文件，零依赖。
- [NSO Duo](https://github.com/2217173240/nso-duo-live2d)，让两个角色形态可以互相切换。一个 111 层，一个 103 层。变个身，用上了 214 层。

---

入选 OpenAI 的 [Codex for Open Source](https://openai.com/form/codex-for-oss/) 计划。
