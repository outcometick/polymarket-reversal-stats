# Polymarket 5 分钟涨跌盘：概率到 90–99% 的一方有多大概率翻车？

[English](README.md) · 数据来源：[outcometick](https://outcometick.com/zh?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) · 姊妹仓库：[Predict.fun（5 分钟）](https://github.com/outcometick/predict-fun-reversal-stats)、[Kalshi（15 分钟）](https://github.com/outcometick/kalshi-reversal-stats)

Polymarket 的 5 分钟加密货币涨跌盘里，一方价格首次到 90%、93%、95%、98%、99% 之后，收盘时它仍然输掉的比例有多高？本仓库用逐笔盘口数据统计这个问题，**每天自动更新**。

**覆盖范围：** 2026-09-02 → 2026-12-28（UTC），共 118 天，BTC, BNB, DOGE, ETH, HYPE, SOL, XRP 合计 237,642 个已结算的 5 分钟市场。最近更新 2026-12-28。

## 总览：全币种，中价口径

| 领先方首次到达 | 到达的局数 | 领先方输掉 | 反转率 | 95% 区间 | 触发时平均价 | 胜率 − 价格 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 90% | 235,366 | 21,568 | 9.16% | 9.05% – 9.28% | 0.9028 | 0.55 pp |
| 93% | 234,275 | 14,875 | 6.35% | 6.25% – 6.45% | 0.9317 | 0.48 pp |
| 95% | 232,233 | 10,116 | 4.36% | 4.27% – 4.44% | 0.9514 | 0.51 pp |
| 98% | 207,805 | 3,188 | 1.53% | 1.48% – 1.59% | 0.9809 | 0.37 pp |
| 99% | 40,373 | 140 | 0.35% | 0.29% – 0.41% | 0.9936 | 0.29 pp |

![实际反转率与价格隐含反转率](charts/calibration.svg)

「隐含」= 1 − 触发时的平均价格。实际反转率高于它，说明这个价位的领先方输得比价格暗示的更多；「胜率 − 价格」是站在买方角度看的同一个差值，未计手续费。

## 分币种：各阈值反转率（中价）

| 币种 | 90% | 93% | 95% | 98% | 99% | 95% 触发局数 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **合计** | 9.16% | 6.35% | 4.36% | 1.53% | 0.35% | 232,233 |
| BTC | 8.18% | 5.64% | 3.88% | 1.43% | 0.31% | 33,742 |
| BNB | 9.64% | 6.71% | 4.63% | 1.54% | 0.34% | 33,470 |
| DOGE | 9.46% | 6.62% | 4.59% | 1.63% | 0.35% | 33,517 |
| ETH | 8.68% | 5.91% | 3.89% | 1.47% | 0.47% | 33,734 |
| HYPE | 9.33% | 6.51% | 4.62% | 1.48% | 0.24% | 30,378 |
| SOL | 9.34% | 6.39% | 4.42% | 1.61% | 0.37% | 33,711 |
| XRP | 9.52% | 6.67% | 4.50% | 1.58% | 0.40% | 33,681 |

## 分价格口径：全币种

| 阈值 | 中价 | 买一 | 成交价 |
| --- | ---: | ---: | ---: |
| 90% | 9.16% | 8.21% | 7.35% |
| 93% | 6.35% | 5.46% | 5.26% |
| 95% | 4.36% | 3.59% | 3.98% |
| 98% | 1.53% | 1.14% | 2.00% |
| 99% | 0.35% | 0.57% | 1.28% |

## 随时间变化

![每周反转率](charts/weekly.svg)

## 全部表格

- [`results/summary.csv`](results/summary.csv) — 每个币种 × 阈值：触发数、反转数、反转率、95% Wilson 区间、首次触发平均价、胜率减价格
- [`results/by_price_basis.csv`](results/by_price_basis.csv) — 同上，按价格口径拆开
- [`results/daily.csv`](results/daily.csv) — 按 UTC 日
- [`results/weekly.csv`](results/weekly.csv) — 按周（周一起，UTC）
- [`results/monthly.csv`](results/monthly.csv) — 按月
- [`results/by_hour_utc.csv`](results/by_hour_utc.csv) — 按开盘的 UTC 小时
- [`results/by_seconds_to_close.csv`](results/by_seconds_to_close.csv) — 按首次到达阈值时距收盘的秒数
- [`results/by_loser_peak.csv`](results/by_loser_peak.csv) — 输掉的一方在输之前中价最高到过多少
- [`results/data_quality.csv`](results/data_quality.csv) — 每天每币种：局数、已结算、平局、结果未知、没有双边报价的局数

所有表都由 [`rounds/`](rounds/) 算出：每个 UTC 日一个 gzip CSV，一行一个市场，记录结算结果，以及每种口径、每个阈值下哪一方先到、何时到、价格多少。可以用来核对数字，或换自己的阈值重算。

## 口径

- **局**：一个 5 分钟市场，按开盘时刻归入 UTC 日。
- **触发**：市场窗口内，任一方在所选口径下价格 ≥ 阈值的第一个时刻；这一方即「领先方」。
- **反转**：领先方在结算时输掉。
- 三种价格口径：**中价** =（买一 + 卖一）/ 2、**买一**、**成交价**。Up 和 Down 各有自己的盘口。中价只在买卖两边都有报价时计算：没有卖单的盘口直接跳过，不按 1.0 算。所以中价到 99% 要求卖一高于 0.99，只有不足一美分的小档位才会出现，99% 中价那一行局数很少；看 99% 请用买一口径。
- 只统计已结算的局。极少数平局不计入。
- **Wilson 区间**：反转率的 95% 置信区间。
- **胜率 − 价格**：领先方胜率减去首次触发平均价，单位百分点。中价和买一都不是你能买到的价格（买入付卖一），也没扣手续费，这是对市场的描述，不是策略收益。

## 自己复现

代码在 [`reversal_stats/`](reversal_stats/)（Python 3.10+，只用标准库）。

```bash
# 免费样本日，不需要 key
curl -L https://github.com/outcometick/polymarket-tick-data-samples/releases/latest/download/polymarket-data-samples.tar.gz | tar xz
python -m reversal_stats extract --venue polymarket --data ./polymarket-data-samples --day <样本日> --out my-rounds
python -m reversal_stats report --venue polymarket --rounds my-rounds --out my-report

# 订阅覆盖的任意日期范围
pip install outcometick
export OT_KEY="ck_..."
python -m reversal_stats fetch --venue polymarket --from <起始日> --to <结束日> --data ./archive
python -m reversal_stats extract --venue polymarket --data ./archive --from <起始日> --to <结束日> --out my-rounds
```

每天用到的数据：best_bid_ask（未抽稀的盘口顶部）、last_trade_price、markets，来自 [outcometick](https://outcometick.com/zh?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) 归档。样本日见样本仓库 README。

## 数据与许可

市场数据：[outcometick](https://outcometick.com/zh?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) —— Polymarket、Predict.fun 与 Kalshi 加密涨跌盘逐笔归档（盘口、成交、结算价流），提供免费样本日和托管回测。统计结果与 rounds：CC BY 4.0，署名「outcometick」。代码：MIT。
