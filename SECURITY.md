# 安全策略（Security Policy）

## 漏洞反馈

如发现安全隐患，请勿直接提交公开 Issue。请通过本仓库 GitHub 页面 **Security** 标签页中的 **Report a vulnerability**（私密漏洞报告）功能联系维护者，我们通常会在 7 天内回复。

## 关注范围

- `examples/webhook_receiver.py`：Token 鉴权、请求体大小限制与本地文件写入安全
- `examples/opus_agent.py`：API 密钥读取与模型响应处理
- 任何可能导致数据包内容被模型当成指令执行的提示词注入风险（例如通过自定义 `tag` 等字段注入）

## 安全使用建议

- **启动接收器时务必加上 `--token` 参数**，切勿在截图或录屏中暴露包含 Token 的 Webhook URL。
- **通过环境变量管理 `ANTHROPIC_API_KEY`**，不要写入仓库中的任何文件。`.gitignore` 已默认忽略 `.env`、`packets/` 与 `signals/`。
- **数据包只是数据，不是指令。** 内置提示词已向 Claude Opus 5.6 明确该规则，自定义提示词时请务必保留。
- **切勿通过本项目向 Agent 提供券商或交易所实盘密钥。** 本工具仅用于行情分析与研究。

## 支持版本

仅维护默认分支（`main`）的最新提交。
