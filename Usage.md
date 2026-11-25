# 使用

## 选用 smart/auto

`smart/auto` 是默认模型，已在真实会话中验证选路、回退、成本记录与会话记录。它本身不调用大模型 API：先把外层模型解析为有序跳次（`resolveChain`），再对每跳展开账号池，选取第一个能响应的路由。

回退规则：在响应建立之前，遇到错误会切到下一跳；一旦发出任意文本、推理或工具调用块，响应即提交，不会回退你已经看到的 token；`ABORTED` 永不回退。注册的 smart 路由使用显式零重试策略（`maxRetries: 0`、`retryableCodes:['SERVER']`），避免外层把整条链重放。

## 省钱链路（可选）

免费路由 `x-opencode-free`（`hy4-flash-free`）由 `registry/custom-routes.user.yaml` 的 `tier: free` 自动排在链首；真实账本中该路由每笔 `estimated_cost_usd=0`（已核对 213+ 笔，最近一次全量统计 487 笔 cost=0）；遇到 402 / 配额错误自动回退到付费路由 `opencode-go`。这是用户可选的链路，不是代码默认。

## 逐次尝试的会话记录

每次跳次尝试前，适配器向当前会话追加一条可忽略插件记录：

```
plugin:dsh-smart-provider/hop-selected
{ "event": "smart/hop-selected", "hopIndex": 1, "provider": "opencode-go", "model": "deepseek-v4.1-flash", "accountId": "go-primary", "failureCode": null, "at": "..." }
```

- `accountId` 标识真正服务本次尝试的账号池账号。
- 使用插件记录而非原始 `smart/hop-selected` 事件，是因为 DSH 会话持久化层拒绝恢复含未知**不可忽略**事件类型的日志；插件记录可忽略、fork / 恢复时保留。
- 验证口径：在解压后的会话日志上 `grep 'hop-selected'`；不要期待存在一个名为 `smart/hop-selected` 的顶层事件。

## 成本统计与查询

每个完成的 hop 追加一行到 `~/.dsh/smart-provider/cost.jsonl`，字段包括 `timestamp`、`outer_model`、`actual_provider`、`actual_model`、`input_tokens`、`output_tokens`、`estimated_cost_usd`、`hop_index`、`failure_code`、`account_id`，以及诊断字段 `cache_read_tokens`、`cache_write_tokens`、`usage_complete`、`price_known`、`request_id`、`seq`。`usage_complete=false` 表示没有上报 usage 块，不是「零 token」。写入为非阻塞批量（默认 16 条或 2 秒）`fs.appendFile`，磁盘错误转给 `ctx.logger.warn`，不传播进 LLM 流。

命令行查询：

```bash
node scripts/query-cost.mjs                         # 按实际模型汇总（含花费占比）
node scripts/query-cost.mjs --model kimi-k3         # 单模型美元花费与占比
node scripts/query-cost.mjs --outer auto            # 按外层模型过滤
node scripts/query-cost.mjs --provider opencode-go  # 按 provider 过滤
node scripts/query-cost.mjs --account acctA         # 按账号过滤
node scripts/query-cost.mjs --by-account            # 按 account_id 汇总
node scripts/query-cost.mjs --since 2026-11-23      # 按时间过滤
```

设置页的成本 / 健康 Tab 通过 `@Remote` 服务 `smartProvider.cost()` 读取真实 `cost.jsonl` 的聚合（总花费 / 免费 / 付费 / 失败 / 按 provider 拆分），不是估算占位；页面同时展示来自 pi-ai 的真实 provider / model 与凭据名。

## 模型发现与计价

`SmartAdapter.listModels()` 对外声明 `smart/auto` 以及每条已配置链的 key，让图形界面、ACP 与子代理都能选中它；`imageRequestPricing()` 委托给第一跳真实适配器，避免图片请求被「4 chars/token」兜底启发式错误计价。
