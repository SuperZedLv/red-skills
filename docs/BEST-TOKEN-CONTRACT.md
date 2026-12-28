# BEST TOKEN 服务端接入契约

> 仅定义接入边界。实际 Base URL、认证头、模型名、请求体和响应体必须根据当前 BEST TOKEN API 文档与测试结果补充，禁止猜测。

## 配置

仅服务端环境变量：
- `BEST_TOKEN_BASE_URL`
- `BEST_TOKEN_API_KEY`
- `BEST_TOKEN_DEFAULT_TEXT_MODEL`
- `BEST_TOKEN_DEFAULT_IMAGE_MODEL`
- `BEST_TOKEN_TIMEOUT_MS`

不得提交真实值；提供 `.env.example` 时只放占位符。

## 适配器职责

- 统一封装鉴权、请求 ID、超时、重试、错误映射。
- 模型名通过服务端配置，不接受客户端任意指定模型。
- 记录模型、耗时、状态、用量、成本和关联任务 ID；避免记录敏感 prompt/照片。
- 仅对明确可重试错误进行有限重试；非幂等任务重试前检查任务状态。
- 设置每用户/每产品预算、并发限制和熔断。

## 错误分类

AUTH_FAILED、RATE_LIMITED、INSUFFICIENT_BALANCE、MODEL_UNAVAILABLE、TIMEOUT、INVALID_REQUEST、CONTENT_REJECTED、UPSTREAM_ERROR、UNKNOWN。

## 联调验收

- 服务端密钥不出现在浏览器/客户端包/日志。
- 鉴权失败、余额不足、限流、模型不可用、超时均有可理解错误。
- 记录真实 usage/成本；无用量返回时明确标记 unavailable，不自行估算为精确值。
- 完成文本与图像模型各一条真实测试后，才能把相应模型标记为 VERIFIED。
