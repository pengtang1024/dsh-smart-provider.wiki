# 配置

## 总览

插件配置里的 `chains`、`accounts`、`ranking`、`ranking.routing` 都是 volatile 配置：设置页改完即时生效，无需重启。内置默认链刻意为空（`DEFAULT_CHAINS={auto:[]}`）；未配置 `chains` 时由 `discoverAutoChain()` 从实时注册表按 provider / model 名排序生成中立 `auto` 链，不内置任何具体用户的模型。老配置（`chains` / `accounts` / `custom-routes.user.yaml`）原样保留、不覆盖。

## 链（chains）

`resolveChain(outerModel, chains)` 产出有序的 `{provider, model}` 跳次。示例：

```json
{
  "chains": {
    "auto": [{ "provider": "opencode-go", "model": "deepseek-v4.1-flash" }]
  }
}
```

## 账号池（accounts）

模型与账号是两个正交维度。DSH / pi-ai 每条 provider 路由只绑定一个 key，因此同一厂商第二个账号 = 第二条 provider 路由（例如 `opencode-go-alt`）。账号池记录 `model -> account[]`：

```json
{
  "chains": {
    "auto": [{ "provider": "opencode-go", "model": "deepseek-v4.1-flash" }]
  },
  "accounts": [
    { "id": "go-primary", "provider": "opencode-go", "credentialRef": "OPENCODE_GO_API_KEY", "models": ["deepseek-v4.1-flash", "glm-5.3-flash"] },
    { "id": "go-alt", "provider": "opencode-go-alt", "credentialRef": "OPENCODE_GO_KEY_B", "models": ["deepseek-v4.1-flash"] }
  ]
}
```

- `id`：稳定账号标识，是冷却键，也是跳次记录与成本行里的 `accountId`。
- `provider`：已存在的 DSH 路由名（一条路由 = 一个 key）。
- `credentialRef`：仅用于文档与脱敏展示；真实 key 始终留在 DSH 凭据中，绝不写入此配置。
- `models`：该账号可服务的模型 id 列表。

选择逻辑：优先本跳路由上的健康账号，再按最少使用排序；转向下一个模型前会尝试该模型的每一个健康账号。冷却以 `accountId` 为键，账号 A 的 402 只跳过 A，同模型的账号 B、C 仍可选。显式账号会替换同一路由上的隐式跳次账号，`normalizeAccounts()` 会丢弃格式错误条目（缺 id / provider / models、id 重复），而不是让请求失败。未配置 `accounts` 时为隐式模式（id 为 `hop:<provider>/<model>`），行为与旧版逐字节一致。

## 账号择优 ranking（P1，默认关闭）

`ranking.js` 提供成本 / 速度 / 等级 / 负载四因子评分，默认关闭；关闭或 `strategy:'legacy'` 时排序保持旧行为（路线优先 + 最少使用）。预设：`legacy` / `balanced`（中立 .25）/ `cost-first` / `speed-first` / `tier-first` / `custom`。权重可自定义并在保存时归一化到和 = 1；典型 token 配比仅影响排序、不影响计费；`historical` 账本反哺用最近 N 条真实成本记录校正配比，但不能反推真实单价。字段清单见 `lib/ranking.js` 的 `RANKING_CONFIG_SCHEMA`。

## 两层智能路由 routing（P2，默认关闭）

routing 配置嵌在 `ranking` 对象下（`schema.js` 中 `routing` 字段为 volatile，配置页可改、无需重启）。只有 `ranking.routing.enabled=true` 才激活；未配置、`null` 或 `enabled !== true` 时该代码路径完全不运行、逐字节等于现状。

```json
{
  "ranking": {
    "enabled": false,
    "strategy": "balanced",
    "routing": {
      "enabled": true,
      "strategy": "balanced",
      "tierPolicy": "auto",
      "weights": { "cost": 0.25, "speed": 0.25, "tier": 0.25, "load": 0.25 },
      "positionOverrides": { "vendor/model": ["reasoning", "longctx"] },
      "tierLimit": 2,
      "longContextTokens": 200000,
      "dynamicAuto": []
    }
  }
}
```

- `strategy`：8 种预设 `balanced` / `cost-first` / `speed-first` / `reasoning-first` / `longctx-first` / `vision-first` / `legacy` / `custom`；`balanced` 是中立默认，省钱（`cost-first`）是显式选择。
- `tierPolicy`：层一强制层，`auto` 不强制；`reasoning-first` / `longctx-first` / `vision-first` 会强制优先选对应位置。
- `weights`：层二账号评分权重，自定义时归一化；routing 启用时会覆盖 ranking 的权重。
- `positionOverrides`：手动指定某模型的位置标签（键用 `provider/model` 或 `model`）。
- `tierLimit`：最多选几个候选层，默认 2。
- `longContextTokens`：长上下文判定阈值，默认 200000；tokens 按 chars/4 估算，仅用于选路、不用于计费。
- `dynamicAuto`：动态 auto 链；只在用户没有配置该 outer model 与 `*` 时生效，显式配置始终优先（向后兼容）。

位置标签由 `derivePosition()` 从模型 catalog 自动推导：`reasoning === true` → `reasoning`；`contextWindow >= 200000` → `longctx`；`input` 含 `image` → `vision`；`tool !== false` → `tool`（聊天模型默认具备）；所有模型都带 `general`。手填 `tags` 经白名单过滤后与 `general` 合并，来源标记 `auto` / `user` / `mixed`。配置错误只会 WARN 并回退 legacy，不会崩溃。

## 重要禁令

切勿在 `llm-pi-ai.providers` 里添加 `smart:` 块：`smart` 路由由 `registerAdapter` 注册，两边都做会触发 `DUPLICATE_ADAPTER`。自建路由只在 `registry/custom-routes.user.yaml` 声明，`credentialRef` 绝不写明文 key。
