# 交易场景 · 行为准则(项目级)

> 本文件是「交易」场景的行为约定,会话启动自动加载。
> 范围:加密现货/合约/链上/打新。**这里只放规则与心得(原则),不放单笔记录**——单笔记录见 `02_Trades/`,复盘见 `03_Reviews/`,经验见 `04_Lessons/`;设计体系见 `交易经验库-PRD.md`。
> 总原则:本系统只产出研究/决策参考,**不构成交易建议,拍板永远在人**。

---

## 一、硬风控红线(最高优先,决策前第0步必过)

命中任一即拦下,量化超额并给降仓到合规的替代方案,不替用户拍板下单。

- **不准满仓**:单笔保证金 / 权益(`margin ÷ equity`)≤ 30-50%,永远留干火药。
  - ⚠️ 实战教训(T-2026-TRUMP-01):满仓=一单波动即账户全部回撤,无容错。
- **必设止损**:无止损不开仓;止损与入场同时挂(OCO/条件单),不裸挂、不扛单。
- **杠杆克制**:小资金(如100u级)默认杠杆 ≤ 3x;妖币/高波动标的更低。
- **R/R 门槛**:reward_risk ≥ 2 才考虑入场,否则放弃。
- **单笔风险**:risk_usd / 权益 控制在可接受范围(建议 1-3%);小资金核心是"活下来"不是"一把翻倍"。
- **连亏降仓**:连续止损后降仓/冷静期,禁止报复性加仓。
- **不一把梭多个标的**:小资金集中守一个计划,不把本金拆碎导致止损空间被压缩。

## 二、决策与复盘原则

- **入场前锁定、事后不可改**:thesis(逻辑)、invalidation(逻辑失效条件)、stop_price(机械止损)、targets(止盈)。
- **机械止损 vs 逻辑失效分离**:机械止损先于逻辑失效触发,保护本金;不必等 thesis 完全证伪才离场。
- **决策质量独立于结果**:process_score 只看流程(是否锁thesis/设止损/耐心入场/守纪律),**不因盈亏回改**。亏钱但守纪律=好交易;赚钱但off-plan=坏流程。
- **耐心入场优于追高**:看好的标的若已涨高,挂限价等回踩在支撑上方成交,拒绝追现价(止损空间小、R/R更好)。
- **每单必复盘**:平仓后写复盘到 `03_Reviews/R-<交易序号>.md`,算 r_multiple、锁评估、提炼/验证经验。无复盘则闭环断裂。
- **诚实标注边界**:数据缺失、确认不足、样本不够,明确标注,不臆造。

## 三、已沉淀的交易心得(实战提炼,持续验证)

> status: testing(样本少)。命中 trigger 时按 expected_effect 执行;附 falsification_rule 防过拟合。

1. **跌破关键清算簇即降级**(crypto-perp)
   做多轧空标的,若价格跌破入场依赖的下方厚清算簇 → 厚簇从支撑变阻力是结构恶化信号,收紧止损/降级警惕,不放宽止损去扛。
   _证伪:若多次跌破后仍快速收复并到TP,则无效。_

2. **限价等回踩优于追现价**(universal)
   看好的标的已涨高/正回踩 → 挂限价在支撑上方等成交,拒绝追高。

3. **OI 持续 unwind + 费率向零 = 轧空逻辑瓦解,应离场**(crypto-perp)
   轧空做多持仓中,OI 从高位持续下滑且费率向零/转正 → 视为 thesis 走弱,结合价格考虑提前离场,不死等机械止损。
   _证伪:若 OI 下滑但价格仍创新高到TP,则无效。_

4. **小资金满仓是最大风控漏洞**(universal · risk)
   单笔 margin/权益 接近 100% → 强制降仓,设单笔保证金占比上限,永远留干火药。

5. **庄家控盘多维度检测**(universal · methodology · L-006)
   庄家无法同时隐藏所有痕迹。对候选标的过 8 维度清单：OI/价格背离、现货vs永续CVD、链上持仓集中度、交易所净流量、巨鲸转账、订单簿压力、费率异常、流动性。吸筹期≥3项命中→候选深挖；派发期≥3项命中→直接avoid。单一维度异常不决策。
   _证伪:若吸筹信号≥3项但价格持续下跌/派发信号≥3项但价格持续创新高,则权重需重校准。_

6. **做空安全门**(crypto-perp · risk-management · L-007)
   单倍做空垃圾币的核心风险是成为庄家对手盘。做空前必须过7道安全门：OI/市值>20%→avoid、流动性severe_decay→avoid、Top10持仓>50%→avoid、合约独推+现货不跟(L-005)→avoid、费率极端负+价格在涨(真轧空)→avoid、交易所净流出→avoid、买方防守→avoid。命中任一即直接avoid。全部通过后可研究做空时机(仍需等反弹到阻力/不追跌/R/R≥2/带止损)。
   _证伪:若通过安全门的标的仍被庄家拉盘爆空,则阈值需收紧。_

7. **庄家撤离检测与做空窗口**(crypto-perp · market-structure · L-008)
   庄家撤离分四阶段:拉盘→派发→崩盘→阴跌。**做空最佳窗口是派发期中后段**。派发期10大信号:现货/永续CVD背离(极高)、OI从高位unwind(高)、费率向零收敛(高)、Taker卖盘主导、链上集中度下降、交易所净流入、巨鲸转入交易所、订单簿卖方压制、缩量反弹无力、流动性衰减。≥3项命中=派发确认→过L-007安全门→分层入场:3-4项等反弹到阻力(正常仓位),5-6项当前价可入(半仓),7+项当前价可入(正常仓位)。统一用信号判断,不按阶段标签过滤:崩盘后死猫跳反弹到阻力可空,阴跌+费率正持空还能收钱。铁律不妥协:range position<20%绝不做空(已跌透)。
   _证伪:若派发信号≥3项但价格仍创新高且现货CVD跟上转aligned_buying,则庄家是洗盘非撤离,信号无效。_

8. **基本面档位调节做空严格度**(crypto · fundamentals · L-009)
   基本面(月到年的价值)和盯盘(分钟到天的博弈)是两个轴,基本面不是入场信号而是**安全门调节因子**。四层定义:①真实现金流(fee switch/P-F)②护城河(TVL黏性/开发者/切换成本)③供给结构(解锁/通胀,最易暴雷)④叙事(=情绪,非基本面)。分档:A档(BTC/ETH/SOL/HYPE/BNB)、B档(AAVE/UNI/LINK/MKR/LDO/ENA)、C档(多数L2如OP/ARB)、D档(meme+扫出的小市值妖币)。**双向规则**:做空侧——A/B档基本面币一旦现货吸筹(spot CVD转正/aligned_buying/净流入)→派发不成立,提前降级或砍,不必等派发三件套(基本面币现货买盘是底仓,做空易被轧回);做多侧——D档无基本面妖币在"过度延伸/确认缺失"外追加"无基本面"砍点(无下方支撑,庄家撤即归零)。边界:候选已过L-007+L-008派发≥3项时结构信号优先,基本面只调仓位不否决。
   _证伪:若A/B档基本面币在现货吸筹下仍持续下跌到TP,则"基本面=安全垫"无效;若D档妖币无基本面但做多到TP,则"无基本面必砍"过严。_

9. **卖方主导做空路径**(crypto-perp · market-structure · L-010)
   不是庄家派发也可以做空,只要不是庄家控盘。L-008 派发检测瞄准的是"庄家高位出货"(OI 从高位 unwind + CVD 背离),但市场大部分时间不是庄家在出货。路径C(L-010)平级于 L-008,覆盖空头碾压和多头割肉场景。三条件:①L-007 7门全过(非庄家地盘)②14d 偏空(price_down_oi_up 空头加仓 或 price_down_oi_down 多头出清 + aligned_selling 确认)③30d CVD aligned_selling(现货+期货同向卖,卖方主导)。辅助:费率非极端负(>-0.05%)、range>20%、门7非 bid_support、4h K线非 bullish 反转。R/R 通常不如 L-008 但覆盖更广。仓位比 L-008 更保守(妖币≤1x,主流≤2x),因为 aligned_selling 可能随时反转。
   _证伪:若路径C通过的标的被轧空(价格反弹穿透止损),则需收紧辅助条件(如加 K线形态确认);若 aligned_selling 持续但价格横盘不跌,则"卖方主导"判断需重新评估。_

10. **庄家砸盘前兆检测**(crypto-perp · risk-management · L-011)
    做多庄家币的核心风险不是"庄家控盘"本身,而是"庄家砸盘"。庄家砸盘前必须有人接货,不可能无声无息——五层预警信号:①现货 CVD 减速(latest spot taker 从 >1.1 降到 <0.95,庄家开始卖现货)②OI 增长减速(1h OI Δ 与 1d OI Δ 背离,庄家不再加仓)③费率极端(>0.1%,多头过度拥挤,庄家可反手砸)④订单簿翻转(bid_support→ask_heavy,卖压在增加)⑤量价背离(价格新高+量缩+RSI/MACD bearish divergence)。≥2项→降级减仓一半,≥3项→直接离场。五层信号来源于现有 skill:①`detect_spot_perp_flow_divergence` ②`perp_contract_analysis` ③`perp_contract_analysis` ④`review_perp_orderbook_pressure` ⑤`kline_pattern_recognition`。
    _证伪:若≥3项命中但价格继续涨到TP,则阈值需调整;若某层信号持续假阳性,降权或剔除。_

11. **庄家控盘做多检测**(crypto-perp · methodology · L-012)
    做空需 L-007 过滤庄家控盘(做庄家对手盘=给庄家送钱),但做多反而可以跟庄——庄家控盘恰恰是币能拉几倍的原因。做多应区分"庄家在吸筹"和"庄家在出货":吸筹信号=现货 CVD 正+aligned_buying+费率非极端正+range非贴顶;出货信号=现货 CVD 负(L-005)+mixed/divergent+费率极端正+range贴顶。≥2项吸筹→可以做多(跟庄吃波段,杠杆≤2x),≥2项出货→直接砍。和 L-011 的关系:L-012 判断能不能跟庄,L-011 判断什么时候该跑。
    _证伪:若吸筹≥2项但价格持续下跌,则"跟庄"逻辑失效;若出货≥2项但价格仍创新高且现货CVD跟上,则庄家是洗盘非出货。_

## 四、分析工作流约定

- **1000 前缀合约包（如 1000PEPE、1000BONK、1000XEC）**:底层标的完全相同，合约端（OI/费率/CVD/perp_contract_analysis）用 1000 前缀查，**其余所有辅助数据**（链上持仓集中度/巨鲸转账/交易所流量/流动性/holder_distribution/spot_perp_flow_divergence/analyze_open_interest_price_divergence/detect_funding_rate_regime_shift/analyze_taker_flow_imbalance/kline_pattern_recognition/track_exchange_inflow_outflow_pressure）用底层标的（去掉 1000 前缀）查。**在阶段 2/2.5/3 遇到 1000 前缀候选时，合约端 skill 用 1000 前缀，其余 skill 全部改用底层 symbol。**

- **数据源**:合约结构用 `perp_contract_analysis`;做多候选 `altcoin_scanner_perp`;现货突破 `altcoin_breakout_scanner_spot`;清算簇 `detect_liquidation_cluster_risk`(兜底: `binance_data.py lsratio` 多空比间接判断);大盘 `daily_market_overview`;宏观体制 `crypto_macro_overview`;OI 暗流——单币版 `detect_oi_dark_flow_setup`,批量版 `rank_oi_dark_flow_candidates`;做空候选池——路径A `perp_scanner_candidates`(正费率+OI上升+市值≤2B+24h量≥$20M),路径B `capitulation_rebound_scanner`(崩盘+OI去杠杆+真实清算);崩盘反弹评分 `capitulation_rebound_setup`;派发检测——`analyze_open_interest_price_divergence`、`analyze_taker_flow_imbalance`、`detect_funding_rate_regime_shift`、`detect_holder_distribution_trend`、`track_exchange_inflow_outflow_pressure`、`monitor_whale_transfer_anomalies`、`detect_token_liquidity_decay`。

- **数据兜底工具（skill 不可用时替代）**: 当 cmc-skill-hub 的 skill 返回 blocked/error 时，用以下 Python 脚本从公开 API 获取同等数据，无需 key。脚本输出格式与 skill 尽量对齐，使用方式：`python3 99_Meta/tools/<脚本> <命令> <SYMBOL>`。
  ```text
  ┌──────────────────────┬───────────────────────────────────────┬──────────────────────────────┐
  │ skill 被 blocked     │ 兜底工具                              │ 关键命令                     │
  ├──────────────────────┼───────────────────────────────────────┼──────────────────────────────┤
  │ perp_contract_analysis│ okx_data.py 或 binance_data.py       │ oi <SYMBOL> / funding <SYMBOL> │
  │ kline_pattern_recognition│ okx_data.py 或 binance_data.py    │ klines <SYMBOL> 4H           │
  │ detect_spot_perp_flow   │ binance_data.py（taker 买卖比替代） │ takerls <SYMBOL>             │
  │ 缺 CVD 方向判断          │ 同上                               │ takerls <SYMBOL>             │
  │ detect_funding_rate_regime│ okx_data.py 或 binance_data.py   │ funding-history <SYMBOL>     │
  │ score_holder_concentration│ cmc_holder.py（已有）              │ <SYMBOL> --json              │
  │ detect_liquidation_cluster│ `binance_data.py lsratio` 多空比间接判断 │ lsratio <SYMBOL>             │
  └──────────────────────┴───────────────────────────────────────┴──────────────────────────────┘
  ```
  **Taker 买卖比替代 CVD 方向判断规则**: Binance 的 `takerls` 返回买/卖比，>1.1=买方主导（≈ aligned_buying），<0.9=卖方主导（≈ aligned_selling），0.9-1.1=均衡。连续 N 根周期同向可确认趋势。速率变化（快速从 >1.1 降到 <0.95）≈ CVD 减速信号（L-011 第①条）。
  **多空比替代清算风险判断规则**: Binance 的 `lsratio` 返回全网多空账户比，long>65% 或 short>65% 视为拥挤，对应清算风险高。`toplsratio` 返回大户多空持仓比，>2.0 或 <0.5 为极端值（往往是反向指标）。两者结合使用：多空比极端 + 价格在关键位 = 清算事件可能触发。
  **OKX 上未上架的币种**（如 EUL 等小市值）先用 Binance 查，Binance 也查不到时跳过该 skill，标注"数据缺失"。

- **OI 硬底线分级**: 做多候选的 OI < $3M 不碰；$3-8M 警惕标注，杠杆≤1x，仓位减半；≥$8M 正常处理。做空候选不做此限制（低 OI 本身是空头信号之一）。

- **BTC.D 趋势检查**: 做多盯盘前查 BTC.D（比特币市占率）。BTC.D 上升（>0.5%/周）→ 山寨币压力大，做多更严格（仅 L-012≥4 项）；BTC.D 下降（<-0.5%/周）→ 山寨币季节，做多可适当放宽。数据来源：`daily_market_overview` 中的 BTC dominance 字段。

- **数据降级兜底路径**: 当 perp 相关数据全部 blocked 但 spot 数据可用（如 `altcoin_breakout_scanner_spot` 排名靠前 + narrative 评分 ≥7）：降级为 spot-only 分析（仅用 klines + spot CVD 判断），杠杆≤1x，仓位减半，设更紧止损（1.5× ATR），标注"spot-only 降级入场"。若 narrative <7 且无催化剂确认，直接砍。

- **催化剂评估**: 深挖阶段，检查 scanner 返回的 narrative 评分。≥7 视为催化剂确认；<7 时补跑 `web_search` 或 `coinmarketcap_news` 验证近期催化剂；无催化剂确认→砍。

- **盯盘拆分为两个独立 agent(各跑各的,互不阻塞)**:

  **【Agent A:做多盯盘】**
  ⚡ 并行原则：互不依赖的 skill 调用必须并行跑（同一轮内同时发出），不要串行等待。
  1. **并行跑** `daily_market_overview{preview:true}` + `crypto_macro_overview{preview:true}` + `altcoin_scanner_perp{preview:true}` + `altcoin_breakout_scanner_spot{preview:true}`。**隐私币赛道强制纳入**：scanner 的 universe 中必须包含 `99_Meta/privacy-coins.md` 的全部 11 个隐私币（ZEC/DASH/ROSE/SCRT/ZEN/XMR/NYM/BEAM/ARRR/MANTA/ALEO），不依赖 scanner 自身筛选。
  2. 筛选:有现货确认的轧空/多头蓄势/有真实催化剂的突破;过滤过度延伸(涨幅过大/RSI过热)、数据降级、确认缺失。**L-005(合约独推+现货不跟)→直接砍（不论多空都不碰）。OI/市值>20% 不直接砍——只做警惕标注，继续深挖（庄家控盘恰恰是币能拉几倍的原因，做多是庄家的队友）。**
  3. 初筛通过→深挖（**并行跑**）:`perp_contract_analysis{4h}` + `detect_spot_perp_flow_divergence{30d}`(做多看aligned_buying) + `kline_pattern_recognition{4h}` + `detect_liquidation_cluster_risk`
     **兜底**：以上 skill 任一返回 blocked/error → 用 `python3 99_Meta/tools/binance_data.py oi <SYMBOL>` 补 OI 和费率，`python3 99_Meta/tools/binance_data.py takerls <SYMBOL>` 替代 CVD 方向判断，`python3 99_Meta/tools/okx_data.py klines <SYMBOL> 4H` 补 K 线。清算数据不可用则用 `python3 99_Meta/tools/binance_data.py lsratio <SYMBOL>` 看多空比间接判断清算风险，标注"清算数据转为多空比代理"。
     **催化剂评估**（并行）：检查 scanner 的 narrative 评分，≥7 通过；<7 则补跑 `web_search` 验证近期催化剂，无催化剂确认→砍。
  3b. 深挖通过→L-012 庄家控盘做多检测 + L-011 砸盘前兆检测（并行跑，增强安全网）：
     **L-012 庄家控盘做多检测（判断庄家是在吸筹还是出货，决定是否跟庄）：**
     | 信号 | 吸筹（可以做多） | 出货（不能做多） | 数据来源 |
     |------|-----------------|-----------------|---------|
     | 现货 CVD | 正（现货在跟进买） | 负（L-005 合约独推+现货出货） | `detect_spot_perp_flow_divergence`，兜底: `binance_data.py takerls <SYMBOL>` |
     | 14d 方向 | price_up_oi_up（多头建仓） | price_up_oi_up 但现货 CVD 负 | `perp_contract_analysis`，兜底: `binance_data.py oi <SYMBOL>` |
     | 30d flow | aligned_buying（现货+期货同向买） | mixed/divergent（背离） | `detect_spot_perp_flow_divergence`，兜底: `binance_data.py takerls <SYMBOL>` |
     | 费率 | 非极端正（<0.1%） | 极端正（>0.1%，费率收割） | `perp_contract_analysis`，兜底: `binance_data.py funding <SYMBOL>` |
     | range position | 非贴顶（<90%）+ 量能未衰减（vol_ratio>0.8） | 贴顶（>90%）+ **OI 下降**（庄家出货）而非单纯贴顶 | `kline_pattern_recognition`，兜底: `binance_data.py klines <SYMBOL> 4h` |
     **注意**：价格从支撑位启动后涨幅 <30% 且 aligned_buying 持续 → range 条件放宽到 <95%（不给趋势跑了的判断判死刑）。
     **≥2 项吸筹信号→可以做多（跟庄吃波段），≥2 项出货信号→直接砍。**
     **L-011 砸盘前兆检测（五层预警，≥2项→降级减仓一半，≥3项→直接离场）：**
     | 信号 | 阈值 | 数据来源 |
     |------|------|---------|
     | ① 现货 CVD 减速 | latest spot taker 从 >1.1 降到 <0.95 | `detect_spot_perp_flow_divergence{30d}`，兜底: `binance_data.py takerls <SYMBOL>` |
     | ② OI 增长减速 | 1h OI Δ 与 1d OI Δ 背离（1h 跌/1d 涨） | `perp_contract_analysis{4h}`，兜底: `binance_data.py oi <SYMBOL>` |
     | ③ 费率极端 | > 0.1%（多头拥挤，庄家可反手砸） | `perp_contract_analysis{4h}`，兜底: `binance_data.py funding <SYMBOL>` |
     | ④ 订单簿翻转 | bid_support → ask_heavy/seller_capping | `review_perp_orderbook_pressure` |
     | ⑤ 量价背离 | 价格新高 + 量缩 + RSI/MACD bearish divergence | `kline_pattern_recognition{4h}`，兜底: `binance_data.py klines <SYMBOL> 4h` |
     **L-011 和 L-012 的关系：L-012 判断能不能跟庄，L-011 判断什么时候该跑。两者并行跑，互不依赖。**
  4. 结合 regime/F&G 判断进攻/防御日，**防御日分级**：
     - **进攻日**（regime≥70 或 F&G≥50）：正常执行，杠杆≤3x
     - **选择性日**（regime 50-70 或 F&G 30-50）且 regime ≥ 50：仅 L-012≥4 项吸筹 + 催化剂确认的标的可入场，杠杆≤1.5x，单笔风险 1%
     - **防御日**（regime<50 且 F&G<30）：仅 L-012≥3 项吸筹 + 催化剂确认的标的可入场，杠杆≤1x，单笔风险 1%，仅路径A（回踩入场）
     做多四件套(entry=支撑上方限价,stop=结构失效位,target≥T1,R/R≥2,杠杆≤3x妖币更低,单笔风险1-3%)。未到点只说触发价位。**L-012 通过的标的，杠杆 ≤2x（跟庄做多比纯多头建仓风险更高）。**
     **入场触发条件（两条路径，满足其一即可）：**
     - **路径A（回踩入场）**：价格回踩到动态支撑位（4h EMA20 / fib 0.382 / 前低，取三者中位值）+ 4h 出现 bullish 反转形态（hammer/morning star/engulfing）+ 量比 > 0.8x。限价入场，不追现价。
     - **路径B（突破入场）**：价格突破前高/关键阻力位 + 4h 收盘确认突破 + 量比 > 1.2x。可在突破后回踩到阻力变支撑位时限价入场，杠杆≤1.5x（突破跟进的 R/R 弱于回踩）。
     **仓位计算公式**：名义仓位 = 权益 × 单笔风险% ÷ (entry - stop)；限制杠杆 = 名义仓位 ÷ 权益 ≤ 该标的允许的最大杠杆；实际仓位 = min(名义仓位, 权益 × 最大杠杆)。例：权益 1000u，风险 2%，entry $1.50，stop $1.42 → 名义仓位 = 1000×2%÷0.08 = 250u，杠杆 = 250÷1000 = 0.25x（未超限，取 250u）。
     **持仓管理规则（入场后）**：
     - **移动止损**：浮盈达到 1.5× R 后，移动止损到保本价（entry）
     - **分批止盈**：T1 减仓 50%，T2 清仓剩余 50%（或移动止损保本后让利润跑）
     - **加仓条件**：禁止加仓（单一标的单笔入场，不加仓不加杠杆）
     - **时间止损**：持仓超过 14 天未达 T1 → 平仓，释放资金
     - **L-011 触发**：持仓期间 L-011 砸盘前兆 ≥2 项→减仓一半，≥3 项→直接离场（覆盖 stop 优先）
     **候选优先级排序**：吸筹信号数（0-5）× 催化剂评分（0-10）× 结构质量系数（0.5/0.75/1.0，对应 range>70%/30-70%/<30%）。取分最高的 2 个深挖。
     **观察区超时淘汰**：同一标的在观察区连续跟踪超过 14 天未触发入场 → 自动移出，标注"超时淘汰"。若 14 天内结构改善（如 30d flow 从 divergent 转 aligned_buying）可重新纳入。
     **解锁悬顶检查**：给四件套前，必须跑 `analyze_token_unlock_impact`(参数 token_id_or_symbol + window 30d/90d)。大额近期解锁（>流通量 1%）→ 直接砍或降级（杠杆减半，止损收紧 1.5× ATR）。
  5. 报告:【做多盯盘】+ 大盘定调 + 做多机会 + 【庄家控盘做多检测】(L-012 吸筹/出货信号) + 【砸盘前兆】(L-011 五层预警) + 被砍原因 + cost + 【术语解释】。推送飞书。同时写入 `05_Reports/YYYY/MM/DD/long-HHMM.md`。
  6. **飞书报告必须包含【术语解释】专栏(详细版,每个术语至少3-5句话,包含:术语定义+判断标准+为什么重要+本轮具体数据+怎么用):** 对每个专业判断给出详细解释,让交易新手也能理解。格式: **术语名** → 含义(1-2句) → 判断标准(阈值是多少) → 本轮具体数据(数值) → 为什么导致砍掉/通过 → 下次怎么用。示例见下方。

  **【Agent B:做空盯盘】**
  ⚡ 并行原则：互不依赖的 skill 调用必须并行跑（同一轮内同时发出），不要串行等待。
  1. **并行跑 4 个扫描**：
	     - `daily_market_overview{preview:true}` — 大盘快照
	     - `crypto_macro_overview{preview:true}` — 宏观体制（流动性+利率+ETF+情绪），给 regime 标签+确认/失效条件，比 daily 的新闻 lane 更稳
	     - `perp_scanner_candidates`(min_funding_rate=-0.01, min_open_interest_change_pct=0, max_market_cap_usd=2B, min_perp_volume_usd_4h=3333333, top_n=20) — 拥挤多头候选（路径A：多头拥挤→派发→做空）
	     - `capitulation_rebound_scanner`(min_drop_pct=-10, min_oi_drop_pct=-10, min_liq_usd_4h=500000, min_oi_usd=10000000, max_confirm=10) — 崩盘去杠杆候选（路径B：崩盘→死猫跳→继续跌→做空）
	     **隐私币赛道强制纳入**：universe 中必须包含有永续的隐私币（ZEC/DASH/ROSE/SCRT/ZEN/XMR/MANTA/ALEO，见 `99_Meta/privacy-coins.md`），但这些币仍需通过 scanner 自身筛选条件。若未进入候选池，在报告中单独列「隐私币赛道快照」说明当前状态。
	     **两条路径合并**：路径A（拥挤多头）和路径B（崩盘去杠杆）的候选都进入同一个 L-007 安全门过滤。路径B 候选需额外关注：崩盘后反弹是否是真反转（用 `capitulation_rebound_setup` 评分），死猫跳反弹到阻力再做空。
  2. 阶段2-安全门（两阶段过滤，先跑门1，砍掉后跳过剩余门）：
     **第一轮—门1（OI/市值>20%→砍）**：对每个候选先跑 `perp_contract_analysis{4h}` 拿 OI/市值，>20% 直接砍，不再检查后续门。**多个候选的 perp_contract_analysis 并行发出。**
     **第二轮—门5/门7/门4（不需 CA，按顺序串行，候选被砍后跳过后续门）**：
     - **门5(费率)**：从门1 `perp_contract_analysis` 已获取，极端负+价格涨→砍。**不需额外 skill 调用。**
     - **门7(买方防守)**：`review_perp_orderbook_pressure`，buyer_defending→砍。不需 CA。**并行发出所有候选。**
     - **门4(L-005)**：`detect_spot_perp_flow_divergence{30d}`，合约独推+现货不跟→砍。不需 CA。**仅门7通过的候选并行发出。**
     **第三轮—门3/门2（需要 CA，按顺序串行，候选被砍后跳过后续门）**：
     - 先并行跑 `altcoin_token_profile` 解析所有剩余候选的 CA，缺 CA 视为通过。
     - **门3(Top10持仓)**：`score_holder_concentration_risk`，>50%→砍。修正：先跑 `monitor_whale_transfer_anomalies` + 对照 `99_Meta/exchange-wallets.md` 扣除交易所钱包，扣除后仍>50%→砍，<50%→通过。**skill 失败兜底**：若 `score_holder_concentration_risk`/`detect_holder_distribution_trend` 报错或 schema 不符，跑 `python3 99_Meta/tools/cmc_holder.py <SYMBOL>`（自动映射 cryptoId + 扣除合约/国库/交易所钱包 + 给门3判定），拿扣除后真实巨鲸 Top10% 作为门3依据，而非标"数据缺失"。
     - **门2(流动性)**：`detect_token_liquidity_decay`，severe_decay→砍。**仅门3通过的候选并行发出。** 缺 CA 视为通过。
     **每条门必须给出具体数值+判定依据。命中任一即砍。候选被砍后不再跑后续门。**
  3. 阶段3-做空路径检测（L-008 派发检测 与 L-010 卖方主导做空 **并行跑**，平级，互不依赖）：
     **仅门2-7 全部通过的候选进入，不限数量，全部必须跑。**
     **L-009 基本面分档（并行，叠加在 L-008/L-010 之上）**：先对候选做基本面分档(A档BTC/ETH/SOL/HYPE/BNB、B档AAVE/UNI/LINK/MKR/LDO/ENA、C档多数L2如OP/ARB、D档meme+小市值妖币)。**若候选是A/B档基本面币 且 `detect_spot_perp_flow_divergence` 显示现货吸筹(spot CVD转正/aligned_buying/净流入)→ 视为真实买盘接盘,直接降级或砍,不等其余信号凑数**(基本面币现货买盘是底仓,做空易被轧回)。报告注明档位+降级依据。**例外**:若 L-008 派发已≥3项确认,结构信号优先,基本面只调小仓位不否决。

     === L-008 派发检测（路径A：庄家高位出货）===
     **核心三件套（并行跑）**：`detect_spot_perp_flow_divergence{30d}`(如阶段2已跑则复用，兜底: `binance_data.py takerls <SYMBOL>`)+`analyze_open_interest_price_divergence`(兜底: `binance_data.py oi <SYMBOL>` + `binance_data.py klines <SYMBOL> 4h`)+`detect_funding_rate_regime_shift`(兜底: `binance_data.py funding-history <SYMBOL>` 或 `okx_data.py funding-history <SYMBOL>`)。
     **辅助四件套（仅≥2项命中时补跑，并行）**：`analyze_taker_flow_imbalance`+`kline_pattern_recognition{4h}`+`detect_holder_distribution_trend`+`track_exchange_inflow_outflow_pressure`(如阶段2已跑则复用)。
     **判定：** ≥3项命中=派发确认→分层入场(3-4项等反弹正常仓位,5-6项当前价半仓,7+项当前价正常仓位)。铁律:range position<20%绝不做空。

     === L-010 卖方主导做空（路径C：不需要庄家出货也能做空）===
     **核心逻辑：** 不是庄家派发也能做空，只要确认"卖方在主导市场"。L-008 瞄准庄家高位出货（OI 从高位 unwind + CVD 背离），L-010 瞄准空头碾压或多头割肉（aligned_selling + 价格在跌）。L-010 的 R/R 通常不如 L-008，但覆盖更广。
     **三条件（缺一不可）：**
     | 条件 | 阈值 | 数据来源 |
     |------|------|---------|
     | ① L-007 全过 | 门1-7 全部通过 | 阶段2 |
     | ② 14d 方向偏空 | price_down_oi_up（空头加仓）或 price_down_oi_down（多头出清）+ aligned_selling 确认 | `perp_contract_analysis{4h}`，兜底: `binance_data.py oi <SYMBOL>` + `binance_data.py klines <SYMBOL> 4h` |
     | ③ 30d CVD 同向卖 | aligned_selling（现货 CVD + 期货 CVD 同向为负），非 divergent/mixed | `detect_spot_perp_flow_divergence{30d}`，兜底: `binance_data.py takerls <SYMBOL>` |
     **辅助确认（三条件满足后，并行跑，用于校准仓位和止损）：**
     - `analyze_taker_flow_imbalance`：net taker 为负（卖 > 买）→ 确认卖方主导；net taker 为正 → 有人在吸筹，L-010 降级，仓位减半。
     - `token_historical_ta{interval:4h, indicators:[RSI,ADX,ATR]}`：RSI < 50（无超卖反弹）、ADX > 20（趋势够强）、ATR 校准止损（≥ 1.5× ATR）。
     - 费率：非极端负（>-0.05%），正费率更优（持空收钱）。
     - range position：> 20%（铁律不变，已跌透不追）。
     - 门7：当前非 bid_support（有人护盘 → L-010 不成立）。
     - 4h K 线：`kline_pattern_recognition{4h}` 非 bullish 反转形态（hammer/morning star 等）。
     **判定：** 三条件 + 辅助全通过 → L-010 通过 → 给做空四件套。仓位比 L-008 保守（妖币 ≤1x，主流 ≤2x），aligned_selling 可能随时反转。报告标注「L-010：卖方主导做空（非庄家派发）」。
     **L-010 失效条件**：L-010 通过后，aligned_selling 持续但价格在 5 天内未创新低（横盘或反弹），且 taker 买/卖比从 <0.9 回升到 >1.0 → 卖方主导逻辑可能被吸筹托底打断，砍。报告标注「L-010 失效：卖方主导但价格不跌，可能有人在吸筹」。**铁律：L-010 通过后跟踪超过 14 天未触发入场 → 自动移出，标注"L-010 超时"。**

  4. L-008 和 L-010 各自独立判定。任一通过即可给四件套。两者同时通过时，L-008 优先（仓位按 L-008 标准）。
  5. 做空四件套(entry=阻力下方限价/当前价,stop=阻力上方/前高上方,target≥T1,R/R≥2,杠杆≤2x妖币≤1x,单笔风险1-3%)。
  6. **报告必须包含【庄家控盘检测】专栏:** 对每个进入深挖的候选,逐项列出 L-007 7门的具体数值:OI/市值(X%,安全/警惕/禁区)、Top10持仓(X%,安全/警惕/禁区)+持有人数、流动性(stable/moderate_decay/severe_decay)、订单簿(buyer_defending/seller_capping/balanced_two_way+最大买卖单量级)、现货vs永续CVD(具体数值,同向/背离)、交易所净流量(净流入/净流出/数据缺失)、巨鲸转账(最近大额/数据缺失)。**综合判定:安全/警惕/高风险(庄家地盘,勿碰)。** 缺失数据如实标注,不臆造。
  7. 报告末尾设【黑名单-庄家控盘】栏,列出本轮命中禁区(OI/市值>20%或Top10>50%或L-005)的标的及具体数值,提醒用户远离。
  8. 报告新增【崩盘去杠杆候选（路径B）】栏：列出 `capitulation_rebound_scanner` 返回的崩盘+OI去杠杆候选，每个给价格跌幅、OI跌幅、清算量、反弹阶段判断。对反弹到阻力位的候选，跑 `capitulation_rebound_setup` 评分（0-100），<40 分=死猫跳确认→可做空，≥40 分=可能真反转→观望。
9. **报告必须包含【庄家控盘检测】专栏:** 对每个进入深挖的候选,逐项列出 L-007 7门+控盘三件套的具体数值:OI/市值(X%,安全/警惕/禁区)、Top10持仓(X%,安全/警惕/禁区)+持有人数、流动性(stable/moderate_decay/severe_decay)、订单簿(buyer_defending/seller_capping/balanced_two_way+最大买卖单量级)、现货vs永续CVD(具体数值,同向/背离)、交易所净流量(净流入/净流出/数据缺失)、巨鲸转账(最近大额/数据缺失)。**综合判定:安全/警惕/高风险(庄家地盘,勿碰)。**
10. 报告末尾设【黑名单-庄家控盘】栏,列出本轮命中禁区(OI/市值>20%或Top10>50%或L-005)的标的及具体数值,提醒用户远离。
  10. 报告:【做空盯盘】+ 大盘定调 + 【庄家控盘检测】(每个候选的具体数值) + 做空机会 + 派发信号命中数+分层建议 + 【黑名单-庄家控盘】+ 被砍原因 + cost + 【术语解释】。推送飞书。**推送顺序：先创建飞书文档 → 拿到文档链接 → 再发群聊摘要（必须包含文档链接）。同时写入 `05_Reports/YYYY/MM/DD/short-HHMM.md`。** 飞书报告必须通过飞书文档(mcp__lark__docx_builtin_import{useUAT:false})发送完整报告,包含术语解释专栏,同时推送群聊摘要。**useUAT 必须为 false（应用 token），用户 token 已过期。**
  11. **飞书报告必须包含【术语解释】专栏(详细版,每个术语至少3-5句话,包含:术语定义+判断标准+为什么重要+本轮具体数据+怎么用):** 对每个专业判断给出详细解释,让交易新手也能理解。格式: **术语名** → 含义(1-2句) → 判断标准(阈值是多少) → 本轮具体数据(数值) → 为什么导致砍掉/通过 → 下次怎么用。术语解释示例:

  - **两个 agent 并行派发,各自独立完成,互不等待。**
- **早期妖币捕捉(每小时盯盘必跑,2026-06-25 新增)**:三扫描后补跑 `rank_oi_dark_flow_candidates`,universe = 当轮 perp/breakout scanner 候选 ∪ 主流币(BTC/ETH/SOL/BNB)∪ 当前跟踪清单。只有 state=`dark_flow`(非 `weak_dark_flow`/`crowded_noise`)+ 评分高 + 通过二次确认才纳入跟踪。

    **术语解释示例(做空方向):**
    - **OI/市值**: 合约持仓量÷流通市值,衡量合约端对现货的影响力。>20%意味着合约端规模远超现货端,庄家可以通过合约低成本操纵价格。本轮AKE OI/MC=223.9%,合约端是现货端的2.2倍,庄家完全控场,做空=给庄家送对手盘→直接砍。
    - **range position**: 价格在近期波动区间中的位置,0%=区间底部,100%=区间顶部。<20%意味着价格已跌透,反弹风险远大于剩余下跌空间。本轮WLD range position=12.8%,庄家已不可能在这个位置出货,OI下降是多头割肉而非庄家派发→铁律拦。
    - **CVD背离**: 现货CVD(累积成交量增量)与永续CVD方向相反。现货CVD跌+永续CVD涨=合约端在拉盘但现货端在出货,是庄家派发的核心信号。但仅CVD背离不够——必须同时看到OI unwind(庄家仓位在减少)才确认派发。本轮VVV现货CVD=-1.67M+永续CVD=+2.15M,但OI在涨而非降,说明新多头在涌入而非庄家在撤退→非派发,砍。
    - **price_down_oi_up**: 价格下跌但OI上升。空头在加仓(或新空头在进场),不是多头建仓。scanner容易误判为"轧空"(因为费率负+OI涨),但需要区分:价格涨+OI涨=多头建仓,价格跌+OI涨=空头碾压。本轮HOME 14d价格-53%+OI+32%=空头在持续加仓,不是轧空→砍。
    - **OI unwind**: OI从高位持续下降,持仓量在减少。如果发生在价格高位或中位=庄家在平仓出货(派发);如果发生在价格低位=多头割肉平仓(被动出清)。关键看range position>20%还是<20%。本轮1000PEPE OI -21.8%但range在50%左右=派发嫌疑,但仅2项信号不满足≥3项阈值→继续观察。
    - **L-005派发陷阱**: 合约独推(永续CVD暴涨)+现货不跟(现货CVD不动或微涨)+极端涨幅(数百%+)=庄家借合约拉盘掩护现货出货。不论多空都不碰——做多接最后一棒,做空给庄家当对手盘。本轮PUMP永续CVD=+4.86M+现货CVD=-1.45M+已涨数百%=L-005触发→多空皆砍。
    - **L-007安全门**: 做空前7道过滤,排除庄家仍在控盘的标的。门1(OI/市值>20%),门2(流动性severe_decay),门3(Top10持仓>50%),门4(L-005),门5(费率极端负+价格涨=真轧空),门6(交易所净流出),门7(买方防守)。命中任一即砍,全部通过才能进派发检测。
    - **L-008派发检测**: 10大庄家撤离信号,≥3项命中=派发确认。信号1(CVD背离,极高),信号2(OI从高位unwind,高),信号3(费率向零收敛,高),信号4-10(辅助确认)。3-4项等反弹正常仓位,5-6项当前价半仓,7+项当前价正常仓位。
    - **分层入场**: 根据派发信号命中数决定入场方式。信号越强,对"等反弹"的要求越松。3-4项=必须等反弹到阻力,正常仓位;5-6项=当前价可入,半仓;7+项=当前价可入,正常仓位。铁律不妥协:range<20%绝不做空。
    - **费率**: 永续合约每8小时结算一次的资金费率。正费率=多头在付钱给空头(做空能收钱),负费率=空头在付钱给多头(做空要付钱)。极端负费率(-0.1%以下)+价格在涨=真轧空,不能做空;价格跌+费率极端负=空头碾压,可以做空但要等反弹。
  - **教训来源**:SYN 14 天涨 +1227%(12倍)全程未被任一 scanner 扫到——`max_gain_threshold:300` 把它挡门外、低 OI/市值不进候选池、"过滤过度延伸"纪律天然与抓妖币早期对立。dark_flow 是补此盲区的二级探针,但仍受限于 universe 必须含该币。
  - **门槛放宽(覆盖早期妖币)**:链上 scanner `max_gain_threshold` 可放宽到 500-1000(原 300),捞起涨中段标的;但放宽必然增噪+增踩雷概率,故**强制二次确认**:暗盘吸筹/突破候选必须跑 `classify_kline_pattern_quality` 查背离方向领先价格 + 现货 CVD 确认 + 非 range 顶部追,三者缺一不进。妖币杠杆 ≤1-2x、必带止损、仓位更小。
  - **诚实边界**:dark_flow 只能抓"已知 universe 内的早期背离",抓不到完全不在视野的新妖币;要真覆盖 SYN 级需大幅放宽全 scanner 市值/涨幅门槛,代价是噪音与踩雷率剧增,与"宁可错过不可踩雷"红线冲突——故定位为增强探针,非万能雷达。
- **深挖增强(到点候选必跑)**:
  - **解锁悬顶** `analyze_token_unlock_impact`(参数 token_id_or_symbol + window 30d/90d):做多/突破候选在给四件套前必查,解锁悬顶是"叙事未被确认"之外的另一个高频杀手——大额近期解锁直接砍或降级。
  - **ATR 风险校验** `design_atr_based_trade_risk_plan`(参数 entry_idea{side,entry_price,ohlcv}+stop_logic{atr_period,atr_multiple}+capital_at_risk):给四件套时用 ATR 校验止损/止盈/仓位,避免止损过紧被区间噪声扫损;手算结构位与 ATR 取更保守者。
  - **支撑阻力共振校准** `review_support_resistance_confluence`(参数 token_id_or_symbol + timeframe 1h/4h/1d):给四件套前用主+上级周期的共振关键位校准 entry/stop——做多 entry 挂共振支撑上方、stop 放共振支撑下方;做空反之。共振位优先于单周期位。
  - **形态质量+背离(领先信号/埋伏用)** `classify_kline_pattern_quality`(参数 symbol + interval 默认4h + lookback≥220):在 `kline_pattern_recognition` 基线之上加 EMA200 + RSI/MACD/OBV 背离 + 形态质量分级。背离=价格未动但动量先转,是提前建仓/埋伏的领先信号;埋伏候选(dark_flow/吸筹亮灯)必跑,确认背离方向是否领先价格,无背离则不提前进。
- **大盘 regime 增强**:解释"为什么进攻/防御日"时,除 `daily_market_overview` 外可补跑 `detect_market_regime`(直接给 regime 标签)+ `decode_macro_event_impact`(CPI/利率/地缘等事件如何传导到 crypto),比 daily 的新闻 lane 更稳,避免被单轮新闻口径漂移误导。
- **盯盘**:定时任务跑分析 → 报告推飞书 + 写入 `05_Reports/YYYY/MM/DD/long-HHMM.md` / `short-HHMM.md`，发送失败则终端备份到同目录。
- **watchlist 维护**:每次盯盘结束后,将进入过深挖的候选(无论是否砍掉)同步到 `99_Meta/watchlist.md`——做多/做空候选写入对应观察区(含触发条件+止损位),被砍标的写入黑名单(含砍掉原因+对应经验)。下轮盯盘启动时先读 watchlist,对已在观察区的标优先复核是否到触发条件,已触发→给四件套,结构恶化→移出或降级。
- **复盘**:每日复盘写 `01_Daily/YYYY-MM-DD-review.md`,交叉对比盯盘筛选 vs 实际涨幅榜/跌幅榜,检查盲区;每周复盘 watchlist 留存率与移出原因;每月复盘过滤标准有效性与 L-006 维度权重。
- **过滤标准**:优先"证据质量高、结构干净"——有现货确认的轧空、明确多头衰竭、有真实催化剂的突破;**过滤掉数据降级、确认缺失、过度延伸(涨幅过大)的妖币**。
- **跟踪标的入场点动态更新**: 对观察区标的（如 EUL、TRX），每轮盯盘后按以下优先级重新计算入场点：① 4h EMA20（趋势跟踪）；② fib 0.382 回撤位；③ 前低支撑/结构位。三者取最保守者（离现价最近的那个）。不再钉死在初始入场点不更新。
- **报告口径**:简洁中文;给价格+结构+是否到操作点;没到点说继续等,不催进场;末尾标注"研究参考,非交易建议"。
- **时间口径**:用户在东八区(UTC+8)。所有报告时间统一用东八区本地时间,UTC 放后面括号,格式如 `6/16 09:13(UTC 01:13)`。skill 返回的时间戳为 UTC,需 +8 小时换算。
- **复盘归档**:单笔记录写 `02_Trades/`、复盘写 `03_Reviews/`(不写本文件);经验在多笔复现后可晋级。

---

## 五、操作契约(目录 / ID / schema / 检索)

> 所有写入者(定时任务 / Workflow / 交互 agent)启动先读本节。详细 schema 见 `99_Meta/Templates/`。

### 5.1 目录与放置

| 类型 | 目录 | 命名 |
|------|------|------|
| 每日观察 | `01_Daily/` | `2026-06-13.md`（手动复盘） |
| 交易记录 | `02_Trades/` | `T-2026-NNNN-SYM.md` |
| 复盘 | `03_Reviews/` | `R-<交易序号>.md` |
| 经验 | `04_Lessons/` | `L-NNN.md` |
| 盯盘报告 | `05_Reports/YYYY/MM/DD/` | `long-HHMM.md` / `short-HHMM.md`（定时任务） |
| 深研 | `07_Research/` | `2026-06-13-SYM-deepdive.md` |
| 临时速记 | `00_Inbox/` | 自由（盯盘完成后清理） |

**盯盘报告存放规则**：做多/做空子 agent 生成的报告写入 `05_Reports/YYYY/MM/DD/`，文件名 `long-HHMM.md` 或 `short-HHMM.md`（HHMM=东八区时间，24h 制，如 `long-0913.md`）。`00_Inbox/` 只放临时中间文件，盯盘完成后不保留报告副本。飞书推送失败时终端备份到 `05_Reports/` 对应目录。

### 5.2 ID 与 status 生命周期

- 交易 ID:`T-<年>-<序号>`(深研先行时复用同序号 `idea_id`);经验 `L-<序号>`;复盘 `R-<对应交易序号>`。
- status:`idea → researching → candidate → open → closed → reviewed`,由 agent 各阶段推进。

### 5.3 scope 检索与晋级

- **检索规则**:做某类交易时,拉 `universal ∪ 当前类整条祖先链`。例:crypto-perp → `universal + crypto + crypto-perp`。
- **晋级规则**:某类出生的经验在别类复现 → scope 向上提升(如 crypto-perp 纪律经验 → universal)。
- **经验晋级判据**:`testing`(n<5)→ `active`(n≥~8 且期望值正)→ `core`;被证伪即记 `counter_evidence` 或 `retire`。**active 上限 ≤15**,优先强化旧经验。

### 5.4 链接(交易记录=中枢)

- 交易 frontmatter 挂 `daily_origin / research / review / lessons_applied / lessons_born`;各阶段笔记反指 `[[T-xxxx]]`。
- 深研末步必须把简报写进 `07_Research` 并带 `idea_id` + 指向未来交易记录的桩。

### 5.5 账户与权益(派生,见 `99_Meta/account.md`)

- `当前权益 = initial_capital + Σ已平仓 pnl_usd ± 出入金`;风险%/仓位% 自动派生、可双向换算。
- 决策前检查用 cmc 报价盯市求实时 heat,对照 `99_Meta/risk_policy.md`。

### 5.6 决策前检查(四步,第0步先过 risk_policy)

`0 过 risk_policy(§一红线)→ 1 反方先行 pre-mortem → 2 历史镜子(标样本量,n<10 注明)→ 3 结构/数据(盯市算实时 heat)→ 4 裁决`。当魔鬼代言人,不当啦啦队。

---

_本文件 = 交易"宪法"(规则/心得 + 操作契约),持续迭代。单笔记录 → `02_Trades/`。_
