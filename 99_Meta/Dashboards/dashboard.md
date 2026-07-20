---
type: dashboard
---

# 交易看板

> 需 Obsidian + Dataview 插件渲染。纯文本打开看到的是查询源码,正常。

## 当前权益(派生)

```dataviewjs
const acc = dv.pages('"99_Meta/account.md"')[0];
const init = acc?.initial_capital ?? 0;
const closed = dv.pages('"02_Trades"').where(p => p.status == "closed" || p.status == "reviewed");
const pnl = closed.array().reduce((s,p)=> s + (p.pnl_usd ?? 0), 0);
dv.paragraph(`初始 ${init} + 已实现 ${pnl.toFixed(2)} = **当前权益 ${(init+pnl).toFixed(2)}**`);
```

## 管线(在途机会)

```dataview
TABLE status, symbol, direction, setup, reward_risk AS "R/R", risk_usd
FROM "02_Trades"
WHERE status != "closed" AND status != "reviewed"
SORT status
```

## 待复盘(已平仓未复盘)

```dataview
TABLE symbol, exit_date, pnl_usd, r_multiple
FROM "02_Trades"
WHERE (status = "closed") AND !review
```

## 按 setup 期望值

```dataview
TABLE length(rows) AS 笔数,
  round(sum(rows.r_multiple),2) AS 总R,
  round(sum(rows.r_multiple)/length(rows),2) AS 平均R
FROM "02_Trades"
WHERE r_multiple
GROUP BY setup
```

## 按 regime 切片

```dataview
TABLE length(rows) AS 笔数, round(sum(rows.r_multiple),2) AS 总R
FROM "02_Trades"
WHERE r_multiple
GROUP BY regime
```

## 纪律体检

```dataview
TABLE trade_grade, stop_honored, entry_quality, process_score
FROM "02_Trades"
WHERE status = "closed" OR status = "reviewed"
SORT exit_date DESC
```

## 有效经验清单

```dataview
TABLE scope, category, status, confidence, length(evidence) AS 样本
FROM "04_Lessons"
WHERE status != "retired"
SORT confidence DESC
```

## 资金曲线(R 累计)

```dataview
TABLE exit_date, r_multiple
FROM "02_Trades"
WHERE r_multiple
SORT exit_date ASC
```
