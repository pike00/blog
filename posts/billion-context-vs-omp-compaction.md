---
title: "Bili folded the context. The savings still weren’t enough."
description: "After fixing an OpenAI Codex WebSocket bypass, I ran three matched Billion Context and OMP compaction trials on a long research task."
date: "2026-12-22"
tags: ["OMP", "AI", "Benchmark", "Billion Context"]
draft: true
---

The first result looked confusing: Billion Context used fewer input tokens, yet cost more. It was not a valid Bili test. The proxy had never seen a model request.

I fixed the routing and reran a controlled comparison. Bili really did fold old context—by **75–80%** in the ranges it selected—but its **DeepSeek-rate-card cost was only 6.9% lower**, short of my predeclared 10% bar for switching. One final answer also described the laptop syncing to Ares but dropped the explicit Syncthing name. My decision: **keep OMP as the default for now; don’t adopt Bili on the strength of the old savings estimate.**

OMP compaction uses its configured fallback method and keeps recent turns verbatim ([OMP context docs](https://omp.sh/docs/context)). Bili instead offers tools to fold, search and restore selected ranges in a session ([Bili README](https://github.com/ranxianglei/billion-context)). I wanted to know whether that different path buys lower cost on the same source task, not just a smaller context gauge.

## The proxy bug changed the experiment

I had already run the same question 15 times with plain OMP and 15 times with OMP launched through Bili. Those runs reported small token differences and a higher Bili rate-card cost. But the proxy logs contained **no intercepted model requests and no compression**. The comparison measured run-to-run variation in OMP, not Billion Context.

The cause matched Bili’s [OpenAI Codex WebSocket bypass issue](https://github.com/ranxianglei/billion-context/issues/9040). OMP’s `openai-codex` route used a WebSocket that skipped the proxy. I reran **both arms over SSE**, with `PI_CODEX_WEBSOCKET=0`. This time Bili logged real `chatgpt.com` model requests and executed its `compress` tool.

## A bounded, matched replay

The chosen source task was the DocsGPT-alternatives research: find a lightweight option that would work for our shared documents, support MCP for my wife, and keep one Syncthing-fed index on Ares. I reused a frozen packet of six public pages from the original embedding-price and Ollama Cloud research, five times across five staged prompts. The final questions tested the local BGE-M3 recommendation, API price arithmetic, whether Ollama Cloud had embeddings, and retention of the original integration constraints.

I pinned OMP **19.8.10** and Bili **0.1.219**. To force compaction in a manageable run, both arms used the **same 80,000-token maintenance limit**: OMP automatic **soft** compaction on one side and Bili’s configured context limit on the other. Both used `gpt-6-luna` through the same Codex subscription and account, over SSE. I disabled OMP prewalk in both arms so separate edit-planning calls did not become another variable. I alternated which arm ran first across **three paired trials**. No subscription or global agent configuration changed.

This is a repeatable context-pressure replay, not a replay of all 245 model calls in the original conversation, and not a comparison of either product’s default context threshold. The source excerpts are public; no real Documents or live Homelab services were touched.

## What happened

All three Bili sessions intercepted requests and performed a fold. The proxy measured **80%, 75%, and 80%** shrinkage of the ranges it selected. Every OMP session also invoked native soft compaction. The six final answers cited the supplied sources and preserved the one-tree, central-Ares-index, wife-accessible MCP and local-embedding requirements; one Bili answer described the laptop syncing to Ares but omitted the name *Syncthing*.

| Trial | OMP, DeepSeek-equivalent | Bili, DeepSeek-equivalent | Bili cost change |
|---:|---:|---:|---:|
| 1 | $0.029790495 | $0.027491454 | −7.7% |
| 2 | $0.029616369 | $0.027754689 | −6.3% |
| 3 | $0.029772297 | $0.027750192 | −6.8% |
| **Total** | **$0.089179161** | **$0.082996335** | **−6.9%** |

DeepSeek off-peak [input, cached-input and output rates](https://api-docs.deepseek.com/quick_start/pricing/) were **$0.15/M, $0.003/M and $0.60/M**. I repriced each arm’s recorded Codex usage at those rates; it is **not a live DeepSeek run or a charge**.

| Aggregate metered usage | OMP soft | Bili |
|---|---:|---:|
| Fresh input tokens | 544,847 | 500,680 |
| Cached input tokens | 410,637 | 848,245 |
| Total input tokens | 955,484 | 1,348,925 |
| Output tokens | 10,367 | 8,916 |
| Weighted cache-read share | 43.0% | 62.9% |
| **Recorded Codex rate-card total** | **$0.06377457** | **$0.06300845** |

At the Codex rate card, Bili is only **1.2% cheaper**. My Codex subscription itself is not metered at these token prices, so neither the Codex nor DeepSeek-equivalent total is a projected reduction in that subscription bill.

## Decision

**Keep OMP as the default; do not switch on the $94/month planning estimate.** That estimate assumed a large reduction in long-history input while preserving the historical cache-hit rate. This small controlled replay did not validate that assumption. Bili demonstrated that its compression works on this route, but the measured savings missed the bar, and the new run’s cache and context profile is not representative enough to project a monthly bill.

I would revisit Bili if a representative long-session replay clears the 10% bar at the same provider and does so without losing a hard requirement. The five-turn fixture, fixed 80K limit and single decision task are useful evidence—but not a production-default or full-conversation benchmark.
