# DeepSeek V4.1 Flash 1214: Runpod pod templates (handoff package)

Two tested, one-click Runpod pod templates for
[deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
(MIT, ungated, 763B MoE with image input, 1,048,576-token native context), served with vLLM.

This repo is a handoff package for whoever finishes publishing. It is not a source repo for the templates.

## Templates (public, deployable today)

| GPUs | Template | Deploy | Pod price (Secure) |
|---|---|---|---|
| 2x B300 (576GB total) | `u4anjr97fk` | [deploy](https://console.runpod.io/deploy?template=u4anjr97fk) | $18.58/hr |
| 4x H200 SXM (564GB total) | `mzv0tw3viu` | [deploy](https://console.runpod.io/deploy?template=mzv0tw3viu) | $21.16/hr |

The full configuration of each is in [`templates/`](templates) (image, start command, env, ports, disk).
Both are community templates on a personal dev account; neither is official or Verified yet.

## What the templates do

- Image `vllm/vllm-openai:v0.35.0`, port `8000/http`, 1000 GB container disk, no Jupyter, no SSH.
- Weights are about 476 GiB on disk (FP8 dense + FP4 experts); about 270 GiB sits on the GPUs with Engram offloaded to CPU.
- Cold start is about 20 to 25 minutes (mostly the download). `VLLM_ENGINE_READY_TIMEOUT_S=3600` covers it.
- OpenAI-compatible API at `https://<POD_ID>-8000.proxy.runpod.net/v1`, with the `deepseek_v41` tool-call and reasoning parsers enabled.
- B300 recipe: TP2, `FLASHINFER_MLA_SPARSE_DSV41` attention backend, FP8 KV cache, 1,048,576 context.
- H200 recipe: TP4, no extra attention flags, default context.
- **The server is open.** There is no API key option. Port 8000 is exposed with no auth, and the start command prints a note saying so in the pod logs.

## Known limits

- Thinking is always on. `reasoning_effort` accepts `low`, `high`, `xhigh`, `max` or an integer from 1 to 100. `"off"` returns HTTP 400. Reasoning text comes back in the `reasoning` field.
- Does not fit a 24 GB card (270 GiB of weights on the GPUs).
- The "1,048,576 context verified" claim comes from the template test phase (a long-input test inside the pod), not from the benchmark below.

## Benchmark (Dec 15, 2026, pods booted from the public templates above)

| Card | Median tok/s | p10 to p90 | TTFT | First-answer passes (default thinking) |
|---|---|---|---|---|
| 2x B300 | 217.9 | 217.3 to 218.5 | 0.017 s | 10/10 |
| 4x H200 SXM | 179.7 | 179.6 to 193.1 | 0.027 s | 10/10 |

Single-user generation speed, streamed single requests, client inside the pod, token counts from the server's usage block.
Cross-checked against vLLM's own throughput log lines on both pods; server and client token counts matched (ratio 1.0).
Details: [`benchmark/out/results.md`](benchmark/out/results.md), [`benchmark/out/tasks/tasks.md`](benchmark/out/tasks/tasks.md),
raw results in [`benchmark/results`](benchmark/results) and [`benchmark/tasks`](benchmark/tasks), charts and the speed card in [`benchmark/out`](benchmark/out).

Caveats: the `off` reasoning level is unsupported by this model so only `high` and `low` were run; one H200 `low` task failed (`evaluate_expr`);
GPU energy is board power only and is roughly one GPU's draw on the multi-GPU pods; cost per task is list price times wall time.

## What is not done

- **Verified or official status.** Not set. `isVerified` is a manual admin flag; official templates come from `runpod/containers` (`official-templates/`).
- **Template README text.** The template API has no README field, so it has to be added in the console. Suggested points: supported cards (2x B300, 4x H200), about 25 minute first boot, open server with no auth, `reasoning_effort` values, not for 24 GB cards.
- **Org-owned public templates.** Not possible until the Dec 17 release, which is why these live on a personal account.
