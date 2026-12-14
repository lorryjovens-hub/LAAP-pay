# LAAP-pay：支付与 Agent 经济系统详细职责规划

版本：0.1 · 2026-12-14 · Draft

## 1. 产品定位
LAAP-pay 是 LAAP 生态的交易基础设施，为应用、游戏、创作者、服务提供者和 Agent 提供安全、可审计、可对账的支付与结算能力。它支持用户付款、Agent 在受限授权下代办交易、应用内购、订阅、数字商品、服务采购和开发者收益分配。Agent 的“自主性”不能转化为不受约束的资金支配权。

## 2. 领域边界
LAAP-pay 是订单、支付状态、账本、退款和结算事实的权威系统。LAAP Official 是账号/组织/目录主源；LAAPer 是用户侧代理；LAAP Protocol 提供身份、授权和 CSF 契约；Mobile/Design/Game 提供商品和订单入口。Pay 不负责认知规划，不持有私人记忆，不负责用户登录，不代替商户或支付机构的法定职责。

## 3. 服务分层
- Payment API：创建支付意图、查询状态、取消、退款和渠道回调。
- Order Service：报价、订单状态机、商品快照、价格/税费/币种、过期与取消。
- Wallet Authorization：授权凭证、预算、限额、商户/品类白名单、设备确认和撤销。
- Channel Adapter：支付渠道适配器、路由、签名/验签、超时、重试和渠道状态映射。
- Ledger：不可变复式账本、账户科目、入账、冲正、退款和手续费。
- Settlement：开发者/商户分账、结算批次、提现申请、对账和异常处理。
- Risk Engine：交易风险、频率限制、异常设备/商户、欺诈信号和人工复核。
- Webhook/Event Delivery：签名事件、幂等消费、重放保护、重试和死信队列。
- Sandbox & Reconciliation：渠道模拟器、故障注入、账实对账、财务报表和审计导出。

## 4. 核心数据模型
UserAccountRef、Merchant、DeveloperAccount、Product、PriceQuote、Order、PaymentIntent、PaymentAttempt、AuthorizationGrant、WalletPolicy、LedgerAccount、LedgerTransaction、LedgerEntry、Refund、Dispute、SettlementBatch、Payout、WebhookEvent、ReconciliationRun。金额使用整数最小货币单位，币种使用 ISO 4217；禁止浮点数金额。订单必须保存价格、商品和费率快照，避免商品更新改变历史订单。

## 5. 交易状态机
Order：draft → quoted → awaiting_authorization → authorized → payment_pending → paid → fulfilled；并支持 cancelled、expired、refunding、refunded、disputed。
PaymentAttempt：created → submitted → pending → succeeded/failed/unknown。遇到 unknown 必须先查询渠道最终状态，不得盲目重试扣款。
Webhook：received → signature_verified → deduplicated → processed / rejected / dead_letter。
Ledger：所有入账通过不可变复式分录完成；错误用反向分录/退款修正，不允许更新或删除已过账记录。

## 6. Agent 支付授权模型
默认 Agent 只可查报价、创建待确认支付意图和读取交易状态。自动支付仅限用户明确启用的策略：
- 单笔、日、月预算上限；
- 商户、商品类别、币种、地域和时间窗限制；
- 允许的支付方式和设备；
- 订阅续费是否允许；
- 超额或异常时的强制人工确认。
每笔交易授权绑定 owner、agent、merchant、order、amount、currency、purpose、expiry、policy_version、consent_evidence 和 idempotency_key。策略变更必须重新授权；授权撤销应立即阻止未提交的后续扣款。

## 7. 安全与可靠性
渠道私钥只保存在服务端秘密管理系统。Webhook 必须验签、检查时间窗口、事件 ID 和幂等键。所有支付 API 需有并发控制和幂等语义。对支付状态采用渠道查询与 webhook 双轨对账。敏感卡信息优先交由合规支付渠道托管，不在 LAAP 自建系统保存原始卡号或安全码。分离开发、测试和生产凭证；建立审计日志、异常告警、备份恢复、密钥轮换和事故演练。

## 8. 监管与渠道合规
真实支付上线前必须逐一确认经营主体、商户身份、渠道合同、支付机构准入、消费者权益、退款/争议规则、隐私、税务、跨境和数据驻留要求。接入微信/支付宝等渠道的工程计划不等于已经获得渠道授权或支付业务资质。不得自行托管用户资金或发行未经法律审查的储值工具。

## 9. 路线图
P0：领域建模、资金流图、风险/合规清单、威胁模型、渠道可行性验证。
P1：订单状态机、模拟支付渠道、幂等和不可变账本。
P2：接入一个经授权的真实渠道，完成 webhook 验签、状态查询和账实对账。
P3：退款、争议、开发者分账、结算批次和财务审计。
P4：用户钱包策略、Agent 预算授权、A2A 报价/采购/交付确认。
P5：多币种、跨境渠道和第三方支付适配器生态。

## 10. 验收指标
重复扣款率、账本差错率、授权误用率、Webhook 处理延迟、对账差异、退款成功率、结算准时率、欺诈损失、争议处理时长、审计覆盖率和故障恢复时间。所有指标必须由可追溯生产/沙箱数据计算。

## 11. 明确不做
不发行未经审查的稳定币/储值产品；不自行托管用户资金；不绕过渠道风控；不把 Agent 身份签名视为用户支付授权；不允许 Agent 自主扩大预算；不以链上交易替代法定支付渠道的授权和合规流程。