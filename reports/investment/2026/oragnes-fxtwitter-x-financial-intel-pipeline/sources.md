# 来源与核验记录：开源 FxTwitter 零成本 X 金融情报管线评估

- **核验时间**：2026-12-22 16:15–16:25（北京时间 UTC+8）

## 1. X 原帖
1. [@oragnes (2135285210191220913)](https://x.com/oragnes/status/2135285210191220913)（2026-12-22 16:04 UTC+8）：分享使用开源项目 FxTwitter（宣称 V2 接口 1,000 次/分/IP）配合 Grok Bot / Codex / Gemini 搭建 58 个信息源、每日 7 次巡检的 X 金融与加密情报官工作流。

## 2. 一手技术文档核验
1. **FxEmbed 官方 API 文档**：[API Overview | FxEmbed](https://docs.fxembed.com/api/introduction/) — 核验 `https://api.fxtwitter.com/2/` 与 `https://api.fxbsky.app` 公共 JSON API v2 架构及覆盖端点；页面未出现“1,000 req/min/IP”的 SLA 声明。
2. **FxEmbed 自托管凭证文档**：[Credentials | FxEmbed](https://docs.fxembed.com/deployment/credentials/) — 核验其底层抓取依赖 X/Twitter 账号凭证，证实公共代理的上游脆弱性。
