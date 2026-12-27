# FAQ — LLM 安全工具与使用说明

## 这是什么？
`llm-security-toolkit` 是一个索引与在线入口（https://qin-z-x.github.io/llm-security-toolkit/ ），把 14 个开源小工具收在一处：
- 输出面防护 7 件套：markdown XSS、工具调用参数注入、输出 PII/密钥脱敏、RAG 语料投毒、生成 SQL 注入、Agent 权限审计、路径穿越。
- 可靠性与供应链 7 件套：FailBench（失败探针）、llm-json-doctor（JSON 修补）、llm-invisible-guard（隐形字符）、llm-exfil-guard（外泄路径）、slopsquat-guard（编造包名）、regex-redos-guard（正则 ReDoS）、弈心·围棋陪练（本地围棋 AI 练习）。

## 怎么运行？
多数工具只依赖 Python 标准库。每个仓库 README 写了命令与示例；FailBench 可跑 `python -m failbench validate --strict`，其余跑 `python -m unittest`。详细步骤以各仓库 README 为准。

## 为什么不用大模型当裁判？
FailBench 用确定性探针 + 代码校验，结果可复现、零 API 成本、不依赖供应商；代价是只覆盖已知的确定性失败模式，不代表模型通用能力。

## 数据真实吗？
README 里的示例结果是合成演示（synthetic demo），用于展示工具用法；不是厂商评测，也不是 CVE 声明。每个仓库的 THREAT_MODEL/EVIDENCE 给出可复现证据，所有数字都能本地复跑。

## 有视频演示吗？
B站空间：https://space.bilibili.com/3546588788033730 （含 7 件套合集与逐段实测）。7 款大模型同题视频对比属独立内容，为人工视觉复评、仅本次样本，不代表通用能力。

## 怎么贡献？
- 贴一个可复现的 AI 失败案例到 Issue #4，我们会整理成探针并署名。
- 讨论在 Discussions；欢迎 PR 补探针/文档/测试。MIT License。
