# 数据包结构说明：`claude-opus-5.6/v1`

默认每根 K 线收盘发送一条 JSON 数据包（也可在指标参数「Send JSON packet」中切换为仅在出现机会或持仓更新时发送）。缺失数据统一以 `null` 表示，价格自动按当前品种最小变动价位取整。

完整数据包示例见 [`examples/sample_packet.json`](../examples/sample_packet.json)。

## 顶层字段（Top level）

| 字段 | 类型 | 说明 |
|---|---|---|
| `schema` | string | 固定为 `"claude-opus-5.6/v1"` |
| `event` | enum | `BAR_CLOSE`、`LONG_SETUP`、`SHORT_SETUP`、`TRADE_UPDATE` |
| `symbol` | string | 带交易所前缀的标的代码，如 `BINANCE:BTCUSDT` |
| `timeframe` | string | TradingView 周期代码：`1`、`15`、`60`、`240`、`D`、`W` |
| `time` | string | K 线收盘时间，ISO 8601 UTC 格式 |
| `state_code` | string | 一行式状态摘要：`OPUS\|TICKER\|TF\|REGIME\|L<long>\|S<short>\|SIDE:STATUS` |
| `candle` | object | 刚刚收盘的当前 K 线详析 |
| `recent_candles` | array | 最近 N 根 K 线序列（默认 5 根），按从旧到新排列，最后一条为当前 K 线 |
| `regime` | enum | `TREND_UP`、`TREND_DOWN`、`RANGE`、`HIGH_VOLATILITY` |
| `trend` | object | EMA 均线组与高周期趋势偏置 |
| `momentum` | object | RSI 与 MACD 动量状态 |
| `strength` | object | ADX 与 DI 趋势强度 |
| `volatility` | object | ATR 及其历史百分位 |
| `volume` | object | 相对成交量 |
| `structure` | object | 波段高低点与结构突破 |
| `levels` | object | 关键支撑/阻力参考位 |
| `scores` | object | 多空共振总分与五大分项因子得分 |
| `trade` | object | 指标当前跟踪的模拟持仓信息 |
| `last_setup` | object | 最近一次触发机会的记录 |

## `candle`（当前收盘 K 线）

| 字段 | 类型 | 说明 |
|---|---|---|
| `open`、`high`、`low`、`close` | number | 开盘价、最高价、最低价、收盘价 |
| `volume` | number 或 null | 成交量 |
| `direction` | enum | `bull`（阳线）、`bear`（阴线）、`flat`（平盘） |
| `body_pct` | number | 实体占整根 K 线振幅的百分比 |
| `upper_wick_pct` | number | 上影线占振幅的百分比 |
| `lower_wick_pct` | number | 下影线占振幅的百分比 |
| `range_atr` | number 或 null | 当前 K 线振幅除以 ATR 的倍数 |
| `close_position_pct` | number | 收盘价在当根 K 线区间中的位置：0 = 最低点，100 = 最高点 |
| `gap_pct` | number 或 null | 本根开盘价相对上根收盘价的跳空百分比 |
| `closed_above_prev_high` | bool | 收盘价是否高于上一根 K 线最高价 |
| `closed_below_prev_low` | bool | 收盘价是否低于上一根 K 线最低价 |
| `pattern` | enum | K 线形态，完整枚举见 [SPECIFICATION.md](SPECIFICATION.md#形态识别patterns) |

## `recent_candles[]`（近期 K 线序列）

| 字段 | 类型 | 说明 |
|---|---|---|
| `bars_ago` | int | 距离当前 K 线的根数（0 = 当前收盘 K 线） |
| `o`、`h`、`l`、`c` | number | 开、高、低、收价格 |
| `v` | number 或 null | 成交量 |
| `dir` | enum | `bull`、`bear`、`flat` |
| `body_pct` | number | 实体占比（%） |
| `range_atr` | number 或 null | 该根 K 线振幅与当时 ATR 的比值 |
| `pattern` | enum | 该根 K 线识别出的形态 |

## `trend`（趋势）

| 字段 | 类型 | 说明 |
|---|---|---|
| `ema_fast`、`ema_mid`、`ema_slow` | number | 默认对应 EMA 20、50、200 |
| `stack` | enum | `BULLISH`（多头排列 fast > mid > slow）、`BEARISH`（空头排列）、`MIXED`（交织） |
| `slow_slope` | enum | 慢速均线斜率：`RISING`、`FALLING`、`FLAT` |
| `htf` | string | 使用的高周期代码 |
| `htf_bias` | enum | 高周期方向偏置：`UP`、`DOWN`、`FLAT`、`N/A` |

## `momentum`、`strength`、`volatility`、`volume`

| 字段 | 类型 | 说明 |
|---|---|---|
| `momentum.rsi` | number | RSI(14) |
| `momentum.macd_hist` | number | MACD 柱状图数值 |
| `momentum.macd_hist_rising` | bool | 当前 MACD 柱状图是否高于上一根 K 线 |
| `strength.adx` | number | ADX(14) |
| `strength.di_plus`、`strength.di_minus` | number | DMI 正负方向指标 |
| `volatility.atr` | number | ATR(14) |
| `volatility.atr_percentile` | number | ATR 在最近 100 根 K 线中的百分位排名（0–100） |
| `volume.relative` | number 或 null | 当前成交量 / 20 周期均量 |

## `structure` 与 `levels`

| 字段 | 类型 | 说明 |
|---|---|---|
| `structure.bias` | enum | 波段结构方向：`BULLISH`、`BEARISH`、`MIXED` |
| `structure.event` | enum | 结构事件：`BREAK_UP`（向上突破）、`BREAK_DOWN`（向下跌破）、`NONE` |
| `structure.last_swing_high` | number 或 null | 最近一个已确认的波段高点 |
| `structure.last_swing_low` | number 或 null | 最近一个已确认的波段低点 |
| `levels.prev_day_high` | number 或 null | 前一日最高价（PDH） |
| `levels.prev_day_low` | number 或 null | 前一日最低价（PDL） |
| `levels.vwap` | number 或 null | 日内锚定 VWAP |

## `scores`（五因子共振评分）

| 字段 | 类型 | 说明 |
|---|---|---|
| `long`、`short` | int | 多头与空头总分（0–100） |
| `threshold` | int | 当前生效的触发阈值（默认 70） |
| `long_factors`、`short_factors` | object | `trend`、`momentum`、`strength`、`volume`、`htf` 五项明细，每项 0–20 分 |

## `trade` 与 `last_setup`

| 字段 | 类型 | 说明 |
|---|---|---|
| `trade.side` | enum | 最近一次模拟跟踪的方向：`LONG`、`SHORT`、`NONE` |
| `trade.status` | enum | `ACTIVE`、`TARGET_1_HIT`、`TARGET_2_HIT`、`STOPPED`、`STOPPED_AFTER_T1`、`NONE` |
| `trade.entry`、`trade.stop`、`trade.target_1`、`trade.target_2` | number 或 null | 模拟持仓的入场、止损、目标 1 与目标 2 价位 |
| `trade.bars_since_entry` | int 或 null | 自开仓以来经过的 K 线数量 |
| `last_setup.side` | enum | 最近一次触发机会的方向：`LONG`、`SHORT`、`NONE` |
| `last_setup.bars_ago` | int 或 null | 距离最近一次机会触发经过的 K 线数量 |

## 版本演进规则

如有不向后兼容的结构改动，将启用新的协议版本号（如 `claude-opus-5.6/v2`）。建议 Claude Opus 5.6 或你的接收脚本在解析前始终校验 `schema` 字段。
