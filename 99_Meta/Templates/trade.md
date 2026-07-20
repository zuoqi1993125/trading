---
type: trade
id: T-2026-0000
status: open               # idea|researching|candidate|open|closed|reviewed
asset_class: crypto-perp   # crypto-onchain|crypto-spot|crypto-perp|crypto-alpha|equity-us|equity-hk
symbol:
direction: long
setup:
# 决策(入场前锁定,事后不可改)
thesis: ""                 # 【入场必填】逻辑
invalidation: ""           # 【入场必填】逻辑失效条件(≠机械止损)
stop_price:                # 【入场必填】机械止损价
targets: []                # 【入场必填】止盈目标
reward_risk:               # =(目标-入场)/(入场-止损),agent 派生
planned_entry:
time_stop:
regime:                    # 从当日 daily 继承
conviction:                # 1-5
decision_snapshot:
# 风险/仓位
risk_usd:                  # 【入场必填】
risk_pct:                  # = risk_usd/权益
size_usd:                  # 【入场必填】
margin_usd:                # 合约:保证金
leverage: 1
# 结果(平仓后 agent 计算,净于成本)
entry_date:
exit_date:
entry_price:
exit_price:
fees_usd:
funding_usd:               # 合约:持仓期 funding 净额
funding_4h:
pnl_usd:
pnl_pct:
r_multiple:                # 净 pnl_usd / risk_usd
mae_r:                     # 【复盘补填】最大不利偏移(R)
mfe_r:                     # 【复盘补填】最大有利偏移(R)
# 评估(平仓即锁,不因盈亏回改)
hold_time:                 # 【复盘补填】
exit_reason_planned:       # 【复盘补填】stop|target|time|invalidation
exit_reason_actual:        # 【复盘补填】
stop_honored:              # 【复盘补填】true|false
entry_quality:             # 【复盘补填】patient|chased
process_checklist: {}      # 【复盘补填】7 项布尔
process_score:             # 由 checklist 派生
trade_grade:               # 【复盘补填】A+|A|B|C|off-plan
mistakes: []
emotion_entry:
emotion_exit:
execution_notes: ""
# 链接
daily_origin:
research:
review:
lessons_applied: []
lessons_born: []
# 扩展(按 asset_class):perp:oi_trend/liq_price · onchain:chain/contract/liquidity_usd · alpha:listing_date/lockup
tags: [trade]
---
正文:进场依据、过程记录、复盘。
