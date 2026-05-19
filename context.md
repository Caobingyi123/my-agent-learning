# Hello-Agents 学习上下文

## 当前状态

- 仓库位置：`/Users/cby/Documents/agent/hello-agents`
- 仓库来源：`https://github.com/datawhalechina/hello-agents.git`
- 当前学习目标：先跟着教程打基础，读章节、跑小 demo、理解 Agent 核心概念；暂时不急着做大项目。
- 后续方向：等基础章节和 demo 练熟之后，再和 Codex 一起魔改 demo，或做一个自己的 Agent 项目。

## 仓库目录理解

- `README.md`：项目总介绍、章节导航和学习建议。
- `docs/`：主教材，按章节组织，是当前学习主线。
- `code/`：每章配套 demo 代码，用来边读边练。
- `my-demos/`：自己手写的学习代码和练习 demo，会跟随本仓库提交到远程。
- `Extra-Chapter/`：补充专题，例如环境配置、上下文工程补充、Agent Skills、WebAgent 等。
- `Co-creation-projects/`：社区共创毕业项目案例，后期做项目时再重点参考。
- `.env`：本地 API Key 配置文件，放在仓库根目录但被 `.gitignore` 忽略，不能提交到远程。

## 推荐学习节奏

当前采用轻量节奏：

1. 先读 `docs/chapter1/第一章 初识智能体.md`。
2. 跑或阅读 `code/chapter1/FirstAgentTest.py`，理解最小 Agent demo。
3. 每学完一小节，用自己的话总结 3 件事：
   - 这个概念是什么？
   - 它解决什么问题？
   - demo 里哪里体现了它？
4. 暂时不做复杂项目、不搭大型框架、不追求一次性学完。

## 当前学习进度

- 已完成：克隆仓库到本地。
- 已完成：粗略浏览项目目录和 README。
- 已确认：先学习基础，不先做完整 Code Assistant 项目。
- 已完成：把外层手写 demo 移入 `my-demos/num4/1.py`。
- 已完成：把外层 `.env` 移入仓库根目录，并确认会被 Git 忽略。
- 下一步：从第一章开始，理解 Agent 的定义、组成、运行循环，并阅读/运行第一个 demo。

## 关键问题与答案

### Q1. `docs/` 和 `code/` 分别是什么？

答案：`docs/` 是教材正文，负责解释概念和思路；`code/` 是配套 demo，负责把章节里的概念跑起来。学习时应该先读一小段，再看对应代码。

---

### Q2. Agent 和普通 Workflow 有什么区别？

答案：Workflow 更像固定流程，步骤通常由人提前写死；Agent 更强调让模型根据目标和环境反馈自主决定下一步，比如先思考、再选工具、观察结果、继续行动。

---

### Q3. 一个最小 Agent 通常由哪些部分组成？

答案：通常至少包括目标或用户任务、LLM 思考模块、工具集合、行动解析与执行逻辑、观察结果记录、停止条件。第一章 demo 里的 `Thought -> Action -> Observation -> Finish` 就是在展示这个循环。

## 我多次问到的问题

暂无。等学习过程中某个知识点被反复问到，再按“问题：...？/答案：...”格式补充。
