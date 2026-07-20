---
type: watchlist
---

# Watchlist · 候选池 + 决策台账

> 记录"没做的交易"以防样本偏差(PRD §6.8)。过期(超 expires_at)由 agent 自动清理。
> decision: `watch`(观察) | `pass`(纠结后否掉,记理由) | `traded`(成交,链交易记录) | `missed`(没动手但后来跑了)

| symbol | asset_class | 来源 | created_at | expires_at | priority | decision | 理由 | 后验 |
|--------|-------------|------|-----------|-----------|----------|----------|------|------|
| GWEI | crypto-perp | altcoin_scanner_perp(二级) | 2026-06-13 | 2026-06-20 | low | watch | bullish+现货确认,但大盘逆风未到点 | |
| TAO | crypto-perp | daily_overview二级 | 2026-06-13 | 2026-06-20 | pass | pass | 实测现货+合约aligned_selling,假阳性确认 | |
| VVV | crypto-perp | altcoin_scanner_perp(二级) | 2026-06-13 | 2026-06-20 | low | watch | bullish+现货确认,等大盘转中性 | |
| SIREN | crypto-perp | 永续榜首 | 2026-06-13 | 2026-06-20 | pass | pass | 14天-71%+极端正费率,接飞刀陷阱 | |
| WNCG | crypto-spot | altcoin_breakout_scanner_spot | 2026-06-13 | 2026-06-20 | medium | watch | 技术+催化剂(Ragnarok Breaker上线)双全;已+44%,scanner建议wait_for_pullback。等大盘转中性+回踩EMA50企稳+R/R≥2,不追现价(L-002) | |
| LX | crypto-spot | altcoin_breakout_scanner_spot | 2026-06-13 | 2026-06-20 | pass | pass | 纯技术最强(composite0.696)但查无实质催化剂,撞"确认缺失"过滤标准 | |
