# Haoyuan Sun · Shy

中国科学院大学（UCAS）人工智能方向研究生，研究计算病理。参与 AI Agent 框架、记忆检索与计算机视觉项目的开源开发。

[sunhaoyuan25@mails.ucas.ac.cn](mailto:sunhaoyuan25@mails.ucas.ac.cn)

## 开源贡献

**[Microsoft Agent Framework](https://github.com/microsoft/agent-framework)** <sub>☆ 143</sub>

改进了 Python SDK 的异步响应流、向量检索和记忆存储，也修复了 Azure 内容过滤异常的处理问题。

<details>
<summary>查看 6 个已合并的 PR</summary>

- [#8331](https://github.com/microsoft/agent-framework/pull/8331) · 让响应流正确等待作为数据源的异步任务。
- [#8393](https://github.com/microsoft/agent-framework/pull/8393) · 识别 Azure 的内容过滤错误码，让应用能捕获对应异常。
- [#8535](https://github.com/microsoft/agent-framework/pull/8535) · 按条件删除向量记录时保留 MongoDB 主键的原始类型。
- [#8629](https://github.com/microsoft/agent-framework/pull/8629) · 向 Redis 写入记忆向量时使用与索引一致的数据类型。
- [#8630](https://github.com/microsoft/agent-framework/pull/8630) · 修复内存文件存储列出 Unicode 路径时截断文件名的问题。
- [#8637](https://github.com/microsoft/agent-framework/pull/8637) · 在汉明距离检索中保留大整数精度，避免将不同向量误判为匹配。

</details>

**[OpenAI Agents SDK](https://github.com/openai/openai-agents-python)** <sub>☆ 31.0k</sub>

改进了 SQLite 会话的用量记录，让数据库读取不再阻塞事件循环，并确保并发操作时用量归入正确的对话轮次。<br>
已合并 [#4981](https://github.com/openai/openai-agents-python/pull/4981)

**[AgentScope](https://github.com/agentscope-ai/agentscope)** <sub>☆ 37.1k</sub>

在记忆检索中对文件去重，避免同一文件占满检索名额。为 Qdrant 检索增加了按浮点型元数据过滤的支持。<br>
已合并 [#2776](https://github.com/agentscope-ai/agentscope/pull/2776) · [#2783](https://github.com/agentscope-ai/agentscope/pull/2783)

**[Hindsight](https://github.com/hindsightai/hindsight)** <sub>☆ 64.7k</sub>

修复了不同中文标题生成相同文档 ID 的问题，避免导入新文档时覆盖已有记忆。<br>
已合并 [#4330](https://github.com/hindsightai/hindsight/pull/4330)

**[Orca](https://github.com/stablyai/orca)** <sub>☆ 154.3k</sub>

改进了 Hermes 插件的远程重装流程，避免覆盖用户在安装期间修改的配置。<br>
已合并 [#20631](https://github.com/stablyai/orca/pull/20631)

**[Kornia](https://github.com/kornia/kornia)** <sub>☆ 12.5k</sub>

修复了半精度图像转为 HSV 时黑色像素产生 NaN 的问题，让饱和度和反向传播梯度保持有限。<br>
已合并 [#4561](https://github.com/kornia/kornia/pull/4561)

<sub>☆ 为上游仓库 Star 数，更新于 2026-12-04。</sub>

## 贡献记录

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shy7777/Shy7777/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Shy7777/Shy7777/output/github-snake.svg">
  <img alt="由 Shy7777 的 GitHub 贡献图生成的贪吃蛇动画" src="https://raw.githubusercontent.com/Shy7777/Shy7777/output/github-snake.svg" width="100%">
</picture>
