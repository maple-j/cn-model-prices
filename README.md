# 国产模型官网人民币价格

收录 DeepSeek、MiniMax、智谱 GLM、阿里云千问，以及火山方舟的豆包、Seedance 和 Seedream。采集范围为厂商中国大陆官网公布的人民币在线按量价，未引入美元换算、经销商报价或采购折扣。

**核对日期为 2026-12-29。** 当前快照包括 16 个有公开报价的型号和 9 个旧版记录。Qwen4-Max 缓存读取价格待核实。

[下载 Excel 价目表](./prices.xlsx) · [浏览 JSON](./prices.json) · [直接读取 JSON](https://raw.githubusercontent.com/maple-j/cn-model-prices/main/prices.json)

## 查价方法

Excel 可按型号、核对结果和规格筛选。先查「模型索引」确认版本，再查对应单价。蓝色链接指向厂商原文。

| JSON 字段 | 内容 | 单位或用途 |
| --- | --- | --- |
| `models` | 型号、版本状态与核价提示 | 区分现行、升级、关停和替换 |
| `textPrices` | 普通输入、缓存读取、输出 | 元 / 百万 Token。部分型号按时间或输入长度分档 |
| `videoPrices` | 输出分辨率、是否有视频输入 | 元 / 百万视频 Token。示例费用另存于 `exampleOnly` |
| `imagePrices` | 输入张数、输出场景及像素范围 | 元 / 张。像素范围下界不含，上界包含 |
| `referenceOnly` | 历史报价及替代版本 | 只供查旧记录，勿用于现行结算 |
| `sources` | 厂商文档标题和网址 | 用每条记录的 `source` 查找 |
| `rules` | 分时、缓存、视频最低用量等规则 | 按北京时间理解分时条件 |

单价为空或 `null` 表示未核实或不适用，只有数字 `0` 才表示该项免费。Seedance 的每秒估算只适用于对应示例。含参考视频时可能触发最低计费用量，实际费用以厂商返回的计费量和账单为准。

这是手动整理的价格快照。接入计费系统前请核实厂商、版本、地区、计价单位和分档条件。JSON 仅提供查询数据，不能直接用作 New API 倍率配置。

## 厂商来源

| 厂商 | 价格与版本文档 |
| --- | --- |
| DeepSeek | [模型与价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) · [版本更新](https://api-docs.deepseek.com/zh-cn/updates/) |
| MiniMax | [定价概览](https://platform.minimax.cn/docs/pricing/overview) |
| 智谱 | [API 定价](https://docs.bigmodel.cn/cn/guide/start/pricing) |
| 阿里云百炼 | [Qwen4-Max](https://help.aliyun.com/zh/model-studio/qwen4-max) · [缓存规则](https://help.aliyun.com/zh/model-studio/context-cache) |
| 火山方舟 | [模型价格](https://console.volcengine.com/ark/region%3Acn-beijing/docs/model-pricing) · [模型清单](https://docs.volcengine.com/docs/ark/model-list?lang=zh) · [下线公告](https://docs.volcengine.com/docs/ark/model-deprecation-notice?lang=zh) |
