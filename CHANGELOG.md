# 更新日志（Changelog）

## 1.0.3-zh · 2026-12-26

- 基于上游 `roan-maverick/Opus-5.6-Trader` v1.0.3 发布中文完整维护版（`Allencake/Opus-5.6-Trader`）。
- 完整中文化 README、系统提示词、数据包字段字典、指标规范说明书与协作文档。
- 新增 `NOTICE.md` 清晰标注 MIT 上游来源，重绘高清中文图表与架构示意图。
- 保持 `claude-opus-5.6/v1` 数据包规范、Pine Script v6 指标与 Python 测试套件 100% 兼容通过。

## 1.0.3 · 2026-12-24

- 上游例行维护版本。

## 1.0.2 · 2026-12-24

- 上游例行维护版本。

## 1.0.1 · 2026-12-24

- 上游例行维护版本。

## 1.0.0 · 2026-12-24

- Claude Opus 5.6 专用 TradingView 指标首个开源版本发布。
- 每根收盘 K 线输出一份结构化 JSON 数据包（`claude-opus-5.6/v1`），包含五因子多空评分、ATR 风控区间与 Opus Readout 面板。
- 内置 `CLAUDE.md`，支持 Claude Code 自动读取数据包与分析提示词。
- 提供纯 Python 3 标准库实现的 `examples/opus_agent.py` 与 `examples/webhook_receiver.py`。
