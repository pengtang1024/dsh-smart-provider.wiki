# 常见问题

## smart 是省钱脚本吗？

不是。它是通用智能路由，四个目标是省钱 / 高性能 / 高能力 / 复合（智能），由用户自己选。代码默认中立（均衡权重 .25），「省钱优先」是用户自己的 `cost-first` 配置，不是出厂默认。

## 免费路由为什么排在最前？

免费档由 `registry/custom-routes.user.yaml` 的 `tier: free` 自动排首，不需要改代码；遇到 402 / 配额错误会自动回退到付费路由。该链路是用户可选配置。

## 一个账号 402 了，模型就被冻结了吗？

不会。账号池以 `accountId` 为冷却键，只跳过该账号；同模型的其他健康账号继续服务。DSH 每条 provider 路由只绑定一个 key，所以同厂商第二个账号 = 第二条 provider 路由；推荐在 `accounts` 池数组里同时声明两条路由，使账号级冷却生效。

## 已经输出了一部分内容，还会切模型吗？

不会。仅在响应建立前回退；一旦发出任意文本 / 推理 / 工具调用块，响应即提交；`ABORTED` 永不回退。这是为了避免回退你已经看到的 token。

## 成本估算是真实账单吗？

不是。`lib/pricing.json` 是从 Bifrost 只读导出的公开标价，不是账单：未建模订阅与折扣，缺字段按降级表回退；估算是离线标价，未与 provider 真实账单对账。典型 token 配比只影响排序、不影响计费；`historical` 账本反哺不能反推真实单价。

## 为什么某笔记录显示 usage_complete=false？

表示该次没有上报 usage 块，不是「零 token」。正常、出错、中止的流都会尽量保留 usage。

## P1 / P2 默认开启吗？

都默认关闭。账号择优 ranking 需显式启用；两层路由 routing 只有 `ranking.routing.enabled=true` 才激活，未配置时逐字节走 legacy；配置错误只 WARN 并回退，不会崩溃。8 种预设在真实多账号场景下的效果依赖你自己的配置与资源，本项目不承诺具体收益数字。

## 自动测速可用吗？

自动测速属于 future（账本无起止时间）；`speedTier` 需手填。

## 设置页显示的 provider / model 数量是固定的吗？

不是。数量随用户 DSH 实时注册表变化，文档与 Wiki 不写死具体数字。

## 会话日志里为什么找不到 smart/hop-selected 事件？

逐次尝试写成的是可忽略插件记录 `plugin:dsh-smart-provider/hop-selected`，在解压后的会话日志上用 `grep 'hop-selected'` 查找；直接发未知不可忽略事件类型会让会话持久化拒绝恢复日志。

## 贡献与版本怎么约定？

分支模型：`master` 是发布分支、`develop` 是本地集成分支；`feature/*` / `fix/*` 从 develop 开出合回 develop；`release/*` / `hotfix/*` 双向合流（合 master 用 `--no-ff`，回灌 develop 用 fast-forward 保持 divergence 0/0）。提交格式 `type(scope): 中文描述`，精确 `git add <文件>`，禁 `git add .`、禁 force push，push 需用户明确授权。发布 tag 使用 SSH 签名（`gpg.format=ssh`）。版本 2.0.0 的变更见 [变更记录](Changelog)。如果本项目对你有帮助，欢迎给仓库 star。
