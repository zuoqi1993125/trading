---
type: watchlist
updated: 2026-07-20 06:20 UTC+8
---

# 重点观察列表

> 列入的 token 每次盯盘自动复核（perp_contract_analysis + spot_perp_flow + kline），
> 移入移出由盯盘 agent 根据结构变化判断。

## 当前持仓

_无持仓_

---

## 当前观察（做多方向 · 等回踩确认）

| Symbol | 方向 | 当前问题 | 触发条件 | 止损失效位 | 备注 |
|--------|------|---------|---------|-----------|------|
| LDO | 做多 | 7/19 20:25 刷新：price_up_oi_up 多头建仓，spot-led CVD 双正，但 OI/MC=12.68%>10% 合约端影响力加大 + 14d 涨 30.8% OI 膨胀 85.3% 过度延伸 | 回踩 $0.342-0.355 支撑企稳 + spot CVD 放量 + 4h 反转形态 | 跌破 $0.342 | 7/19 做多盯盘，结构最好但 OI 膨胀过快，等进一步回踩 |
| ATOM | 做多 | 7/20 06:20 刷新：OI=$35.88M OI/MC=4.68%✅，费率-0.009179% mild negative，14d CVD背离(期货-$7.06M vs 现货+$1.56M) 经典吸筹，30d spot_absorption+early_accumulation taker 1.0774 最新1.556(加速)，4h Evening Star 未确认(score 0.0) + bullish RSI/MACD divergence(领先信号)，4h+1d bearish EMA 未反转，清算簇blocked | 4h 收盘站上 EMA50 或 bullish 反转形态确认(如Morning Star/Bullish Engulfing+volume) | 跌破 $1.445 | 7/20 做多盯盘，吸筹信号极强但结构未反转，Entry$1.478限价/Stop$1.445/T1$1.558/T2$1.635/R/R 2.2:1，等确认 |
| INJ | 做多 | 7/19 刷新：4h 上行趋势 bullish EMA，range 87.25% 极度延伸，Bearish Engulfing（score 0.4）+ RSI/MACD 双重 bearish 背离 | 回踩 $5.06(4h+1d 共振)或 $4.92 支撑企稳+形态 | 跌破 $5.06 | 7/18 dark_flow 吸筹信号，近端支撑 $5.06，远端 $4.92 |
| DOT | 做多 | flow mixed，未到支撑 | 回踩 $0.83 支撑区 | 跌破 $0.83 | 上次紧贴阻力 $0.8606，需等回踩 |
| APE | 做多 | 区间内无形态触发 | 突破区间上沿 + 量确认 | 区间下沿 | 保留观察，需 follow-through |
| JASMY | 做多 | 7/19 刷新：OI $6.29M 低于 $10M 硬底线，perp_contract_analysis 判定 context-only；30d flow mixed/divergent，最新 taker 0.7434 偏卖；1d bearish EMA 压制。 | **回踩 $0.00435** 限价（支撑 $0.0043-0.0044 上方），当前 $0.00479 距 entry 9.9% | **跌破 $0.00415** | 7/19 做多盯盘，OI 太薄暂不满足入场，继续等回踩 |
| 1000PEPE | 做多 | 7/19 22:15: perp scanner 评分90.4，OI+18.0%，full spot CVD确认 | 回踩支撑企稳+4h反转形态 | 待定 | 7/19 做多盯盘，扫描器高分但未深挖，下轮关注 |
| TRAC | 做多 | 7/19 22:15: spot breakout scanner 综合分0.58，RSI 69.5合理，无催化剂确认 | 突破确认+催化剂出现 | 待定 | 7/19 做多盯盘，技术面尚可但缺叙事，继续观察 |

## 当前观察（做空方向 · 等反弹到阻力）

| Symbol | 方向 | 当前问题 | 触发条件 | 止损失效位 | 备注 |
|--------|------|---------|---------|-----------|------|
| SUI | 做空 | 4h Evening Star，CVD 双负(spot_selling)，daily bearish EMA，range 47% | 反弹到 $0.75 阻力区受阻 | 突破 $0.75 | 7/18 确认，CVD 双负支持做空，等反弹 |
| RAVE | 做空 | price_up_oi_down（空头平仓驱动），range 67.8% | 反弹到 $0.307-0.331 阻力区 | 突破 $0.331 | 方向对但未到阻力，做空铁律不追 |
| SNDK | 做空 | price_down_oi_up（空头加仓），但已跌距阻力 23% | 反弹到 $1468-1508 区域 | 突破 $1508 | spot 数据缺失，等反弹 |
| DYDX | 做空 | spot-led downside + Bearish Engulfing，range 29.8% | 反弹到 $0.1276 阻力 | 突破 $0.1276 | 接近底部不可追空 |
| TIA | 做空 | 方向对但已跌透接近支撑 | 反弹到 $0.39-0.40 阻力区 | 突破 $0.40 | 追空=接飞刀，必须等反弹 |
| PENGU | 做空 | 30d long_liquidation，费率转正，但派发信号仅2-3项不足门槛，range 24.5%低位 | 反弹到 $0.006 阻力+派发信号增强至≥3项 | 突破 $0.006 | 7/18 做空盯盘，阴跌+正费率持空收钱，等反弹 |
| WLD | 做空 | 安全门全通过，但 range=5.82%已跌透，14d price-10.27%+OI-9.81%(多头割肉)，铁律砍 | 反弹到 $0.38-0.39 阻力+rp>20%+派发信号≥3 | 突破 $0.387 | 7/19 做空盯盘，铁律砍，等反弹 |
| VVV | 做空 | 7/19 刷新：安全门通过，OI/MC=4.85%，派发0/10项。flow blocked(spt taker缺失)，30d long_liquidation(price -17.2%, OI -0.05%)非派发，费率 carry_normalization。 | OI转降+到 $11.97 阻力+派发≥3项 | 突破 $11.97 | 7/19 做空盯盘，派发 0 项 → 移出观察 |
| 1000PEPE | 做空 | 7/19 刷新：安全门通过，派发0/10项。30d late_long_crowding(OI +20.3% vs price +0.24%)，14d price_up_oi_down 矛盾。费率 carry_normalization。flow partial。 | 费率持续转正+OI从高位unwind+CVD背离加剧 | 待定 | 7/19 做空盯盘，派发 0 项，方向矛盾 → 移出观察 |
| DOT | 做空 | 7/19 刷新：30d aligned_selling（CVD双负同向），price_down_oi_up（空头加仓），派发0项。已跌透（-12.92% 30d），OI/MC仅4.29% | 反弹到阻力+CVD背离+派发≥3项 | 待定 | 7/19 做空盯盘，无派发特征，砍 |
| WLFI | 做空 | 7/20 05:00 刷新：安全门全通过(门2/3数据缺失)，OI/MC=7.25%。30d aligned_selling confirmed(CVD双负同向，perp -$22.28M + spot -$7.96M)，new_shorts_building(price -2.30%, OI +8.53%)，费率 stable_carry。派发 0/10 项。巨鲸11笔$307.5M(最大$135.6M)但缺交易所标签。 | 反弹到阻力+CVD背离+派发≥3项 | 待定 | 7/20 做空盯盘，方向偏空但派发不足，保留观察 |
| RENDER | 做空 | 7/19 23:00: 14d price_down_oi_up(-8.28%/+16.01%)空头加仓+CVD双负(期货-$4.89M+现货-$385K)+taker 0.7173 偏卖+无反转形态。OI/MC=2.38%安全。 | 反弹到阻力+CVD背离+派发≥3项 | 待定 | 7/19 做多盯盘深挖确认空头方向，移入做空观察 |
| ETC | 做空 | 7/19 新增：安全门全通过，OI/MC=2.92%(极低)。30d new_shorts_building(price -8.68%, OI +1.12%)，flow mixed_flow divergent。费率 carry_normalization。派发 0/10 项。 | 反弹到阻力+CVD背离+派发≥3项 | 待定 | 7/19 做空盯盘，方向偏空但 OI 极低合约端影响力弱，保留观察 |
| ONDO | 做空 | 7/20 05:00 新增：安全门全通过(门3 Top10=70.3%⚠含交易所钱包待扣)，OI/MC=4.46%。30d new_shorts_building(price -2.19%, OI +34.92%)空头建仓，CVD mixed_flow divergent(perp -$58.73M + spot +$86K)，费率 stable_carry。派发 1/10 项(CVD背离)不足门槛。流动性 moderate_decay(-17.71%)。 | 反弹到阻力+CVD背离+OI unwind+派发≥3项 | 待定 | 7/20 做空盯盘，方向偏空但派发不足，保留观察 |
| BEAT | 做空 | 7/20 05:00 新增：安全门通过(门2/3数据缺失)，OI/MC=3.65%。30d short_covering_or_profit_taking(price +30.64%, OI -30.97%)空头回补反弹，14d price_down_oi_down 多头出清。派发 0/10 项。 | 方向矛盾，不触发 | — | 7/20 做空盯盘，14d 多头出清+30d 空头回补，做空方向矛盾，砍 |

---

## 隐私币赛道（独立监控）

> 清单见 `99_Meta/privacy-coins.md`，每轮盯盘自动纳入 universe。

| Symbol | 最新状态 | 触发条件 | 止损失效位 | 备注 |
|--------|---------|---------|-----------|------|
| ZEC | 7/20 06:20: 未进 perp/spot scanner 候选池，无板块轮动信号 | 突破 MA20 + 量放大 1.5x | — | 7/20 做多盯盘，无板块轮动 |
| XMR | 7/20 05:00: 未进 perp/spot scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 7/20 做空盯盘，无做空机会 |
| DASH | 7/20 05:00: 未进 perp/spot scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 7/20 做空盯盘，无做空机会 |
| ROSE | 7/20 05:00: 未进 perp/spot scanner 候选池，无板块轮动信号 | 突破 MA20 + 量放大 1.5x | — | 7/20 做空盯盘，量/OI 信号不足 |
| SCRT | 7/20 05:00: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 7/20 做空盯盘，量/OI 信号不足 |
| ZEN | 7/20 05:00: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 7/20 做空盯盘，量/OI 信号不足 |
| NYM | 7/20 05:00: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 仅现货监控 |
| BEAM | 7/20 05:00: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 仅现货监控 |
| ARRR | 7/20 05:00: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 仅现货监控 |
| MANTA | 7/20 05:00: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 7/20 做空盯盘，量/OI 信号不足 |
| ALEO | 7/20 05:00: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 7/20 做空盯盘，量/OI 信号不足 |

---

## 黑名单（已砍 · 勿碰）

| Symbol | 砍掉原因 | 对应经验 |
|--------|---------|---------|
| ORDI | price_up_oi_down（+11% vs OI -4.45%），空头回补非多头建仓；30d CVD 双负；hidden bearish OBV 背离 | 过滤标准 |
| HOME | 14d -52~55%，price_down_oi_up + CVD 双负，空头主导非轧空 | L-005 派发陷阱 |
| AKE | 合约独推 +257% + 现货 CVD 为负，OI/MC 比 287% | L-005 派发陷阱 |
| CRV | 现货 taker ratio 0.45 重度抛售，永续/现货背离 | L-005/L-006 |
| EGL1 | RSI 97+ 过度延伸，无催化剂 | 过滤标准 |
| ATLAS | RSI 92-93+ 过度延伸，+45% 单日涨幅，数据缺失 | 过滤标准 |
| OXT | RSI 过热，过度延伸，无催化剂 | 过滤标准 |
| NKN | 无催化剂确认，无叙事支撑 | 过滤标准 |
| 1000BONK | 已跌透 37%+，做空铁律禁追，K线数据缺失 | 做空铁律 |
| SRM | 过度延伸 + 低流动性 | 过滤标准 |
| CXMT | spot 数据缺失，无法确认 | 数据降级 |
| BOOE | perp 数据 blocked + spot flow blocked + 无叙事支撑 | 数据严重不足 |
| WIF | 14d price_down_oi_down 非轧空，flow mixed/divergent，range 19% 近低点 | L-005 确认缺失 |
| ICP | price_down_oi_up + CVD 双负 + flow 偏卖，无反转信号 | 结构不干净 |
| SOON | funding +0.056-0.076% 极端正但 range 支撑附近，不能追空 | 做空铁律 |
| VVV | 做空方向对但 range 7% 接近底部=接飞刀，flow blocked | 做空铁律 |
| TRB | 下跌趋势无触发 | 无形态 |
| MON | 信号矛盾，无清晰方向 | 确认不足 |
| CFX | range 85.5% 阻力位，日线 bearish+MACD 顶背离 | 结构不干净 |
| 1000XEC | 14d +83% 过度延伸，OI +1293% 极度拥挤，funding -0.072% 深度负值，kline+清算簇 blocked | 过滤标准+确认缺失 |
| SKHY | OI/MC=7435%，合约端是现货端74倍，极端庄家控盘 | L-007 门1 |
| AKE | OI/MC=221%，合约端是现货端2.2倍，庄家完全控场 | L-007 门1 |
| ALLO | OI/MC=53.7%，合约端超过现货端一半 | L-007 门1 |
| BANK | OI/MC=44.4%，合约端接近现货端一半 | L-007 门1 |
| US | OI/MC=37.5%，合约端占比过高 | L-007 门1 |
| KAITO | OI/MC=34.2%，合约端占比过高 | L-007 门1 |
| FARTCOIN | OI/MC=26.4%，合约端占比过高 | L-007 门1 |
| LIT | bid/ask=1.48 买方防守，最大买单$421K护盘 | L-007 门7 |
| ONDO | Top10持仓=70.26%，持有人205,584，高度集中 | L-007 门3 |
| ARB | Top10持仓=50.9%，持有人64,400，中度集中超阈值 | L-007 门3 |
| ESPORTS | 7/19 刷新：OI/MC=89.46%(禁区)，CVD期货-1.72M(-2169%)+现货-194K(-3605%)双出货，RSI bearish divergence(8根4h前)，1d下降趋势，range midpoint 73%，短拥挤陷阱非轧空 | L-007 门1+过滤标准 |
| LAB | OI/MC=68.60%，14d -98.93% 归零币，合约端是现货端 0.69 倍 | L-007 门1 |
| XPL | OI/MC=28.43%，14d -22.99% price_down_oi_down，合约端占比过高 | L-007 门1 |
| RENDER | price_down_oi_up + CVD 双负（期货 -$4.74M + 现货 -$275K），空头主导非多头建仓 | 过滤标准 |
| TLM | OI/MC=51.85%>20%(L-007门1)+OI<$10M+14d崩盘出清(price-35.64% OI-57.3%)+funding-0.726%极端负+30d mixed_flow fragile | L-007 门1 |
| ESPORTS | OI/MC=89.46%(禁区)+CVD期货-1.72M+现货-194K双出货+RSI bearish divergence+1d下降趋势+range midpoint 73%，短拥挤陷阱非轧空 | 过滤标准+L-007 门1 |
| RUNE | OI=$6.43M<$10M硬底线 + range 92.7%极度延伸 + 1d下行趋势 | 过滤标准 |
| SEI | price_down_oi_up + CVD 双负 = 空头方向，非做多候选 | 结构不干净 |

---

## 待验证（数据恢复后复核）

| Symbol | 缺失数据 | 备注 |
|--------|---------|------|
| ATLAS | perp_contract_analysis 部分 blocked | 等数据恢复后重新评估 |
| TRAC | perp 数据 blocked，3 hidden bearish divergence | 等数据恢复 |
| GLEEC | 无催化剂 + 过度延伸 | 若有新叙事再复核 |

---

## 历史（已移出）

| 移出日期 | Symbol | 原因 |
|----------|--------|------|
| 2026-07-13 | CAKE | 结构恶化：OI 14d -5.3%，期货 CVD -$1.71M，price_up_oi_down |
| 2026-07-13 | T | 平仓：L-003 触发（OI unwind + 费率回归），$0.004806 支撑翻回阻力，平本离场 |
| 2026-07-13 | KITE | 1d 下行压制 + 期货 CVD 持续为负 + flow mixed + RSI 过热，无方向性优势 |

---

## 复盘日历

| 周期 | 复盘内容 | 输出 |
|------|---------|------|
| 每日 | 盯盘筛选 vs 实际涨幅榜/跌幅榜交叉对比 | `01_Daily/YYYY-MM-DD-review.md` |
| 每周 | watchlist 留存率、移出原因分布、经验验证 | `01_Daily/YYYY-Wxx-review.md` |
| 每月 | 盲区统计、过滤标准有效性、L-006 维度权重校准 | `03_Reviews/monthly-YYYY-MM.md` |