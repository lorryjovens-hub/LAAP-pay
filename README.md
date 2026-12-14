# LAAP-pay — Agent Economy & Payment Infrastructure

> LAAP 生态的支付、账本、交易与开发者结算基础设施。规划基线：2026-12-14。

## 1. Mission
LAAP-pay 为 LAAPer、应用、游戏、创作者和服务提供安全、可审计、可对账的交易能力，支持人类用户付款、Agent 代用户发起受限交易、应用内购、订阅、数字商品和开发者收益结算。目标是建立 Agent-to-Agent（A2A）商业协作的支付基础设施，而不是让 Agent 获得不受约束的资金自主权。

## 2. Responsibilities
- Payment orchestration：支付渠道适配、支付方式选择、路由、幂等、超时和状态查询。
- Wallet & authorization：用户钱包视图、支付工具授权、预算、限额、商户白名单和撤销。
- Order service：报价、订单、订单状态机、支付意图、取消和过期。
- Ledger：不可变复式账本、资金状态、手续费、退款、冲正和对账。
- Developer settlement：应用/游戏创作者收入分成、结算周期、提现申请、税务/合规所需记录。
- A2A commerce：Agent 商品发现、报价、采购请求、服务交付确认和争议处理。
- Risk & compliance：欺诈检测、异常行为、制裁/合规筛查接口、审计和风控策略。
- Sandbox：支付模拟器、渠道契约测试、Webhook 回放和故障注入。

## 3. Hard boundaries
LAAP-pay 不负责 Agent 认知规划，不持有 LAAPer 的私人记忆，不决定用户目标，不代替 LAAP Official 的统一身份，不将支付授权解释为一般工具授权。Official 提供账户/开发者主体，LAAP Protocol 提供身份、授权与 CSF 契约，Mobile/Design/Game 提供商品和订单入口，LAAP-pay 是交易账本与支付结果的权威来源。

## 4. Transaction lifecycle
Discover → Quote → User/Policy Authorization → Create Order → Payment Intent → Channel Execution → Webhook Verification → Capture/Confirm → Ledger Posting → Merchant Settlement → Reconciliation. 状态必须单向、可审计；Webhook 需签名验证、幂等键、重放保护和死信处理。支付结果不可仅凭前端回调确认。

## 5. Agent spending controls
- 默认 Agent 只能读取报价和创建待确认支付意图，不可直接扣款。
- 用户可设单笔/日/月预算、商户范围、品类限制、时间窗口和总额上限。
- 低风险自动支付仅能在用户明确授权的限额策略内执行，并可随时撤销。
- 超预算、陌生商户、订阅续费、跨境支付、提现和高风险交易需再次确认。
- 每笔交易绑定 owner、agent、merchant、order、amount、currency、purpose、expiry、policy version 和 consent evidence。
- 资金转移、提现和退款操作使用强认证与分权审批。

## 6. Security & correctness
不在客户端保存渠道私钥；渠道密钥通过秘密管理服务注入。账本采用不可变双分录，禁止直接改写已入账记录；错误通过冲正/退款事件处理。金额使用整数最小货币单位和明确币种，不用浮点数。所有 API 使用幂等键和并发控制。Webhook 必须验签、校验时间窗口并持久化原始事件摘要。定期执行账实对账、渠道余额对账和异常告警。

## 7. Roadmap
P0 先完成支付领域模型、资金流图、威胁模型、监管/渠道可行性与数据分类；P1 建立模拟渠道、订单状态机和不可变账本；P2 接入首个真实支付渠道和 Webhook 对账；P3 加入钱包授权、预算策略、退款和开发者分账；P4 支持 A2A 商业协议、跨境渠道和多币种结算。

## 8. Acceptance metrics
授权误用率、重复扣款率、账本差错率、Webhook 处理延迟、对账差异、退款成功率、结算准时率、欺诈损失、争议处理时长和可审计覆盖率。所有渠道能力按真实资质、合同和沙箱/生产证据分级。

## 9. Legal and launch gate
支付业务需依据运营地区、支付渠道合同、牌照要求、消费者保护、隐私和税务义务进行专业合规审查。不得将接入微信/支付宝等渠道的技术计划等同于已获准开展相关金融业务。未经渠道授权和安全评估不得处理真实资金。

## 10. Non-goals
不发行未经审查的储值/稳定币，不自行托管用户资金，不绕过支付渠道风控，不把链上转账或 Agent 签名视为法定支付授权，不允许 Agent 自主扩大预算。


## Detailed architecture
- [LAAP-pay architecture and responsibility plan](docs/LAAP_PAY_ARCHITECTURE.md)
