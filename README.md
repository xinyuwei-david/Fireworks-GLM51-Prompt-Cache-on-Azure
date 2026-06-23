# Fireworks GLM-5.1 Prompt Cache on Azure

![Azure AI Foundry](https://img.shields.io/badge/Azure%20AI%20Foundry-Fireworks-0078D4) ![Model](https://img.shields.io/badge/Model-FW--GLM--5.1-2EA44F) ![Cache](https://img.shields.io/badge/Prompt%20Cache-Validated-6F42C1) ![Concurrency](https://img.shields.io/badge/64--Concurrency-Smoke%20Test-FFB000) ![Language](https://img.shields.io/badge/Docs-EN%20%7C%20CN-lightgrey)

A reproducible prompt-cache investigation for catalog **FW-GLM-5.1** on Azure AI Foundry Fireworks PAYGO. It shows how stable prompt prefixes, `x-session-affinity`, and `prompt_cache_key` affect cached prompt tokens, and why catalog PAYGO results must not be over-interpreted as custom full-weight model performance.

> Author: Wei Xinyu (Xinyu Wei), Microsoft AI and Apps Global Black Belt (GBB) Senior System Engineer

[English](README.md) | [中文版](README-CN.md)

---

## Executive Summary

This repo captures a controlled cache and concurrency smoke test on **catalog FW-GLM-5.1** deployed through Azure AI Foundry Fireworks PAYGO.

| Question | Result | Evidence |
|---|---:|---|
| Can catalog FW-GLM-5.1 expose prompt-cache metrics? | Yes | `cached_tokens` returned in usage fields |
| Can a stable repeated prompt prefix hit cache? | Yes, up to 99% in probes | `data/cache_probe_results.json` |
| Does changing only the suffix preserve most cache benefit? | Yes, about 90% in recheck | `cache_suffix_recheck` summary |
| Does changing the prompt prefix break cache? | Yes, down to about 5% | `affinity_prefix_change` summary |
| Can PAYGO at 400k TPM run a 64-concurrency smoke test? | Yes, 64/64 succeeded | `data/loadtest_summary.json` |
| Can public HF prompts capture TTFT and tokens/sec? | Yes, via streaming `perf_metrics` | `data/hf_ultrachat_streaming_summary.json` |
| Is this a custom full-weight model benchmark? | No | Catalog baseline only |

**High-signal result:** after raising the catalog deployment to **400k TPM**, the warm-cache 64-concurrency smoke test completed with 64/64 HTTP 200, about **89.17% token cache rate**, and no rate-limit failures.

**Boundary:** this is not an inference benchmark for a customer merged full-weight custom model. Full-weight custom deployment requires Provisioned SKU in the tested Azure AI Foundry Fireworks path, so custom-model cache and latency must be validated on Provisioned/PTU.

---

## What Is Real Vs What Is Not

| Area | What is real | What is not claimed |
|---|---|---|
| Catalog model | Real Azure AI Foundry Fireworks catalog `FW-GLM-5.1` deployment | Not a customer merged full-weight model |
| Cache metrics | Real `cached_tokens` and prompt-token counts from API responses | Not a guarantee for every deployment topology |
| 64-concurrency smoke | Real 64 concurrent requests against catalog PAYGO after capacity increase | Not a production SLA or PTU benchmark |
| Custom full-weight boundary | Live deployment attempt returned a Provisioned-only requirement | Not a claim that custom PTU cannot work |
| Customer applicability | Methodology and routing hypotheses are applicable | Exact customer workload performance is not reproduced here |

---

## Source Context: Microsoft Learn + Fireworks Runtime Docs

Microsoft Learn is the Azure-side authority for the Fireworks on Foundry integration:

> "Through integration with Fireworks AI, Microsoft Foundry customers can" experiment with open-source models, "import and deploy custom model weights," and "scale up using Provisioned throughput."  
> Source: Microsoft Learn, Fireworks models on Microsoft Foundry, accessed 2026-06-23: https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/enable-fireworks-models

The same Microsoft Learn page describes catalog deployment configuration in Foundry, including **Data Zone Standard** and **Global provisioned throughput** deployment types, plus a **Tokens per Minute Rate Limit** setting. It also lists `FW-GLM-5.1` in the Fireworks catalog table; at the time of access, that table lists GLM-5.1 supported offers as PTU. In the tested Azure subscription, catalog `FW-GLM-5.1` was also accepted as a `DataZoneStandard` PAYGO deployment. Treat the PAYGO result in this repo as an observed test result in one Azure subscription, not as a blanket availability promise.

Microsoft Learn also documents custom model import and deployment through Fireworks on Foundry. The custom deployment examples use `GlobalProvisionedManaged` and Provisioned throughput units. That is the Azure-side context for the custom full-weight boundary in this repo.  
Source: https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/import-custom-models

Fireworks runtime behavior is documented by Fireworks AI. The cache behavior below comes from Fireworks runtime documentation, not Microsoft Learn.

Fireworks documents prompt caching as a platform feature:

> "Prompt caching is enabled by default for all Fireworks models and deployments."  
> Source: Fireworks AI Docs, Prompt caching, accessed 2026-06-23: https://docs.fireworks.ai/guides/prompt-caching

Fireworks also documents the core matching rule:

> "Prompt caching works only for exact prefix matches within a prompt."  
> Source: Fireworks AI Docs, Prompt caching, accessed 2026-06-23: https://docs.fireworks.ai/guides/prompt-caching

For routing, the same guide states that prompt caching works within one replica and recommends stable routing hints such as `user` or `x-session-affinity`. The Chat Completions API reference also exposes `prompt_cache_key` and `prompt_cache_isolation_key` fields.  
Source: https://docs.fireworks.ai/api-reference/post-chatcompletions

Fireworks' own Microsoft Foundry integration page also describes three deployment modes: PayGo, PTU, and Custom Models. It positions PayGo/Data Zone Standard for prototyping, PTU for production workloads with consistent traffic, and Custom Models under PTU pricing.  
Source: https://docs.fireworks.ai/ecosystem/integrations/azure-foundry

---

## Background

A field escalation asked whether Fireworks prompt caching could approach a self-hosted setup that used SGLang HiCache and session affinity. The key technical question was not merely whether caching exists, but whether stable routing and stable prompt prefixes can materially improve token cache rate.

The work split into two tracks:

| Track | Purpose | Status |
|---|---|---|
| Catalog GLM-5.1 PAYGO | Validate cache behavior, routing hints, and measurement scripts | Completed in this repo |
| Custom merged full-weight model | Validate customer artifact import/deploy/invoke behavior | Requires Provisioned/PTU for inference |

The catalog track is a control baseline. It tests Fireworks runtime cache behavior without claiming to represent custom full-weight model performance.

---

## Test Environment

| Field | Value |
|---|---|
| Cloud | Azure AI Foundry Fireworks |
| Model | Catalog `FW-GLM-5.1` |
| Deployment SKU | `DataZoneStandard` PAYGO |
| Final catalog capacity | 400k TPM, 400 requests/minute |
| Auth | Microsoft Entra token in the original run; scripts also support API key |
| API | Chat Completions-compatible endpoint |
| Measurement type | Non-streaming response latency and token usage |
| Included TTFT? | No; included latency is full non-streaming response latency |

---

## Methodology

The probes isolate prompt-cache behavior instead of mixing it with custom-model inference or PTU capacity.

The original field replay prompts were not available. To avoid overfitting to a hand-written internal prompt, the streaming TTFT test uses **64 public user prompts** sampled from the Hugging Face `HuggingFaceH4/ultrachat_200k` `test_sft` split under a transparent length filter.

### Prompt Cache Mechanics

Fireworks public runtime documentation does **not** publish a GLM-5.1-specific minimum token threshold for prompt-cache activation. The documented mechanism is prefix-based rather than threshold-based:

| Mechanism | Fireworks documentation | What this repo observed |
|---|---|---|
| Cache match rule | Exact prompt prefix match | Repeating a 105-token prompt cached 104 tokens |
| Reuse granularity | Fireworks finds the longest cached prefix and processes the remaining suffix normally | Changing only the suffix still cached 96/107 tokens |
| Prefix sensitivity | A change at the beginning invalidates the cache chain after that token | Changing the prefix dropped cache to 5/106 tokens |
| Routing locality | Prompt caching works within one replica; session routing hints improve reuse | `x-session-affinity` repeat cached 104/105 tokens |
| Request-body routing key | `prompt_cache_key` routes requests to the same backend and takes priority over `user` | `prompt_cache_key` repeat cached 104/105 tokens |
| Cache lifetime | Cached prompts usually stay for at least several minutes and can last hours depending on model/load/deployment | A same-session recheck a few minutes later cached 87/88 tokens |

So the practical rule is not "cache begins after N same tokens". It is: keep the longest possible prefix byte/token-identical, route the same user/session consistently, and place dynamic content at the end of the prompt. If a minimum-token threshold exists internally for a specific model or deployment shape, it is not documented publicly in the Fireworks or Microsoft Learn pages reviewed for this repo.

### Cache Probe Matrix

| Case | Variable under test | Expected signal |
|---|---|---|
| `no_affinity_warm` -> `no_affinity_repeat` | Same prompt repeated | Whether cache is observable at all |
| `affinity_warm` -> `affinity_repeat` | Stable `x-session-affinity` | Whether sticky routing preserves cache |
| `prompt_cache_key_warm` -> `prompt_cache_key_repeat` | Stable `prompt_cache_key` | Whether request-body key works |
| `affinity_suffix_change` | Same prefix, changed suffix | Whether prefix cache survives suffix variability |
| `affinity_prefix_change` | Changed prefix | Whether exact-prefix rule is visible |

### 64-Concurrency Smoke

The load test used 64 concurrent requests, 16 stable session keys, and a stable prompt prefix. Each request generated up to 64 completion tokens. The goal was to confirm that the raised PAYGO limit could support concurrent catalog traffic and to observe cache behavior before and after warm-up.

```mermaid
flowchart LR
  A[Stable shared prefix] --> B[64 concurrent requests]
  B --> C{Routing hint}
  C -->|x-session-affinity| D[Replica-local prompt cache]
  D --> E[usage.prompt_tokens_details.cached_tokens]
  E --> F[Cache ratio + latency summary]
```

### HF UltraChat Streaming TTFT Test

The second benchmark path uses public Hugging Face prompts and streaming responses. It reads server-side TTFT from Fireworks `perf_metrics["server-time-to-first-token"]` and output speed from `completion_tokens / generation-duration`.

| Field | Value |
|---|---|
| Dataset | `HuggingFaceH4/ultrachat_200k` |
| Split | `test_sft` |
| License | MIT |
| Prompt selection | first 64 unique first-user prompts with 80-700 characters |
| Prompt text in repo? | No; metadata contains prompt IDs, SHA-256 hashes, and lengths |
| Concurrency | 64 |
| Max output tokens | 96 |

---

## Results

<div align="center">
  <img src="images/cache-latency-summary.png" width="960" alt="FW-GLM-5.1 prompt cache and latency summary" />
</div>

The chart summarizes the 64-concurrency smoke test before and after cache warm-up.

### Cache Probe Results

| Scenario | Prompt Tokens | Cached Tokens | Cache Ratio | Interpretation |
|---|---:|---:|---:|---|
| No affinity warm | 105 | 0 | 0.00% | First request warms cache |
| No affinity repeat | 105 | 104 | 99.05% | Repeated prefix hits cache |
| Affinity warm | 105 | 95 | 90.48% | Prefix was partly warmed by earlier probes |
| Affinity repeat | 105 | 104 | 99.05% | Stable session key hits cache |
| Prompt cache key warm | 105 | 0 | 0.00% | First request for key warms cache |
| Prompt cache key repeat | 105 | 104 | 99.05% | `prompt_cache_key` also hits cache |
| Same prefix, changed suffix | 107 | 96 | 89.72% | Stable prefix still reuses most cache |
| Changed prefix | 106 | 5 | 4.72% | Prefix change breaks cache |

> Result: Fireworks behavior matches the documented exact-prefix cache model. Keep static content first, dynamic content last, and use a stable routing key.

### 64-Concurrency Load Test

| Round | Success | Errors | Cache Ratio | P50 Latency | P95 Latency | Completion TPS | Requests/sec |
|---|---:|---:|---:|---:|---:|---:|---:|
| Round 1 | 64/64 | 0 | 71.53% | 4.7426s | 5.6835s | 616.70 | 9.64 |
| Warm Round 2 | 64/64 | 0 | 89.17% | 3.8579s | 4.5928s | 774.03 | 12.09 |

> Result: once the catalog PAYGO deployment was raised to 400k TPM, 64-concurrency smoke traffic completed without rate-limit failures. Warm cache improved cache ratio, response latency, and completion throughput.

### HF UltraChat Streaming TTFT + Tokens/sec

| Round | Success | Cache Ratio | TTFT P50 | TTFT P90 | TTFT P95 | Output tok/s P50 | Output tok/s P90 | Wall TPS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Cold | 64/64 | 14.84% | 1.014s | 2.4134s | 3.2813s | 42.858 | 56.8619 | 873.41 |
| Warm | 64/64 | 44.07% | 1.417s | 1.5725s | 3.3578s | 44.715 | 60.9962 | 1018.59 |

> Result: with diverse public prompts, cache ratio is naturally lower than the synthetic stable-prefix matrix. This is expected: each user prompt is different, so only the shared system prompt and repeated formatting can be reused. The warm round still improved cache ratio and wall throughput.

---

## Interpretation

The catalog baseline supports three practical conclusions:

1. Fireworks prompt-cache metrics are observable through API usage fields.
2. Stable prompt prefixes plus stable routing hints can produce very high cached-token ratios.
3. A lower cache rate in a PTU/custom-model run should first trigger investigation of prompt-prefix stability, session routing, cache namespace behavior, and replica-local cache effects.

This repo does **not** prove that a custom full-weight model will get the same cache rate. It does provide a clean checklist for the next PTU test.

---

## Recommended PTU Follow-Up

For a custom or Provisioned deployment, the next test should record the following:

| Dimension | Required control |
|---|---|
| Prompt structure | Static system/context prefix first; dynamic user data last |
| Routing | `x-session-affinity` or `prompt_cache_key` fixed per user/session |
| Cache isolation | Record any `prompt_cache_isolation_key` or cache reset behavior |
| Replica topology | Ask whether cache is replica-local and whether sessions can move |
| Metrics | prompt tokens, cached tokens, request cache hit rate, TTFT, generation TPS |
| Traffic | Replay actual session grouping, not random request shuffling |

The most important question for a lower PTU cache rate is: did the test preserve stable session routing and exact prompt-prefix stability?

---

## Reproducing

### Prerequisites

- Python 3.10+
- `aiohttp` for concurrent load tests
- An Azure AI Foundry Fireworks deployment with a Chat Completions-compatible endpoint
- Either a bearer token or an API key

```bash
pip install -r requirements.txt
```

### Environment Variables

```bash
export FIREWORKS_AZURE_ENDPOINT="https://<your-ai-services-account>.cognitiveservices.azure.com/"
export FIREWORKS_DEPLOYMENT="<your-deployment-name>"
export FIREWORKS_BEARER_TOKEN="<entra-access-token>"
# or, if local auth is enabled:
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

Use lower concurrency first if your deployment capacity is small.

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

The script writes per-request JSONL plus round summaries. It records server-side TTFT from streaming `perf_metrics`, not client-side first rendered text.

---

## Data Files

| File | Description |
|---|---|
| `data/cache_probe_results.json` | Sanitized cache probe matrix and boundary results |
| `data/loadtest_summary.json` | Sanitized 64-concurrency summary results |
| `data/hf_ultrachat_streaming_summary.json` | Sanitized streaming TTFT and output tokens/sec results from public HF prompts |
| `data/hf_ultrachat_prompt_sample_metadata.json` | HF prompt source metadata, prompt IDs, hashes, and lengths without duplicating prompt text |
| `data/custom_paygo_boundary.json` | Sanitized evidence that custom full-weight PAYGO deployment returns Provisioned-only error |

Raw endpoint names, subscription IDs, resource groups, request IDs, and credentials are intentionally excluded.

---

## Limitations

- The included benchmark uses catalog `FW-GLM-5.1`, not a customer merged full-weight custom model.
- The latency metric is end-to-end non-streaming response latency, not server-side TTFT.
- The prompt is synthetic but structured from the actual investigation questions.
- The HF streaming prompt set is public and fairer than the synthetic cache prompts, but it is still not a customer traffic replay.
- The PAYGO quota was manually raised within the subscription quota. Smaller deployments will hit rate limits earlier.
- Custom full-weight model behavior must be validated on Provisioned/PTU.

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

This repo is a focused prompt-cache and routing baseline. Related Azure AI Foundry and agent engineering examples may live in sibling folders under `david-share/Agents/` as the public repo evolves.
