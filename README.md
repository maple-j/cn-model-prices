# 国产模型官网人民币价格

收录 DeepSeek、MiniMax、智谱 GLM、阿里云千问，以及火山方舟的豆包、Seedance 和 Seedream。采集范围为厂商中国大陆官网公布的人民币在线按量价，未引入美元换算、经销商报价或采购折扣。

**核对日期为 2026-12-29。** 当前快照包括 16 个有公开报价的型号和 9 个旧版记录。Qwen4-Max 缓存官网价待核实，另见下方独立的网关销售价。

[下载 Excel 价目表](./prices.xlsx) · [浏览 JSON](./prices.json) · [直接读取 JSON](https://raw.githubusercontent.com/maple-j/cn-model-prices/main/prices.json)

## New API 同步测试

[查看兼容文件](./ratio_config.json) · [下载同步文件](https://cdn.jsdelivr.net/gh/maple-j/cn-model-prices@main/ratio_config.json)

适用于 **New API v1.0.0-rc.52**。本文件把人民币价格数值直接写入模型表达式。仅在人民币显示、汇率 1、每元 500000 额度的同口径环境使用。核价以有效分组倍率 1 为基准。其他设置请停止导入，避免错价。分组倍率和插件专价仍会影响实际收费。

1. 超级管理员打开「模型管理 → 同步价格 → 选择价格来源」。只勾选「官方定价预设」，将该行「同步端点」中的内容整体替换为下方完整地址，保留 `custom`。无需改渠道基础地址。
2. 点「确认选择」读取差异。先核实来源字段与模型 ID，保留来源价格，不再乘除汇率。可核对 MiniMax-M4 的普通输入、缓存读取、输出分别为 5、0.30、20 元 / 百万 Token。
3. **测试到预览即可。** 「应用同步」并最终确认会更改网关销售价。正式调价前备份原配置，逐项核对，确认需要恢复时按原配置回填。更换源地址不会撤销已保存的价格。

```text
https://cdn.jsdelivr.net/gh/maple-j/cn-model-prices@main/ratio_config.json
```

`@main` 可能存在 CDN 缓存。复测指定版本时，把 `main` 替换为已核验的提交 SHA。同步对象是模型级价格，缺少可用渠道时不会自动开通模型。已有插件专价优先，须单独核实。

| 类别 | 收录的 14 个 ID（12 个模型，另含 2 个兼容名称） | 计费范围 |
| --- | --- | --- |
| 文本 | `MiniMax-M4`、`glm-5.4`、`doubao-seed-2-1-pro-260628`、`doubao-seed-2-1-turbo-260628` | 普通输入、缓存读取、输出。仅计推理，缓存存储等附加服务另计 |
| 千问销售价 | `qwen4-max` | 普通输入 10、输出 30、缓存读取 0.5、通用缓存创建 12.5 元 / 百万 Token |
| 分时文本 | `deepseek-flash`、`deepseek-v4-pro` | 北京时间周一至周五 09:00–12:00、14:00–18:00 为高峰，结束时刻起为空闲 |
| Flash 兼容名称 | `DeepSeek-V4.1-Flash-1017`、`DeepSeek-V4.1-Flash-1214` | 与本版 `deepseek-flash` 采用相同的分时单价，按完整 ID 分别同步 |
| 视频 | `doubao-seedance-2-0-260128`、`doubao-seedance-2-0-fast-260128`、`doubao-seedance-2-0-mini-260615` | 按输出分辨率、参考视频和实际计费 Token 定价，秒价样例仅供阅读 |
| 图片 | `doubao-seedream-5-0-flash-260915`、`doubao-seedream-5-0-pro-260628` | 按输出张数计价。Pro 区分像素档位与图层，输入图从第 2 张开始收费 |

**Qwen4-Max 销售价适用范围**

普通输入与输出对应[百炼北京地域实时推理价](https://help.aliyun.com/zh/model-studio/qwen4-max)。缓存读取与创建采用 2026-12-15 报价单的折前销售价，尚未通过百炼控制台核实。仅用于销售同步，官网参考清单仍保留待核状态。

仅适用于普通输入、缓存读取及通用短时写入可准确拆分的渠道。请核实网关能从用量中识别缓存读取和创建数量，例如 Chat Completions 的 `prompt_tokens_details.cached_tokens` 与 `prompt_tokens_details.cache_write_tokens`。未识别的写入可能按普通输入计费。报价未单列长效写入，rc.52 可能套用默认倍率。使用 1 小时等长效缓存或无法核对用量时，请跳过此行。

**DeepSeek Flash 同步后仍显示零价时**

在同步预览中搜索渠道实际使用的完整 ID。例如渠道使用 `DeepSeek-V4.1-Flash-1017`，就选择该行并核对来源，单独同步 `deepseek-flash` 不会更新这一行。普通输入、缓存命中、输出每百万 Token 的高峰价分别为 2、0.04、8 元，空闲价分别为 1、0.02、4 元。应用后回到同名模型的「定价」核对分时表达式。

[DeepSeek 版本公告](https://api-docs.deepseek.com/zh-cn/updates/)说明 1017 升级至 1214 时价格不变，官方 API 调用名仍为 `deepseek-flash`。两个版本名仅用于兼容网关报价。同步不会创建渠道或修改调用映射，使用前请核对上游实际支持的名称和计费口径。

**已知边界**

- DeepSeek 表达式沿用工作周规则，未扣除法定节假日。周一至周五恰逢节假日时，上述两个窗口按高峰收费，是厂商空闲单价的两倍。原始清单保留厂商节假日规则。
- 豆包 Seed 2.1 的型号以[方舟模型清单](https://docs.volcengine.com/docs/ark/model-list?lang=zh)中的 Pro 和 Turbo 260628 版本为准。按[方舟在线推理价格](https://console.volcengine.com/ark/region%3Acn-beijing/docs/model-pricing)的非音频输入档位核价，Pro 对应不超过 1024K，Turbo 不超过 256K。档位上限不代表模型实际上下文长度，表达式不校验请求长度或输入模态。
- 图片和视频按 rc.52 内置 `doubao` 任务插件的用量字段核价。需要上游提供准确的完成计费用量，视频核对 `usage.completion_tokens`，图片核对每张的尺寸和输入图数量。若字段缺失，插件可能采用总量或估算值，无法保证最终费用一致。缺少证据的渠道请跳过。
- Seedance 2.5 的 4K 和样片、Seedream 5.5 的三档输出、豆包 2.1 Lite 的音频与缓存组合、豆包 2.0 Pro 长度分档未完整验证，暂不导入。除表中两个 Flash 兼容名称外，未为其他旧 ID 或别名单独报价。应用前请检查渠道映射和插件专价。别名没有独立表达式且没有插件专价时，任务可能使用映射目标的新价格。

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

这是手动整理的价格快照。接入计费系统前请核实厂商、版本、地区、计价单位和分档条件。`prices.json` 用于查询，New API 读 `ratio_config.json`。

## 厂商来源

| 厂商 | 价格与版本文档 |
| --- | --- |
| DeepSeek | [模型与价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) · [版本更新](https://api-docs.deepseek.com/zh-cn/updates/) |
| MiniMax | [定价概览](https://platform.minimax.cn/docs/pricing/overview) |
| 智谱 | [API 定价](https://docs.bigmodel.cn/cn/guide/start/pricing) |
| 阿里云百炼 | [Qwen4-Max](https://help.aliyun.com/zh/model-studio/qwen4-max) · [缓存规则](https://help.aliyun.com/zh/model-studio/context-cache) |
| 火山方舟 | [模型价格](https://console.volcengine.com/ark/region%3Acn-beijing/docs/model-pricing) · [模型清单](https://docs.volcengine.com/docs/ark/model-list?lang=zh) · [下线公告](https://docs.volcengine.com/docs/ark/model-deprecation-notice?lang=zh) |
