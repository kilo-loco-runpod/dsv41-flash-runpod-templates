# DeepSeek V4.1 Flash 1214: Runpod pod template, 2x B300

A one-click Runpod pod template for
[deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
(MIT, ungated, 763B MoE with image input, 1,048,576-token native context), served with vLLM.

## Template

| GPUs | Template | Deploy | Pod price (Secure) |
|---|---|---|---|
| 2x B300 (576GB total) | `u4anjr97fk` | [deploy](https://console.runpod.io/deploy?template=u4anjr97fk) | $18.58/hr |

The full configuration is in [`templates/2x-b300.json`](templates/2x-b300.json).

## What the template does

- Image `vllm/vllm-openai:v0.35.0`, port `8000/http`, 1000 GB container disk.
- Cold start is about 20 to 25 minutes, mostly the 476 GiB weight download.
- OpenAI-compatible API at `https://<POD_ID>-8000.proxy.runpod.net/v1`, with the `deepseek_v41` tool-call and reasoning parsers enabled.
- TP2, `FLASHINFER_MLA_SPARSE_DSV41` attention backend, FP8 KV cache, 1,048,576 context.
- **The server is open.** There is no API key option, and port 8000 is exposed with no auth.

## Reasoning

Thinking is always on. `reasoning_effort` accepts `low`, `high`, `xhigh`, `max` or an integer from 1 to 100, and `"off"` returns HTTP 400. Reasoning text comes back in the `reasoning` field.

## Benchmark (Dec 15, 2026)

| Card | Median tok/s | p10 to p90 | TTFT | First-answer passes (default thinking) |
|---|---|---|---|---|
| 2x B300 | 217.9 | 217.3 to 218.5 | 0.017 s | 10/10 |

Single-user generation speed, streamed single requests, client inside the pod. Details are in [`benchmark/out/results.md`](benchmark/out/results.md) and [`benchmark/out/tasks/tasks.md`](benchmark/out/tasks/tasks.md), with raw results in [`benchmark/results`](benchmark/results) and [`benchmark/tasks`](benchmark/tasks) and the charts and speed card in [`benchmark/out`](benchmark/out).
