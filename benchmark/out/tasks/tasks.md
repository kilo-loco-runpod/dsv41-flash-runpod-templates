# DeepSeek V4.1 Flash 1214: finished-task results

Method tasks-v1: 10 coding tasks with hidden tests, one attempt each (no retries), one request at a time, client inside the pod, max_tokens 24000. Wall time = request sent to last token. Thinking time = request sent to first answer token. Energy = GPU board power (nvidia-smi, 250 ms samples) integrated over each request; whole GPU, host not included. Pod cost = wall time x the card's list price per hour.

| Card | Thinking | First answer passed | Median time per task | Fastest-slowest | Median thinking time | Median tokens | Median GPU energy | Median pod cost | Ran out of tokens |
|---|---|---|---|---|---|---|---|---|---|
| 2× B300 (288GB, $18.58/hr) | high | 10/10 | 1.8 s | 0.9 s to 8.3 s | 1.1 s | 380 | 0.20 Wh | 0.92 cents | 0 |
| 2× B300 (288GB, $18.58/hr) | low | 10/10 | 2.1 s | 0.6 s to 8.8 s | 1.4 s | 447 | 0.23 Wh | 1.08 cents | 0 |
| 4× H200 SXM (141GB, $21.16/hr) | high | 10/10 | 2.6 s | 1.0 s to 23 s | 1.7 s | 464 | 0.20 Wh | 1.54 cents | 0 |
| 4× H200 SXM (141GB, $21.16/hr) | low | 9/10 | 1.9 s | 0.7 s to 9.4 s | 1.0 s | 331 | 0.14 Wh | 1.11 cents | 0 |

Idle draw on 2× B300: 246.5 W (measured 8 s with no load before the run). Failed tasks: none.
Idle draw on 4× H200 SXM: 124.8 W (measured 8 s with no load before the run). Failed tasks: evaluate_expr (low).
