---
name: best-token-integration
description: 将产品服务端安全接入 BEST TOKEN API，管理模型路由、密钥、成本、限流和错误恢复。
---

# BEST TOKEN Integration Skill

## 前置条件
先阅读 `docs/BEST-TOKEN-CONTRACT.md`。必须取得当前有效官方/内部 API 文档和测试凭据；不得猜测 endpoint、header、模型名或请求格式。

## 实施要求
- 只从服务端调用 BEST TOKEN。
- 密钥通过环境变量或 Secret 注入；禁止进入前端、日志、Git 历史。
- 建立统一 adapter，隔离业务代码与上游协议。
- 配置模型 allowlist、超时、并发、每用户额度、每产品预算。
- 记录 request_id、模型、状态、耗时、usage 和成本；敏感输入脱敏。
- 明确哪些错误可重试，避免重复扣费和重复生成。
- 对余额不足、鉴权失败、限流、超时、内容拒绝提供用户友好提示。

## 验收
真实文本/图像请求分别通过；失败场景有测试；客户端构建产物中搜索不到密钥；成本可追踪。未实测不得标记 VERIFIED。
