# Azure 上的 Fireworks GLM-5.1 Prompt Cache 实测

![Azure AI Foundry](https://img.shields.io/badge/Azure%20AI%20Foundry-Fireworks-0078D4) ![Model](https://img.shields.io/badge/Model-FW--GLM--5.1-2EA44F) ![Cache](https://img.shields.io/badge/Prompt%20Cache-Validated-6F42C1) ![Concurrency](https://img.shields.io/badge/64--Concurrency-Smoke%20Test-FFB000) ![Language](https://img.shields.io/badge/Docs-EN%20%7C%20CN-lightgrey)

这是一个针对 Azure AI Foundry Fireworks PAYGO 上 catalog **FW-GLM-5.1** 的 Prompt Cache 复现实验。它验证 stable prompt prefix、`x-session-affinity`、`prompt_cache_key` 对 cached prompt tokens 的影响，同时明确说明 catalog PAYGO 结果不能直接等同于 custom full-weight model 的线上表现。

> Author: Wei Xinyu (Xinyu Wei), Microsoft AI and Apps Global Black Belt (GBB) Senior System Engineer

[English](README.md) | [中文版](README-CN.md)

---

## Executive Summary

本 repo 记录了 Azure AI Foundry Fireworks PAYGO 上 **catalog FW-GLM-5.1** 的 cache 与并发 smoke test。

| 问题 | 结果 | 证据 |
|---|---:|---|
| catalog FW-GLM-5.1 是否返回 prompt-cache 指标？ | 是 | API usage 字段里有 `cached_tokens` |
| stable prompt prefix 重复请求能否命中 cache？ | 是，probe 中最高约 99% | `data/cache_probe_results.json` |
| 只改 suffix 是否保留大部分 cache？ | 是，复测约 90% | `cache_suffix_recheck` 摘要 |
| 改 prompt prefix 是否破坏 cache？ | 是，降到约 5% | `affinity_prefix_change` 摘要 |
| PAYGO 400k TPM 是否能跑 64 并发 smoke？ | 可以，64/64 成功 | `data/loadtest_summary.json` |
| 公共 HF prompts 能否抓 TTFT 和 tokens/sec？ | 可以，通过 streaming `perf_metrics` | `data/hf_ultrachat_streaming_summary.json` |
| 这是不是 custom full-weight model benchmark？ | 不是 | 这里只测 catalog baseline |

**核心结果：** catalog deployment 提升到 **400k TPM** 后，warm-cache 64 并发 smoke test 全部 HTTP 200，token cache rate 约 **89.17%**，没有 rate-limit failure。

**边界：** 这不是客户 merged full-weight custom model 的推理 benchmark。实测路径里 full-weight custom deployment 需要 Provisioned SKU，所以 custom model 的 cache 和 latency 仍需在 Provisioned/PTU 上验证。

---

## What Is Real Vs What Is Not

| 范围 | 已真实验证 | 不声称什么 |
|---|---|---|
| Catalog model | 真实 Azure AI Foundry Fireworks catalog `FW-GLM-5.1` deployment | 不是客户 merged full-weight model |
| Cache metrics | API response 里真实返回 `cached_tokens` 和 prompt token 计数 | 不保证所有 deployment topology 都一样 |
| 64-concurrency smoke | capacity 提升后，真实对 catalog PAYGO 发起 64 并发请求 | 不是生产 SLA，也不是 PTU benchmark |
| Custom full-weight 边界 | live deployment attempt 返回 Provisioned-only 要求 | 不表示 custom PTU 不能跑 |
| 对客户问题的价值 | 方法论和 routing 假设可复用 | 不代表已复现客户真实 workload |

---

## Source Context: Microsoft Learn + Fireworks Runtime Docs

Microsoft Learn 是 Fireworks on Foundry 在 Azure 侧的权威入口：

> "Through integration with Fireworks AI, Microsoft Foundry customers can" experiment with open-source models, "import and deploy custom model weights," and "scale up using Provisioned throughput."  
> Source: Microsoft Learn, Fireworks models on Microsoft Foundry, accessed 2026-06-23: https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/enable-fireworks-models

同一篇 Microsoft Learn 文档说明了 Foundry 里的 catalog deployment 配置项，包括 **Data Zone Standard**、**Global provisioned throughput**，以及 **Tokens per Minute Rate Limit**。它也在 Fireworks catalog 表中列出 `FW-GLM-5.1`；访问时该表里 GLM-5.1 的 supported offers 写的是 PTU。我们在测试订阅里实际创建 catalog `FW-GLM-5.1` 的 `DataZoneStandard` PAYGO deployment 成功。因此，本 repo 的 PAYGO 结果应理解为某个 Azure 订阅中的实测结果，不是对所有订阅和区域的通用可用性承诺。

Microsoft Learn 也记录了 Fireworks on Foundry 的 custom model import 和 deployment 流程。custom deployment 示例使用 `GlobalProvisionedManaged` 和 Provisioned throughput units。这是本 repo 里 custom full-weight 边界结论的 Azure 侧来源。  
Source: https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/import-custom-models

Fireworks runtime 行为由 Fireworks AI 文档说明。下面关于 cache 的规则来自 Fireworks runtime 文档，不是 Microsoft Learn。

Fireworks 官方文档把 prompt caching 描述为平台能力：

> "Prompt caching is enabled by default for all Fireworks models and deployments."  
> Source: Fireworks AI Docs, Prompt caching, accessed 2026-06-23: https://docs.fireworks.ai/guides/prompt-caching

Fireworks 也明确说明匹配规则：

> "Prompt caching works only for exact prefix matches within a prompt."  
> Source: Fireworks AI Docs, Prompt caching, accessed 2026-06-23: https://docs.fireworks.ai/guides/prompt-caching

同一份 guide 还说明 prompt cache 在一个 replica 内生效，并建议使用 `user` 或 `x-session-affinity` 等稳定 routing hint。Chat Completions API reference 还提供 `prompt_cache_key` 和 `prompt_cache_isolation_key` 字段。  
Source: https://docs.fireworks.ai/api-reference/post-chatcompletions

Fireworks 自己的 Microsoft Foundry integration 页面也把部署模式拆成 PayGo、PTU 和 Custom Models。该页面把 PayGo/Data Zone Standard 定位为 prototyping 和低流量 workload，把 PTU 定位为稳定生产流量，把 Custom Models 归到 PTU pricing。  
Source: https://docs.fireworks.ai/ecosystem/integrations/azure-foundry

---

## Background

一次 field escalation 关注 Fireworks prompt caching 是否能接近 self-hosted SGLang HiCache + session affinity 的效果。关键问题不是“有没有 cache”，而是 stable routing 和 stable prompt prefix 是否能显著提升 token cache rate。

整个验证拆成两条线：

| 线 | 目的 | 状态 |
|---|---|---|
| Catalog GLM-5.1 PAYGO | 验证 cache 行为、routing hint 和测量脚本 | 本 repo 已完成 |
| Custom merged full-weight model | 验证客户 artifact 的 import/deploy/invoke 行为 | 推理需要 Provisioned/PTU |

Catalog 线是 control baseline。它只验证 Fireworks runtime cache 行为，不代表 custom full-weight model 的性能。

---

## Test Environment

| 字段 | 值 |
|---|---|
| Cloud | Azure AI Foundry Fireworks |
| Model | Catalog `FW-GLM-5.1` |
| Deployment SKU | `DataZoneStandard` PAYGO |
| 最终 catalog capacity | 400k TPM，400 requests/minute |
| Auth | 原始测试使用 Microsoft Entra token；脚本也支持 API key |
| API | Chat Completions-compatible endpoint |
| 测量类型 | Non-streaming response latency 和 token usage |
| 是否包含 TTFT | 不包含；这里的 latency 是完整 non-streaming response latency |

---

## Methodology

实验只隔离 prompt-cache 行为，不把 custom-model inference 或 PTU capacity 混进来。

原始 field replay prompts 没有提供。为了避免只围绕手写 internal prompt 测试，streaming TTFT 测试使用 Hugging Face `HuggingFaceH4/ultrachat_200k` `test_sft` split 中抽样的 **64 条公开用户 prompt**，并使用透明的长度过滤规则。

### Prompt Cache Mechanics

Fireworks 公开 runtime 文档**没有**给出 GLM-5.1 专属的 prompt cache 最小 token 触发阈值。它描述的是 prefix-based 机制，而不是 threshold-based 机制：

| 机制 | Fireworks 文档说明 | 本 repo 实测 |
|---|---|---|
| Cache match rule | exact prompt prefix match | 105-token prompt 重复请求时缓存 104 tokens |
| Reuse granularity | Fireworks 会寻找已经在 cache 里的 longest prefix，剩余 suffix 正常处理 | 只改 suffix 仍缓存 96/107 tokens |
| Prefix sensitivity | 开头发生变化会让后续 cache chain 失效 | 改 prefix 后只缓存 5/106 tokens |
| Routing locality | prompt cache 在一个 replica 内生效；稳定 routing hint 能提升复用 | `x-session-affinity` repeat 缓存 104/105 tokens |
| Request-body routing key | `prompt_cache_key` 会把请求路由到同一 backend，优先级高于 `user` | `prompt_cache_key` repeat 缓存 104/105 tokens |
| Cache lifetime | cached prompts 通常至少保留数分钟，并可能在不同模型/负载/deployment 配置下保留数小时 | 同 session 几分钟后重测缓存 87/88 tokens |

所以实践规则不是“相同 tokens 超过 N 个才触发 cache”。更准确的说法是：尽量保持最长 prefix 完全一致，让同一 user/session 稳定路由，并把动态内容放在 prompt 尾部。如果某个模型或 deployment shape 内部存在最小 token 阈值，Fireworks 和 Microsoft Learn 的公开文档里没有写出来。

### Cache Probe Matrix

| Case | 测什么变量 | 预期信号 |
|---|---|---|
| `no_affinity_warm` -> `no_affinity_repeat` | 同 prompt 重复 | cache 指标是否可观测 |
| `affinity_warm` -> `affinity_repeat` | 稳定 `x-session-affinity` | sticky routing 是否保留 cache |
| `prompt_cache_key_warm` -> `prompt_cache_key_repeat` | 稳定 `prompt_cache_key` | request body key 是否有效 |
| `affinity_suffix_change` | 同 prefix，改 suffix | prefix cache 是否能跨 suffix 复用 |
| `affinity_prefix_change` | 改 prefix | exact-prefix 规则是否明显 |

### 64-Concurrency Smoke

Load test 使用 64 并发、16 个稳定 session key、同一个稳定 prompt prefix。每个请求最多生成 64 个 completion tokens。目标是确认提升后的 PAYGO limit 能承载并发 catalog traffic，并观察 warm-up 前后的 cache 行为。

```mermaid
flowchart LR
  A[Stable shared prefix] --> B[64 concurrent requests]
  B --> C{Routing hint}
  C -->|x-session-affinity| D[Replica-local prompt cache]
  D --> E[usage.prompt_tokens_details.cached_tokens]
  E --> F[Cache ratio + latency summary]
```

### HF UltraChat Streaming TTFT Test

第二条 benchmark 使用 Hugging Face 公开 prompts 和 streaming response。TTFT 来自 Fireworks `perf_metrics["server-time-to-first-token"]`，输出速度使用 `completion_tokens / generation-duration` 计算。

| 字段 | 值 |
|---|---|
| Dataset | `HuggingFaceH4/ultrachat_200k` |
| Split | `test_sft` |
| License | MIT |
| Prompt selection | 前 64 条唯一 first-user prompts，长度 80-700 chars |
| Repo 是否保存 prompt 全文 | 不保存；metadata 只保留 prompt ID、SHA-256 hash 和长度 |
| Concurrency | 64 |
| Max output tokens | 96 |

---

## Results

<div align="center">
  <img src="images/cache-latency-summary.png" width="960" alt="FW-GLM-5.1 prompt cache and latency summary" />
</div>

上图汇总了 64 并发 smoke test 在 cache warm-up 前后的变化。

### Cache Probe Results

| Scenario | Prompt Tokens | Cached Tokens | Cache Ratio | 解读 |
|---|---:|---:|---:|---|
| No affinity warm | 105 | 0 | 0.00% | 首次请求预热 cache |
| No affinity repeat | 105 | 104 | 99.05% | 重复 prefix 命中 cache |
| Affinity warm | 105 | 95 | 90.48% | prefix 已被前序 probe 部分预热 |
| Affinity repeat | 105 | 104 | 99.05% | 稳定 session key 命中 cache |
| Prompt cache key warm | 105 | 0 | 0.00% | 首次请求预热 key 对应 cache |
| Prompt cache key repeat | 105 | 104 | 99.05% | `prompt_cache_key` 同样命中 cache |
| Same prefix, changed suffix | 107 | 96 | 89.72% | stable prefix 仍复用大部分 cache |
| Changed prefix | 106 | 5 | 4.72% | prefix 改动会打掉 cache |

> 结果：Fireworks 的行为与官方 exact-prefix cache model 一致。静态内容放前面、动态内容放后面，并使用稳定 routing key。

### 64-Concurrency Load Test

| Round | Success | Errors | Cache Ratio | P50 Latency | P95 Latency | Completion TPS | Requests/sec |
|---|---:|---:|---:|---:|---:|---:|---:|
| Round 1 | 64/64 | 0 | 71.53% | 4.7426s | 5.6835s | 616.70 | 9.64 |
| Warm Round 2 | 64/64 | 0 | 89.17% | 3.8579s | 4.5928s | 774.03 | 12.09 |

> 结果：catalog PAYGO deployment 提升到 400k TPM 后，64 并发 smoke traffic 没有 rate-limit failure。Warm cache 后，cache ratio、response latency 和 completion throughput 都有改善。

### HF UltraChat Streaming TTFT + Tokens/sec

| Round | Success | Cache Ratio | TTFT P50 | TTFT P90 | TTFT P95 | Output tok/s P50 | Output tok/s P90 | Wall TPS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Cold | 64/64 | 14.84% | 1.014s | 2.4134s | 3.2813s | 42.858 | 56.8619 | 873.41 |
| Warm | 64/64 | 44.07% | 1.417s | 1.5725s | 3.3578s | 44.715 | 60.9962 | 1018.59 |

> 结果：使用多样化公开 prompts 时，cache ratio 明显低于 synthetic stable-prefix matrix，这是预期现象：每条 user prompt 都不同，只有共享 system prompt 和固定格式可复用。Warm round 仍然提高了 cache ratio 和整体输出吞吐。

---

## Interpretation

Catalog baseline 支持三个实用结论：

1. Fireworks prompt-cache metrics 可以通过 API usage 字段观测。
2. stable prompt prefix + stable routing hint 可以得到很高的 cached-token ratio。
3. 如果 PTU/custom-model run 的 cache rate 偏低，第一步应检查 prompt-prefix stability、session routing、cache namespace、replica-local cache 等因素。

本 repo **不证明** custom full-weight model 也会得到同样 cache rate。它提供的是下一轮 PTU 测试的 checklist 和对照基线。

---

## Recommended PTU Follow-Up

对 custom 或 Provisioned deployment，下一轮测试应记录：

| 维度 | 必须控制 |
|---|---|
| Prompt structure | Static system/context prefix 放前面；dynamic user data 放后面 |
| Routing | 每个 user/session 固定 `x-session-affinity` 或 `prompt_cache_key` |
| Cache isolation | 记录是否使用 `prompt_cache_isolation_key` 或 cache reset 行为 |
| Replica topology | 确认 cache 是否 replica-local，session 是否可能迁移 |
| Metrics | prompt tokens、cached tokens、request cache hit rate、TTFT、generation TPS |
| Traffic | 按真实 session grouping replay，不要随机打散请求 |

如果 PTU cache rate 偏低，最重要的问题是：测试是否保留了 stable session routing 和 exact prompt-prefix stability？

---

## Reproducing

### Prerequisites

- Python 3.10+
- `aiohttp` 用于并发 load test
- 一个 Azure AI Foundry Fireworks Chat Completions-compatible deployment
- Bearer token 或 API key

```bash
pip install -r requirements.txt
```

### Environment Variables

```bash
export FIREWORKS_AZURE_ENDPOINT="https://<your-ai-services-account>.cognitiveservices.azure.com/"
export FIREWORKS_DEPLOYMENT="<your-deployment-name>"
export FIREWORKS_BEARER_TOKEN="<entra-access-token>"
# 如果启用了 local auth，也可以使用：
export FIREWORKS_API_KEY="<api-key>"
```

### Cache Probe

```bash
python scripts/cache_probe.py \
  --endpoint "$FIREWORKS_AZURE_ENDPOINT" \
  --deployment "$FIREWORKS_DEPLOYMENT" \
  --output data/my-cache-probe.jsonl
```

### 64-Concurrency Load Test

```bash
python scripts/loadtest_fireworks.py \
  --endpoint "$FIREWORKS_AZURE_ENDPOINT" \
  --deployment "$FIREWORKS_DEPLOYMENT" \
  --concurrency 64 \
  --sessions 16 \
  --max-tokens 64 \
  --output data/my-loadtest.jsonl \
  --summary data/my-loadtest-summary.json
```

如果 deployment capacity 较小，先从低并发开始。

### Streaming TTFT With Hugging Face Prompts

```bash
python scripts/streaming_ttft_loadtest.py \
  --endpoint "$FIREWORKS_AZURE_ENDPOINT" \
  --deployment "$FIREWORKS_DEPLOYMENT" \
  --prompt-count 64 \
  --concurrency 64 \
  --sessions 16 \
  --max-tokens 96 \
  --output-dir data/my-hf-streaming-run
```

脚本会写出 per-request JSONL 和每轮 summary。TTFT 来自 streaming `perf_metrics` 的 server-side 指标，不是客户端首个渲染字符。

---

## Data Files

| File | 说明 |
|---|---|
| `data/cache_probe_results.json` | 脱敏后的 cache probe matrix 和边界结果 |
| `data/loadtest_summary.json` | 脱敏后的 64 并发 summary 结果 |
| `data/hf_ultrachat_streaming_summary.json` | 基于公开 HF prompts 的 streaming TTFT 和 output tokens/sec 脱敏结果 |
| `data/hf_ultrachat_prompt_sample_metadata.json` | HF prompt 来源 metadata、prompt ID、hash 和长度；不复制 prompt 全文 |
| `data/custom_paygo_boundary.json` | custom full-weight PAYGO deployment 返回 Provisioned-only 错误的脱敏证据 |

原始 endpoint 名称、subscription ID、resource group、request ID 和 credentials 已有意排除。

---

## Limitations

- 本测试使用 catalog `FW-GLM-5.1`，不是客户 merged full-weight custom model。
- latency 是 end-to-end non-streaming response latency，不是 server-side TTFT。
- prompt 是合成 prompt，但结构来自真实调查问题。
- HF streaming prompt set 来自公开数据集，比 synthetic cache prompts 更公平，但仍不是客户真实流量 replay。
- PAYGO quota 在原始测试中被手动提升到订阅限额内；小 capacity deployment 会更早碰到 rate limit。
- Custom full-weight model 行为必须在 Provisioned/PTU 上验证。

---

## References

| Topic | Source |
|---|---|
| Fireworks prompt caching | https://docs.fireworks.ai/guides/prompt-caching |
| Fireworks Chat Completions API | https://docs.fireworks.ai/api-reference/post-chatcompletions |
| Microsoft Learn: Fireworks models on Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/enable-fireworks-models |
| Fireworks serverless overview | https://docs.fireworks.ai/serverless/overview |
| Fireworks Microsoft Foundry integration | https://docs.fireworks.ai/ecosystem/integrations/azure-foundry |
| Fireworks rollout/session affinity notes | https://docs.fireworks.ai/guides/rollout-inference |
| Azure AI Foundry Fireworks custom model import | https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/import-custom-models |

---

## Cross-References

本 repo 是一个聚焦 prompt cache 和 routing 的 baseline。后续公开的 Azure AI Foundry / Agent engineering 示例可以继续放在 `david-share/Agents/` 下形成系列。
