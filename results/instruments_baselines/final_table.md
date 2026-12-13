# Instruments: TIGER-style vs LETTER-TIGER (notebook 02)

Test set: 24,772 users, full catalogue of 9,922 items, beam size 20, seed 42.

| experiment | tokenizer | tau | epochs | R@1 | R@5 | R@10 | N@5 | N@10 |
|---|---|---|---|---|---|---|---|---|
| plain_tau1.0 (TIGER-style) | plain RQ-VAE | 1.0 | 91 | 0.0606 | 0.0880 | 0.1069 | 0.0744 | 0.0805 |
| letter_tau1.0 | LETTER (alpha 0.02, beta 1e-4) | 1.0 | 95 | 0.0614 | 0.0869 | 0.1091 | 0.0744 | 0.0815 |
| letter_tau0.7 (full LETTER) | LETTER (alpha 0.02, beta 1e-4) | 0.7 | 95 | 0.0607 | 0.0880 | 0.1084 | 0.0744 | 0.0809 |

## Tokenizer statistics

| tokenizer | collision rate | level-1 codes used (of 256) | CF-neighbour code overlap |
|---|---|---|---|
| plain | 0.0018 | 95 | 0.0525 |
| LETTER | 0.0018 | 145 | 0.0612 |

SASRec (32-d, used for the collaborative embeddings): test H@10 0.1037, N@10 0.0583.
