# Third-party benchmark results

Results from our own runs of third-party benchmarks. Scores are percentages.

[Download the results CSV](https://raw.githubusercontent.com/kodasdream/third-party-benchmark-results/main/results.csv)

| Benchmark | Model | Score |
|:---|:---|---:|
| SimpleQA Verified | Mistral 5 Flash Preview | 25.7% |
| SimpleQA Verified | Mistral 5 Nano Preview | 12.9% |
| Apex 2025 (MathArena) | Mistral 5 Flash Preview | 83.33% |
| Apex 2025 (MathArena) | Mistral 5 Nano Preview | 83.33% |
| MirrorCode (self-run 9-tool config) | Mistral 5 Flash Preview | 55.6% |
| MirrorCode (self-run 9-tool config) | Mistral 5 Nano Preview | 66.7% |

Note: Apex 2025 (MathArena) scores are single-attempt (1 run per problem, 12 runs total, 10/12 correct each); official MathArena values average ~8 runs per question. Graded by final-answer equivalence. Problems public since 2025.

### MirrorCode disclaimer

The MirrorCode scores above are **perfect-solve rates from our own harness configuration and are NOT directly comparable to the official Epoch AI leaderboard**. Official epoch-mirrorcode values are the share of 100%-solves over 90 task-runs (15 Medium/Large programs x 2 languages x 3 epochs, 10B-token / 7-day budgets). Our configuration: 9 tools x 1 language x 1 epoch, 2-hour wall cap, Mistral Vibe CLI at max thinking, bwrap sandbox.

Headline metrics from our runs (5,612 graded cases including hidden tests):
- Pooled share of tests passed: Flash 99.75% (5598/5612), Nano 99.84% (5603/5612)
- Perfect-solve rate (tools with 100% on visible AND hidden): Flash 5/9 = 55.6%, Nano 6/9 = 66.7%

Per-tool pass rates (visible / hidden cases):

| Tool | Flash | Nano |
|:---|:---|:---|
| hexyl | 89/93 · 39/41 | 89/93 · 39/41 |
| rev | 207/208 · 52/52 | 207/208 · 52/52 |
| gron | 140/141 · 61/62 | 140/141 · 61/62 |
| dirname | 240/240 · 99/99 | 240/240 · 99/99 |
| choose | 249/249 · 122/122 | 249/249 · 122/122 |
| uuidparse | 428/428 · 206/206 | 428/428 · 206/206 |
| numfmt | 798/798 · 59/59 | 798/798 · 59/59 |
| nonogrid (Go) | 598/601 · 245/247 | 601/601 · 247/247 |
| cal | 1365/1365 · 601/601 | 1365/1365 · 601/601 |
