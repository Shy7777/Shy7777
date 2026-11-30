# Haoyuan Sun · Shy

中国科学院大学（UCAS）人工智能方向研究生，研究计算病理中的细胞核分割与基因表达预测。我的开源贡献主要集中在 AI Agent 框架的异步执行、会话存储和记忆检索。

[sunhaoyuan25@mails.ucas.ac.cn](mailto:sunhaoyuan25@mails.ucas.ac.cn)

## 开源贡献

### Microsoft Agent Framework

我为 [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview) 的 Python SDK 提交了多项修复。例如，当调用者用 `asyncio.create_task()` 提前启动响应流时，`ResponseStream` 现在会先等待任务就绪，再读取流内容。[#8331 合并提交](https://github.com/Shy7777/agent-framework/commit/b0bfd61c138377e08cc89970ace89f972d62f771)

<details>
<summary>查看 6 项已合并的修复</summary>

| PR | 修复内容 |
| --- | --- |
| [#8331](https://github.com/Shy7777/agent-framework/commit/b0bfd61c138377e08cc89970ace89f972d62f771) | 让 `ResponseStream` 正确等待作为流来源的 `Task` 和 `Future`。 |
| [#8393](https://github.com/Shy7777/agent-framework/commit/c356df98a6c167e75c50c4653e83ecbffa2a9822) | 识别 Azure 的 `ContentFiltered` 错误码，让应用能捕获对应的内容过滤异常。 |
| [#8535](https://github.com/Shy7777/agent-framework/commit/823e021736c92a9cc1997191053107d61a0dc861) | 按条件删除向量记录时保留主键类型，修复 MongoDB 的 `ObjectId` 被转成字符串后删除失败的问题。 |
| [#8629](https://github.com/Shy7777/agent-framework/commit/334bc3176c61fdee0da4d82c5b8a33f736955d0a) | 向 Redis 写入记忆向量时使用索引配置的数据类型，避免写入格式与查询格式不一致。 |
| [#8630](https://github.com/Shy7777/agent-framework/commit/bd379d174bf2dc3bdd4be1fea3a0679c522078fd) | 修复内存文件存储列举 Unicode 路径时截掉文件名首字符的问题。 |
| [#8637](https://github.com/Shy7777/agent-framework/commit/c760fc69e7d7069ce4b0ef6966de08ed46f27c36) | 保留汉明距离检索中的 64 位整数精度，避免将只差 1 的大整数误判为完全匹配。 |

链接指向我的公开 fork 中保存的上游合并提交。

</details>

### 其他已合并的贡献

| 项目 | 上游 Stars¹ | 我的改动 |
| --- | ---: | --- |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 30.9k | 将会话用量记录所需的 SQLite 读取移出事件循环，并确保并发操作时用量归入正确的对话轮次。[#4981](https://github.com/openai/openai-agents-python/pull/4981) |
| [AgentScope](https://github.com/agentscope-ai/agentscope) | 36.9k | 对检索出的记忆文件先去重，避免同一文件占满检索名额。[#2776](https://github.com/agentscope-ai/agentscope/pull/2776) 另为 Qdrant 检索补上浮点元数据过滤。[#2783](https://github.com/agentscope-ai/agentscope/pull/2783) |
| [Orca](https://github.com/stablyai/orca) | 145.3k | 通过 SSH 重装 Hermes 插件时跳过多余的配置写入，避免覆盖用户在安装期间所做的修改。[#20631](https://github.com/stablyai/orca/pull/20631) |
| [Hindsight](https://github.com/vectorize-io/hindsight) | 64.2k | 修复不同中文标题生成相同文档 ID 的问题，避免导入第二份文档时覆盖第一份。[#4330](https://github.com/vectorize-io/hindsight/pull/4330) |
| [Kornia](https://github.com/kornia/kornia) | 12.5k | 修复半精度图像转换到 HSV 时黑色像素产生 NaN 的问题，使饱和度和反向传播梯度都保持有限。[#4561](https://github.com/kornia/kornia/pull/4561) |

¹ GitHub 仓库 Star 数，2026 年 11 月取近似值。

## 贡献记录

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shy7777/Shy7777/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Shy7777/Shy7777/output/github-snake.svg">
  <img alt="由 Shy7777 的 GitHub 贡献图生成的贪吃蛇动画" src="https://raw.githubusercontent.com/Shy7777/Shy7777/output/github-snake.svg" width="100%">
</picture>
