

```markdown
当前“用户在 agent 回答时点击停止输出”，本质上是取消当前 run。实现上分成两条路径：

  - 显式停止：前端点 Stop，调用取消接口
  - 隐式停止：SSE 连接断开，后端按 on_disconnect=cancel 自动取消

  核心代码在：

  - backend/app/gateway/routers/thread_runs.py
  - backend/app/gateway/services.py
  - backend/packages/harness/deerflow/runtime/runs/manager.py
  - backend/packages/harness/deerflow/runtime/runs/worker.py

  1. 前端点 Stop 时，调用的是 run cancel 语义

  当前接口层明确支持取消 run：

  - POST /api/threads/{thread_id}/runs/{run_id}/cancel
  - POST /api/threads/{thread_id}/runs/{run_id}/stream?action=interrupt

  其中后者代码里已经写明了：

  > LangGraph SDK 的 joinStream 和 useStream stop button 都用这个 POST 接口

  见 backend/app/gateway/routers/thread_runs.py:298。

  也就是说，用户点击停止，不是单纯前端“别显示了”，而是会发一个取消当前 run的请求。

  2. RunManager 收到取消请求后做两件事

  取消逻辑在 backend/packages/harness/deerflow/runtime/runs/manager.py:466。

  它会：

  1. 设置 record.abort_event
  2. 调用 record.task.cancel()

  具体就是：

  - record.abort_action = action
  - record.abort_event.set()
  - record.task.cancel()
  - record.status = interrupted

  所以取消不是靠一个布尔标志慢慢等，而是：

  - 一方面发协作式停止信号 abort_event
  - 一方面直接 cancel 后台 asyncio task

  这是“双保险”。

  3. worker 在流式执行中会持续检查 abort_event

  后台真正跑 agent 的地方是 backend/packages/harness/deerflow/runtime/runs/worker.py:125。

  它在迭代 agent.astream(...) 的时候，每拿到一个 chunk 都会先检查：

  if record.abort_event.is_set():
      logger.info("Run %s abort requested — stopping", run_id)
      break

  见 backend/packages/harness/deerflow/runtime/runs/worker.py:313 和 backend/packages/harness/deerflow/runtime/runs/
  worker.py:327。

  这表示：

  - 如果取消发生在 chunk 边界之间，worker 会在下一个流事件到达时停下
  - 如果 task.cancel() 先打断了协程，会走 CancelledError 分支

  4. 如果 asyncio task 被直接 cancel，会走 CancelledError 收尾

  run_agent() 明确捕获了 asyncio.CancelledError，见 backend/packages/harness/deerflow/runtime/runs/worker.py:366。

  默认 action=interrupt 时：

  - 状态设为 interrupted
  - 保留当前 checkpoint

  如果 action=rollback 时：

  - 会尝试把线程恢复到 run 开始前的 checkpoint

  所以“停止输出”不仅是 UI 停止，也会决定这次运行最终状态如何落盘。

  5. 为什么用户点停止后，流会自然结束

  因为 worker 不管是：

  - 正常跑完
  - 发现 abort_event
  - 收到 CancelledError
  - 还是抛异常

  最终都会进入 finally，然后结束该 run 的流桥接生命周期。SSE 消费侧订阅的是 StreamBridge，一旦 run 结束，前端就会收到流
  结束信号，不再继续显示新内容。

  这就是为什么 Stop 按钮后，前端不是“硬断文本渲染”，而是服务端 run 真正进入终止流程。

  6. 还有一条自动停止路径：SSE 断连

  如果用户不是点按钮，而是：

  - 关闭页面
  - 浏览器断网
  - 代理层断开连接

  那 sse_consumer() 会在服务端检测到 request.is_disconnected()，见 backend/app/gateway/services.py:392。

  然后在 finally 里，如果该 run 的 on_disconnect == cancel，就会自动调用：

  - await run_mgr.cancel(record.run_id)

  见 backend/app/gateway/services.py:416。

  当前线程运行接口默认就是：

  - on_disconnect: "cancel"

  见 backend/app/gateway/routers/thread_runs.py:52。

  所以默认行为是：

  - 前端流断了
  - 后端自动取消这次 run
  - 不会让后台继续白跑

  7. 整个 Stop 的完整链路

  可以概括成这条时序：

  用户点击 Stop
    ↓
  前端 / SDK 调用 runs cancel / cancel-then-stream 接口
    ↓
  RunManager.cancel(run_id)
    ↓
  设置 abort_event
    ↓
  取消后台 asyncio task
    ↓
  worker 在 astream 循环中检测到取消，或直接收到 CancelledError
    ↓
  将 run 标记为 interrupted（或 rollback）
    ↓
  发布流结束
    ↓
  SSE 结束，前端停止接收增量输出

  8. 一个重要细节

  当前“停止输出”停掉的是整个 run，不是只停“文本流显示”。

  也就是说，Stop 不是纯前端行为，而是服务端真实中断这次 agent 执行。

  所以它会影响：

  - run 状态
  - checkpoint 是否保留
  - token 统计是否落盘
  - thread 最终状态是否为 interrupted

  9. interrupt 和 rollback 的区别

  这也是当前实现里很重要的一点：

  - interrupt
    停止执行，但保留当前进度/checkpoint

  - rollback
    停止执行，并回滚到这次 run 开始前的 checkpoint

  普通“停止回答”通常更接近 interrupt。
```

