# 做空盯盘 2026-07-19 00:30 东八区 (UTC 2026-07-18 16:30)

## 大盘定调
- Regime: selective_research_confirmed, 宏观 tailwind_expansion, 评分 76/100
- F&G: 34（恐惧）
- BTC ETF: 今日 +$132.3M, 3日 +$319.1M, 机构需求偏多
- CMC100 24h: +0.79%
- 稳定币: $277.47B
- 宏观风险: 地缘冲突负面偏压, 鸽派利率部分抵消
- 风控: 选择性研究, 杠杆 avoid_or_minimal

## 候选池
perp_scanner_candidates 扫描 100 个标的, 保留 10 个:
- new_longs_building: BANK, LAB, ALLO, PENGU, AKE, AAVE, INJ, LIT, WIF
- shorts_pressuring: OP

## L-007 安全门
- **砍**: BANK(40.2%), LAB(61.9%), ALLO(54.1%), AKE(228.5%) -- OI/市值 > 20%
- **通过**: PENGU(8.4%), AAVE(8.3%), INJ(7.7%), LIT(14.3%), WIF(17.1%), OP(12.2%)

## L-008 派发检测

| 标的 | 信号1 CVD | 信号2 OI | 信号3 费率 | 命中 |
|------|----------|----------|-----------|------|
| PENGU | aligned跌 | OI unwind -9.9% | stable_carry | 1 |
| AAVE | perp跌/spot涨 | 趋势+多拥挤(+18.9%/+40.9%) | stable_carry | 0 |
| INJ | aligned跌 | OI弱unwind -2.0% | stable_carry | 1 |
| LIT | BLOCKED | 趋势+多拥挤(+35.9%/+23.1%) | stable_carry | 0 |
| WIF | perp跌/spot涨 | 新空头建立(-7.8%/+21.6%) | stable_carry | 1 |
| OP | perp跌/spot涨+最新taker转卖 | 新空头建立(-13.1%/+1.6%) | stable_carry | 1 |

## 结论
**本轮无做空机会。** 全部候选未达 L-008 >= 3 项门槛。

## 后续关注
- WIF: new_shorts_building (price -7.8% + OI +21.6%), 若费率转正+卖盘持续可深挖
- OP: new_shorts_building (price -13.1% + OI +1.6%), 最新 taker 转卖

## Cost
daily_market_overview 1 + perp_scanner_candidates 1 + detect_spot_perp_flow_divergence 6 + analyze_open_interest_price_divergence 6 + detect_funding_rate_regime_shift 6 = 20 次

研究参考, 非交易建议。