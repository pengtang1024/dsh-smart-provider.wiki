# 安装

## 前提

`dsh-smart-provider` 是 DeepSeek Harness（DSH）的 bundle 插件，不是独立调用大模型 API 的程序：它依赖你已经在 DSH 里配置好的供应商路由（`llm-pi-ai.providers`）。`smart` 路由由插件自己注册，不要手工在 `llm-pi-ai.providers` 里添加 `smart:` 块——两边都做会触发 `DUPLICATE_ADAPTER`。

## 当前状态

插件已安装并启用，已设为默认模型，插件状态 ACTIVE。`smart/auto` 可在真实会话中选用。

## 包结构与安装相关文件

- `package.json` —— bundle 清单（`dsh.bundle.patch`）。
- `cordis.patch.yml` —— 一条 Host 插件行；刻意不写 `smart: provider` 块。
- `index.js` —— 插件入口：`registerAdapter(['smart'], adapter)`，注册 `@Remote` 与只读 host 命令。
- `lib/` —— 适配器、链发现、账号池、评分、路由、成本计量等实现。
- `registry/custom-routes.user.yaml` —— 自建路由唯一人工编辑点。
- `scripts/` —— 成本查询、自定义路由生成与校验脚本。
- `locale/` —— 插件显示元数据（覆盖 zh / en / es / fr / de / ru / pt 共 7 种语言）。
- `docs/DETAIL.md` —— 插件管理器详情页。

## 自建路由（可选）

免费路由 `x-opencode-free`（`hy4-flash-free`）只在 `registry/custom-routes.user.yaml` 声明，通过 `tier: free` 自动排在链首，不需要改代码。改完该文件后运行：

```bash
node scripts/validate-custom-routes.mjs
node scripts/gen-custom-routes.mjs --write
```

`credentialRef` 只放凭据引用名，绝不放明文 key。

## 安装后验证

以下命令在插件包目录执行；`node` 为 v24.21.0，DSH 运行时探针使用 `ELECTRON_RUN_AS_NODE=1 "$DSH_NODE_EXECUTABLE"`。

```bash
# 语法检查（全部 JS/MJS 文件，逐个 node --check）
node --check index.js
node --check schema.js
node --check lib/adapter.js
node --check lib/chains.js
node --check lib/routing.js

# JSON 完整性
node -e 'const p=require("./lib/pricing.json"); if(p._rows!==p.entries.length)throw Error("mismatch")'

# 回归测试（账号池 + ranking + routing）
ELECTRON_RUN_AS_NODE=1 "$DSH_NODE_EXECUTABLE" --test test/account-pool.test.mjs test/ranking.test.mjs
```

构建时已执行上述检查并全部通过（汇总退出码 0），另完成真实 DSH 运行时冒烟：零重试策略、`listModels` 含 `smart/auto`、仅在建立前回退、成本 JSONL 写入、`hop-selected` 插件记录及会话恢复保留。

详见 [配置](Configuration)、[使用](Usage) 与主仓库 README。
