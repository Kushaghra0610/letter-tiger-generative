# Amazon Beauty results

Test set: 22,363 users, full catalogue of 12,101 items, beam size 20.

| model | item IDs | R@1 | R@5 | R@10 | N@5 | N@10 | source |
|---|---|---|---|---|---|---|---|
| TIGER-style | plain RQ-VAE (mpnet, 200 tokenizer epochs, alpha = beta = 0) | 0.0117 | 0.0379 | 0.0592 | 0.0249 | 0.0317 | midterm report |
| LETTER-TIGER | IDs released with the LETTER repository | 0.0136 | 0.0409 | 0.0662 | 0.0274 | 0.0356 | midterm report |
| LETTER-TIGER | our LETTER tokenizer (alpha 0.1, beta 1e-4, 3,000 epochs) | 0.0123 | 0.0396 | 0.0641 | 0.0260 | 0.0339 | notebook 01, `letter_tau1.0` |

Paper reference (Wang et al., CIKM 2024): TIGER R@10 0.0610 / N@10 0.0331; LETTER-TIGER R@10 0.0672 / N@10 0.0364.

Note: the midterm TIGER-style tokenizer was trained for only 200 epochs, without collaborative embeddings,
so part of the Beauty gap may come from the stronger tokenizer training of the LETTER IDs.
