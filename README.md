# 交易经验库(TradingVault)

> 本地、私有、长期的交易经验库。设计见 `交易经验库-PRD.md`,运行规范见 `CLAUDE.md`(宪法,所有写入者必读)。
> 总原则:只产出研究/决策参考,**不构成交易建议,拍板永远在人**。

## 目录导航

| 目录 | 用途 |
|------|------|
| `00_Inbox/` | 临时速记 / 扫描原始落点,待整理 |
| `01_Daily/` | 每日市场观察(`2026-06-13.md`),设 regime |
| `02_Trades/` | 交易记录,一笔一文件(`T-2026-TRUMP-01.md`) |
| `03_Reviews/` | 复盘(单笔/周/月)(`R-2026-TRUMP-01.md`) |
| `04_Lessons/` | ★ 原子经验(可复用、可检索、可证伪)(`L-001.md`) |
| `05_Playbooks/` | 策略/Setup 库(按需建) |
| `06_Assets/` | 标的档案(按需建) |
| `07_Research/` | 深研报告归档 |
| `99_Meta/` | account/risk_policy/Templates/Dashboards |
| `Watchlist.md` | 候选池 + 决策台账 |
| `CLAUDE.md` | ★ 宪法(规则 + 心得) |

## 机会生命周期(同一 ID 贯穿)

```
扫描/灵感 → 深研 → 决策 → 持仓 → 平仓 → 复盘 → 经验
 01_Daily  07_Research  02_Trades(candidate→open→closed)  03_Reviews  04_Lessons
status: idea → researching → candidate → open → closed → reviewed
```

## 快速上手

- **记今天市场**:"记录今天市场" → 跑 daily_market_overview → 写 `01_Daily/<today>.md`
- **找标的**:"扫一下" → 三 scanner → 候选入 `Watchlist.md`
- **深研**:"深研 X" → perp_contract_analysis 等 → `07_Research/`
- **决策前检查**:0 过 risk_policy → 1 pre-mortem → 2 历史镜子 → 3 结构/数据 → 4 裁决
- **入场/平仓/复盘**:对话驱动,agent 落盘 + 挂链 + 提炼经验

## 看板

`99_Meta/Dashboards/dashboard.md` —— 需 Obsidian + Dataview 插件渲染(当前权益/管线/待复盘/期望值/纪律体检/经验清单/资金曲线)。

## 现状

- 已迁移:T-2026-TRUMP-01(reviewed)+ L-001~L-004(testing)
- 账户:initial_capital 待确认(`99_Meta/account.md`,默认 100u)
