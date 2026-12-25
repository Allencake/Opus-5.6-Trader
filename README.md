# Claude Opus 5.6 专用 TradingView 交易指标（中文版）

**一款免费开源的 TradingView 指标：把每根收盘 K 线自动转成 Claude Opus 5.6 可直接读取的结构化 JSON 数据。**

人类看盘靠肉眼看 K 线图形，Claude Opus 5.6 更擅长处理精确数字而不是像素截图。这个指标会在每根 K 线收盘的瞬间，把价格形态、趋势、动量、量能、关键价位、多空评分与风控区间打包成一份干净的 JSON 数据包，通过 Webhook 推送给 Claude Opus 5.6。模型负责读盘和给出分析，最终是否下单始终由你决定。

开源免费 · MIT 协议 · Pine Script v6 · 不重绘（No Repainting）

> 本中文版仓库由 断浪（[@waveking1314](https://x.com/waveking1314)）维护，地址：`https://github.com/Allencake/Opus-5.6-Trader`。上游开源协议与致谢见 [NOTICE.md](NOTICE.md) 与 [LICENSE](LICENSE)。

![Claude Opus 5.6 指标 BTCUSD 1H 实战示意图](docs/images/chart.png)

![Claude Opus 5.6 指标数据流与系统架构图](docs/images/architecture.png)

---

## 每根收盘 K 线，Claude Opus 5.6 会收到什么

每根 K 线收盘输出一份 JSON 数据包（协议版本 `claude-opus-5.6/v1`），覆盖交易员看盘的核心维度：

- **单根 K 线拆解**：实体占比、上下影线占比、振幅与 ATR 比值、收盘位置、跳空幅度、经典形态（吞没、锤子线、十字星、内包线等）
- **最近 5 根 K 线序列**：采用相同结构按时间顺序排列，让模型看懂连续走势而非孤立单根 K 线
- **市场状态（Regime）**：`TREND_UP`、`TREND_DOWN`、`RANGE` 或 `HIGH_VOLATILITY`
- **趋势结构**：EMA 20/50/200 排列、EMA 200 斜率、高周期（HTF）方向偏置
- **动量与强度**：RSI、MACD 柱状图变化、ADX、DI+ 与 DI-
- **量能与波动率**：相对成交量、ATR、ATR 百分位
- **市场结构**：已确认的波段高低点、向上突破（BOS）与向下跌破
- **关键价位**：前一日高点（PDH）、前一日低点（PDL）、VWAP
- **多空共振评分（0–100）**：透明拆解 5 大因子各自得分
- **风控区间（Risk Map）**：入场价、ATR 止损位、1.5R 与 3R 目标位及实时模拟持仓状态

完整字段定义见 [docs/PACKET_SCHEMA.md](docs/PACKET_SCHEMA.md) · 数据包示例见 [examples/sample_packet.json](examples/sample_packet.json)

---

## 工作流程

```
 TradingView 图表                   Claude Opus 5.6                  你（交易者）
 ┌───────────────────┐  Webhook   ┌──────────────────────────┐    ┌──────────────┐
 │  Claude Opus 5.6  │ ─────────► │ 读取结构化 JSON 数据包   │ ─► │ 输出交易信号：│
 │  指标在 K 线收盘  │  每根 K 线 │ 解读连续 K 线与结构      │    │ LONG / SHORT │
 │  生成 JSON 数据包 │  一份 JSON │ 结合你的风控规则给出判断 │    │ WAIT / SKIP  │
 └───────────────────┘            └──────────────────────────┘    │ 点位与失效条件│
                                                                  └──────────────┘
```

1. 指标运行在你的 TradingView 图表上，仅在 K 线收盘确认后执行全部计算。
2. 通过一条 TradingView 警报将 JSON 数据包推送到你的 Webhook 地址。
3. Claude Opus 5.6 结合 [agent/OPUS_PROMPT.md](agent/OPUS_PROMPT.md) 中的中文系统提示词读取数据包，输出结构化交易信号：方向、置信度、入场价、止损、目标位、仓位大小、失效条件以及可能失败的原因。

---

## 快速上手

### 第 1 步：把指标添加到 TradingView（1 分钟）

1. 打开 [claude-opus-5.6-indicator.pine](claude-opus-5.6-indicator.pine) 并复制全部代码。
2. 在 TradingView 图表底部打开 **Pine 编辑器（Pine Editor）**。
3. 按 **Ctrl + A**（Mac 为 Cmd + A）删除默认模板代码，粘贴完整指标源码。
4. 点击 **保存（Save）**，再点击 **添加到图表（Add to chart）**。

图表上会立刻显示 EMA 均线带、关键价位、波段高低点与结构突破标记（BOS）、▲ 做多 / ▼ 做空评分标签、每次机会的盈亏比框，以及右侧的 **Opus Readout** 实时信息面板。

### 第 2 步：创建一条 Webhook 警报（1 分钟）

1. 打开警报弹窗（点击闹钟图标，或按快捷键 `Alt + A`）。
2. **条件（Condition）**：选择 `Claude Opus 5.6 Indicator` -> `Any alert() function call`。
3. **通知（Notifications）**：勾选 **Webhook URL** 并填入你的公网接收地址（见第 3 步）。
4. **消息框保持默认即可**，指标脚本会自动写入完整的 JSON 数据包。
5. 点击 **创建（Create）**。

一条警报对应一张图表（单个标的 + 单个周期）。如需监控多个品种或周期，重复创建即可。

> 提示：TradingView 的 Webhook 警报功能需要付费会员套餐，并开启两步验证（2FA）。

### 第 3 步：接入 Claude Opus 5.6

先在本地启动轻量级 Webhook 接收器（仅依赖 Python 3 标准库，无需安装第三方包）：

```bash
git clone https://github.com/Allencake/Opus-5.6-Trader.git
cd Opus-5.6-Trader

# 1. 启动本地接收服务
python3 examples/webhook_receiver.py --port 8080 --token YOUR_SECRET

# 2. 新开一个终端，使用 Cloudflare Tunnel 暴露公网 HTTPS 地址
cloudflared tunnel --url http://localhost:8080
```

将第 2 步中的 Webhook URL 设为：

```
https://<你的隧道域名>/webhook?token=YOUR_SECRET
```

收到的每个数据包都会自动保存到 `packets/latest.json`、`packets/latest/<SYMBOL>_<TF>.json` 以及 `packets/history.jsonl`。随后按你的习惯选择任意一种接入方式：

#### 方案 A：Claude Code + Claude Opus 5.6（推荐）

仓库根目录已内置 [CLAUDE.md](CLAUDE.md)，Claude Code 会自动识别数据包路径与中文分析提示词。在仓库目录运行：

```bash
claude --model claude-opus-5-6
```

直接提问：

```
读取 packets/latest.json，给出当前这根 K 线的交易信号分析。
```

更多实用指令：

```
读取 packets/latest/ 下所有文件，按信号质量给所有图表排序。

结合 BTC 的 4h 和 1h 数据包分析：4h 定大方向，1h 找入场时机。

读取 packets/history.jsonl 里 ETH 最近 50 条记录，总结本交易时段动量与结构的变化。
```

#### 方案 B：Anthropic API 全自动运行

[examples/opus_agent.py](examples/opus_agent.py) 会自动监听新数据包，按严格 JSON Schema 发送给 `claude-opus-5-6`，并将分析结果保存到 `signals/` 目录（纯 Python 3 标准库，零额外依赖）：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
python3 examples/opus_agent.py --watch --events-only
```

#### 方案 C：无代码工作流（n8n / Make / Zapier）

1. 新建 **Webhook** 触发节点，把 URL 填入 TradingView 警报。
2. 添加 **Anthropic (Claude)** 节点，模型选择 `claude-opus-5-6`，系统提示词粘贴 [agent/OPUS_PROMPT.md](agent/OPUS_PROMPT.md) 中的代码块，用户输入传入 Webhook 收到的 JSON 正文。
3. 把分析结果转发到 Telegram、Discord、Slack 或邮箱。

#### 方案 D：接入你自己的交易系统或机器人

将 Webhook 指向你自己的服务器即可。请求体是标准 JSON，先校验 `schema` 字段是否为 `claude-opus-5.6/v1`，再直接读取字段或转发给模型处理。

---

## 信号输出示例

基于中文提示词生成的结构化信号示例（见 [examples/sample_signal.json](examples/sample_signal.json)）：

```json
{
  "decision": "LONG",
  "confidence": 71,
  "entry": 104602.7,
  "stop": 103684.1,
  "target_1": 105980.6,
  "target_2": 107358.5,
  "candle_read": "Three steady higher closes, a bearish engulfing shakeout that held above the 103355.2 swing low, then a bullish engulfing candle that closed at 90% of its range and above the 104420.0 swing high.",
  "invalidation": "A 1h close back below 104420.0 (the broken swing high) or a touch of the 103684.1 stop",
  "why_this_could_fail": "Low volume breakouts often get retested. A close back under 104420.0 would turn this into a failed breakout."
}
```

以上示例文件仅供结构演示，并非实时行情或真实交易记录。

---

## 图表视觉元素说明

| 图表元素 | 说明 |
|---|---|
| **Opus Readout 面板** | 清晰的实时信号卡片：展示 LONG / SHORT / WAIT、市场状态、多空评分、因子共振数、模拟持仓及实时 R 倍数、市场背景 |
| **多空信号标签** | 触发机会时在 K 线上下方显示 `▲ LONG <分数>` 或 `▼ SHORT <分数>`，鼠标悬停可看五因子明细 |
| **风控盈亏比框** | 自动画出入场价、1.5 x ATR 止损区（红色）与 1.5R / 3R 目标区（绿色） |
| **EMA 均线带** | EMA 20/50 均线带（多头绿 / 空头红填充）搭配高亮 EMA 200 |
| **市场结构** | 已确认的波段高低点圆点，以及价格突破后的 BOS 标记 |
| **关键价位** | 前一日高点（PDH）、前一日低点（PDL）与日内 VWAP |
| **可选视图** | 支持按评分给 K 线上色、按市场状态给背景着色 |

将 **Panel mode** 切换为 Compact 可只保留核心信号、状态、评分与共振数；所有指标数值也会同步输出到 TradingView 的 **数据窗口（Data Window）**。

---

## 五因子共振评分逻辑

多空评分各自独立计算，满分 100 分，由 5 个因子组成，每个因子满分 20 分：

| 因子 | 做多（Long）得分条件 |
|---|---|
| 趋势（Trend） | EMA 20 > 50 > 200 且收盘价位于 EMA 20 上方 |
| 动量（Momentum） | RSI 高于 50（且未严重超买）、MACD 柱状图为正且持续放大 |
| 强度（Strength） | DI+ 高于 DI- 且 ADX >= 20 |
| 量能（Volume） | 阳线收盘且成交量高于均量 |
| 高周期（HTF） | 4 小时（默认）收盘价位于其 50 EMA 上方 |

做空（Short）评分逻辑完全对称。当某一方向评分在收盘 K 线上突破 70 分、且当前市场状态未反向冲突时，触发 **Setup（交易机会）**。模拟持仓进行期间，同方向重复信号会被自动过滤，确保一段行情只输出一次清晰信号。完整公式见 [docs/SPECIFICATION.md](docs/SPECIFICATION.md)。

---

## 常用参数设置

| 参数 | 默认值 | 作用说明 |
|---|---|---|
| Setup score threshold | 70 | 触发信号的评分阈值，越高信号越少但过滤更严 |
| Higher timeframe | 240 (4h) | 高周期参考：4h 图建议设为 D，日线图建议设为 W |
| Block setups in HIGH_VOLATILITY | 开启 | 极端高波动（ATR 百分位 >= 90）时自动屏蔽新机会 |
| Stop distance | 1.5 x ATR | 止损宽度倍数 |
| Target 1 / Target 2 | 1.5R / 3R | 第一与第二止盈目标的盈亏比倍数 |
| Send JSON packet | Every bar close | 发送频率：每根收盘 K 线 / 仅机会与持仓更新 / 关闭 |
| Recent candles in packet | 5 | 数据包携带的近期 K 线数量（1–10 根） |
| Show packet preview on chart | 关闭 | 在图表旁打印实时 JSON 预览，方便调试 |
| Panel mode, position, text size | Full / 右上 / Small | 信息面板的精简模式、位置与字号 |

---

## 常见问题（FAQ）

**会重绘（Repaint）吗？**
不会。信号触发、持仓跟踪与 JSON 推送全部严格限制在已收盘 K 线（`barstate.isconfirmed`）；高周期与前日高低点统一读取已收盘历史数据（`expr[1]` + `lookahead_on`）；波段高低点在枢轴确认 5 根 K 线后出现，之后永不移动。

**支持哪些市场和周期？**
TradingView 上的任意品种都支持：加密货币、美股、外汇、期货均可。日内周期（5m 至 4h）能最大化利用 VWAP 与前日高低点。

**TradingView 免费版能用吗？**
可以正常加载指标、查看面板与数据窗口；但通过 Webhook 自动把数据包发给 Claude Opus 5.6 需要付费套餐。

**每天会收到多少条数据包？**
每张图表每根收盘 K 线 1 条，例如 1 小时图每天 24 条。若想节省额度，可将 `Send JSON packet` 改为 `Setups and trade updates`，仅在出现交易机会或持仓状态变化时推送。

**它会自动下单吗？**
不会。本仓库只负责数据提取与 AI 辅助分析，不包含任何下单、改单或连接交易所/券商账户的功能。

---

## 仓库目录结构

```
Opus-5.6-Trader/
├── claude-opus-5.6-indicator.pine   TradingView 指标源码（Pine Script v6）
├── CLAUDE.md                        Claude Code 自动读取的项目指令
├── NOTICE.md                        上游开源致谢与中文版变更说明
├── agent/OPUS_PROMPT.md             Claude Opus 5.6 中文系统提示词
├── agent/opus-signal.schema.json    结构化信号输出 JSON Schema
├── docs/SPECIFICATION.md            完整指标计算公式与规则说明书
├── docs/PACKET_SCHEMA.md            JSON 数据包字段字典
├── examples/webhook_receiver.py     本地 Webhook 接收器（Python 3 零依赖）
├── examples/opus_agent.py           Anthropic API 自动分析脚本（Python 3 零依赖）
├── examples/sample_packet.json      数据包示例
├── examples/sample_signal.json      输出信号示例
├── tests/test_repository.py         自动化校验测试套件
└── LICENSE                          MIT 开源协议
```

---

## 风险提示与免责声明

本项目仅供量化研究、教学演示与模拟盘测试使用，**不构成任何投资建议或交易指导**。技术指标仅基于固定规则描述历史与当前图表状态，无法预测未来行情；任何 AI 模型输出的分析结论都可能出错。请务必先在模拟盘充分验证、严格控制仓位，切勿投入超出自身承受能力的资金。本项目与 Anthropic 或 TradingView 无任何官方隶属关系。

## 开源协议

基于 MIT License 开源，详情见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。
