# Claude Opus 5.6 交易指标技术规范（Specification）

版本 1.0 · Pine Script v6 · 数据包协议 `claude-opus-5.6/v1`

本文档完整列出指标内部的每一项计算公式与判定规则，确保交易员和 Claude Opus 5.6 都能逐项核对每一个输出数字。

---

## 1. 设计原则

| 原则 | 实现方式 |
|---|---|
| 严格不重绘 | 交易机会、模拟持仓跟踪与 Webhook 推送仅在 `barstate.isconfirmed` 为真（即 K 线正式收盘）时评估。 |
| 零未来函数 | 日线与高周期指标全部采用 `expr[1]` 搭配 `lookahead = barmerge.lookahead_on`，只读取已经收盘的高周期数据。 |
| 模型优先输出 | 所有指标值以固定字段名和枚举值写入标准 JSON，模型无需猜测图表颜色或图形。 |
| 透明五因子评分 | 总分等于 5 个公开因子的算术和（每项 20 分），每个数据包都附带分项得分。 |
| 兼顾人眼看盘 | 同一套数值同步呈现在图表右侧的 Opus Readout 面板与 TradingView 数据窗口中。 |

---

## 2. 输入参数与默认值

| 分组 | 参数 | 默认值 |
|---|---|---|
| Signals | 机会触发评分阈值（Setup score threshold） | 70 |
| Signals | 高波动状态屏蔽信号（Block setups in HIGH_VOLATILITY） | true |
| Signals | 高周期（Higher timeframe） | 240 (4h) |
| Signals | 高周期 EMA 长度 | 50 |
| Trend and momentum | 快 / 中 / 慢速 EMA | 20 / 50 / 200 |
| Trend and momentum | 慢速 EMA 斜率回看周期 | 5 根 K 线 |
| Trend and momentum | RSI 周期、超买、超卖 | 14、75、25 |
| Trend and momentum | ADX / DMI 周期、趋势阈值 | 14、20 |
| Volume and volatility | 成交量均线周期 | 20 |
| Volume and volatility | ATR 周期 | 14 |
| Volume and volatility | ATR 百分位回看长度、高波动阈值 | 100、90 |
| Structure and levels | 波段枢轴左右确认根数 | 左右各 5 根 |
| Risk map | 止损距离 | 1.5 x ATR |
| Risk map | 目标 1 / 目标 2 | 1.5R / 3R |
| Claude Opus 5.6 packet | 发送 JSON 数据包频率 | 每根收盘 K 线（Every bar close） |
| Claude Opus 5.6 packet | 数据包携带近期 K 线数量 | 5 |

---

## 3. 核心指标计算

| 指标 | 计算公式 |
|---|---|
| 快 / 中 / 慢速 EMA | `ta.ema(close, 20 / 50 / 200)` |
| RSI | `ta.rsi(close, 14)` |
| MACD 柱状图 | `ta.macd(close, 12, 26, 9)` |
| DI+ / DI- / ADX | `ta.dmi(14, 14)` |
| ATR | `ta.atr(14)` |
| ATR 百分位 | `ta.percentrank(ATR, 100)`，范围 0–100 |
| 相对成交量 | `volume / ta.sma(volume, 20)` |
| VWAP | `ta.vwap(hlc3)`（按交易日锚定） |
| 前一日高点 / 低点 | 日线已收盘 `high[1]`、`low[1]` |
| 高周期趋势偏置 | 高周期 `close[1]` 对比 `EMA(50)[1]`：高于为 `UP`、低于为 `DOWN`、相等为 `FLAT`；若所选高周期未高于当前图表周期则为 `N/A` |

---

## 4. 市场状态（Regime）

按以下顺序依次判断，命中首条即返回：

| 市场状态 | 判定条件 |
|---|---|
| `HIGH_VOLATILITY` | ATR 百分位 >= 90 |
| `TREND_UP` | 收盘价 > 慢速 EMA，且慢速 EMA 近 5 根上升，且 ADX >= 20 |
| `TREND_DOWN` | 收盘价 < 慢速 EMA，且慢速 EMA 近 5 根下降，且 ADX >= 20 |
| `RANGE` | 其他所有情况 |

---

## 5. 五因子共振评分（Confluence Scores）

`long` 与 `short` 各自独立计算，范围 0–100，包含 5 个因子、每项满分 20 分。

### 做多评分（Long score）

| 因子 | 计分细则 |
|---|---|
| 趋势（Trend） | 快速 EMA > 中速 EMA 得 +7；中速 EMA > 慢速 EMA 得 +7；收盘价 > 快速 EMA 得 +6 |
| 动量（Momentum） | RSI > 50 得 +10（若 RSI >= 75 处于超买区间则仅得 +4）；MACD 柱状图 > 0 得 +5；MACD 柱状图上升得 +5 |
| 强度（Strength） | DI+ > DI- 得 +10；若同时满足 ADX >= 20 再加 +10 |
| 量能（Volume） | 阳线且相对量能 >= 1.5 得 20；阳线且 >= 1.0 得 12；阳线但缩量得 6；否则 0 |
| 高周期（HTF） | 高周期偏置为 `UP` 得 20；`FLAT` 或 `N/A` 得 10；`DOWN` 得 0 |

### 做空评分（Short score）

与做多规则完全镜像：均线空头排列、RSI < 50（<= 25 超卖仅得 +4）、MACD 柱状图为负且下降、DI- > DI+、阴线量能、高周期偏置为 `DOWN`。

---

## 6. 交易机会触发条件（Setups）

在收盘 K 线上满足以下条件时触发机会：

| 机会类型 | 触发条件 |
|---|---|
| `LONG_SETUP` | 做多评分向上穿越阈值（本根 >= 70 且上根 < 70），且市场状态不是 `TREND_DOWN`，且（开启高波动拦截时）不是 `HIGH_VOLATILITY` |
| `SHORT_SETUP` | 做空评分向上穿越阈值，且市场状态不是 `TREND_UP`，且（开启高波动拦截时）不是 `HIGH_VOLATILITY` |

若同一根 K 线多空同时触发，则双边均忽略。当前已有模拟持仓时，同方向的新机会会被忽略，避免一段趋势反复刷屏；反方向机会则会替换当前模拟持仓。

---

## 7. 风控区间与模拟持仓跟踪

机会触发时，指标按信号 K 线的收盘价建立一条模拟跟踪记录：

| 字段 | 做多（Long） | 做空（Short） |
|---|---|---|
| Entry（入场价） | 收盘价 `close` | 收盘价 `close` |
| Stop（止损位） | `entry - 1.5 x ATR` | `entry + 1.5 x ATR` |
| Risk（单倍风险 R） | `entry - stop` | `stop - entry` |
| Target 1（目标 1） | `entry + 1.5R` | `entry - 1.5R` |
| Target 2（目标 2） | `entry + 3R` | `entry - 3R` |

此后每根收盘 K 线用当根最高/最低价更新状态，**先检查止损再检查止盈**（单根 K 线同时触及两端时采用保守判定）。

| 状态 | 含义 |
|---|---|
| `ACTIVE` | 持仓中，尚未触及任何关键位 |
| `TARGET_1_HIT` | 已触及目标 1，继续向目标 2 跟踪 |
| `TARGET_2_HIT` | 已触及目标 2，模拟持仓结束 |
| `STOPPED` | 触及目标 1 前触发止损，模拟持仓结束 |
| `STOPPED_AFTER_T1` | 触及目标 1 后回撤触发止损，模拟持仓结束 |
| `NONE` | 暂无跟踪记录 |

模拟持仓仅作为给 Claude Opus 5.6 的上下文参考，并非完整回测，未计入手续费、滑点与分批平仓。

---

## 8. K 线解剖与形态识别

| 字段 | 计算定义 |
|---|---|
| `direction` | `close > open` 为 `bull`，`close < open` 为 `bear`，否则 `flat` |
| `body_pct` | `abs(close - open) / (high - low) x 100` |
| `upper_wick_pct` | `(high - max(open, close)) / range x 100` |
| `lower_wick_pct` | `(min(open, close) - low) / range x 100` |
| `range_atr` | `(high - low) / ATR` |
| `close_position_pct` | `(close - low) / range x 100`（100 表示光头收盘在最高点） |
| `gap_pct` | `(open - prev_close) / prev_close x 100` |

### 形态识别（Patterns）

仅按几何形状匹配，按以下优先级返回首个命中项：

| 形态 | 规则 |
|---|---|
| `FLAT` | 最高价等于最低价 |
| `BULLISH_ENGULFING` | 当前阳线、前一根阴线，且 `close >= prev_open`、`open <= prev_close` |
| `BEARISH_ENGULFING` | 上述看涨吞没的镜像 |
| `DOJI` | 实体占比 <= 10% |
| `HAMMER` | 下影线 >= 2 倍实体，且上影线 <= 振幅的 15% |
| `SHOOTING_STAR` | 上影线 >= 2 倍实体，且下影线 <= 振幅的 15% |
| `BULLISH_MARUBOZU` / `BEARISH_MARUBOZU` | 实体占比 >= 90% |
| `INSIDE_BAR` | `high < prev_high` 且 `low > prev_low` |
| `OUTSIDE_BAR` | `high > prev_high` 且 `low < prev_low` |
| `WIDE_RANGE_BULL` / `WIDE_RANGE_BEAR` | 振幅 >= 1.8 x ATR |
| `NONE` | 以上均不满足 |

---

## 9. 市场结构（Market Structure）

波段高点与低点采用左右各 5 根 K 线确认的枢轴点（`ta.pivothigh` / `ta.pivotlow`），在枢轴出现 5 根 K 线后正式绘制，之后永不移动。

| 字段 | 判定规则 |
|---|---|
| bias `BULLISH` | 最新波段高点 > 前一波段高点，且最新波段低点 > 前一波段低点 |
| bias `BEARISH` | 最新波段高点 < 前一波段高点，且最新波段低点 < 前一波段低点 |
| bias `MIXED` | 其他情况 |
| event `BREAK_UP` | 收盘价向上突破最近一个已确认波段高点 |
| event `BREAK_DOWN` | 收盘价向下跌破最近一个已确认波段低点 |

---

## 10. 输出形式一览

| 输出通道 | 说明 |
|---|---|
| JSON 数据包 | 通过 `alert()` 在每根 K 线收盘触发，结构见 [PACKET_SCHEMA.md](PACKET_SCHEMA.md) |
| 静态警报条件 | 内置「Opus: LONG setup」与「Opus: SHORT setup」两个常规警报条件 |
| Opus Readout 面板 | 图表实时卡片：展示 LONG / SHORT / WAIT、状态、市场阶段、多空评分、共振因子数（单项 >= 12/20 计入共振）、持仓实时 R 倍数、K 线与结构（支持 Full / Compact 两种模式） |
| 数据窗口（Data Window） | 同步输出多空评分、状态码、高周期偏置、RSI、ADX、相对成交量、ATR 百分位与持仓方向 |
| 图表绘图 | EMA 均线带与 EMA 200、前日高低点、VWAP、波段高低点、BOS 突破标记、带五因子悬浮提示的评分标签、带价位标签的盈亏比框 |

---

## 11. 已知局限性

- 评分与 K 线形态基于确定性规则，用于客观描述图表，不具备未来预测能力。
- 模拟持仓跟踪仅作参考，不包含手续费、滑点与分批止盈。
- 缺少成交量数据的品种（部分指数或外汇源）其成交量字段为 `null`，量能因子得分为 0。
- VWAP 与前一日高低点在日内周期（5m–4h）参考价值最高。
- 自动 Webhook 推送依赖 TradingView 付费套餐及两步验证（2FA）。
