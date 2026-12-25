# 贡献指南（Contributing）

欢迎提交 Bug 反馈、新的数据包字段建议或更高效的 Agent 工作流。请保持图表视觉干净克制：新增的细节尽量放进 JSON 数据包，而不是把 K 线画面堆满。

## 基本原则

1. **严格不重绘（No Repainting）**：信号、模拟持仓跟踪与 JSON 数据包推送必须运行在已收盘 K 线（`barstate.isconfirmed`）；高周期数据必须使用 `expr[1]` 搭配 `lookahead = barmerge.lookahead_on`。
2. **数据完整入包**：只要图表面板上展示了对模型决策有用的数值，JSON 数据包里也必须同步携带。
3. **显式维护 Schema**：新增或重命名字段时，必须同步更新 `docs/PACKET_SCHEMA.md` 与 `examples/sample_packet.json`；若为破坏性变更，须升级协议版本（如 `claude-opus-5.6/v2`）。
4. **保持数据包紧凑**：单行压缩后的 `examples/sample_packet.json` 必须控制在 4,096 字符以内，以适配 TradingView 单条警报限制。
5. **不加入实盘下单功能**：本项目仅输出结构化数据与分析信号，不合并任何自动下单、改单或撤单的 PR。

## 本地开发流程

```bash
git clone https://github.com/Allencake/Opus-5.6-Trader.git
cd Opus-5.6-Trader
python3 -m unittest discover -s tests -v   # 仅依赖 Python 3 标准库
```

提交 Pull Request 前请确认：

- 将 `claude-opus-5.6-indicator.pine` 粘贴到 TradingView Pine 编辑器，确认无报错编译通过。
- 运行上述测试套件且全部通过（CI 会在 Python 3.10 与 3.12 上自动校验）。
- 在 PR 说明中写清楚图表或数据包发生了哪些变化，附带截图更佳。

## 代码风格

- Pine Script v6，统一 4 空格缩进，输入参数沿用现有 `G_*` 分组风格。
- 图表标签力求简短清晰；JSON 枚举值统一使用 `UPPER_SNAKE_CASE`。
- Python 示例脚本坚持只用标准库，零外部依赖。
