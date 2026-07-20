# 交易经验库 PRD(Trading Journal & Experience Base)

| 项 | 内容 |
|---|---|
| 文档版本 | v1.4 |
| 日期 | 2026-06-02 |
| Owner | dan.li@coinmarketcap.com |
| 状态 | 已搭建(M1 精简版);**运行一切以 `CLAUDE.md` 为准** |
| vault 路径 | `~/Downloads/TradingVault` |
| 载体 | Obsidian(本地)+ Claude(Cowork / Code)+ CMC 数据(MCP / CLI) |

---

## 0. 变更记录(v1.3)

> 本 PRD 已与已搭建的 `CLAUDE.md` 对齐;运行时**以 `CLAUDE.md` 为准**。v1.3 相对 v1.0 的关键演进:

- **反摩擦(避免"太重没人用")**:分级低摩擦捕获——入场只强制 thesis/invalidation/stop_price/targets/risk/size,其余复盘补;打新/短炒走 lite;支持"一句话建仓"。
- **硬风控(最高优先)**:新增 `99_Meta/risk_policy.md`(单笔/heat/相关性/单日单周止损/连亏降仓/事件窗口);决策前检查**第0步先过它**;实时 heat 用 cmc 报价盯市。
- **决策/执行质量**:区分"逻辑失效(invalidation)vs 机械止损(stop_price)";加 targets/reward_risk;复盘加 MAE/MFE(agent 从 OHLCV 自动算)、hold_time、exit_reason_planned/actual;`process_score` 改为 `process_checklist` 派生(7 项布尔)。
- **经验防过拟合**:active 上限 ≤15(core≈10)、优先强化旧经验、月度合并;每条经验加 applies_when/does_not_apply_when/expected_effect/falsification_rule/last_validated_at。
- **决策前检查**:0 过风控 → 1 反方先行(pre-mortem)→ 2 历史镜子(**标样本量**,n<10 注明)→ 3 结构/数据 → 4 裁决;当魔鬼代言人不当啦啦队。
- **样本偏差 + 候选卫生**:Watchlist 升级为"候选池+决策台账"(created/expires/priority/decision=watch|pass|traded|missed/理由/后验),记录"没做的交易",过期自动清。
- **复盘纪律**:行为模式检测(报复性/tilt)、每周复盘提醒、process 锁定+挑刺。
- **精简起步**:M1 实建为精简版,暂未建 `05_Playbooks/`、`06_Assets/`,按真实使用再加。

**v1.4 增补(交付形态 + 回写对齐,2026-06-09):**
- **交付机制定型**:把本系统做成 CMC Agent Hub skill `build_trading_review_setup`——execute 返回固定搭建指令(evidence_pack),user agent 本地 scaffold;**不以 PRD 交付给终端 user agent**(详见 §16)。交付包:`~/Downloads/build_trading_review_setup/`。
- **回写对齐(vault 已有、PRD 补记)**:① `99_Meta/analysis-templates.md` +「完整版(5/25 风格)」输出约定(运行 daily/perp/scanner 默认用之);② 强制**基本面/新闻核查 L-002**(`get_crypto_latest_news`,决策前/异动/平仓前;基本面事件不套用技术目标);③ trade 扩展字段 `margin_usd`、`funding_4h`;④ `risk_policy` 的 `max_size_pct` 按**保证金÷权益**口径(§6.7);⑤ 看板「按 regime 切片」「资金曲线」可由现有 Dataview 数据推导(暂未单列)。
- CLAUDE.md 版本标签同步至 v1.4。

---

## 1. 背景与问题

我需要一个**本地、私有、长期**的交易经验库,用来复盘自己的交易、沉淀可复用的经验,并在**下一次交易决策前主动调用这些经验**。

现状痛点:
- 交易记录散落,复盘靠记忆,经验无法被检索和复用。
- 用 PnL 衡量交易 → 奖励运气、惩罚纪律,无法区分"决策好坏"和"结果好坏"。
- 市场分析(CMC)、交易决策、复盘三段割裂,没有一条可追溯的链。
- 跨资产类别(加密 onchain/spot/perp/打新、美股、港股)经验有共性也有差异,没有统一又能区分的组织方式。

## 2. 目标与非目标

**目标(Goals)**
1. 用对话(agent)完成全部录入、检索、管理,几乎不手动写结构。
2. 把"原始记录"与"可复用经验"分离,经验原子化、带证据链、可被证伪。
3. 形成闭环:交易 → 复盘 → 提炼经验 → 决策前被调用 → 新结果验证/淘汰经验。
4. 决策质量与结果分离评估(反结果偏差)。
5. CMC 数据(每日概览、Alpha 扫描、深研、技术面/OHLCV)接入,定时自动采集。
6. 跨资产统一组织:通用经验一处,类别专属经验可定位、可跨类晋级。
7. 深研 → 决策 → 复盘 全程用同一 ID 串成可追溯链。

**非目标(Non-goals)**
- 不做自动下单 / 自动交易;系统只产出"决策简报",拍板永远在人。
- 不做实时行情终端;只在节点(每日、扫描、深研)取数。
- 不做组合实盘对账(账户权益靠手动录入,除非后续接券商/交易所 API)。

## 3. 设计原则

1. **原始 vs 提炼分离**:`02_Trades`/`01_Daily` 是素材,`04_Lessons` 是被复用的资产。
2. **决策质量独立于结果**:入场前写死 thesis/invalidation,事后不可改;`process_score` 与盈亏无关。
3. **状态外置到文件,不靠上下文**:每个自动任务都是新上下文 → 开局读 vault、收尾写 vault,vault 即长期记忆。
4. **一切可查询**:用 frontmatter + Dataview,而非纯文本。
5. **一切可追溯**:一个机会一个稳定 ID,双链互指。
6. **约定即合同**:`CLAUDE.md` 是所有写入者(定时任务 / Workflow / 交互)共同遵守的唯一规范。
7. **诚实标注覆盖边界**:数据缺失、未覆盖资产(股票)、样本不足的经验,明确标注,不臆造。

## 4. 核心流程(经验闭环)

```
        CMC 市场分析                你的复盘
              │                        │
              ▼                        ▼
   ┌─ 盘前/决策 ─┐          ┌─ 盘后/复盘 ─┐
   │ 每日观察    │          │ 平仓记录    │
   │ Alpha 扫描  │          │ 单笔复盘    │
   │ 深度分析    │          │ 周期总结    │
   │ ★决策前检查 │◄─────────┤ ★提炼经验   │
   └─────┬───────┘  调用经验 └──────┬──────┘
         │                          │
         └────► 04_Lessons 经验库 ◄─┘
              (原子化、可检索、可证伪、可跨类晋级)
```

机会生命周期(同一 ID 贯穿):
```
扫描/灵感 → 深研 → 决策 → 持仓 → 平仓 → 复盘 → 经验
 01_Daily  07_Research  02_Trades(candidate→open→closed)  03_Reviews  04_Lessons
status:  idea → researching → candidate → open → closed → reviewed
```

## 5. 系统架构

```
┌─────────────────────────── Obsidian Vault(单一事实源)───────────────────────────┐
│  00_Inbox 01_Daily 02_Trades 03_Reviews 04_Lessons 05_Playbooks 06_Assets 07_Research │
│  99_Meta(Templates/Dashboards)   CLAUDE.md(宪法)   README.md                        │
└───────────▲───────────────────────▲────────────────────────────▲────────────────────┘
            │ 读/写                  │ 读/写                       │ 读/写
   ┌────────┴────────┐    ┌──────────┴──────────┐      ┌──────────┴──────────┐
   │ L1 定时采集      │    │ L2 按需深研          │      │ L3 交互决策/复盘     │
   │ Scheduled tasks  │    │ Workflow 工具        │      │ 你 + agent 对话      │
   │ (日报/4h 扫描)   │    │ (并行多源→决策简报)  │      │ (决策前检查/复盘)    │
   └────────┬────────┘    └──────────┬──────────┘      └──────────────────────┘
            └──────────────┬──────────┘
                  ┌─────────┴──────────┐
                  │ 数据源              │
                  │ crypto-skill-hub MCP│  daily_market_overview / 三 scanner / deep_research / perp_contract_analysis
                  │ cmc-mcp             │  technical_analysis / quotes / global / derivatives / narratives / macro
                  │ cmc CLI             │  历史 OHLCV
                  └─────────────────────┘
```

---

## 6. 数据模型

### 6.1 目录结构

```
TradingVault/
├── 00_Inbox/          # 临时速记 / 扫描原始落点,待整理
├── 01_Daily/          # 每日市场观察   2026-06-02.md
├── 02_Trades/         # 交易记录,一笔一文件  T-2026-0042-SOL.md
├── 03_Reviews/        # 复盘(单笔深度 / 周报 / 月报)  R-2026-0042-SOL.md
├── 04_Lessons/        # ★ 提炼的原子经验(可复用、被检索)  L-007.md
├── 05_Playbooks/      # 交易策略/Setup 库
├── 06_Assets/         # 标的档案(SOL.md / AAPL.md …)
├── 07_Research/       # 深研报告归档(含 Workflow 自动产出)
├── 99_Meta/
│   ├── Templates/     # 各类型模板(按 asset_class)
│   ├── Dashboards/    # Dataview 看板
│   ├── account.md     # 初始资金 + 出入金;当前权益自动推导(§6.6)
│   └── risk_policy.md # ★ 硬风控红线(§6.7),决策前检查第0步必过
├── Watchlist.md       # 候选池 + 决策台账(§6.8)
├── CLAUDE.md          # ★ 所有写入者遵守的规范(见附录 A)
└── README.md
```

> M1 精简起步实建未含 `05_Playbooks/`、`06_Assets/`,需要时再加。

### 6.2 资产分类与 scope 词表

`asset_class`(枚举,放每笔交易):`crypto-onchain | crypto-spot | crypto-perp | crypto-alpha | equity-us | equity-hk`

经验 scope 树(`04_Lessons` 用,决定经验适用范围与检索):
```
universal                 # 适用一切:风控、心理、纪律、仓位、期望值
├─ crypto                 # 所有加密通用:叙事轮动、24/7、稳定币流向、链上情绪
│  ├─ crypto-onchain      # rug/蜜罐、退出流动性、MEV、gas、持仓分布
│  ├─ crypto-spot         # 无清算、机会成本、择时、现货吸筹
│  ├─ crypto-perp         # funding、清算、杠杆、OI、多空比、挤压
│  └─ crypto-alpha        # 打新:上市抛压、锁仓、积分稀释、sybil(仅从交易角度衡量)
└─ equity                 # 所有股票通用:财报、盘前盘后、停牌、板块轮动、宏观
   ├─ equity-us           # PDT、期权、Fed、结算
   └─ equity-hk           # T+0、印花税、南向资金、A/H 溢价
```

**检索规则**:做某类交易时,拉 `universal ∪ 当前类的整条祖先链`。例:crypto-perp 交易 → `universal + crypto + crypto-perp`。
**晋级规则**:某类出生的经验若在别类复现 → scope 向上提升(如 crypto-perp 的纪律经验 → universal)。这是经验复利的来源。

### 6.3 各笔记类型 frontmatter schema

**交易记录 `02_Trades/T-2026-0042-SOL.md`**(打新也用此 schema;短炒/打新可走 lite)
字段标注:**【入场必填】**=建仓强制;**【复盘补填】**=平仓/复盘补;其余可空。
```yaml
---
type: trade
id: T-2026-0042
status: open               # idea|researching|candidate|open|closed|reviewed
asset_class: crypto-perp
symbol: SOL
direction: long
setup: 突破回踩
# 决策(入场前锁定,事后不可改)
thesis: ""                 # 【入场必填】逻辑
invalidation: ""           # 【入场必填】逻辑失效条件(≠ 机械止损)
stop_price:                # 【入场必填】机械止损价
targets: []                # 【入场必填】止盈目标(可多个)
reward_risk:               # =(目标-入场)/(入场-止损),agent 派生
planned_entry:             # 可选
time_stop:                 # 可选
regime:                    # 从当日 daily 继承
conviction:                # 1-5
decision_snapshot:         # 决策时刻 TA/截图,可选
# 风险/仓位(单一账户全局口径)
risk_usd:                  # 【入场必填】
risk_pct:                  # = risk_usd/当前权益(agent 算)
size_usd:                  # 【入场必填】
leverage: 1
# 结果(平仓后 agent 计算,净于成本)
entry_date:
exit_date:
entry_price:
exit_price:
fees_usd:
funding_usd:               # 合约:持仓期 funding 净额
pnl_usd:                   # 扣 fees+funding
pnl_pct:
r_multiple:                # 净 pnl_usd / risk_usd
mae_r:                     # 【复盘补填】最大不利偏移(R),agent 从 OHLCV 算
mfe_r:                     # 【复盘补填】最大有利偏移(R)
# 评估(平仓即锁,不因盈亏回改)
hold_time:                 # 【复盘补填】agent 由进出日期派生
exit_reason_planned:       # 【复盘补填】stop|target|time|invalidation
exit_reason_actual:        # 【复盘补填】
stop_honored:              # 【复盘补填】true|false
entry_quality:             # 【复盘补填】patient|chased
process_checklist: {}      # 【复盘补填】7 项布尔(见 §7 / CLAUDE.md §8)
process_score:             # 由 checklist 派生(不手打)
trade_grade:               # 【复盘补填】A+|A|B|C|off-plan
mistakes: []
emotion_entry:
emotion_exit:
execution_notes: ""        # 滑点 / 未达计划仓位
# 链接(统一记录)
daily_origin:
research:
review:
lessons_applied: []
lessons_born: []
# 扩展(按 asset_class):perp:funding_rate/liq_price/oi_trend · onchain:chain/contract/liquidity_usd/holders/smart_money · alpha:listing_date/lockup/allocation/tge_price · equity:shares/account_type/earnings_date/lot_size
tags: [trade]
---
正文:进场依据、过程记录、复盘。
```
**lite(打新/短炒)**:只填 id/status/asset_class/symbol/direction/risk_usd/size_usd/entry_price/exit_price/pnl_usd/r_multiple/trade_grade + 一句话。

**每日观察 `01_Daily/2026-06-02.md`**
```yaml
---
type: daily
date: 2026-06-02
btc_price:
fear_greed:
sentiment:        # risk-on|risk-off|neutral
regime:           # trending-riskon|chop|...(供当日交易继承)
trend:
macro_events: []  # 来自 get_upcoming_macro_events
narratives: []    # 来自 trending_crypto_narratives
watchlist: []
source: daily_market_overview
---
正文:市场概览、衍生品/链上候选、风险旗标、缺失数据。
```

**经验 `04_Lessons/L-007.md`**(系统核心资产;**active 上限 ≤15**,优先强化旧经验)
```yaml
---
type: lesson
id: L-007
title: RSI 超买且远离均线时不要追多
scope: crypto              # universal|crypto|crypto-onchain|crypto-spot|crypto-perp|crypto-alpha|equity|equity-us|equity-hk
category: entry            # entry|exit|risk|psychology|sizing|market-structure
status: testing            # testing(n<5)|active(n≥~8且期望值正)|core|retired
confidence: medium         # low|medium|high
trigger: ""                # 命中条件(尽量可判定)
applies_when: ""           # 适用边界
does_not_apply_when: ""    # 不适用边界
expected_effect:           # avoid|reduce_size|delay_entry|exit —— 命中时怎么做
falsification_rule: ""     # 什么观察能证伪它
evidence: []               # 支持样本(sample_count=长度)
counter_evidence: []       # 反例
last_validated_at:         # 最近验证日期
tags: [lesson]
---
**经验** / **为什么** / **怎么用**(命中 trigger 时按 expected_effect 执行)。
```

**Playbook `05_Playbooks/突破回踩.md`**
```yaml
---
type: playbook
name: 突破回踩
scope: crypto
status: active            # active|testing|retired
# 统计由 Dataview 从交易记录聚合,不手填
---
入场/出场/止损规则、适用 regime、反例。
```

**标的档案 `06_Assets/SOL.md`**
```yaml
---
type: asset
symbol: SOL
asset_class: crypto-spot   # 主要交易方式
cmc_id:
tags: [asset]
---
项目概要、我对它的认知、历史交易索引(Dataview)。
```

**深研 `07_Research/2026-06-01-SOL-deepdive.md`**
```yaml
---
type: research
date: 2026-06-01
subject: SOL
idea_id: T-2026-0042       # 预埋,挂到(未来)交易记录
asset_class: crypto-perp
source: [altcoin_deep_research, perp_contract_analysis, cmc-mcp-TA]
verdict: trade             # trade|watch|pass
timeframe: swing
---
决策简报:偏向 / thesis 候选 / 失效点 / 关键位 / 结构(funding,OI)/ 历史类比与经验 / 风险旗标 / 裁决。
```

**复盘 `03_Reviews/R-2026-0042-SOL.md`**
```yaml
---
type: review
id: R-2026-0042
scope: trade              # trade|weekly|monthly
trade: "[[T-2026-0042]]"
date: 2026-06-03
period:
---
做对了什么 / 做错了什么(分析 vs 执行)/ 是否守纪律 / 提炼经验(链到 L-xxx)。
```

### 6.4 ID 与生命周期

- **交易/机会 ID**:`T-<年>-<四位序号>`,如 `T-2026-0042`。深研先行时复用同一序号(`idea_id`)。
- **经验 ID**:`L-<序号>`;复盘 ID:`R-<对应交易序号>`。
- **status 生命周期**:`idea → researching → candidate → open → closed → reviewed`,由 agent 在各阶段推进。

### 6.5 链接与统一记录

- **交易记录 = 中枢**:frontmatter 挂 `daily_origin / research / review / lessons_applied / lessons_born`,各阶段笔记反指 `[[T-xxxx]]`。
- **Obsidian 反向链接 + Dataview** 从任意节点还原全链。
- **L2 深研 Workflow 末步**必须把简报写进 `07_Research` 并带 `idea_id` + 指向未来交易记录的桩,确保自动产物长在链上。

### 6.6 账户规模与权益(派生,几乎零维护)

当前权益**派生**得出,不做定期快照:
```
当前权益 = initial_capital + Σ(已平仓 pnl_usd) ± 出入金
```
- `99_Meta/account.md` 只记两样:`initial_capital`(初始资金,一个数)+ `adjustments` 出入金清单 `| date | ±amount | note |`(平时为空)。
- Dataview 把已平仓 `pnl_usd` 自动累加,当前规模随时是活的;无需手动记权益。
- **两种 % 自动派生**:风险% `= risk_usd/权益`(1R 占账户的百分比,风控主尺)、仓位% `= size_usd/权益`(敞口)。
- **双向换算**:你给 $(risk_usd / size_usd)→ agent 算出%;你说"冒 1% / 用 20% 仓"→ agent 按当前权益算出 $。分母统一、可审计。
- portfolio heat = 所有 open 交易**当前**风险之和(决策前检查用 cmc 报价**盯市**求实时值),对照 `risk_policy.md` 上限。重杠杆可选填 `equity_checkpoints`(net_liq)。

> 手输每笔占用% 可作便捷输入,但不单独存为唯一来源(基准会漂移)。派生权益为"已实现权益",忽略未平仓浮盈与零星手续费,用于控仓足够;决策前检查会用盯市修正。

### 6.7 风控红线 `99_Meta/risk_policy.md`(硬规则)

只放可执行的红线,数值由用户填(留空=不启用):单笔最大 R/size/杠杆、组合 `max_portfolio_heat_pct`、相关性暴露、`max_class_exposure_pct`、单日/单周最大亏损线、连亏 N 笔后降仓/停手、重大事件窗口黑名单。
**agent 执行**:决策前检查**第0步**核对;命中即拦下、量化超额、给降仓到合规的替代;平仓后累计当日/当周亏损,触线则后续建仓拒绝并提示冷静期。
- **`max_size_pct` 口径**:合约/杠杆仓位按**保证金 ÷ 权益**计,现货/无杠杆按名义计。

### 6.8 Watchlist `Watchlist.md`(候选池 + 决策台账)

每个候选:`symbol / asset_class / 来源 / created_at / expires_at / priority / decision / 理由 / 后验`。
- `decision`:`watch`(观察)| `pass`(纠结后否掉,记理由)| `traded`(成交,链交易记录)| `missed`(没动手但后来跑了)。
- **记 pass/missed 是为防样本偏差**——让系统也从"没做的交易"学习;周报时 agent 回看后验走势校准选股。
- 过期(超 `expires_at`)由 agent 自动清理,避免候选越积越脏。

---

## 7. 功能模块(对话交互意图)

按闭环三阶段。你说自然语言,agent 负责结构化 + 落盘 + 连接 + 检索。

### 阶段 A — 盘前/决策(配 CMC,**调用**经验)
| 意图 | agent 动作 | 落盘 |
|---|---|---|
| 记录今天市场 | daily_market_overview + cmc-mcp 补充 | 01_Daily,设 regime |
| 扫 alpha | 三 scanner(按 class) | 07_Research/Watchlist |
| 深度分析 X | deep_research / perp_contract_analysis / TA | 07_Research + 06_Assets |
| ★决策前检查 | **0 过 risk_policy → 1 pre-mortem → 2 历史镜子(标样本量)→ 3 结构/数据 → 4 裁决**;经验侧(universal∪class)× 数据侧(盯市算实时 heat) | 新建 candidate 交易记录 |

### 阶段 B — 交易中(**记录**)
| 意图 | agent 动作 |
|---|---|
| 我入场了… | 建/更新交易记录(open),算 risk,挂链 |
| 加仓 / 移止损 | 更新字段与正文 |

### 阶段 C — 盘后/复盘(**提炼**)
| 意图 | agent 动作 |
|---|---|
| 平仓了 | 算净 pnl/R,status→closed,**MAE/MFE 自动算**,锁评估(process_checklist 派生分),提示复盘 |
| 复盘这笔 | 写 03_Reviews;提炼/更新 04_Lessons,挂证据链;验证或证伪旧经验 |
| 本周/月总结 | Dataview 统计 → 周/月报 |
| 查关于 X 的经验 | 按 scope/category 检索 04_Lessons |

---

## 8. 工作流与自动化

### 8.1 三层架构
| 层 | 对应 | 性质 | 机制 |
|---|---|---|---|
| L1 定时采集 | 日报、4h 扫描 | 无人值守、写 vault | Cowork scheduled tasks(必要时 launchd) |
| L2 按需深研 | perp 分析 + deep_research | 人触发、并行多源 | Workflow 工具 |
| L3 决策/复盘 | 抉择、定计划、复盘 | 人工 + agent | 交互对话 |

### 8.2 L1 定时采集(scheduled tasks)
- **机制**:`mcp__scheduled-tasks__create_scheduled_task`,cron 按**本地时间**,任务跑在 Cowork 应用内 → cmc/skill-hub **可用**。
- **关键限制**:仅在 Cowork 开着时触发;关机错过则下次启动补跑一次(非逐时段补齐)。
- **无状态**:每次新上下文 → prompt 必须自包含,开局读 `CLAUDE.md` + vault,收尾写回。
- **任务**:
  - 日报 `0 8 * * *`(本地)→ 写 `01_Daily/<today>.md`,设 regime。✅ 适配好。
  - 4h 扫描 `5 */4 * * *`(本地)→ 三 scanner 去重写 Watchlist。**开机时段执行即可,不做通宵覆盖、不配 launchd**;关机错过的时段下次开机补跑一次(可接受)。

### 8.3 L2 按需深研(Workflow)
存为命名 workflow `deep-dive-candidate`(args: symbol/asset_class/regime/vault):
```
Gather(并行):altcoin_deep_research + cmc-mcp TA / cmc CLI OHLCV
             + 经验检索(universal∪class + 该币战绩 + setup×regime 胜率)
             + (perp 时)perp_contract_analysis
Synthesize:合成决策简报(偏向/thesis/失效点/关键位/结构/类比经验/风险/裁决)
末步:写入 07_Research(带 idea_id + 交易记录桩)
```

### 8.4 L3 决策与复盘
- 读简报(已过 risk_policy)→ 抉择 → 锁定 thesis/invalidation/stop_price/targets/risk → status: candidate→open。
- 平仓 → 复盘(MAE/MFE + process_checklist + 行为模式检测)→ 提炼/强化经验(带 expected_effect 与边界)→ 经验登记 evidence。

### 8.5 交互模型:单一 agent,vault 为枢纽

**统一发生在 vault(磁盘文件),不在对话里**:任何能读写 vault 的 Claude 会话看到的都是同一份数据,**surface 之间零复制粘贴**。
- 同一个 Claude 应用即可担当唯一交互 agent(具备:scheduled-tasks + MCP + 本地读写 + Workflow),无需在多 app 间切换。
- 后台定时任务(每次新上下文)把日报/扫描**写进 vault** 并通知你;前台你开的对话**读写同一 vault** 做深研/决策/记录/复盘。两者是不同 session,经 vault 对接,体感即"一个持续在管库的 agent"。
- 发现候选 → 直接说"深研 Watchlist 里的 X",agent 自行读盘,**无需粘贴**扫描内容。
- 状态全在文件、不依赖聊天记忆 → 随时新开对话说"复盘 T-2026-0042"也能冷启动。
- (可选)Claude Code 终端仅在偏好命令行 / 项目式 Workflow 时使用,功能非必需。

---

## 9. 数据源接入(已确认 unique_name)

| 阶段 | 工具 | 入参 |
|---|---|---|
| 每日概览 | `daily_market_overview` | `{preview:true}`(备选 `build_daily_market_brief{time_window}`) |
| 补充宏观/情绪 | cmc-mcp `get_global_metrics_latest` / `get_global_crypto_derivatives_metrics` / `trending_crypto_narratives` / `get_upcoming_macro_events` | — |
| Alpha-现货 | `altcoin_breakout_scanner_spot` | `{preview:true}`(调参版 `scan_spot_altcoin_breakout_with_social_confirmation`) |
| Alpha-合约 | `altcoin_scanner_perp` | `{preview:true}`(阈值版 `perp_scanner_candidates`) |
| Alpha-链上 | `onchain_token_scanner` | `{top_n_deep_dive:1-2, max_gain_threshold}` |
| 深研-单币 | `altcoin_deep_research` / 快档 `altcoin_token_profile` | symbol/slug/cmcid |
| 深研-合约结构 | `perp_contract_analysis` | `{symbol, timeframe}` |
| 技术指标 | cmc-mcp `get_crypto_technical_analysis` / `get_crypto_marketcap_technical_analysis` | symbol |
| 历史 OHLCV | cmc **CLI** | — |
| 实时报价 | cmc-mcp `get_crypto_quotes_latest` | symbol |

> **覆盖边界(诚实标注)**:股票(美股/港股)CMC 不覆盖,数据自动化需另接(券商 API / WebSearch / 其它 MCP);但记录结构、scope 检索、决策快照原则照样适用。打新数据(BN Alpha 积分/分配)CMC 覆盖有限,以手录为主。

---

## 10. 看板与度量(Dashboards)

放 `99_Meta/Dashboards`,Dataview 实现:

- **管线(在途机会)**:`FROM "02_Trades" WHERE status != "closed" SORT status`
- **待复盘**:`WHERE status="closed" AND !review`
- **按 setup 期望值**:`GROUP BY setup → 笔数 / 胜率 / 平均R / 总盈亏`
- **按 regime 切片胜率**:`GROUP BY regime`
- **纪律体检**:off-plan 占比、stop_honored 率、process_score 分布
- **有效经验清单**:`FROM "04_Lessons" WHERE status IN (active,core) SORT confidence`
- **资金曲线/回撤**:由 closed 交易的 r_multiple/pnl 累计(单一账户全局)

---

## 11. 技术实现与环境

| 能力 | 方案 |
|---|---|
| 知识库载体 | Obsidian(本地 markdown + YAML) |
| 必装插件 | Dataview(查询/看板)、Templater(模板)、核心 Daily Notes |
| 数据 | crypto-skill-hub MCP、cmc-mcp、cmc CLI |
| 交互/管理 | Cowork 或 Claude Code 对话 |
| 定时(L1) | Cowork scheduled tasks(开机时段执行,符合需求,不配 launchd) |
| 编排(L2) | Workflow 工具(`deep-dive-candidate`) |
| 规范 | vault 根 `CLAUDE.md`(所有 actor 必读) |

**定时机制对比**
| 机制 | 跑在哪 | 关机跑? | cmc/skill-hub | 适合 |
|---|---|---|---|---|
| Cowork scheduled tasks | 应用内 | ❌ 补跑一次 | ✅ | 日报、活跃时段扫描 |
| Claude Code 远程 routine | 云端 | ✅ | ⚠️ 可能掉线 | 不依赖本地 MCP |
| launchd → `claude -p` | 本机 | ❌ | ✅ | 全天候 + 本地 MCP |

## 12. 约束与已知限制

- Cowork scheduled 仅在应用开着时准点;通宵 4h 有缺口风险。
- 远程 routine 可能够不到交互登录的 skill-hub(需验证)。
- 股票、打新数据无 CMC 自动化,需手录或另接。
- 经验过拟合风险 → active 上限 ≤15、优先强化旧经验、样本量阶梯、适用边界(applies_when/falsification_rule)+ counter_evidence 约束。
- 账户绩效曲线由交易记录自动得出;账户规模派生(§6.6),决策前检查用 cmc 盯市给实时权益/heat,不接 API。
- 系统价值依赖人坚持复盘;无复盘则闭环断裂。

## 13. 路线图

**M1 地基 ✅ 已完成(精简版)**:目录 + `CLAUDE.md`(含 Tier1 + 风控 + v1.3)+ 模板 + 看板 + `risk_policy.md` + README,落地 `~/Downloads/TradingVault`。
**M2 手动闭环(跑通一周)**:纯对话完成 日报→扫描→深研→交易→复盘→经验 全链,验证 schema 与链接顺手。
**M3 自动采集**:写自包含 prompt → 建 scheduled task(日报必上;4h 视常开情况)。
**M4 深研编排**:存 `deep-dive-candidate` workflow,接入决策前检查。
**M5 度量与调优**:补全看板;按数据迭代 schema、晋级/淘汰经验。
**M6(可选)股票/打新数据源**:接券商 API 或半自动录入。

## 14. 验收标准 / 成功度量

- **覆盖率**:每笔交易都有 thesis + invalidation + 复盘;每次复盘至少校验 1 条经验。
- **决策质量**:off-plan 交易占比下降;stop_honored 率上升;process_score 与盈亏脱钩可分析。
- **经验有效性**:active/core 经验数稳定增长;被 `lessons_applied` 引用率上升;及时淘汰被证伪经验。
- **绩效可视**:能算出 expectancy、profit factor、按 setup/regime 胜率、最大回撤、R 分布。
- **系统使用**:开仓交易经过"决策前检查"的比例 ≥ 目标值。
- **自动化**:日报每日按时生成;扫描候选自动入 Watchlist。

## 15. 决策记录

1. **vault 路径**:`~/Downloads/TradingVault`(本地,不入同步盘)。
2. **4h 覆盖**:仅开机时段执行,不做通宵覆盖、不配 launchd;关机错过的时段下次开机补跑一次。
3. **股票数据源**:美股/港股手动录入(无自动化)。
4. **账户权益**:不接 API。`account.md` 只记 `initial_capital` + 出入金调整,当前权益由 Dataview **自动推导**(`initial_capital + Σ已实现pnl ± 出入金`)作 `risk_pct`/heat 分母;风险%与仓位% 自动派生、可双向换算(详见 §6.6)。几乎零维护。
5. **远程 routine**:不使用,故无需 headless 鉴权实测。定时统一走 Cowork scheduled tasks。
6. **专业 review(含 Codex)采纳**:精简起步 + 折入 Tier1(低摩擦 / 经验上限 / 复盘纪律)、硬风控 `risk_policy`、未交易样本(Watchlist 台账)、执行质量量化(MAE/MFE / exit_reason / checklist)、经验适用边界。详见 §0 变更记录。

---

## 16. 交付形态:setup skill + 固定搭建指令

**结论:把本系统交付给终端 user agent 的形态 = 一个 CMC Agent Hub skill,不是 PRD。**

- **机制**:用户(经其 user agent)`execute` skill `build_trading_review_setup` → skill-hub 返回一份**固定搭建指令**(`result_type: evidence_pack`,三阶段:引导式 setup → 逐字写文件 → 校验收尾)+ 工作区模板文件内容 → user agent 在本地 scaffold 出整套 vault。
- **分层**:capability 层(CMC 无状态 skill:daily_market_overview / 三 scanner / perp_contract_analysis,经 MCP)与 workspace 层(有状态 vault,以 `CLAUDE.md` 为运行契约)分离;交付给 user agent 的是后者的**搭建指令**,搭好后由前者驱动。**CLAUDE.md = 大脑;PRD = 内部设计文档,不随 skill 下发。**
- **为什么不是 PRD**:PRD 需 agent 再推导、产出不确定;固定搭建指令是确定性、可直接执行的能力,符合 capability-layer「提供能力,不拥有编排」。
- **单一事实源**:`~/Downloads/TradingVault` = golden master(reference implementation);交付包 `assets/vault-template/` 是其**去个人化快照**。改 master → 同步快照 → 必要时同步 `SKILL.md` Output Contract 与本 PRD。
- **SKILL.md 规范**:`level: L2` / `l2_type: workflow` / `skill_type: agent` / `result_type: evidence_pack`;Output Contract 定义搭建指令 schema(参考指引类 skill `build_exchange_transfer_guide`)。上架走 Intake:`get_skill_md_spec → validate_skill_md → check_data_boundary → find_existing_skills → create_skill_submission`。
- **交付包**:`~/Downloads/build_trading_review_setup/`(`SKILL.md` + `SETUP-INSTRUCTIONS.md` + `assets/vault-template/`)。

---

## 附录 A:`CLAUDE.md`(vault 宪法)大纲

> 所有写入者(定时任务 / Workflow / 交互 agent)启动先读它。

1. **目录与放置规则**:什么类型放哪个文件夹、文件命名。
2. **ID 与 status 规则**:T-/L-/R- 格式;status 生命周期与推进时机。
3. **各类型 frontmatter schema**(§6.3 全文)。
4. **资产分类与 scope 检索/晋级规则**(§6.2)。
5. **链接规则**:交易记录必挂哪些链;各阶段必反指 `[[T-xxxx]]`。
6. **三阶段交互意图 → 标准动作**(§7)。
7. **数据源调用配方**(§9 表)。
8. **经验晋级/淘汰判据**:testing→active→core 的样本与期望值门槛;证伪即记 counter_evidence/retire。
9. **决策质量原则**:thesis/invalidation 入场前锁定不可改;process_score 与盈亏分离;决策快照。
10. **诚实标注**:数据缺失、未覆盖资产、样本不足必须显式标注,不臆造。
