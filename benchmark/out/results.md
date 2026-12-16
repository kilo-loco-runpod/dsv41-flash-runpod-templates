# DeepSeek V4.1 Flash 1214 output speed, standardized method (Dec 15, 2026)

Method (same definitions as Artificial Analysis, vLLM/SGLang bench_serving, NVIDIA GenAI-Perf):
- Streaming chat completions, one request at a time, one warm-up request excluded.
- Output speed = (output tokens - 1) / (time of last token - time of first token). TTFT reported separately.
- Output tokens from the server's usage block (speculative decoding streams several tokens per chunk).
- 5 prompts (2 code, 3 prose) x 3 runs, max_tokens 1500; reasoning tokens count as output.
- Client ran inside each pod against localhost, so Runpod's proxy is not in the timing.
- Each pod booted from the public template as shipped.

| Card | Template | Median tok/s | p10-p90 | Median TTFT | Code / prose median | Server-reported | Server/client tokens |
|---|---|---|---|---|---|---|---|
| 2× B300 576GB ($18.58/hr) | vLLM, FP8 dense + FP4 experts, 1,048,576 context verified (u4anjr97fk) | 217.9 | 217.3-218.5 | 0.017 s | 217.7 / 218.2 | - | 1.0 |

Per prompt (median): 2× B300: code 217.7, explain 217.7, api 217.6, story 218.5, compare 218.1
