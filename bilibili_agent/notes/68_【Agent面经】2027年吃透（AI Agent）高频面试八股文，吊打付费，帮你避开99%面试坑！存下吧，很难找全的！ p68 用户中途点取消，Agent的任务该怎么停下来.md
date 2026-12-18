## 68. 用户中途点击取消，Agent 的任务该如何优雅地停下来？

- **考察意图**：考察候选人对异步 Agent 控制流、信号级联取消、OS 进程组清理、LLM API 上下文完整性约束（`tool_use` / `tool_result` 配对）以及执行中插话队列的真实底层工程实现能力。
- **核心结论（30 秒版）**：仅仅断开前端 HTTP/SSE 流远远不够——后台已拉起的 Shell/工具仍在运行、API 费用照收，且下一轮请求会因缺少 `tool_result` 直接报错。完整方案必须做到四件事：**① 通过 `AbortController` / `CancellationToken` 层层派生传递取消信号并在主循环/调用前主动检查；② 终止外部命令时杀掉整个进程组（PGID）；③ 清理半截回答并给无结果的工具调用补齐 `tool_result`；④ 若非取消而是中途补要求，则用 `steer`/`follow-up` 队列排队注入。**
- **详细回答框架**：
  1. **为什么不能只断开前端请求？**
     - 断开的只是前端可见输出流：后台启动的 `bash` 进程仍在跑、写到一半的文件可能已改坏代码、Anthropic 等计费按服务端已算 Token 照收，且下轮发请求必因缺失 `tool_result` 报错。
  2. **第一关：取消信号如何往下传？（层层派生 + 主动检查）**
     - *错误方案*：全局变量 `is_canceled`（无法打断阻塞网络 IO，且多子 Agent 并行分不清停谁）；直接强杀主 Agent 进程（整个会话和上下文全丢）。
     - *正确方案*：使用 JS `AbortController` 或 Rust `CancellationToken` 层层派生**子信号**（父信号取消则子信号同步取消，子信号取消不反向影响父信号）。
     - *主动检查点*：类似 Java `Future.cancel(true)` 只打中断标记，Agent 主循环、每次调 LLM 前、每个工具启动前都必须主动检查取消状态，已取消则绝不发起新步骤（如 Claude Code 机制）。
  3. **第二关：正在运行的外部命令（如 Shell）怎么停？（杀整个进程组）**
     - 执行 `npm run dev` 会派生子进程（如 Node），只杀 Shell 父进程会导致子进程残留、端口持续占用。必须**终止整个进程组**（父进程及全部派生子进程）。
     - *信号选择*：`SIGTERM`（温和请求退出，允许先清理后退）vs `SIGKILL`（无法拦截，强制强杀）。Codex 对一次性命令偏温和，先发 `SIGTERM` 等 **50ms** 未退再发 `SIGKILL`；Claude Code 更直接，直接发 `SIGKILL` 整组强杀。
     - *前后台子 Agent 区分*：前台子 Agent 共用主取消信号，按 ESC 同步停；后台子 Agent 持有独立信号，按 ESC 不停需单独结束。
  4. **第三关：中断后如何修复会话历史？（踩坑重灾区）**
     - **API 硬规则**：每个 `tool_use` 后面必须且只能紧跟一个 `tool_result`，中间不能插入任何其他内容；如果什么都不做，下一轮请求必报错。
     - **行业通用修复**：删除被打断的半轮回答并/或给所有无结果的工具调用统一补齐 `tool_result`（告知“用户主动取消了操作，修改类操作未写入新内容，等待新指令”；部分实现直接补 `"No result provided"` 删掉半截回答从最后完整状态重启；Codex 还会额外提示模型后台进程可能仍在跑、被打断命令可能已执行一半，让模型先检查状态）。
  5. **延伸追问：用户不是取消，而是执行中插话补充要求怎么办？（Steering 机制）**
     - 同样受限于 `tool_use` 与 `tool_result` 间不能硬插消息的规则，必须将新输入放入排队队列，等当前批次工具全执行完、下一次调模型前再注入。
     - 成熟 Agent 常维护两条队列：**`steer` 队列**（当前轮工具执行完即注入，适合中途改方向）和 **`follow-up` 队列**（等 Agent 完全停下再顺序执行）。例如 Claude Code 默认排队提交，按 `Ctrl+Enter` 则将当前 Shell 转后台运行并立即发送新输入。
- **高频追问 / 延伸点**：
  - **追问 1**：在跨多语言或分布式部署（比如主 Agent 是 Python FastAPI，工具跑在独立远程容器/MCP Server）下，本地内存里的 `AbortController` / `CancellationToken` 跨不过网络进程边界怎么办？
    - *参考方向*：在网关与任务发起时绑定全局唯一的 `task_id` / `request_id`，配合 Redis Pub/Sub 广播或轻量控制面 `cancel` RPC 接口；远程 MCP Server 或沙箱控制器订阅取消事件并向自身托管的进程组发 `SIGTERM`/`SIGKILL`；同时客户端断开 SSE 时触发 FastAPI `request.is_disconnected()` 回调去联动发布取消信号（注意需区分“用户真点取消”和“网络瞬断重连”——应由前端显式发 `/cancel` 接口触发而非一断流就误杀后台长任务）。
  - **追问 2**：补齐虚假的 `tool_result`（例如 `"User cancelled"`）写进历史后，模型下一轮会不会因为看到报错样式的 `tool_result` 而产生错觉，以为工具出了 Bug 自动去重试刚才被用户取消的操作？
    - *参考方向*：会在提示文案里明确语义边界！补齐的 `tool_result` 内容不能只写 `"Error: failed"`，而必须写明指令级说明（如 `"[CANCELLED_BY_USER] The user explicitly aborted this action. Do NOT retry automatically unless the user asks."`），引导模型停下来核对现场状态并等待用户新指示。
- **常见踩坑 / 误区**：
  - 只关掉前端流式 UI 展示而不向后端和工具层传取消信号，白烧钱且后台改坏文件。
  - `kill(pid)` 只杀 Shell 主进程而不用 `killpg(-pgid)` 杀进程组，留下一堆僵尸/孤儿进程占死端口。
  - 强行截断消息后直接把残缺的 `tool_use` 留在历史里（或把插话直接塞在 `tool_use` 与 `tool_result` 中间），导致下轮调 LLM 接口全线 400 报错。
- **原稿疑似口误/术语校正**：
  - 「to result / to use」→「`tool_result` / `tool_use`」；「aboard control」→「`AbortController`」；「流失请求」→「流式请求」；「复兴号」→「父信号」；「cancellation token」→「`CancellationToken`」；「cloud code」→「Claude Code」；「紫禁城」→「子进程」；「system / sc term」→「`SIGTERM`」；「CQ / c q」→「`SIGKILL`」；「后台自agent」→「后台子 Agent」；「绘画历史」→「会话历史」；「派的做法」→ 疑指特定 Agent 框架「Pi 的做法」或「另外的做法」；「control加enter」→「`Ctrl+Enter`」。
