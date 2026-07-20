---
type: account
initial_capital: 100      # 初始资金(USD),按需修改
currency: USD
---

# 账户

> 当前权益**派生**得出,不做定期快照(PRD §6.6):
> `当前权益 = initial_capital + Σ(已平仓 pnl_usd) ± 出入金`

## 出入金调整(adjustments)

平时为空,有出入金时追加一行:

| date | ±amount | note |
|------|---------|------|
|      |         |      |

## 派生口径

- **风险%** = `risk_usd / 当前权益`(1R 占账户百分比,风控主尺)
- **仓位%** = `size_usd / 当前权益`(敞口);合约/杠杆按 `margin_usd ÷ 权益`
- **portfolio heat** = 所有 open 交易当前风险之和(决策前用 cmc 报价盯市求实时值)
