---
type: risk_policy
# 硬风控红线(PRD §6.7)。数值留空=不启用。决策前检查第0步必过。
max_margin_pct: 50          # 单笔保证金÷权益上限(%);小资金建议 30
max_risk_pct: 3             # 单笔风险 risk_usd÷权益上限(%);建议 1-3
max_leverage: 3             # 默认杠杆上限;妖币/高波动更低
min_reward_risk: 2          # R/R 门槛,低于不入场
max_portfolio_heat_pct: 6   # 组合总 heat 上限(%),= 所有 open 风险之和
max_class_exposure_pct:     # 单一 asset_class 敞口上限(留空=不启用)
max_daily_loss_pct: 6       # 单日最大亏损线(%),触线停手
max_weekly_loss_pct: 10     # 单周最大亏损线(%)
consecutive_loss_limit: 3   # 连亏 N 笔后降仓/冷静期
event_blackout: []          # 重大事件窗口黑名单(如 CPI/FOMC 当日)
---

# 风控红线

> 命中任一即拦下:量化超额 → 给降仓到合规的替代方案 → **不替用户拍板下单**。

## 决策前检查第0步(逐条核对)

1. **保证金占比** `margin/权益` ≤ `max_margin_pct`?超了 → 算出合规保证金
2. **单笔风险** `risk_usd/权益` ≤ `max_risk_pct`?
3. **杠杆** ≤ `max_leverage`?妖币降级
4. **R/R** ≥ `min_reward_risk`?否则放弃
5. **必设止损**:无止损不开仓,止损与入场同时挂(OCO/条件单)
6. **组合 heat**:加上这笔后总 heat ≤ `max_portfolio_heat_pct`?
7. **连亏/单日单周亏损**:是否已触线?触线 → 拒绝建仓 + 提示冷静期
8. **事件窗口**:是否落在 `event_blackout`?

## 平仓后维护

- agent 累计当日/当周已实现亏损,触 `max_daily_loss_pct`/`max_weekly_loss_pct` → 后续建仓拒绝
- 连续止损达 `consecutive_loss_limit` → 降仓提示

## 口径

- `max_margin_pct`:合约/杠杆按 **保证金÷权益**;现货/无杠杆按名义÷权益
- 实战教训(T-2026-TRUMP-01):满仓=一单波动即账户全部回撤,无容错
