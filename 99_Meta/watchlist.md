---
type: watchlist
updated: 2026-08-02 16:12 UTC+8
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
| ETHFI | 做多 | 8/2 16:12 刷新：现价$0.4096，OI/MC=8.27%<10%(合约端secondary)，14d price_down_oi_down(-8.6%/-13.7%)多头出清，CVD mixed(期货-$4.85M+现货+$75K)，30d flow mixed/divergent/taker 0.985 latest 1.0146(中性偏正)，4h range 14.6%(近底部)+支撑$0.3944+kline谨慎看涨但无触发形态，funding 0.0055% neutral | 4h收盘站稳$0.3944支撑+1h跟随确认+4h反转形态+量确认 | 跌破$0.3944(4h收盘) | 8/2 16:12 做多盯盘，近底部但无触发形态，继续等回踩确认 |
| LDO | 做多 | 8/2 16:12 刷新：现价$0.3264，OI/MC=11.51%>10%(合约端有影响力)，14d price_down_oi_down(-8.5%/-18.4%)多头出清+spot_selling_confirms_price_weakness(期货CVD-$3.48M+现货CVD-$2.57M)，30d flow mixed/divergent/taker 0.97 latest 0.96(仍在卖)，1h下行延续，4h range 11%(接近底部)无触发形态 | 回踩 $0.3048 支撑企稳 + spot CVD 放量 + 4h 反转形态 | 跌破 $0.3048 | 8/2 16:12 做多盯盘，30d仍在卖+1h下行延续，继续等回踩确认 |
| ADA | 做多 | 8/2 16:12 新增：现价$0.1863，OI/MC=3.18%(现货主导)，14d price_up_oi_up(+12%/+22%)多头建仓，现货CVD+$2.51M(确认走强)但期货CVD-$10.22M(perp端卖家主导)，30d flow mixed/divergent/taker 0.96偏卖 latest 1.13(转正)，4h range 97.76%(近顶)无触发形态，下方$0.17894有1.64亿清算簇(轧空目标)，L-012仅1项吸筹->砍 | 回踩 $0.1729-0.1789 支撑区间 + 4h反转形态 + 30d flow转正确认 | 跌破 $0.1658 | 8/2 16:12 做多盯盘，30d flow未确认+range贴顶，等回踩支撑再评估 |
| ATOM | 做多 | 7/31 14:23 移出：14d -17.6% price_down_oi_down 多头出清 + CVD mixed(期货-$8.71M+现货+$3.12M) + OI/MC=5.18% 合约端次要 + 1d OI aligned 空头加仓 + 1h downtrend 确认，做多信号完全缺失 | — | — | 7/31 做多盯盘，做多信号完全缺失，移出做多观察 |
| APT | 做多 | 7/31 22:30 移出：14d price_down_oi_up(-8.72%/+7.64%)空头建仓 + CVD双负(期货-$15.84M+现货-$2.30M) + 30d aligned_selling(期货-$23.8M+现货-$2.62M taker 0.9488) + 4h/1d/1h 全bearish，做多方向完全不对 | — | — | 7/31 22:30 做多盯盘，空头建仓+aligned_selling，做多信号完全缺失，移出做多观察。8/2 10:39 做空盯盘 L-010通过，移入做空观察 |
| TIA | 做多 | 7/31 22:30 移出：14d price_down_oi_down(-16%/-23.32%)多头出清 + CVD双负(期货-$17.26M+现货-$2.23M) + 30d mixed_flow/divergent/fragile(taker 0.9587 latest 0.724强卖) + 4h near lows bearish EMA，做多信号缺失 | — | — | 7/31 22:30 做多盯盘，多头出清+30d flow divergent，做多信号缺失，移出做多观察 |
| — | — | — | — | — | — |
| INJ | 做多 | 8/1 05:20 降级移出：14d price_down_oi_down(-7.41%/-10.82%)多头出清+spot_selling_confirms(期货-$31.27M+现货-$23.70M)，30d aligned_selling confirmed(期货-$30.96M+现货-$5.74M taker 0.9306)，latest taker 0.6798强卖，清算下行压力7.2倍于上方($4.41 7214万 vs $5.04 1139万)，1d bullish EMA唯一亮点但与4h/14d/30d矛盾 | — | — | 8/1 做多盯盘，14d+30d双aligned_selling+做多信号完全缺失，移出做多观察 |
| DOT | 做多 | flow mixed，未到支撑 | 回踩 $0.83 支撑区 | 跌破 $0.83 | 上次紧贴阻力 $0.8606，需等回踩 |
| APE | 做多 | 8/2 01:13 刷新移出：14d price_down_oi_down(-7.79%/-8.596%)多头出清，30d flow mixed_flow/divergent(perp CVD -$4.76M+spot CVD -$491K taker 0.978)，做多信号完全缺失，移出观察 | — | — | 8/2 做多盯盘，flow mixed/divergent+做多信号缺失，移出做多观察 |
| JASMY | 做多 | 7/19 刷新：OI $6.29M 低于 $10M 硬底线，perp_contract_analysis 判定 context-only；30d flow mixed/divergent，最新 taker 0.7434 偏卖；1d bearish EMA 压制。 | **回踩 $0.00435** 限价（支撑 $0.0043-0.0044 上方），当前 $0.00479 距 entry 9.9% | **跌破 $0.00415** | 7/19 做多盯盘，OI 太薄暂不满足入场，继续等回踩 |
| 1000PEPE | 做多 | 7/20 19:20 砍：14d price_up_oi_down 空头平仓非多头建仓，CVD双负(期货-$41.39M+现货-$3.66M)，30d flow partial(缺期货CVD)，K线/清算 blocked，weak_dark_flow 不达标 | — | — | 7/20 做多盯盘，方向不匹配+数据缺失，移出做多观察 |
| TRAC | 做多 | 7/19 22:15: spot breakout scanner 综合分0.58，RSI 69.5合理，无催化剂确认 | 突破确认+催化剂出现 | 待定 | 7/19 做多盯盘，技术面尚可但缺叙事，继续观察 |
| BCH | 做多 | 8/1 12:38 刷新：现价$211.01，OI/MC=2.85%(OI=$120.58M)，14d price_down_oi_up(-3.798%/+1.026%)空头建仓，14d CVD mixed(期货-$18.57M+现货+$2.61M)，30d spot_absorption/early_accumulation(期货-$35.62M+现货+$14.20M taker 1.1532)亮点✅，funding 0.0018% neutral，1h未确认，清算下行dominant，4h neutral | 4h收盘站稳$195.58支撑+14d空头出清反转+4h bullish反转形态+量确认 | 跌破$195.58 | 8/1 12:38 做多盯盘，30d现货吸筹亮点但14d空头建仓方向矛盾，等反转 |
| 1000SHIB | 做多 | 7/26 12:25 刷新：14d +25.1% OI+86.22% OI膨胀3.4x价格，4h CVD 期货-11.79M vs 现货+7.95M 背离，OI/MC=1.39%，30d flow partial(缺期货CVD，spot taker 1.0333)，费率 -0.0138%，K线+清算cluster blocked，1h OI+80%未确认 | 回踩支撑+spot CVD放量+4h反转形态确认 | 待定 | 7/26 做多盯盘，OI膨胀过快+期货CVD背离+K线/清算簇blocked，等回踩不追 |
| EUL | 做多 | 8/2 11:12 刷新：现价$1.6254，OI/MC=35.18%>20%警惕。14d price_up_oi_up(+69.77%/OI+652.6%)多头建仓，OI膨胀9.3x价格。30d aligned_buying confirmed✅(perp CVD+$3.89M+spot CVD+$7.61M双正，spot taker 1.0621偏买，latest 1.1418强买)。funding -0.2423% extreme_negative(空头疯狂付钱，但spot-premium funding capture风险)。L-012 4/5吸筹通过(费率中性因extreme_negative含陷阱风险)。L-011 0/5项安全。4h range midpoint 34.12%无触发形态，1h不确认。清算簇数据不可用。防御日立场selective_research杠杆avoid/minimal。 | 回踩$1.416支撑区+4h反转形态+量确认+1h跟随确认+费率正常化 | 跌破$1.416(4h收盘) | 8/2 11:12 做多盯盘，L-012通过+L-011安全但防御日+OI/MC>20%+4h无形态+funding trap+1h不确认，继续等回踩。杠杆≤2x |
| THQ | 做多 | 7/27 08:33 新增：spot突破scanner第1(综合0.70，narrative 7)，催化剂真实(AI/机构收益叙事+CEO 7/30 Stanford BASS tokenized markets panel)，24h+31.94%/vol+1191%/RSI 42→80.76过热，但 perp_contract_analysis blocked(OI缺失)+spot_perp_flow blocked(spot taker缺失)+清算簇blocked(数据严重降级)，4h range 65.72%midpoint无形态+1d downtrend range 11.26%，现价$0.0134 | 数据恢复后复核+回踩$0.0132支撑企稳+4h站上EMA+反转形态+量确认 | 跌破$0.0122 | 7/27 做多盯盘,突破technical强+催化剂真实但perp/flow数据严重降级+RSI过热，等数据恢复不追 |
| ADA | 做多 | 7/26 12:25 刷新：14d +0.6% OI+14.01% OI膨胀23x价格，4h CVD 期货-35.04M vs 现货+3.41M 背离，OI/MC=2.84%，30d aligned_selling(期货-30.36M+现货-18.80M，taker 0.9487偏卖)，费率 -0.0041%，清算热力图偏上，K线+清算cluster blocked | 14d/30d方向矛盾需等30d卖压缓解+14d多头建仓确认 | 跌破14d低点 | 7/26 做多盯盘，14d/30d矛盾+K线/清算簇blocked切，暂不纳入深挖 |
| BOME | 做多 | 7/26 16:10 刷新：perp第4(OI+128.5%)，但 OI=$8.96M<$10M硬底线 context-only + OI/MC=24.60%>20%禁区，14d price_up_oi_up，30d mixed_flow/divergent/fragile(perp CVD-$2.72M+spot CVD-$27万)，费率-0.0398%，4h Shooting Star 顶部反转+range 95.9%极度延伸，清算cluster blocked | OI过$10M+OI/MC回落<20%+回踩$0.0004支撑区+4h反转形态 | 跌破$0.0004 | 7/26 做多盯盘，OI太薄+OI/MC禁区+顶部Shooting Star+过度延伸，不追高 |
| ENS | 做多 | 7/27 06:34 刷新：perp trend tier(anomaly 85)，OI=$9.41M<$10M硬底线 context-only，OI/MC=4.98%✅，14d price_up_oi_up(+14.66%/OI+45.34%) but 期货CVD-$2.50M vs 现货+$16K背离(passive_spot_bid_absorption)，费率+0.0082%中性，30d flow mixed/fragile/divergent(perp CVD-$3.27M+spot CVD+$491K，taker 1.0341弱偏买)，4h range 70.28% midpoint bearish EMA无形态+1d downtrend range 8.7%，清算簇blocked | OI过$10M+4h站上EMA50+bullish反转形态 | 跌破$4.24 | 7/27 做多盯盘，OI太薄+期货CVD背离+4h无形态range中位，等结构反转 |
| RUNE | 做多 | 7/27 12:33 刷新：perp scanner第4(anomaly 85,OI 24h+39.41%双共振)，OI=$5.56M<$10M硬底线 context-only，OI/MC=3.77%✅，14d price_up_oi_up(+7.56%/OI+42%)spot_buying_confirms(futures CVD+492K/spot CVD+299K双正)方向对，费率+0.011%中性，30d flow mixed/fragile/divergent(perp CVD-709K+spot CVD-209K双负，spot taker 0.9854偏卖 latest 0.9347)，4h range 61.3%midpoint无形态EMA mixed，1h range 97.7%贴顶追高风险，清算簇blocked，支撑$0.4264(4h+1d共振89分)/$0.4193 | 回踩$0.4264/$0.4193支撑(4h+1d共振)放量企稳+4h反转形态 或 OI过$10M放量收上$0.4361阻力 | 跌破$0.4193(4h收盘) | 7/27 12:33 做多盯盘，14d方向对但OI太薄+30d flow mixed偏卖+1h贴顶+无形态，等回踩不追高 |
| KAS | 做多 | 7/27 10:33 新增：perp trend tier(anomaly 91.32,OI 24h+15.43%)+daily点名，OI=$8.55M<$10M硬底线 context-only，OI/MC=1.06%极薄，14d price_up_oi_up(+3.09%/OI+15.53%)but futures CVD-170K+spot CVD-322K双负=passive_spot_bid_absorption，费率+0.0051%中性，30d flow blocked(spot taker缺失)，4h range 86.8%贴阻力$0.0292 EMA mixed，1d downtrend range 17.7%，1h range 99.8%贴顶，清算簇blocked | 回踩$0.0282/$0.0275支撑(4h+1d共振)企稳+4h反转形态+30d flow恢复转aligned_buying | 跌破$0.0275 | 7/27 10:33 做多盯盘，OI太薄+14d CVD双负+1d下行+贴阻力，等回踩不追高 |
| PIEVERSE | 做多 | 7/26 23:33 新增：spot突破scanner第1(综合0.66，vol+1439%)，催化剂真实(Kimi K3模型集成+KuCoin Web3推广$1.6万空投，AI基础设施叙事7/10)，perp OI/MC=11.18%，14d price_up_oi_up(+6.5%/OI+16.83%)+futures CVD+4.05M/spot CVD+1.09M spot_buying_confirms✅，费率+0.00196%中性，但30d flow blocked(spot taker缺失)+1d OI对立-13.83%+4h无形态range 67%+清算簇数据缺失，突破scanner自评建议等回踩+社区有短期派发风险讨论 | 回踩$0.7085/$0.6970支撑企稳+4h反转形态+量确认 | 跌破$0.6970 | 7/26 23:33 做多盯盘，现货确认+真实催化剂但range偏中上+30d flow数据缺失，不追等回踩 |
| DIA | 做多 | 7/26 16:37 新增：spot突破leader(综合0.68)，14d +35.52%/RSI 90.43 极度过热，OI=$3.77M<$10M硬底线 context-only + OI/MC=22.77%>20%禁区，14d price_up_oi_up but OI+308.3%膨胀8.7x价格，期货CVD-$990K vs 现货+$67K，30d mixed_flow/divergent/fragile(taker 0.992偏卖)，4h range midpoint无形态+1d downtrend，清算簇blocked。催化剂真实(RWA ST0x Summer上线) | 回踩$0.11-0.13支撑+OI过$10M+OI/MC回落<20%+4h反转形态 | 跌破$0.11 | 7/26 做多盯盘，催化剂真实但过度延伸+OI膨胀+OI/MC禁区+OI太薄，不追高等回踩 |
| VULT | 做多 | 7/26 22:33 新增：spot突破scanner第2(综合0.72)，RSI 70健康+vol+4801%+催化剂真实(自托管钱包安全更新)，但 perp_contract_analysis blocked(数据缺失)+spot_perp_flow blocked(spot taker缺失)+清算簇blocked，4h downtrend bearish EMA无形态，1d downtrend，现价$0.0916 | 数据恢复后复核+回踩$0.0888支撑+4h站上EMA50+反转形态 | 跌破$0.0866 | 7/26 做多盯盘，突破technical强但perp/flow数据严重降级+4h结构bearish，等数据恢复不追 |
| — | — | — | — | — | — |
| ESP | 做多 | 7/27 05:33 刷新：perp scanner第2(OI 24h+281.8%)，但 14d +71.18%过度延伸+OI +307.7%极度膨胀，**OI/MC=23.23%>20%禁区**，费率-0.1678% extreme_negative(spot-premium费率收割风险)，4h range 98.08%贴顶无触发形态+近端支撑在下方35%(止损空间失控)，30d flow mixed_flow/fragile/divergent(perp CVD-$3.29M vs spot CVD+$817K，taker 1.034弱偏买)，清算簇blocked | 深度回调到$0.07支撑区+OI/MC回落<20%+费率回归+4h反转形态 | 跌破$0.071 | 7/27 做多盯盘，过度延伸+OI/MC禁区+range贴顶，不追高，优先级低 |
| VULT | 做多 | 7/27 05:33 刷新：spot突破leader(narrative 8/催化剂真实=自托管钱包更新+THORChain集成)，RSI 35→74 rising，vol 5.8x，但 perp_contract_analysis blocked+spot_perp_flow blocked+清算簇blocked(数据严重降级)，4h range-bound bearish EMA 84%贴阻力$0.0919+1d downtrend，现价$0.0934 | 数据恢复后复核+回踩$0.0863支撑+4h站上EMA50+反转形态 | 跌破$0.0846 | 7/27 做多盯盘，突破technical强+催化剂真实但perp/flow数据严重降级+4h结构bearish贴阻力，等数据恢复不追 |
| JTO | 做多 | 7/27 07:32 刷新：perp scanner第3(trend supported)，OI/MC=7.99%<10%合约端弱，14d price_down_oi_down(-7.14%/-3.11%)多头出清非轧空，30d aligned_selling(perp CVD-$19.31M+spot CVD-$4.80M双负同向 spot taker 0.945偏卖)方向偏空，4h neutral range 32%无形态+bearish EMA，1h downtrend，近端支撑$0.5679阻力$0.5844，清算簇blocked | 30d转aligned_buying+4h站上$0.5844阻力+bullish反转形态+量确认 | 跌破$0.5679 | 7/27 做多盯盘，30d aligned_selling方向偏空+做多信号缺失，等flow转向 |
| TRX | 做多 | 8/2 07:14 刷新：现价$0.3277，30d aligned_buying confirmed(spot taker 1.0988/latest 1.3553)✅，4h range中点50.6%无形态触发，下单簿balanced_two_way(ask_heavy大单偏斜但总体balanced)，清算上下均衡。1d OI-16.65%继续对立，1h不确认。 | 回踩$0.3226支撑+4h反转形态确认+volume确认 | 跌破$0.3170(支撑下方) | 8/2 做多盯盘，aligned_buying仍在但4h无触发形态+range中点，继续等回踩。Entry$0.3230/Stop$0.3170/T1$0.3322/T2$0.3373/R/R 2.1:1 |
| GEOD | 做多 | 7/27 18:33 新增：daily点名+spot突破backup(综合0.54)，催化剂真实(MEXC今日上永续+DePIN收入回购叙事+CoinGecko trending)，4h Inside Bar多头突破(量+波动确认score 0.4，1d uptrend+1h uptrend对齐方向对)，但 perp_contract_analysis blocked + spot_perp_flow blocked(spot taker缺失) + 清算簇blocked(数据严重降级)，4h range 97.18%贴顶追高风险，现价~$0.23 | 数据恢复后复核+回踩$0.22-0.225支撑企稳+4h站稳突破区+量确认 | 跌破$0.22 | 7/27 做多盯盘，催化剂+技术突破强但perp/flow数据严重降级+4h贴顶，等数据恢复不追高 |
| SAFE | 做多 | 7/27 07:32 刷新：spot突破#2(综合0.70/RSI 77.9)，OI=$3.34M<$10M硬底线context-only，14d price_down_oi_up(-9.39%/+20.41%)空头建仓，spot_perp_flow blocked(spot taker缺失)，4h+1d均bearish EMA downtrend+1d range仅6.12%接近底部，但4h有hidden bullish背离(OBV 100%+MACD 39%)+1h bullish待确认，近端支撑$0.0873阻力$0.0962 | flow数据恢复+OI过$10M+4h站上EMA50+bullish背离领先价格确认+回踩$0.0873企稳 | 跌破$0.0784 | 7/27 做多盯盘，数据降级+OI太薄+主趋势bearish但hidden背离亮点保留观察 |
| APE | 做多 | 7/27 23:33 新增：perp scanner第1(anomaly 100)，现价$0.158，OI/MC=7.81%<10%(合约端secondary现货主导)，14d price_up_oi_up方向对+spot_buying_confirms(现货CVD+$378K)✅，费率+0.0057%mild_positive，但30d flow mixed/divergent/fragile(perp CVD-$4.85M+spot CVD-$649K双负，现货taker 0.9768偏卖)矛盾，4h range 94.6% neutral无形态触发，1d仅区间33.5%中位，清算簇blocked，支撑$0.1526/$0.1471阻力$0.1545(近) | 回踩$0.1526/$0.1471(4h支撑)放量企稳+4h反转形态+30d flow转aligned_buying | 跌破$0.1471 | 7/27 23:33 做多盯盘，14d方向对但30d flow矛盾+4h无触发形态+range中上位追高R/R差，等回踩 |
| FARM | 做多 | 7/27 23:33 新增：spot突破leader(综合0.62/narrative 7)，催化剂真实(WETH Autopilot on Base TVL 60d+50.7%)，现价$6.256，4h uptrend bullish EMA(price+21.3% EMA50)，但RSI 80.08过热极度延伸，perp_contract_analysis blocked+spot_perp_flow blocked(数据严重降级)，1d bearish EMA/sideways，4h range 82.6%近高点，最近支撑$5.40(-13.6%)远，清算簇blocked | 数据恢复后复核+回踩$5.40-5.55支撑企稳+4h站稳突破区+量确认 | 跌破$5.40 | 7/27 23:33 做多盯盘，催化剂真实但数据严重降级+RSI过热+近高点追高，不追等数据恢复 |
| STRK | 做多 | 7/28 18:35 刷新：14d flow 逆转 price_down_oi_up(-3.37%/+31.11%)空头建仓(7/28 05:36 仍是 spot_buying_confirms 现已恶化)，CVD mixed(期货-378K vs 现货+403K)，4h range 43.5% 中点无形态，1d downtrend bearish EMA，funding 0.0038% neutral，OI/MC=5.77% ✅ | 等 flow 恢复 price_up_oi_up+spot_buying_confirms + 1d 反转站上 EMA50 + 4h 反转形态 | 跌破 $0.0285 | 7/28 18:35 做多盯盘，flow 逆转做多信号恶化，降级为等 flow 恢复 |
| PENDLE | 做多 | 7/28 23:34 刷新：14d price_down_oi_up(-1.49%/+10.43%)空头建仓 + CVD双负(期货-$6.14M+现货-$815K) + 30d flow mixed/divergent(taker 0.9598偏卖) + hidden bearish背离(RSI/MACD)，OI/MC=8.76%<10%合约端次要，funding 0.0054% mild_positive，4h range底部 near $1.45支撑，1h bearish延续，清算簇blocked | 站稳$1.4436支撑+4h反转形态+volume确认+14d flow转price_up_oi_up+spot_buying_confirms | 跌破$1.4436(4h收盘) | 7/28 23:34 做多盯盘，14d空头建仓+30d flow偏卖，做多方向不对需要等flow逆转，range底部等形态确认不抄底 |
| COTI | 做多 | 7/29 23:35 刷新：现价$0.01685，14d +118.3% OI+1248% 极度延伸，**OI/MC=47.59%>20%禁区**(合约端0.48倍现货，庄家控场)，14d spot_buying_confirms(期货CVD-$3.04M vs 现货CVD+$1.19M)，30d flow mixed/divergent/fragile(期货CVD-$2.60M+现货CVD+$373K taker 1.0122近乎平衡)，费率-0.0524%极端负+1h结算=spot-premium funding capture陷阱，4h range midpoint无触发形态+1d downtrend bearish EMA，近端支撑$0.0078(下方54%止损空间失控)，清算簇downside dominant | OI/MC回落<20%+费率正常化+4h反转形态+回踩支撑 | 待定 | 7/29 23:35 做多盯盘，OI/MC禁区+过度延伸+funding trap+1d结构差，勿碰 |
| LA | 做多 | 7/29 11:40 新增：perp scanner secondary(bullish bias+spot confirmed)，现价$0.0648，14d +13.54% OI +252.7% price_up_oi_up，但 OI/MC=93.43%>20%禁区（合约端0.93x现货端，庄家控场），30d flow mixed/divergent（perp CVD -$19.21M + spot CVD -$547K，taker 0.9878偏卖）非aligned_buying，Funding -1.5149% extreme_negative（spot-premium funding capture陷阱），4h uptrend回踩25%range但1d bearish EMA冲突+1h无确认+无触发形态，清算簇blocked，perp分析警告"Do not upgrade to bullish squeeze read" | OI/MC回落<20% + 30d flow转aligned_buying + 4h反转形态确认 + funding trap解除 | 待定 | 7/29 做多盯盘，OI/MC禁区+flow非aligned_buying+funding trap+1d结构冲突，见庄家控盘信号远离，等条件全部满足才考虑 |
| UAI | 做多 | 7/30 11:36 刷新：现价$0.4853，OI/MC=15.74%>10%合约端有影响力，14d price+30.35% OI+151.9%(OI膨胀5.0x价格)过度延伸，期货CVD+$4.52M vs 现货CVD-$294.71K背离(spot_selling_absorbed_by_perp_buying非纯净aligned_buying)，费率+0.0139% mild_positive，4h range 98.2%贴顶无形态 trigger，1d uptrend 97.5%贴顶，30d flow BLOCKED，清算downside dominant($0.4505)，支撑$0.4215(-13.3%)。4砍点叠加：CVD背离+flow blocked+4h贴顶+OI过度膨胀 | 30d flow恢复+回踩$0.4215支撑+4h反转形态+OI/MC回落<10% | 跌破$0.4215 | 7/30 做多盯盘，CVD背离+flow blocked+4h贴顶+OI过度膨胀，4砍点叠加，等数据恢复+回踩，优先级低 |
| CXMT | 做多 | 7/30 14:33 刷新：现价$7.135，OI=$92.93M，OI/MC缺失，14d price+4.83% OI+269%极度膨胀(OI膨胀55.7x价格)，1d OI+311.8%持续膨胀，Funding -0.394% extreme_negative(8h结算short crowding)，14d期货CVD+$336K偏买但现货CVD缺失，30d flow BLOCKED，4h 无形态(17根K线不足)，liquidations downside dominant(压力$7.03)，支撑$7.03阻力$7.35 | 30d flow恢复+现货CVD恢复+回踩$7.03支撑企稳+4h反转形态 | 跌破$7.03 | 7/30 做多盯盘，3重数据缺失+OI极度膨胀55.7x+funding extreme_negative+防御日，不追等数据恢复 |
| EPIC | 做多 | 7/30 14:33 新增：perp scanner Trend Supported(OI+20.68% spot confirmed)，深挖发现 OI/MC=45.58%>20%🚨禁区，14d +93.54%过度延伸，14d CVD spot_buying_confirms(期货+$1.18M+现货+$1.45M)✅，但30d flow divergent(perp CVD -$11.66M vs spot CVD +$157.8K，taker 1.003)，4h range 95.6%贴顶+Morning Star无volume确认，清算 downside dominant，现价$0.857 | OI/MC回落<20%+30d flow转aligned_buying+回踩$0.46支撑(4h high strength)+4h反转形态+volume确认 | 跌破$0.46(4h收盘) | 7/30 做多盯盘，OI/MC禁区+过度延伸+30d flow背离+4h贴顶 4砍点叠加，等深度回调 |

## 当前观察（做空方向 · 等反弹到阻力）

| Symbol | 方向 | 当前问题 | 触发条件 | 止损失效位 | 备注 |
|--------|------|---------|---------|-----------|------|
| SUI | 做空 | 4h Evening Star，CVD 双负(spot_selling)，daily bearish EMA，range 47% | 反弹到 $0.75 阻力区受阻 | 突破 $0.75 | 7/18 确认，CVD 双负支持做空，等反弹 |
| RAVE | 做空 | price_up_oi_down（空头平仓驱动），range 67.8% | 反弹到 $0.307-0.331 阻力区 | 突破 $0.331 | 方向对但未到阻力，做空铁律不追 |
| SNDK | 做空 | price_down_oi_up（空头加仓），但已跌距阻力 23% | 反弹到 $1468-1508 区域 | 突破 $1508 | spot 数据缺失，等反弹 |
| DYDX | 做空 | 7/20 12:20 刷新：14d price_down_oi_up(-5.64%/+13.28%)空头加仓，30d CVD双负(期货-$19.04M+现货-$2.57M)spot_selling_confirms，taker 0.9506偏卖 latest 1.0587偏买，4h range-bound bearish EMA hidden bullish MACD背离，OI/MC=3.06%，support $0.1187 resistance $0.1252 | 反弹到 $0.1252-0.1276 阻力区 | 突破 $0.1276 | 7/20 做多盯盘，空头方向确认但hidden bullish背离需关注，继续等反弹 |
| TIA | 做空 | 7/20 刷新：安全门通过，OI/MC=7.74%，30d long_liquidation(price -3.18%, OI -0.65%)，CVD双负，费率 stable_carry，派发 0/10 项 | 反弹到 $0.39-0.40 阻力+派发≥3项 | 突破 $0.40 | 7/20 做空盯盘，多头出清非派发，砍 |
| PENGU | 做空 | 7/20 刷新：安全门通过，OI/MC=8.17%，30d new_shorts_building(price -9.75%, OI +7.10%)空头建仓，CVD双负，费率 stable_carry，派发 0/10 项 | 反弹到阻力+派发≥3项 | 待定 | 7/20 做空盯盘，空头加仓方向对但非派发，砍 |
| WLD | 做空 | 8/2 12:38 刷新：安全门通过 OI/MC=11.53%，门7 balanced_two_way bid_heavy(买墙$603万>卖墙$396万)。14d price_down_oi_down(-15.02%/-15.79%)多头出清，30d aligned_selling(perp -$190.5M+spot -$4.87M)。L-008 0/3项，L-010条件②不满足(14d多头出清非空头加仓)。4h Bullish Engulfing反弹信号(0.7分)+RSI 54.7中性。已跌27%接近跌透。砍。 | — | — | 8/2 做空盯盘，多头出清+反弹信号+bid_heavy护盘，砍 |
| VVV | 做空 | 7/26 17:45 刷新：安全门通过 OI/MC=4.77%，14d price_up_oi_up(+36.5%)多头建仓，30d flow blocked(spot taker缺失)，OI div=late_long_crowding(价+6.13% OI+18.33%)多头拥挤非派发，费率stable_carry，orderbook balanced/ask_heavy，派发0/3项 | — | — | 7/26 做空盯盘，多头拥挤非派发 → 砍 |
| 1000PEPE | 做空 | 7/26 17:45 刷新：安全门通过 OI/MC=9.04%，14d price_up_oi_up(+6.6%)passive_spot_bid_absorption转多头方向，费率mild_positive | — | — | 7/26 做空盯盘，方向转多头 → 砍 |
| DOT | 做空 | 7/27 21:38 刷新：安全门通过 OI/MC=4.50%(合约端secondary)。14d price_down_oi_up(-3.73%/+0.25%)空头加仓，30d new_shorts_building(价-0.79%/OI+2.29%)新空建仓非高位unwind，flow mixed/fragile/divergent双负同向(perp-$24.6M+spot-$3.85M taker 0.9525 latest 1.1571转买)，费率stable_carry，门7 bid_heavy买墙$1.8M>卖墙$1.2M买方防守，派发0/3项。8/1 21:38 刷新确认门7 bid_heavy+30d flow divergent，砍。 | — | — | 8/1 21:38 做空盯盘，门7 bid_heavy买方护盘，砍 |
| FIL | 做空 | 7/27 01:40 刷新：安全门通过 OI/MC=10.75%(临界)，14d price_down_oi_down多头出清(-3.55%/-21.38%)，30d short_covering(价+0.03% OI-6.07%)空头回补，flow mixed/divergent双负同向(perp-$50.30M+spot-$2.50M aligned selling非背离 taker 0.9665)，费率stable_carry no flip，orderbook balanced/ask_heavy(卖墙$264万>买墙$186万)，派发0/3项 | 空头回补方向转中性偏多，不触发 | — | 7/27 做空盯盘，空头回补非派发+方向转中性 → 砍 |
| AAVE | 做空 | 7/26 19:37 刷新：安全门通过 OI/MC=7.86%，14d price_down_oi_down多头出清，30d short_covering(价+0.85% OI-22.53%)空头回补，flow perp CVD-$58.71M vs spot CVD+$8.22M现货吸筹，费率stable_carry，派发0/3项 | 方向已转中性偏多(空头回补+现货吸筹)不触发 | — | 7/26 做空盯盘，空头回补+现货吸筹 → 砍 |
| ETHFI | 做空 | 7/27 03:38 刷新：OI/MC=8.72%，14d price_down_oi_up但30d trend_confirmation/late_long_crowding(价+16.4% OI+50.64%)多头拥挤，flow mixed/divergent双负偏卖，费率stable_carry微正crowded_longs，orderbook balanced/ask_heavy，派发0/3项 | 方向偏多头，不触发 | — | 7/27 做空盯盘，多头趋势拥挤方向偏多，砍 |
| WLFI | 做空 | 8/2 11:40 刷新：L-010三条件通过但range 12.8%<20%铁律砍。14d price_down_oi_up(-1.90%/+14.25%)空头加仓，30d aligned_selling(perp-$12.43M+spot-$7.10M)持续，订单簿ask_heavy(卖墙$5.80M>买墙$3.63M)，费率0.0055%持空收钱。但4h range仅12.8%<20%，价格已跌到区间底部，做空空间有限。 | 反弹到区间中位(range>20%)+4h反转形态确认阻力位 | 突破$0.0570 | 8/2 11:40 做空盯盘，range 12.8%<20%铁律砍，等反弹到20%+再考虑 |
| RENDER | 做空 | 8/2 11:40 刷新：门7 bid_support砍。14d price_down_oi_down(-7.44%/-20.45%)多头出清，30d spot_selling_confirms(perp-$6.19M+spot-$2.21M)，1h确认下行延续，订单簿bid_support(bid/ask=1.335, 买墙$140K>卖墙$0, crowded_shorts有轧空风险)。做空路径不成立。 | — | — | 8/2 做空盯盘，门7 bid_support买方护盘+多头出清，砍 |
| ETC | 做空 | 7/31 09:38 刷新：安全门通过 OI/MC=3.08%，门7 balanced/bid_heavy(买墙$2.95M>卖墙$1.84M)。14d price_down_oi_up(-1.82%/+1.28%)空头加仓，30d CVD双负(期货-$16.7M+现货-$0.4M taker 0.980)。L-010三条件满足但辅助不通过(门7 bid_heavy)。砍。 | — | — | 7/31 做空盯盘，L-010辅助门7 bid_heavy买方护盘，砍 |
| ONDO | 做空 | 7/20 05:00 新增：安全门全通过(门3 Top10=70.3%⚠含交易所钱包待扣)，OI/MC=4.46%。30d new_shorts_building(price -2.19%, OI +34.92%)空头建仓，CVD mixed_flow divergent(perp -$58.73M + spot +$86K)，费率 stable_carry。派发 1/10 项(CVD背离)不足门槛。流动性 moderate_decay(-17.71%)。 | 反弹到阻力+CVD背离+OI unwind+派发≥3项 | 待定 | 7/20 做空盯盘，方向偏空但派发不足，保留观察 |
| BEAT | 做空 | 7/20 15:08 做空盯盘刷新：安全门全通过，30d short_covering(price+38.45% OI-34.78%)空头回补反弹，派发 0/3 项。 | 方向矛盾，不触发 | — | 7/20 做空盯盘，空头回补非派发，砍 |
| FIL | 做空 | 7/25 22:12 刷新：安全门通过 OI/MC=10.85%，派发1/3项(14d CVD双负同向非背离，30d long_unwind 非派发，费率 carry_normalization sign_flip) | 反弹到阻力+派发≥3 | 待定 | 7/25 做空盯盘，派发 1/3 项不足 → 砍 |
| JUP | 做空 | 7/20 14:05 刷新：安全门通过，OI/MC=3.68%，14d price_down_oi_down 多头出清+CVD双负，30d long_liquidation(price -6.94% OI -2.36%)，流动性 moderate_decay(-28.03%)，费率 stable_carry，派发 0/3 项。 | 反弹到阻力+派发≥3项 | 待定 | 7/20 做空盯盘，多头出清非派发，砍 |
| JTO | 做空 | 7/26 19:37 刷新：OI/MC=8.16%，14d price_down_oi_up空头建仓，30d long_liquidation(价-26.42% OI-13.03%)多头割肉已跌26%，flow aligned_selling confirmed(perp CVD-$19.16M+spot CVD-$4.80M双负同向 taker 0.9448)，费率stable_carry，派发0/3项 | 追空空间有限，不触发 | — | 7/26 做空盯盘，多头割肉非派发+已跌26%接近超卖，砍 |
| 1000BONK | 做空 | 7/27 07:38 刷新：安全门通过(门7大单/费率数据fetch_failed)，OI/MC≈10.8%。14d price_down_oi_up(-20.61%/+5.23%)空头建仓，30d new_shorts_building(价-26.24%/OI+30.93%)，CVD partial(perp缺+spot+$2.24M现货吸筹)，费率 carry_normalization，orderbook balanced bid/ask0.994，已跌26%接近超卖。派发 0/3 项。 | 反弹到阻力+CVD转背离+OI unwind+派发≥3项(注意已跌透) | 待定 | 7/27 07:38 做空盯盘，new_shorts_building非派发+现货吸筹+已跌透风险，保留观察 |
| OP | 做空 | 7/27 07:38 刷新：安全门通过 OI/MC=11.91%，门7 balanced/bid_heavy(买墙$168万>卖墙$118万,bid/ask 1.201)。14d price_down_oi_up(-4.23%/+7.54%)空头建仓，30d new_shorts_building(价-10.13%/OI+4.58%)新空拥挤，CVD mixed/divergent但现货吸筹(perp-$13.34M+spot+$1.45M taker 1.0342)，费率 stable_carry crowded_longs。派发 0/3 项。 | 反弹到$0.0951-0.0962阻力+CVD转背离+OI转unwind+派发≥3项 | 突破$0.0962 | 7/27 07:38 做空盯盘，新空拥挤非派发+现货吸筹方向存疑，保留观察 |
| ARB | 做空 | 7/31 09:38 刷新：安全门通过 OI/MC=8.02%，门7 balanced。14d price_down_oi_down(-11.73%/-7.04%)多头出清，30d CVD双负(期货-$17.8M+现货-$2.8M taker 0.969)，1d OI 对立(+16.08%)。L-008派发0/3项，L-010不满足。砍。 | — | — | 7/31 做空盯盘，多头出清+1d OI 对立，砍 |
| WLFI | 做空 | 8/2 11:40 刷新：L-010三条件通过但range 12.8%<20%铁律砍。14d price_down_oi_up(-1.90%/+14.25%)空头加仓，30d aligned_selling(perp-$12.43M+spot-$7.10M)持续，订单簿ask_heavy(卖墙$5.80M>买墙$3.63M)，费率0.0055%持空收钱。但4h range仅12.8%<20%，价格已跌到区间底部，做空空间有限。 | 反弹到区间中位(range>20%)+4h反转形态确认阻力位 | 突破$0.0570 | 8/2 11:40 做空盯盘，range 12.8%<20%铁律砍，等反弹到20%+再考虑 |
| APT | 做空 | 8/2 15:37 刷新：门7 bid_support砍。14d price_down_oi_up(-5.49%/+7.78%)空头加仓，30d aligned_selling(perp-$23.3M+spot-$2.7M)均支持做空，但门7 bid_to_ask=1.428 买墙$85.7万>卖墙$60.9万买方护盘。L-010不成立。 | — | — | 8/2 15:37 做空盯盘，bid_support买方护盘，砍 |
| OP | 做空 | 7/28 15:40 新增：安全门全通过 OI/MC=11.26%(警惕)。8/1 21:38 刷新：门7 bid_heavy(买墙$1.04M>卖墙$603K)+30d flow mixed/divergent(perp CVD-$14M+spot CVD+$867K背离非aligned_selling)+14d price_down_oi_down(-10.5%/-11.62%)多头出清。L-010条件③不满足(30d CVD非aligned_selling)。砍。 | — | — | 8/1 21:38 做空盯盘，门7 bid_heavy+30d flow divergent，砍 |
| FIL | 做空 | 8/1 23:34 刷新：安全门全过(OI/MC=10.81% 门7 balanced_two_way 门3 20.70%安全)。14d price_down_oi_down(-5.21%/-20.11%)多头出清非空头加仓，30d flow mixed/divergent非aligned_selling，funding stable_carry。L-008 0/3项(OI/price long_liquidation非高位派发+flow mixed非CVD背离+funding stable_carry无sign_flip)。L-010条件②不满足(14d price_down_oi_down非空头加仓)+条件③不满足(30d mixed_flow/divergent非aligned_selling)。4h neutral无形态+ADX 16.7弱趋势。砍。 | — | — | 8/1 23:34 做空盯盘，多头出清+L-008 0/3+L-010条件②③不满足 → 砍 |
| OP | 做空 | 7/28 16:40 刷新：门7 bid_support 买方防守(本轮砍) | — | — | 7/28 做空盯盘，8/1确认门7 bid_heavy → 砍 |
| WLFI | 做空 | 7/28 15:40 刷新：安全门全通过 OI/MC=8.30%，门7 balanced_two_way，14d price_down_oi_up 空头建仓，30d new_shorts_building，flow aligned_selling。派发0/3项。 | 反弹到$0.05621阻力(上方清算簇)+派发>=3项 | 突破$0.05621 | 7/28 做空盯盘，安全门全过但派发0/3项，保留观察等反弹 |
| ENA | 做空 | 7/28 16:40 砍：派发0/3项(trend_confirmation late_long_crowding 30d价+8.82%+OI+4.55%多头拥挤)，B档基本面币，flow aligned_selling双负，费率stable_carry。方向偏多→砍 | — | — | 7/28 做空盯盘，多头拥挤非派发 → 砍 |
| WLD | 做空 | 7/28 16:40 砍：派发0/3项(30d long_liquidation价-27.57%+OI-19.38%多头割肉出清)，14d price_down_oi_down多头出清，已跌27%接近跌透，费率carry_normalization。做空铁律range<20%→砍 | — | — | 7/28 做空盯盘，多头割肉+已跌透 → 砍 |

---

## 隐私币赛道（独立监控）

> 清单见 `99_Meta/privacy-coins.md`，每轮盯盘自动纳入 universe。

| Symbol | 最新状态 | 触发条件 | 止损失效位 | 备注 |
|--------|---------|---------|-----------|------|
| ZEC | 8/1 12:38: 未进 perp/spot scanner 候选池，24h+3.69%为隐私币最佳 | 突破 MA20 + 量放大 1.5x | — | 8/1 12:38 做多盯盘，无板块催化 |
| XMR | 8/1 12:38: 未进 perp/spot scanner 候选池，24h+2.15% | 突破 MA20 + 量放大 1.5x | — | 8/1 12:38 做多盯盘，无板块催化 |
| DASH | 8/1 12:38: 未进 perp/spot scanner 候选池，量/OI 信号不足 | 突破 MA20 + 量放大 1.5x | — | 8/1 12:38 做多盯盘，无板块催化 |
| ROSE | 8/1 12:38: 未进 perp/spot scanner 候选池，量/OI 信号不足 | 突破 MA20 + 量放大 1.5x | — | 8/1 12:38 做多盯盘，量/OI 信号不足 |
| SCRT | 8/1 12:38: 未进 perp/spot scanner 候选池，量/OI 信号不足 | 突破 MA20 + 量放大 1.5x | — | 8/1 12:38 做多盯盘，量/OI 信号不足 |
| ZEN | 8/1 12:38: 未进 perp/spot scanner 候选池，量/OI 信号不足 | 突破 MA20 + 量放大 1.5x | — | 8/1 12:38 做多盯盘，量/OI 信号不足 |
| NYM | 8/1 12:38: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 仅现货监控 |
| BEAM | 8/1 12:38: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 仅现货监控 |
| ARRR | 8/1 12:38: 未进 scanner 候选池 | 突破 MA20 + 量放大 1.5x | — | 仅现货监控 |
| MANTA | 8/1 12:38: 未进 scanner 候选池，量/OI 信号不足 | 突破 MA20 + 量放大 1.5x | — | 8/1 12:38 做多盯盘，量/OI 信号不足 |
| ALEO | 8/1 12:38: 未进 scanner 候选池，量/OI 信号不足 | 突破 MA20 + 量放大 1.5x | — | 8/1 12:38 做多盯盘，量/OI 信号不足 |

---

## 黑名单（已砍 · 勿碰）

| Symbol | 砍掉原因 | 对应经验 |
|--------|---------|---------|
| 1000RATS | 8/2 13:13 做多盯盘：L-005 合约独推+现货不跟(perp CVD+27.02M vs spot CVD-565.70K, spot_selling_absorbed_by_perp_buying)，OI/MC=60.23%庄家完全控盘 | L-005 |
| PUMP | 8/2 10:39 做空盯盘：L-005 合约独推+现货不跟(perp CVD +$12.49M vs spot CVD -$2.57M, 14d +37.84%/+28.47% OI) | L-005 |
| UAI | 8/2 10:39 做空盯盘：L-005 合约独推+现货不跟(perp CVD +$6.45M vs spot CVD -$728K, 14d +54.67%/+175.3% OI) | L-005 |
| LIT | 8/2 10:39 做空盯盘：门7 bid_support 买方护盘(bid/ask=1.909, 买墙$866K >> 卖墙$67K, crowded_longs) | L-007门7 |
| ETC | 8/2 10:39 做空盯盘：门7 bid_support 买方护盘(bid/ask=1.469, crowded_shorts 正被轧空) | L-007门7 |
| BLESS | 8/2 03:09 做多盯盘：OI/MC=47.94%>20%警惕+spot_perp_flow完全blocked(数据降级)+4h Morning Star未验证(0.0 validation)+1h贴顶99.58%追高风险 | 数据降级+无形态确认 |
| MON | 8/2 03:09 做多盯盘：14d price_down_oi_down多头出清+CVD双负(期货-$3.31M+现货-$492K)，做多方向完全不对 | 方向不匹配 |
| APR | 8/2 06:38 做空盯盘：OI/MC=22.06%>20%(L-007门1)，合约端0.22x现货，14d price_up_oi_up偏多方向
8/2 07:14 做多盯盘：OI/MC=22.67%>20%禁区+4h Shooting Star 100%顶部反转+CVD双负+range 98.78%贴顶+L-012做多信号弱→砍 | L-007门1+L-012做多信号弱 |
| MON | 8/2 06:38 做空盯盘：14d price_down_oi_down多头出清非空头加仓+L-010条件②不满足+30d flow BLOCKED+门7 bid_heavy买方护盘，方向偏空但做空路径不成立 | 方向偏空但做空路径不成立 |
| OP | 8/1 21:38 做空盯盘：门7 bid_heavy 买方护盘(买墙$1.04M>卖墙$603K)+30d flow mixed/divergent非aligned_selling | L-007门7 |
| ENA | 8/1 21:38 做空盯盘：B档基本面币+14d price_up_oi_up偏多，方向不匹配 | 方向不匹配 |
| WIF | 8/1 21:38 做空盯盘：14d price_down_oi_down多头出清，L-010条件②不满足，L-008 0/3项 | 派发不足 |
| ICP | 8/1 01:25 做多盯盘：14d price_down_oi_up空头建仓(-3.55%/+12.87%)+CVD双负(期货-$14.87M+现货-$2.15M)spot_selling_confirms+30d flow mixed/divergent偏卖(taker 0.9658, latest 0.8822强卖)+4h bearish Shooting Star近低点，做多方向完全不对 | 方向不匹配 |
| 1000RATS | 8/1 01:40 做空盯盘：OI/MC=57.1%>20%(L-007门1)，合约端0.57x现货，perp#1 score 92.5，庄家完全控盘 | L-007门1 |
| GIGGLE | 8/1 01:40 做空盯盘：OI/MC=64.4%>20%(L-007门1)，合约端0.64x现货，perp#2 score 90.0，庄家完全控盘 | L-007门1 |
| AKE | 8/2 06:38 做空盯盘：OI/MC=55.99%>20%(L-007门1)，合约端0.56x现货，perp#1 score 90.36，14d +198.9%极度延伸，庄家完全控盘
8/2 07:14 做多盯盘：OI/MC=56.58%>20%禁区+range 99.4%贴顶+ask_overhang+price_up_oi_down庄家派发嫌疑+L-012>=2项出货信号→砍 | L-007门1+L-012出货信号 |
| US | 8/1 01:40 做空盯盘：OI/MC=32.3%>20%(L-007门1)，perp#5 score 77.4，合约端0.32x现货 | L-007门1 |
| KAITO | 8/2 06:38 做空盯盘：OI/MC=29.26%>20%(L-007门1)，perp#5 score 55.0，合约端0.29x现货，14d price_up_oi_up(+38.61%)偏多 | L-007门1 |
| WIF | 8/1 01:40 做空盯盘：安全门全过，14d price_down_oi_down(-6.44%/-0.72%)多头出清，30d flow divergent，L-010条件②不满足，L-008 0/3项 | 派发不足 |
| CRV | 8/1 01:40 做空盯盘：安全门全过，14d price_down_oi_down(-3.99%/-6.65%)多头出清，30d flow divergent，L-010条件②不满足，L-008 0/3项 | 派发不足 |
| ALLO | 7/31 21:40 做空盯盘：OI/MC=41.82%>20%(L-007门1)，合约端0.42x现货 | L-007门1 |
| US | 7/31 21:40 做空盯盘：OI/MC=30.55%>20%(L-007门1)，合约端0.31x现货 | L-007门1 |
| XPL | 7/31 21:40 做空盯盘：OI/MC=25.32%>20%(L-007门1)，合约端0.25x现货 | L-007门1 |
| OP | 7/31 21:40 做空盯盘：bid_support 买方强护盘(L-007门7)，bid/ask=1.381，买墙$1.59M>卖墙$1.35M，crowded_longs | L-007门7 |
| INJ | 7/31 21:40 做空盯盘：安全门全过 OI/MC=7.81%，L-010 条件②不满足(14d price_down_oi_down 多头出清非空头加仓)，L-008 0/3项，1d OI+10.71%方向对立 | 派发不足 |
| 1000BONK | 7/31 21:40 做空盯盘：安全门全过 OI/MC=10.37%，14d price_down_oi_down 多头出清，30d perp CVD缺失，L-008 0/3项 | 派发不足+数据降级 |
| MMT | 7/31 21:40 做空盯盘：capitulation 路径B，OI/MC=61.45%>20%(L-007门1)，崩盘-52.8%真实flush但庄家控场 | L-007门1 |
| MMT | 7/31 15:30 做多盯盘：OI/MC=61.45%>20%(L-007门1)，合约端0.61倍现货，14d+66.38%过度延伸+OI+230.6%极度膨胀+4h range 96.7%贴顶+30d flow mixed/divergent，4重叠加 | L-007门1 |
| ASTER | 8/2 04:40 做空盯盘：安全门全过，但L-010条件③不满足(30d CVD mixed/divergent非aligned_selling)，L-008 0/3项(非派发) | 方向偏空但做空路径不成立 |
| CRV | 8/2 04:40 做空盯盘：B档基本面币，安全门全过(门3扣除后20.91%安全)，但L-010条件③不满足(30d CVD mixed/divergent)，L-008 0/3项 | 方向偏空但做空路径不成立 |
| BEAT | 8/2 04:40 做空盯盘：门5真轧空(费率-0.029%+14d价格+78%+spot_buying_confirms)，做空=送钱 | 门5真轧空 |
| MMT | 7/31 20:45 做多盯盘：perp scanner #2，OI/MC=61.45%>20%禁区，不重复添加 | L-007门1 |
| APT | 7/31 22:30 做多盯盘：14d price_down_oi_up空头建仓(-8.72%/+7.64%)+CVD双负(期货-$15.84M+现货-$2.30M)+30d aligned_selling(期货-$23.8M+现货-$2.62M taker 0.9488)+4h/1d/1h全bearish，做多方向完全不对 | 方向不匹配 |
| TIA | 7/31 22:30 做多盯盘：14d price_down_oi_down多头出清(-16%/-23.32%)+CVD双负(期货-$17.26M+现货-$2.23M)+30d mixed_flow/divergent/fragile(taker 0.9587 latest 0.724强卖)+4h near lows bearish EMA，做多信号缺失 | 方向不匹配 |
| ORDI | 7/31 20:45 做多盯盘：perp scanner #3，深挖OI/MC=23.09%>20%+14d空头建仓(price_down_oi_up)+CVD双负(期货-$12.01M+现货-$2.12M)+30d flow偏卖(taker 0.9592)，4重叠加 | L-007门1 |
| DRV | 7/31 20:45 做多盯盘：spot breakout #1，3重数据降级(perp blocked+flow blocked+清算blocked)+4h bearish vs 1d bullish分歧，等数据恢复 | 确认缺失 |
| GIGGLE | 7/31 14:23 做多盯盘：OI/MC=46.35%>20%(L-007门1)，合约端0.46倍现货，庄家控场 | L-007门1 |
| BULLA | 7/31 17:30 做多盯盘：OI/MC=81.14%>20%(L-007门1)，合约端0.81倍现货，14d+129.2%过度延伸+OI+149.2%极度膨胀+期货CVD-$1.82M+range 97.76%贴顶，4重叠加 | L-007门1 |
| BANK | 7/31 09:38 做空盯盘：OI/MC=51.56%>20%(L-007门1)，合约端0.52x现货，庄家控场 | L-007门1 |
| MMT | 7/31 09:38 做空盯盘：OI/MC=51.36%>20%(L-007门1)，合约端0.51x现货 | L-007门1 |
| 1000RATS | 8/1 00:33 做多盯盘：OI/MC=56.68%>20%禁区+14d+93.87%过度延伸+L-005 CVD背离(期货+$3.21M vs 现货-$101K, spot_selling_absorbed_by_perp_buying)+30d flow BLOCKED+K线 BLOCKED+清算簇 ERROR，4重叠加 | L-007门1+L-005 |
| KAITO | 7/31 09:38 做空盯盘：OI/MC=29.20%>20%(L-007门1) | L-007门1 |
| XPL | 7/31 09:38 做空盯盘：OI/MC=25.45%>20%(L-007门1) | L-007门1 |
| LAB | 7/31 09:38 做空盯盘：OI/MC=43.49%>20%(L-007门1) | L-007门1 |
| FARTCOIN | 7/31 09:38 做空盯盘：OI/MC=25.60%>20%(L-007门1) | L-007门1 |
| LIT | 7/31 09:38 做空盯盘：bid_support 买方强护盘(bid/ask=2.32, 买墙$881K>>卖墙$107K) | L-007门7 |
| ASP | 7/30 16:35 做多盯盘：spot breakout #1，14d price_down_oi_up 空头建仓(-16.85%/+96.86%)，CVD 双负(期货-$57.78K+现货-$192.47K)，OI=$480.47K<$10M 硬底线，1d 下行趋势，做多方向完全不对 | 方向不匹配+OI 硬底线 |
| ZIL | 7/30 15:33 做多盯盘：perp #1 anomaly 95，14d price_down_oi_up空头建仓非轧空(-9.6%/+140.1%)，CVD双负(期货-$4.93M+现货-$385K)，OI=$8.97M<$10M硬底线，30d flow偏卖(taker 0.9548)，4h range midpoint无形态，清算簇blocked | 方向不匹配+OI硬底线 |
| VLX | 7/30 15:33 做多盯盘：spot breakout #2，RSI 95.63极度过热+无催化剂确认 | 过度延伸+无催化剂 |
| RSS3 | 7/30 11:36 做多盯盘：spot breakout #2，24h+44% RSI 82.18 极度过热，vol+277%，无催化剂确认，无叙事支撑 | 过滤标准+过度延伸 |
| REDO | 7/30 10:37 做多盯盘：spot breakout #2，24h+22.11% RSI 57.59 健康，但 perp 合约数据 blocked（刚上线无永续），无法确认方向 | 数据降级 |
| SNXX | 7/30 11:36 做多盯盘：perp #3 Crowded Chop，OI+17.66% funding+0.127% bearish bias，偏空方向非做多候选 | 方向不匹配 |
| KORU | 7/30 11:36 做多盯盘：perp Crowded Chop，OI+14.56% funding+ bearish bias，偏空方向非做多候选 | 方向不匹配 |
| DEXE | 7/30 11:36 做多盯盘：perp #1 Crowded Chop，14d price -11.8% OI -17.24% funding -0.168%，偏空方向非做多候选 | 方向不匹配 |
| ESPORTS | 7/30 11:36 做多盯盘：perp #2 Crowded Chop，OI -17.36% funding -0.055%，偏空方向非做多候选 | 方向不匹配 |
| EUL | 7/30 11:36 做多盯盘：perp #4 Crowded Chop，OI/MC=46.71%>20%禁区(已在观察区)，funding -0.286% | OI/MC禁区 |
| SAMSUNG | 7/30 11:36 做多盯盘：perp #5 Crowded Chop，funding +0.189%，现货数据缺失无法确认 | 数据降级 |
| YURU | 7/30 11:36 做多盯盘：spot breakout #3 backup，+49.45% 24h，未进入深挖 | 仅备份候选 |
| RE | 7/30 03:37 做多盯盘：OI/MC=24.76%>20%(L-007门1)，30d aligned_selling(perp CVD-$43.44M+spot CVD-$185.15M taker 0.8577)，14d CVD双负，1d数据不足仅41根K线，做多方向完全不对 | L-007门1+方向不匹配 |
| BANK | 7/29 14:39 做空盯盘：OI/MC=24.27%>20%(L-007门1)，14d+297.6% OI+464.1%极度延伸，合约端0.24倍现货庄家控场 | L-007门1 |
| ALLO | 7/29 14:39 做空盯盘：OI/MC=39.55%>20%(L-007门1)，合约端0.40倍现货庄家控场 | L-007门1 |
| PENGU | 7/29 14:39 做空盯盘：安全门全过(OI/MC=8.71%)，派发0/3(30d new_shorts空头建仓非派发，CVD aligned_selling非背离，stable_carry)，crowded_shorts轧空风险 | 派发不足 |
| TRUMP | 7/29 14:39 做空盯盘：安全门全过(OI/MC=14.89%)，派发0/3(30d long_liquidation多头割肉价-14.3% OI-16.9%非派发，CVD aligned_selling非背离，shift_to_short_paying)，crowded_shorts | 派发不足 |
| FIL | 7/29 14:39 做空盯盘：安全门全过(OI/MC=11.19%)，派发0/3(30d long_liquidation多头割肉价-4.9% OI-15.9%非派发，CVD aligned_selling非背离，carry_normalization)，crowded_shorts | 派发不足 |
| WLFI | 7/29 14:39 做空盯盘：安全门全过(OI/MC=8.45%)，L-010通过(14d price_down_oi_up+30d aligned_selling+RSI 42.26+ADX 20.4+4h downtrend)但铁律拦截range 14.8%<20%已跌透 | 派发不足+做空铁律 |
| AKE | 7/29 21:45 做空盯盘：OI/MC=60.7%>20%(L-007门1)，合约端0.61倍现货，极端庄家控盘 | L-007门1 |
| LAB | 7/29 21:45 做空盯盘：OI/MC=45.6%>20%(L-007门1)，合约端0.46倍现货 | L-007门1 |
| AKE | 8/1 做空盯盘：OI/MC=62.6%>20%(L-007门1)，perp scanner #1 score 87.8 | L-007门1 |
| US | 8/1 做空盯盘：OI/MC=32.9%>20%(L-007门1)，perp scanner #3 | L-007门1 |
| KAITO | 8/1 做空盯盘：OI/MC=28.8%>20%(L-007门1)，perp scanner #5 | L-007门1 |
| ALLO | 8/1 做空盯盘：OI/MC=40.6%>20%(L-007门1)，perp scanner #10 | L-007门1 |
| FARTCOIN | 8/1 做空盯盘：OI/MC=27.2%>20%(L-007门1)，perp scanner #12 | L-007门1 |
| ETC | 8/1 做空盯盘：门7 bid_support买方防守(bid/ask 1.968, 深度32.61% imbalance)，做空方向匹配但门7拦截 | L-007门7 |
| KAITO | 7/29 21:45 做空盯盘：OI/MC=32.4%>20%(L-007门1)，合约端0.32倍现货 | L-007门1 |
| AKE | 8/2 02:39 做空盯盘：OI/MC=156.3%>20%(L-007门1)，perp scanner #1 score 92，合约端1.56倍现货，极端庄家控盘 | L-007门1 |
| KOMA | 8/2 02:39 做空盯盘：路径B崩盘候选，崩盘-57.95%+OI-50.95%真实flush，但OI/MC=156.3%>20%(L-007门1)，崩盘反弹score 92/100但庄家控场 | L-007门1 |
| GIGGLE | 8/2 02:39 做空盯盘：OI/MC=72.7%>20%(L-007门1)，perp方向偏多(price_up_oi_up+51%)，庄家控盘 | L-007门1 |
| CRV | 8/2 02:39 做空盯盘：安全门通过门1(OI/MC=10.57%)+门7(balanced_two_way)，但门3 Top10持仓57.55%>50%，庄家控盘 | L-007门3 |
| LIT | 8/2 02:39 做空盯盘：门1通过(OI/MC=14%)，但门7 bid_support(bid/ask=1.677, 买方护盘)，做空方向匹配但门7拦截 | L-007门7 |
| FARTCOIN | 7/29 21:45 做空盯盘：OI/MC=25.2%>20%(L-007门1)，合约端0.25倍现货 | L-007门1 |
| FET | 7/29 21:45 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=1.392，买墙$747K>卖墙$312K，crowded_longs | L-007门7 |
| LIT | 7/29 21:45 做空盯盘：bid_support 买方强护盘(L-007门7)，bid/ask=2.175，买墙$726K>>卖墙$210K | L-007门7 |
| APT | 7/29 21:45 做空盯盘：bid_support 买方护盘(L-007门7)，bid/ask=1.588，买墙$1.67M>>卖墙$624K | L-007门7 |
| ZAMA | 7/29 21:45 做空盯盘：Top10=96.4%>50%(L-007门3)，仅4,765 holders，极端集中，庄家完全控盘 | L-007门3 |
| BEAT | 7/29 21:45 做空盯盘：安全门全过，派发0/3(30d short_covering空头回补价+38.1% OI-9.1%，方向偏多，绝对不做空) | 派发不足+方向偏多 |
| 1000PEPE | 7/29 21:45 做空盯盘：安全门全过，派发0/3(30d late_long_crowding多头拥挤价+16.4% OI+13.2%，方向偏多，非派发) | 派发不足+方向偏多 |
| FIL | 7/29 06:42 做空盯盘：安全门全过(OI/MC=11.15% 门7 balanced)，派发0/3项(30d long_liquidation多头割肉出清价-1.59%/OI-9.39%，CVD aligned_selling非背离，费率stable_carry)，crowded_shorts轧空风险 | 派发不足 |
| FET | 7/29 06:42 做空盯盘：安全门全过(OI/MC=7.10% 门7 balanced Top10=47.3%)，派发0/3项(30d long_liquidation 价-21.8%/OI-1.96%已跌透，CVD aligned_selling非背离，费率carry_normalization)，crowded_shorts+做空铁律已跌透 | 派发不足+做空铁律 |
| ATOM | 7/29 06:42 做空盯盘：bid_support买方防守(L-007门7)，bid/ask=1.441买墙$2.71M>>卖墙$1.23M，crowded_shorts轧空风险 | L-007门7 |
| US | 7/29 06:42 做空盯盘：OI/MC=62.1%>20%(L-007门1)，合约端0.62倍现货，庄家控场 | L-007门1 |
| BANK | 7/29 09:42 做空盯盘：OI/MC=23.20%>20%(L-007门1)，14d+344% OI+529%极度延伸，capitulation崩盘-49.85%真实flush但OI/MC禁区庄家仍控盘 | L-007门1 |
| AAVE | 7/29 09:42 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=1.309买墙$3.72M>卖墙$2.85M，B档基本面币+现货吸筹30d spot CVD+$9.88M，crowded_longs | L-007门7+L-009 |
| SOON | 7/29 09:42 做空盯盘：安全门全过，派发0/3项(14d spot_buying_confirms多头趋势+65.7%/+211%，30d late_long_crowding多头拥挤非派发，30d flow blocked) | 派发不足 |
| PENGU | 7/29 09:42 做空盯盘：安全门全过，派发0/3项(14d price_down_oi_down多头出清-3.1%/-3.3%，30d new_shorts_building空头建仓非派发，crowded_shorts轧空风险) | 派发不足 |
| ZRO | 7/29 09:42 做空盯盘：安全门全过，派发0/3项(14d price_down_oi_up空头建仓-4.6%/+12.1%，30d late_long_crowding多头拥挤，14d/30d方向矛盾) | 派发不足 |
| XPL | 7/28 23:40 做空盯盘：OI/MC=26.27%>20%(L-007门1)，price_up_oi_up，合约端0.26倍现货，庄家控场 | L-007门1 |
| SRM | 7/29 01:35 做多盯盘：数据降级(perp blocked+spot/perp flow blocked)，价格4h区间95%贴顶，无催化剂，MACD背离已过时，1d range震荡 | 数据降级+结构不干净 |
| AAVE | 7/28 23:40 做空盯盘：bid_support 买方防守(L-007门7)，买墙$3.82M>卖墙$2.12M，bid/ask=1.32，最大买墙$602K，B档基本面币+现货吸筹30d spot CVD+$10.78M | L-007门7+L-009 |
| SOON | 7/28 23:40 做空盯盘：安全门全过，派发仅1项(CVD背离无unwind)，14d+74% OI+217% 合约拉盘现货出货但OI仍在膨胀非派发，D档meme | 派发不足+L-005嫌疑 |
| AKE | 7/28 15:40 做空盯盘：OI/MC=61.44%>20%(L-007门1)，14d+2463%期货CVD+212M vs 现货+9.78M，合约端0.61倍现货，庄家控场 | L-007门1 |
| ON | 7/29 04:42 做空盯盘：OI/MC=49.60%>20%(L-007门1)，合约端0.50倍现货，庄家控场 | L-007门1 |
| BANK | 7/29 04:42 做空盯盘：OI/MC=23.43%>20%(L-007门1)，14d+402%合约独推，虽崩盘-47%但OI/MC禁区 | L-007门1 |
| KAITO | 7/29 04:42 做空盯盘：OI/MC=30.03%>20%(L-007门1)，合约端占比过高 | L-007门1 |
| BEAT | 7/29 04:42 做空盯盘：14d+29.68% price_up_oi_up+spot_buying_confirms，做多方向非做空 | 方向不匹配 |
| AAVE | 7/29 04:42 做空盯盘：B档基本面币(L-009)，30d spot CVD+$10.87M现货吸筹，bid_heavy大单偏买，做空易被轧回 | L-009 |
| PEPE | 7/29 04:42 做空盯盘：14d price_up_oi_up方向偏多，非明确做空方向 | 方向不匹配 |
| 1000PEPE | 7/29 04:42 做空盯盘：14d price_up_oi_up方向偏多，非明确做空方向 | 方向不匹配 |
| INJ | 7/29 04:42 做空盯盘：Top10=96.05%>50%(L-007门3)，47K holders，极端集中，庄家完全控盘 | L-007门3 |
| DOT | 7/29 04:42 做空盯盘：bid_support买方防守(L-007门7)，bid/ask=2.342，买墙$2.12M>卖墙$1.59M | L-007门7 |
| OP | 7/29 04:42 做空盯盘：bid_support买方防守(L-007门7)，bid/ask=1.355，买墙$1.01M>卖墙$685K | L-007门7 |
| TRUMP | 7/29 04:42 做空盯盘：安全门全过，派发0/3项(long_liquidation多头割肉非高位派发，CVD aligned_selling非背离，stable_carry无sign_flip) | 派发不足 |
| FARTCOIN | 7/28 15:40 做空盯盘：OI/MC=24.98%>20%(L-007门1)，14d price_down_oi_down，合约端占比过高 | L-007门1 |
| BANK | 7/28 15:40 做空盯盘：OI/MC=22.38%>20%(L-007门1)+14d+677% 期货CVD+269M vs 现货+3.16M=合约独推(L-005) | L-007门1+L-005 |
| LAB | 7/28 09:41 做空盯盘：OI/MC=69.58%>20%(L-007门1)，合约端0.7倍现货端，庄家控场 | L-007门1 |
| KAITO | 7/28 09:41 做空盯盘：OI/MC=35.02%>20%(L-007门1)，14d +96.43% OI+144.1% 极度延伸 | L-007门1 |
| ALLO | 7/28 09:41 做空盯盘：OI/MC=40.47%>20%(L-007门1)，合约端占比过高 | L-007门1 |
| DEXE | 7/28 09:41 做空盯盘：Top10=98.3% 极端集中(L-007门3)，5,075 holders，庄家完全控盘 | L-007门3 |
| CRV | 7/28 09:41 做空盯盘：bid_heavy 买方防守(L-007门7)，买墙$1.25M>>卖墙$56K，crowded_longs | L-007门7 |
| ONDO | 7/28 09:41 做空盯盘：bid_heavy 买方防守(L-007门7)，买墙$2.34M>卖墙$1.14M，Top10=69.7%+54.8%集中 | L-007门7 |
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
| MON | 7/21 做多盯盘：14d price_down_oi_down(-3.88%/-12.22%)多头出清；CVD 期货-$4.54M+现货+$71.22M mixed；funding 0.0083% mild_positive；1d OI+21.4%方向相反；spot_perp_flow blocked；liq cluster blocked；kline blocked | 确认缺失+数据降级 |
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
| ESPORTS | 7/25 做空盯盘：OI/MC=94.10%>20%(L-007门1)，4h OI+32.5%+Price+27.8%，合约端是现货端的0.94倍 | L-007门1+过滤标准 |
| LAB | OI/MC=68.60%，14d -98.93% 归零币，合约端是现货端 0.69 倍 | L-007 门1 |
| XPL | OI/MC=28.43%，14d -22.99% price_down_oi_down，合约端占比过高 | L-007 门1 |
| RENDER | price_down_oi_up + CVD 双负（期货 -$4.74M + 现货 -$275K），空头主导非多头建仓 | 过滤标准 |
| TLM | OI/MC=51.85%>20%(L-007门1)+OI<$10M+14d崩盘出清(price-35.64% OI-57.3%)+funding-0.726%极端负+30d mixed_flow fragile | L-007 门1 |
| ESPORTS | OI/MC=89.46%(禁区)+CVD期货-1.72M+现货-194K双出货+RSI bearish divergence+1d下降趋势+range midpoint 73%，短拥挤陷阱非轧空 | 过滤标准+L-007 门1 |
| RUNE | OI=$6.43M<$10M硬底线 + range 92.7%极度延伸 + 1d下行趋势 | 过滤标准 |
| SEI | price_down_oi_up + CVD 双负 = 空头方向，非做多候选 | 结构不干净 |
| SLX | 7/20 刷新：OI/MC=44.52%>20%(L-007门1)，14d -49.71%崩盘CVD双负，费率-0.05% | L-007 门1 |
| SIREN | 7/20 刷新：OI/MC=60.21%>20%(L-007门1)，费率0.097%正，1h结算，14d price-12.12% OI-14.89% | L-007 门1 |
| KPEPE | 7/20 刷新：perp_contract_analysis blocked，数据缺失无法判定 | 数据严重不足 |
| RENDER | 7/20 刷新：Top10=93.30% Top1=84.28%(L-007门3)，91,621 holders，极可能项目方/基金会钱包 | L-007 门3 |
| ACE | 7/20 16:16：OI/MC=76.54%>20%(L-007门1)，合约端 0.77 倍现货端，庄家完全控场；24h +126% 过度延伸；30d flow mixed/divergent(spot taker 1.0018近乎平衡，perp CVD -$4.54M) | L-007 门1 + 过滤标准 |
| RUNE | 7/20 刷新：bid_support 买方防守(L-007门7)，bid/ask=1.709 bid_wall=$56.5K，OI=$6.24M<$10M | L-007 门7 |
| TRX | 7/20 刷新：bid_support 买方防守(L-007门7)，bid/ask=1.411 bid_wall=$3.57M，30d aligned_buying | L-007 门7 |
| BEAT | 7/20 做空盯盘：30d short_covering(price+38.45% OI-34.78%)，派发0/3项，空头回补非派发 | 派发不足 |
| 1000BONK | 7/20 做空盯盘：30d new_shorts_building(price-39.32% OI+99.51%)，派发0/3项，已跌40%追空空间有限 | 派发不足 |
| ALLO | 7/21 做空盯盘：OI/MC=49.6%>20%(L-007门1)，合约端接近现货端一半 | L-007 门1 |
| LAB | 7/21 做空盯盘：OI/MC=76.5%>20%(L-007门1)，合约端 0.77 倍现货端 | L-007 门1 |
| FARTCOIN | 7/21 做空盯盘：OI/MC=25.6%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| XPL | 7/21 做空盯盘：OI/MC=28.4%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| ACE | 7/21 做空盯盘：OI/MC=93.56%>20%(L-007门1)，费率-0.45%极端负，14d price+58.5% OI+589.8% | L-007 门1 |
| APT | 7/21 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=1.636 bid_wall=$2.16M，crowded_shorts | L-007 门7 |
| FIL | 7/21 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=1.639 bid_wall=$3.03M，crowded_shorts | L-007 门7 |
| BANK | 7/25 做空盯盘：OI/MC=37.89%>20%(L-007门1)；14d+680% 现货CVD-4M vs 永续CVD+187M=合约独推(L-005) | L-007门1+L-005 |
| XPL | 7/25 做空盯盘：OI/MC=26.41%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| FARTCOIN | 7/25 做空盯盘：OI/MC=25.46%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| VVV | 7/25 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=1.38 bid_wall=$222K，crowded_longs | L-007 门7 |
| LIT | 7/25 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=4.8 bid_wall=$622K(极强护盘) | L-007 门7 |
| ETC | 7/25 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=1.36 bid_wall=$275万 | L-007 门7 |
| DEXE | 7/25 做空盯盘：Top10=98.66% 最大50.23%(L-007门3 庄家地盘)；超卖反弹93/100(≥40 可能真反转) | L-007门3+L-006 |
| PENGU | 7/25 做空盯盘：安全门通过 OI/MC=8.37%，派发0/3项(OI+11.7%在涨=late_long_crowding非派发) | 派发不足 |
| WIF | 7/25 做空盯盘：安全门通过 OI/MC=18.18%，派发0/3项(OI+7%在涨=拥挤多头) | 派发不足 |
| 1000PEPE | 7/25 做空盯盘：安全门通过 OI/MC=8.07%，派发0/3项(价+14% OI+6.8%在涨) | 派发不足 |
| EUL | OI/MC=36.59%>20%(L-007门1)，14d +104.9% OI +780.3% 极度延伸，funding -1.174% 极端负，range 98.5%，latest taker 0.9781偏卖 | L-007门1+过滤标准 |
| ETHFI | 7/26 做多盯盘：14d price_down_oi_up(-4.73%/+8.25%)空头建仓非轧空，CVD双负(perp-$9.04M+spot-$820K)aligned selling，latest taker 0.6905强卖，1h bearish downtrend | scanner 假阳性 |
| QI | 7/26 做多盯盘：+27.58% 24h过度延伸，无催化剂确认，无叙事支撑 | 过滤标准 |
| REQ | 7/26 做多盯盘：+41.86% 24h过度延伸，无催化剂确认，无叙事支撑 | 过滤标准 |
| FIL | 7/25 做空盯盘：安全门通过 OI/MC=10.83%，派发1/3项(OI-12.9%unwind但费率转-6.11bps=空头拥挤有轧空风险) | 派发不足+轧空风险 |
| ZAMA | 7/25 做空盯盘：费率-0.0108%+14d+49.9%=真轧空(L-007门5)，OI/MC=18.44%警惕，崩盘后V型反弹，做空=给多头当对手盘 | L-007 门5 |
| ARB | 7/25 做空盯盘：Top10=58.54%(L-007门3)，持有人64,522，14d price_down_oi_down多头出清，30d CVD双负同向 | L-007 门3 |
| INJ | 7/25 做空盯盘：Top10=96.10%(L-007门3)，持有人47,351，极端集中，14d price_up_oi_up多头建仓，4h orderbook balanced | L-007 门3 |
| BANK | 7/25 做空盯盘：OI/MC=37.89%>20%(L-007门1)；14d+680% 现货CVD-4M vs 永续CVD+187M=合约独推(L-005) | L-007门1+L-005 |
| XPL | 7/25 做空盯盘：OI/MC=26.41%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| FARTCOIN | 7/25 做空盯盘：OI/MC=25.46%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| VVV | 7/25 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=1.38 bid_wall=$222K，crowded_longs | L-007 门7 |
| LIT | 7/25 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=4.8 bid_wall=$622K(极强护盘) | L-007 门7 |
| ETC | 7/25 做空盯盘：bid_support 买方防守(L-007门7)，bid/ask=1.36 bid_wall=$275万 | L-007 门7 |
| DEXE | 7/25 做空盯盘：Top10=98.66% 最大50.23%(L-007门3 庄家地盘)；超卖反弹93/100(≥40 可能真反转) | L-007门3+L-006 |
| PENGU | 7/25 做空盯盘：安全门通过 OI/MC=8.37%，派发0/3项(OI+11.7%在涨=late_long_crowding非派发) | 派发不足 |
| WIF | 7/25 做空盯盘：安全门通过 OI/MC=18.18%，派发0/3项(OI+7%在涨=拥挤多头) | 派发不足 |
| 1000PEPE | 7/25 做空盯盘：安全门通过 OI/MC=8.07%，派发0/3项(价+14% OI+6.8%在涨) | 派发不足 |
| FIL | 7/25 做空盯盘：安全门通过 OI/MC=10.83%，派发1/3项(OI-12.9%unwind但费率转-6.11bps=空头拥挤有轧空风险) | 派发不足+轧空风险 |
| BANK | 7/26 做空盯盘：OI/MC=35.2%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| LAB | 7/26 做空盯盘：OI/MC=74.8%>20%(L-007门1)，合约端 0.75 倍现货端 | L-007 门1 |
| XPL | 7/26 做空盯盘：OI/MC=26.6%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| PIEVERSE | 7/26 做空盯盘：scanner标shorts_pressuring但14d price_up_oi_up+35.7% spot_buying_confirms(现货CVD+635K)=多头建仓spot-led上涨，做空方向不对 | 方向不匹配 |
| PUMP | 7/26 做空盯盘：期货CVD+13.61M vs 现货CVD-2.16M=合约独推+现货不跟(L-005派发陷阱)，多空皆砍 | L-005 |
| APT | 7/26 做空盯盘：14d +0.92%横盘 mixed/none，passive_spot_absorption，方向不明非做空 | 方向不明 |
| ONDO | 7/26 做空盯盘：14d price_up_oi_up+18.62%多头建仓，方向不对 | 方向不匹配 |
| AAVE | 7/26 做空盯盘：30d short_covering(价+0.29% OI-22.49%)空头回补+现货CVD+8.23M吸筹，方向转中性偏多，派发0/3项 | 空头回补+现货吸筹 |
| BANK | 7/26 21:40 做空盯盘：OI/MC=35.76%>20%(L-007门1)+14d 期货CVD+219.73M vs 现货-4.21M=合约独推(L-005)，price_up_oi_up+826% | L-007门1+L-005 |
| ENA | 7/26 21:40 做空盯盘：14d price_up_oi_up(+5.04%/+5.88%)多头建仓+passive_spot_bid_absorption，做空方向不对 | 方向不匹配 |
| ONDO | 7/26 21:40 做空盯盘：14d price_up_oi_up(+17.68%/+32.26%)多头建仓+passive_spot_bid_absorption，做空方向不对 | 方向不匹配 |
| LAB | 7/26 22:46 做空盯盘：OI/MC=74.7%>20%(L-007门1)，合约端0.75倍现货端 | L-007 门1 |
| FARTCOIN | 7/26 22:46 做空盯盘：OI/MC=25.2%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| EUL | 7/26 22:46 做空盯盘：OI/MC=71.9%>20%(L-007门1)+崩盘后死猫跳评分73/100(≥40可能真反转) | L-007门1+L-008反弹陷阱 |
| AAVE | 7/26 22:46 做空盯盘：bid_support买方防守(L-007门7)，买墙$4.96M>卖墙$3.84M，bid/ask 1.284，crowded_longs | L-007 门7 |
| PUMP | 7/26 22:46 做空盯盘：派发0/3项(mixed_flow现货CVD+1.67M吸筹+trend_confirmation多头趋势+费率转正升) | 派发不足+方向偏多 |
| LDO | 7/26 22:46 做空盯盘：派发0/3项(mixed_flow+trend_confirmation +51.8%价/+72.9%OI多头趋势+stable_carry) | 派发不足+方向偏多 |
| ETHFI | 7/26 22:46 做空盯盘：派发1/3项(trend_confirmation late_long_crowding+15.5%价/+49.2%OI+stable_carry) | 派发不足+方向偏多 |
| ENA | 7/26 22:46 做空盯盘：派发1/3项(trend_confirmation多头趋势+费率略负stable+双双卖压非背离) | 派发不足+方向偏多 |
| LAB | 7/26 23:38 做空盯盘：OI/MC=73.5%>20%(L-007门1)，合约端0.74倍现货端 | L-007 门1 |
| FARTCOIN | 7/26 23:38 做空盯盘：OI/MC=25.2%>20%(L-007门1) | L-007 门1 |
| XPL | 7/26 23:38 做空盯盘：OI/MC=26.7%>20%(L-007门1) | L-007 门1 |
| BEAT | 7/26 23:38 做空盯盘：14d price_up_oi_up(+34.36%)spot_buying_confirms(现货CVD+$851K)多头建仓，方向不对 | 方向不匹配 |
| LDO | 7/26 23:38 做空盯盘：14d price_up_oi_up(+23.46%/+36.17%)多头趋势，方向偏多 | 方向不匹配 |
| PUMP | 7/26 23:38 做空盯盘：期货CVD+$15.39M vs 现货-$1.65M合约独推+现货不跟(L-005)，多空皆砍 | L-005 |
| LIT | 7/26 23:38 做空盯盘：bid_support买方防守(L-007门7)，bid/ask=1.34，买墙$583K vs 卖墙$57K | L-007 门7 |
| AAVE | 7/26 23:38 做空盯盘：派发0/3项，30d现货CVD+$8.86M吸筹+OI-20.75%空头回补，B档基本面币降级 | 派发不足+现货吸筹(L-009) |
| BANK | 7/27 03:38 做空盯盘：OI/MC=35.88%>20%(L-007门1)+14d+874% 期货CVD+227M vs 现货-3.63M=合约独推(L-005) | L-007门1+L-005 |
| DOT | 7/27 03:38 做空盯盘：门7买方防守(bid/ask=1.478,买墙$291万>卖墙$189万)+crowded_shorts空头拥挤轧空风险 | L-007门7 |
| ONDO | 7/27 03:38 做空盯盘：14d price_up_oi_up(+23.84%/+28.76%)多头建仓，方向不对 | 方向不匹配 |
| ETC | 7/27 03:38 做空盯盘：14d price_up_oi_up(+3.32%/+6.49%)多头建仓，方向不对 | 方向不匹配 |
| ENA | 7/27 03:38 做空盯盘：14d price_up_oi_up(+7.51%/+6.86%)多头建仓，方向不对 | 方向不匹配 |
| PUMP | 7/27 05:40 做空盯盘：期货CVD+15.81M vs 现货-1.08M 合约独推+现货不跟(L-005派发陷阱)，14d price_up_oi_up+33.5%，多空皆砍 | L-005 |
| LIT | 7/27 05:40 做空盯盘：bid_support买方防守(L-007门7)，bid/ask=1.307，买墙$626K>卖墙$143K，最大买墙$327K护盘，crowded_longs | L-007门7 |
| AAVE | 7/27 05:40 做空盯盘：14d price_up_oi_down空头回补+passive_spot吸收，B档基本面币降级，方向转中性偏多 | 空头回补+L-009 |
| TRUMP | 7/27 05:40 做空盯盘：14d price_up_oi_up(+3.45%/+9.66%)多头建仓，方向不对 | 方向不匹配 |
| XPL | 7/27 06:41 做空盯盘：OI/MC=27.03%>20%(L-007门1)，合约端2.7倍现货，庄家控场 | L-007 门1 |
| FARTCOIN | 7/27 06:41 做空盯盘：OI/MC=24.94%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| PUMP | 7/27 06:41 做空盯盘：派发0/3项，trend_confirmation(价+52%/OI+60%)多头拥挤+现货CVD+2.14M在买+stable_carry | 派发不足+方向偏多 |
| ENA | 7/27 06:41 做空盯盘：派发0-1/3项，trend_confirmation(价+11%/OI+7%)多头拥挤+stable_carry | 派发不足+方向偏多 |
| PENGU | 7/27 06:41 做空盯盘：派发0-1/3项，trend_confirmation(OI+16.8%价+2.2%)新多进场+stable_carry无flip | 派发不足+方向偏多 |
| AAVE | 7/27 06:41 做空盯盘：派发0/3项，现货CVD+9.37M明显吸筹，B档基本面币降级(L-009) | 派发不足+现货吸筹(L-009) |
| TRUMP | 7/27 06:41 做空盯盘：派发2/3项(OI unwind+费率向零)但<3项 且 1d range~4%<20%(做空铁律)，观望非入场 | 派发不足+做空铁律 |
| XPL | 7/27 07:38 做空盯盘：OI/MC≈26.9%>20%(L-007门1)，合约端2.7倍现货 | L-007 门1 |
| FARTCOIN | 7/27 07:38 做空盯盘：OI/MC≈24.9%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| LIT | 7/27 07:38 做空盯盘：bid_support买方防守(L-007门7)，bid/ask=1.487，买墙$586K>>卖墙$71K | L-007 门7 |
| 多头建仓组 | 7/27 07:38 做空盯盘：AAVE/ENA/1000PEPE/VIRTUAL/CRV/ONDO/TRUMP/APT/PENGU 全price_up_oi_up多头建仓，做空方向不对 | 方向不匹配 |
| FARTCOIN | 7/27 08:42 做空盯盘：OI/MC=24.76%>20%(L-007门1) | L-007 门1 |
| XPL | 7/27 08:42 做空盯盘：OI/MC=26.67%>20%(L-007门1)，合约端2.7倍现货 | L-007 门1 |
| LIT | 7/27 08:42 做空盯盘：bid_support买方防守(L-007门7)，bid/ask=1.471，买墙$59.6万>>卖墙$7.3万 | L-007 门7 |
| AERO | 7/27 08:42 做空盯盘：bid_support买方防守(L-007门7)，bid/ask=1.432，买墙$31.5万，卖墙$0 | L-007 门7 |
| PUMP | 7/27 08:42 做空盯盘：期货CVD+14.19M vs 现货-1.80M 合约独推(L-005)，多空皆砍 | L-005 |
| OP | 7/27 08:42 做空盯盘：派发0/3项，long_liquidation多头割肉unwind+现货CVD+$1.52M吸筹 | 派发不足+现货吸筹 |
| FIL | 7/27 08:42 做空盯盘：派发0/3项，short_covering空头回补(价+2.16%/OI-25.21%)方向转中性 | 空头回补 |
| DOT | 7/27 08:42 做空盯盘：派发0/3项，trend_confirmation多头趋势拥挤+bid_heavy护盘轧空风险 | 派发不足+方向偏多 |
| 1000BONK | 7/27 08:42 做空盯盘：派发1/3项，现货CVD+$2.46M吸筹+已跌25%接近超卖(做空铁律)+费率转正轧空风险 | 派发不足+现货吸筹+已跌透 |
| XPL | 7/27 09:39 做空盯盘：OI/MC=26.58%>20%(L-007门1)，合约端2.66倍现货，庄家控场 | L-007 门1 |
| ENA | 7/27 09:39 做空盯盘：派发0项，trend_confirmation late_long_crowding(价+16%/OI+12.8%)多头拥挤+现货未抛售，B档基本面降级(L-009) | 派发不足+方向偏多(L-009) |
| AERO | 7/27 09:39 做空盯盘：派发1/3项，long_liquidation被动去杠杆(价-7.5%/OI-10.2%)+aligned_selling非背离，追空接飞刀 | 派发不足+被动去杠杆 |
| 1000PEPE | 7/27 09:39 做空盯盘：派发0项，trend_confirmation(价+24%/OI+59.7%)极度多头拥挤+现货CVD+5.9M吸筹 | 派发不足+方向偏多 |
| ESP | 7/27 10:36 做空盯盘：OI/MC=27.35%>20%(L-007门1)+费率-0.155%extreme_negative+spot CVD/futures CVD双正spot_buying_confirms=真轧空(门5)，14d+62.78%/OI+399.5%极度延伸 | L-007门1+门5 |
| AAVE | 7/27 10:36 做空盯盘：14d price_up_oi_up(+5.32%/OI+1.02%)多头建仓+passive_spot_bid_absorption现货吸筹，B档基本面降级 | 方向不匹配+L-009 |
| PENGU | 7/27 10:36 做空盯盘：14d price_up_oi_up(+6.67%/OI+13.69%)多头建仓+现货吸筹+mild_positive费率 | 方向不匹配 |
| APT | 7/27 10:36 做空盯盘：14d price_up_oi_up(+4.74%/OI+4.07%)多头建仓+现货吸筹 | 方向不匹配 |
| 多头建仓组 | 7/27 10:36 做空盯盘：LIT/ENA/1000BONK/XPL/LDO/ONDO/AERO/JTO/VIRTUAL/BEAT/FIL/OP/FARTCOIN/WIF/ASTER 全 new_longs_building 多头建仓 | 方向不匹配 |
| XPL | 7/27 11:38 做空盯盘：OI/MC=26.6%>20%(L-007门1)，合约端2.66倍现货，庄家控场 | L-007 门1 |
| AAVE | 7/27 11:38 做空盯盘：4h标shorts_pressuring但14d price_up_oi_up+现货CVD+9.5M吸筹(mixed/divergent taker1.03)，B档基本面降级 | 方向不匹配+L-009 |
| INJ | 7/27 11:38 做空盯盘：14d price_up_oi_up(+3.96%/OI+8.53%)+passive_spot_bid_absorption，做空方向不对 | 方向不匹配 |
| APT | 7/27 11:38 做空盯盘：14d price_up_oi_up(+4.60%/OI+4.08%)+passive_spot_bid_absorption，做空方向不对 | 方向不匹配 |
| PENGU | 7/27 11:38 做空盯盘：14d price_up_oi_up(+6.37%/OI+13.53%)mild_positive费率+现货吸筹，做空方向不对 | 方向不匹配 |
| LIT | 7/27 11:38 做空盯盘：14d price_down_oi_down(-6.44%/OI-23.52%)多头去杠杆洗盘,非派发,空头该平非加 | 方向不匹配(多头washout) |
| INJ | 7/27 12:36 做空盯盘：安全门通过 OI/MC=8.33%，派发0/3(30d trend_confirmation价+6.24%/OI+21.63% late_long_crowding+CVD双负同向aligned selling非背离+stable_carry) | 派发不足+多头拥挤 |
| 1000PEPE | 7/27 12:36 做空盯盘：安全门通过 OI/MC=8.90%，派发0/3(30d价+24.49%/OI+57.69%多头拥挤+现货CVD+5.88M吸筹+费率转正升) | 派发不足+方向偏多 |
| PENGU | 7/27 12:36 做空盯盘：安全门通过 OI/MC=8.29%，派发0-1/3(30d价+3.16%/OI+22.45%多头拥挤+弱背离spot近持平+stable_carry费率转正) | 派发不足+多头拥挤 |
| BANK | 7/27 14:36 做空盯盘：OI/MC=33.0%>20%(L-007门1)+4h价格+33.9%过度延伸，合约端0.33倍现货 | L-007 门1 |
| US | 7/27 14:36 做空盯盘：OI/MC=32.4%>20%(L-007门1)，合约端占比过高 | L-007 门1 |
| FIL | 7/27 14:36 做空盯盘：short_covering_rally空头回补(价+2.53%/OI-24.69%)方向转中性+latest spot taker1.43转买，派发0/3项 | 空头回补 |
| ICP | 7/27 14:36 做空盯盘：14d price_down_oi_up但30d trend_confirmation/late_long_crowding(价+1.91%/OI+5.89%)多头拥挤+latest taker1.22转买+carry_normalization费率转正，派发0/3项 | 派发不足+多头拥挤 |
| AKE | 7/27 15:40 做空盯盘：OI/MC=62.87%>20%(L-007门1)，合约端0.63倍现货，庄家控场；24h flush -56.72% OI -50.55% | L-007 门1 |
| ESP | 7/27 16:39 做空盯盘：OI/MC=27.25%>20%(L-007门1)+费率-0.116%extreme_neg+现货/期货CVD双正=真轧空(门5)，14d+39.2%/OI+343.4% | L-007门1+门5 |
| DEXE | 7/27 16:39 做空盯盘：Top10=98.66%庄家地盘(L-007门3)+14d-93.34%归零已跌透(做空铁律禁追)+现货CVD+27M吸筹 | L-007门3+做空铁律 |
| 多头建仓组 | 7/27 16:39 做空盯盘：BEAT/PEPE/LDO/JTO/ZRO/AAVE/1000PEPE/PUMP/ENA/LIT/PENGU/INJ/WLFI/ETHFI 全 new_longs_building 多头建仓(price_up_oi_up+正费率) | 方向不匹配 |
| AAVE | 7/27 16:39 做空盯盘：14d多头建仓+现货CVD吸筹(B档基本面币L-009降级) | 派发不足+现货吸筹(L-009) |
| BANK | 7/27 15:40 做空盯盘：OI/MC=24.28%>20%(L-007门1)+期货CVD+267M vs 现货-2.12M合约独推(L-005) | L-007门1+L-005 |
| ESP | 7/27 15:40 做空盯盘：OI/MC=27.82%>20%(L-007门1)+费率-0.157%extreme_neg+现货/期货CVD双正=真轧空(门5) | L-007门1+门5 |
| PUMP | 7/27 15:40 做空盯盘：期货CVD+13.22M vs 现货-1.68M合约独推+现货不跟(L-005)，多空皆砍 | L-005 |
| JTO | 7/27 15:40 做空盯盘：安全门通过OI/MC=8.15%，派发0/3(aligned_selling双负非背离+long_liquidation多头割肉已跌23.7%+stable_carry)+latest taker转买接近超卖 | 派发不足+做空铁律 |
| BANK | 7/27 18:37 做空盯盘：OI/MC=22.68%>20%(L-007门1)+14d+758.9% 期货CVD+263M vs 现货-2.26M合约独推(L-005)，路径B崩盘候选(4h-32.2%/24h-48.96%)但庄家控盘多空皆砍 | L-007门1+L-005 |
| VIRTUAL | 7/27 18:37 做空盯盘：14d price_up_oi_down(+7.37%/-1.34%)多头出清+spot CVD+773K现货买入确认(spot_buying_confirms)，做空方向不对 | 方向不匹配 |
| 多头建仓组 | 7/27 18:37 做空盯盘：BEAT/PUMP/ZRO/LAB/PENGU/JTO/AAVE/ENA/WLFI/XPL 全 new_longs_building 多头建仓，做空方向不对 | 方向不匹配 |
| 多头建仓组 | 7/27 19:40 做空盯盘：BEAT(+60.5%)/ZRO(+10.5%)/LDO(+30.1%)/TRUMP/PENGU/PUMP 全 price_up_oi_up 多头建仓，做空方向不对 | 方向不匹配 |
| PUMP | 7/27 19:40 做空盯盘：期货CVD+17.12M vs 现货-1.32M 合约独推+现货不跟(L-005)，多空皆砍 | L-005 |
| FIL | 7/27 19:40 做空盯盘：安全门通过 OI/MC=10.72%，派发0/3(short_covering空头回补价+2.25%/OI-4.76%转中性+双负同向aligned selling非背离+stable_carry) | 派发不足+空头回补 |
| AERO | 7/27 19:40 做空盯盘：派发0/3(long_unwind多头割肉去杠杆价-4.21%/OI-8.93%已跌+aligned_selling接飞刀+stable_carry) | 派发不足+被动去杠杆 |
| WIF/OP/JTO | 7/27 19:40 做空盯盘：WIF空头平仓(price_up_oi_down)+OP/JTO多头出清(price_down_oi_down)+现货吸筹，做空方向不对 | 方向不匹配 |
| FARTCOIN/XPL/LAB/AKE | 7/27 19:40 做空盯盘：OI/MC>20%(L-007门1) | L-007门1 |
| AKE | 7/27 20:38 做空盯盘：OI/MC=63.8%>20%(L-007门1)，合约端6.4倍现货，庄家控场 | L-007门1 |
| XPL | 7/27 20:38 做空盯盘：OI/MC=26.6%>20%(L-007门1)，合约端占比过高 | L-007门1 |
| LAB | 7/27 20:38 做空盯盘：OI/MC=71.9%>20%(L-007门1)，合约端7.2倍现货 | L-007门1 |
| BANK | 7/27 20:38 做空盯盘：OI/MC=22.3%>20%(L-007门1)+14d+725%妖币暴涨后崩-50%+费率仍正=拉高派发后崩盘剧本 | L-007门1+L-008 |
| BEAT/BTW/ZRO | 7/27 20:38 做空盯盘：spot-led上涨/bullish accumulation(现货CVD正现货吸筹)，做空逆势 | 方向不匹配 |
| PUMP | 7/27 20:38 做空盯盘：期货CVD+16.7M vs 现货-1.08M合约独推(L-005)+30d现货CVD转正late_long_crowding多头拥挤，派发0/3 | L-005+派发不足 |
| PENGU | 7/27 20:38 做空盯盘：派发1/3(trend_confirmation late_long_crowding价+2.9%/OI+26.7%多头拥挤+stable_carry) | 派发不足+多头拥挤 |
| FIL | 7/27 20:38 做空盯盘：派发0-1/3(short_covering_rally空头回补价+2.4%/OI-5.5%方向转中性+最新taker1.23转买) | 空头回补 |
| BANK | 7/27 22:34 做空盯盘：OI/MC=22.39%>20%(L-007门1)+14d 期货CVD+265.70M vs 现货-1.11M=合约独推(L-005)，24h-54.49%崩盘路径B候选庄家控盘多空皆砍 | L-007门1+L-005 |
| PUMP | 7/27 22:34 做空盯盘：期货CVD+16.03M vs 现货-1.59M 合约独推+现货不跟(L-005)，14d price_up_oi_up+40%方向偏多，多空皆砍 | L-005 |
| MON | 7/27 22:34 做空盯盘：安全门通过 OI/MC=11.51%，派发0/3(flow blocked+30d late_long_crowding多头拥挤+费率carry_normalization转正)，14d多头出清vs30d多头拥挤方向矛盾 | 派发不足+方向矛盾 |
| BANK | 7/27 23:40 做空盯盘：OI/MC=21.92%>20%(L-007门1)+14d+639% 期货CVD+266.95M vs 现货-704.81K=合约独推(L-005)，路径B崩盘候选(4h-21%/24h-55%)但庄家控盘多空皆砍 | L-007门1+L-005 |
| ZRO | 7/27 23:40 做空盯盘：门1通过OI/MC=10.65%，但14d price_up_oi_up(+7.62%/OI+39.05%)+spot_buying_confirms(现货CVD+1.67M)多头建仓，scanner的shorts_pressuring仅4h短线噪声，做空方向不对 | 方向不匹配 |
| LA | 7/28 01:39 做空盯盘：OI/MC≈118%(scanner OI 23.6M/MC 20M)>20%(L-007门1)，合约端是现货端1.2倍，极端庄家控盘 | L-007门1 |
| ALLO | 7/28 01:39 做空盯盘：OI/MC≈43.6%(OI 29.2M/MC 66.9M)>20%(L-007门1)，合约端占比过高 | L-007门1 |
| BANK | 7/28 01:39 做空盯盘：OI/MC=20.96%>20%(L-007门1)+14d+565.9% 期货CVD+264.43M vs 现货-825K=合约独推(L-005)，路径B崩盘候选(24h-58.26%/OI-60.89%)但庄家控盘多空皆砍 | L-007门1+L-005 |
| ZRO | 7/28 01:39 做空盯盘：门1过OI/MC=10.81%，派发0-1/3(mixed现货CVD+0.8M吸筹+trend_confirmation/late_long_crowding价+21%/OI+58%多头拥挤+carry_normalization)，方向偏多 | 派发不足+方向偏多 |
| WLFI | 7/28 01:39 做空盯盘：门1过OI/MC=8.25%+门7 ask_heavy(卖墙7.04M>买墙3.08M)，派发0-1/3(aligned_selling双负非背离+new_shorts_building价-4.5%/OI+16%空头已加仓非高位unwind+stable_carry费率未向零)，追跌接盘/轧空风险 | 派发不足+新空拥挤 |
| AAVE | 7/28 01:39 做空盯盘：门1过OI/MC=8.63%+门7 bid_heavy买墙4.2M防守，派发0/3(mixed现货CVD+10.4M强吸筹+TVL30d+17.76%+holder增)，B档DeFi蓝筹L-009降级 | 派发不足+现货吸筹(L-009) |
| PEPE | 7/28 02:39 做空盯盘：门1过OI/MC=8.36%(secondary)，但14d price_up_oi_up(+7.30%/OI+18.73%)多头建仓+30d现货CVD+4.37M吸筹(perp lane缺失partial)，scanner的shorts_pressuring仅4h噪声，做空方向不对 | 方向不匹配 |
| ZRO | 7/28 02:39 做空盯盘：门1过OI/MC=10.79%，14d price_up_oi_up(+7.92%/OI+41.33%)+spot_buying_confirms(现货CVD+1.75M/+0.81M)多头建仓+crowded_longs，做空方向不对 | 方向不匹配 |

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