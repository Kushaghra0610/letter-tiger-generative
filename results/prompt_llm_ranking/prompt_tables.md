
### Table 1 – Instruments: ranking 20 candidates (truth + SASRec top-19), Qwen2.5-3B-Instruct, 2000 test users

| method | H@1 | H@5 | H@10 | N@5 | N@10 | fully valid output |
|---|---|---|---|---|---|---|
| Random (shown order) | 0.0455 | 0.2510 | 0.4950 | 0.1454 | 0.2232 | – |
| Popularity | 0.0545 | 0.1365 | 0.2415 | 0.0950 | 0.1287 | – |
| SASRec | 0.0570 | 0.0855 | 0.1065 | 0.0713 | 0.0782 | – |
| LLM – basic prompt | 0.0480 | 0.2425 | 0.4955 | 0.1443 | 0.2252 | 26.4% |
| LLM – recency-focused | 0.0490 | 0.2480 | 0.4785 | 0.1466 | 0.2199 | 36.3% |
| LLM – in-context example | 0.0555 | 0.2515 | 0.4865 | 0.1520 | 0.2270 | 32.4% |
| LLM – bootstrapping (3 orders) | 0.0535 | 0.2370 | 0.4855 | 0.1428 | 0.2219 | 37.3% |

### Table 1 – Beauty: ranking 20 candidates (truth + SASRec top-19), Qwen2.5-3B-Instruct, 2000 test users

| method | H@1 | H@5 | H@10 | N@5 | N@10 | fully valid output |
|---|---|---|---|---|---|---|
| Random (shown order) | 0.0445 | 0.2615 | 0.5155 | 0.1478 | 0.2288 | – |
| Popularity | 0.0345 | 0.1390 | 0.2890 | 0.0844 | 0.1322 | – |
| SASRec | 0.0260 | 0.0540 | 0.0745 | 0.0397 | 0.0464 | – |
| LLM – basic prompt | 0.0540 | 0.2450 | 0.4650 | 0.1482 | 0.2181 | 14.3% |
| LLM – recency-focused | 0.0580 | 0.2545 | 0.4840 | 0.1530 | 0.2258 | 22.7% |
| LLM – in-context example | 0.0555 | 0.2370 | 0.4735 | 0.1436 | 0.2184 | 18.2% |
| LLM – bootstrapping (3 orders) | 0.0465 | 0.2335 | 0.4960 | 0.1386 | 0.2220 | 22.4% |

### Table 2 – Easy candidates (truth + 19 random items) vs hard candidates (truth + SASRec top-19)

| dataset | method | N@10 easy | N@10 hard | H@1 easy | H@1 hard |
|---|---|---|---|---|---|
| Instruments | Random (shown order) | 0.2232 | 0.2232 | 0.0455 | 0.0455 |
| Instruments | Popularity | 0.5063 | 0.1287 | 0.2940 | 0.0545 |
| Instruments | SASRec | 0.6256 | 0.0782 | 0.4075 | 0.0570 |
| Instruments | LLM – recency-focused | 0.2665 | 0.2199 | 0.0715 | 0.0490 |
| Beauty | Random (shown order) | 0.2288 | 0.2288 | 0.0445 | 0.0445 |
| Beauty | Popularity | 0.3752 | 0.1322 | 0.1520 | 0.0345 |
| Beauty | SASRec | 0.5423 | 0.0464 | 0.3390 | 0.0260 |
| Beauty | LLM – recency-focused | 0.2562 | 0.2258 | 0.0800 | 0.0580 |

### Table 3 – Model size (Instruments, same 1000 users for every model)

| model | prompt | H@1 | H@5 | N@10 | fully valid output | sec per LLM call |
|---|---|---|---|---|---|---|
| Qwen2.5-1.5B-Instruct | basic | 0.0570 | 0.2700 | 0.2400 | 38.4% | 0.42 |
| Qwen2.5-1.5B-Instruct | recency | 0.0520 | 0.2580 | 0.2303 | 14.9% | 0.42 |
| Qwen2.5-1.5B-Instruct | bootstrap | 0.0530 | 0.2290 | 0.2131 | 16.0% | 0.42 |
| Qwen2.5-3B-Instruct | basic | 0.0560 | 0.2440 | 0.2264 | 26.4% | 0.73 |
| Qwen2.5-3B-Instruct | recency | 0.0520 | 0.2330 | 0.2155 | 36.3% | 0.73 |
| Qwen2.5-3B-Instruct | bootstrap | 0.0490 | 0.2350 | 0.2186 | 37.3% | 0.73 |
| Qwen2.5-7B-Instruct (4-bit) | basic | 0.0360 | 0.2060 | 0.1868 | 86.5% | 1.81 |
| Qwen2.5-7B-Instruct (4-bit) | recency | 0.0480 | 0.2330 | 0.2008 | 85.4% | 1.81 |
| Qwen2.5-7B-Instruct (4-bit) | bootstrap | 0.0580 | 0.2150 | 0.1922 | 85.2% | 1.81 |
| SASRec (reference) | – | 0.0620 | 0.0820 | 0.0809 | – | – |

### Table 4 – Position bias (Instruments, Qwen2.5-3B-Instruct): H@5 by where the true item was shown in the candidate list

| method | shown at 1–5 | 6–10 | 11–15 | 16–20 |
|---|---|---|---|---|
| LLM – basic prompt | 0.2311 | 0.1475 | 0.2017 | 0.3732 |
| LLM – recency-focused | 0.2251 | 0.1414 | 0.1845 | 0.4191 |
| LLM – bootstrapping (3 orders) | 0.2470 | 0.1947 | 0.2232 | 0.2776 |
| SASRec | 0.1016 | 0.0738 | 0.0837 | 0.0827 |

### Table 4 – Position bias (Beauty, Qwen2.5-3B-Instruct): H@5 by where the true item was shown in the candidate list

| method | shown at 1–5 | 6–10 | 11–15 | 16–20 |
|---|---|---|---|---|
| LLM – basic prompt | 0.1912 | 0.1516 | 0.2234 | 0.4204 |
| LLM – recency-focused | 0.1912 | 0.1437 | 0.2735 | 0.4184 |
| LLM – bootstrapping (3 orders) | 0.2141 | 0.1732 | 0.2610 | 0.2898 |
| SASRec | 0.0746 | 0.0453 | 0.0438 | 0.0510 |

### Table 5 – Popularity bias and output validity (hard candidates)

| stage | method | popularity percentile of top-1 item | fully valid | out-of-range number | incomplete list |
|---|---|---|---|---|---|
| Instruments_Qwen2.5-3B | (true next item) | 72.3 | | | |
| Instruments_Qwen2.5-3B | SASRec | 89.5 | – | – | – |
| Instruments_Qwen2.5-3B | Popularity | 99.6 | – | – | – |
| Instruments_Qwen2.5-3B | LLM – basic prompt | 87.9 | 26.4% | 1.9% | 12.7% |
| Instruments_Qwen2.5-3B | LLM – recency-focused | 88.2 | 36.3% | 1.8% | 12.9% |
| Instruments_Qwen2.5-3B | LLM – bootstrapping (3 orders) | 88.4 | 37.3% | 1.6% | 12.0% |
| Beauty_Qwen2.5-3B | (true next item) | 62.1 | | | |
| Beauty_Qwen2.5-3B | SASRec | 76.7 | – | – | – |
| Beauty_Qwen2.5-3B | Popularity | 98.6 | – | – | – |
| Beauty_Qwen2.5-3B | LLM – basic prompt | 78.6 | 14.3% | 3.7% | 23.7% |
| Beauty_Qwen2.5-3B | LLM – recency-focused | 78.2 | 22.7% | 3.4% | 20.8% |
| Beauty_Qwen2.5-3B | LLM – bootstrapping (3 orders) | 79.5 | 22.4% | 3.8% | 20.8% |
| Instruments_Qwen2.5-7B | (true next item) | 72.6 | | | |
| Instruments_Qwen2.5-7B | SASRec | 88.9 | – | – | – |
| Instruments_Qwen2.5-7B | Popularity | 99.6 | – | – | – |
| Instruments_Qwen2.5-7B | LLM – basic prompt | 90.7 | 86.5% | 0.4% | 3.8% |
| Instruments_Qwen2.5-7B | LLM – recency-focused | 89.2 | 85.4% | 0.8% | 5.8% |
| Instruments_Qwen2.5-7B | LLM – bootstrapping (3 orders) | 89.8 | 85.2% | 0.4% | 5.6% |
| Instruments_Qwen2.5-1.5B | (true next item) | 72.6 | | | |
| Instruments_Qwen2.5-1.5B | SASRec | 88.9 | – | – | – |
| Instruments_Qwen2.5-1.5B | Popularity | 99.6 | – | – | – |
| Instruments_Qwen2.5-1.5B | LLM – basic prompt | 87.7 | 38.4% | 0.0% | 57.7% |
| Instruments_Qwen2.5-1.5B | LLM – recency-focused | 88.2 | 14.9% | 0.1% | 81.8% |
| Instruments_Qwen2.5-1.5B | LLM – bootstrapping (3 orders) | 88.1 | 16.0% | 0.1% | 79.9% |

### Table 6 – Run summary

| stage | users evaluated | LLM calls per user | sec per LLM call (batched, 1 T4) | wall time (min) | stopped by time limit |
|---|---|---|---|---|---|
| Instruments_Qwen2.5-3B | 2000/2000 | 6 | 0.73 | 75 | False |
| Beauty_Qwen2.5-3B | 2000/2000 | 6 | 0.73 | 74 | False |
| Instruments_Qwen2.5-7B | 1000/1000 | 4 | 1.81 | 63 | False |
| Instruments_Qwen2.5-1.5B | 1000/1000 | 4 | 0.42 | 15 | False |