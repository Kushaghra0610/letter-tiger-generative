# Generative Recommendation: Semantic-ID Tokenizers and Prompt-Based LLM Rankers

Final project for **EECS 6412 Data Mining** (York University, Fall 2026)
by **Kushaghra Sharma** and **Mostafa Mahmoud**.

We study generative recommendation, where a model *generates* the identifier of the next item
instead of scoring every item. The project answers three questions:

1. **Generalization:** does the LETTER tokenizer (Wang et al., CIKM 2024) still beat a TIGER-style
   tokenizer (Rajput et al., NeurIPS 2023) on a second dataset?
2. **Better semantic IDs:** which change to ID construction helps most: more collaborative signal,
   more even code usage, or richer (LLM) item embeddings?
3. **Prompt-based LLMs:** how well do open LLMs rank items zero-shot (LLMRank protocol, Hou et al.,
   ECIR 2024), and how much does the prompt matter?

All experiments are Jupyter notebooks that run on **Kaggle (2 × Tesla T4)**. Each one is a single
"Save & Run All" commit and stops itself before Kaggle's 12-hour limit.

---

## Repository structure

```
notebooks/
  01_beauty_tokenizer_ablation.ipynb             Beauty: tokenizer ablation (plain / cf / div / LETTER / tau)
  02_instruments_letter_vs_tiger.ipynb           Instruments: TIGER-style vs LETTER (one click)
  03_instruments_semantic_id_improvements.ipynb  Instruments: alpha 0.1, beta 1e-3, LLM embeddings (one click)
  04_prompt_llm_zero_shot_ranking.ipynb          Beauty + Instruments: LLM zero-shot ranking, 4 prompts (one click)
results/
  beauty/                       Beauty results (midterm + notebook 01)
  instruments_baselines/        notebook 02: final table + full Kaggle log
  instruments_improvements/     notebook 03: combined table, tokenizer stats, semantic-ID files, log
  prompt_llm_ranking/           notebook 04: all tables, per-stage results, example prompt, log
presentation/
  final_presentation.tex / .pdf Final 9-minute presentation (Beamer)
```

---

## Main results

### Part I: semantic-ID tokenizers (full catalogue, beam size 20)

| Dataset | Tokenizer | R@10 | N@10 |
|---|---|---|---|
| Beauty | TIGER-style (plain RQ-VAE) | 0.0592 | 0.0317 |
| Beauty | LETTER (released IDs) | **0.0662** | **0.0356** |
| Instruments | TIGER-style (plain RQ-VAE) | 0.1069 | 0.0805 |
| Instruments | LETTER (alpha 0.02) | 0.1091 | 0.0815 |
| Instruments | LETTER, **alpha 0.1** (our best) | **0.1105** | **0.0817** |
| Instruments | LETTER, beta 1e-3 | 0.1071 | 0.0804 |
| Instruments | LETTER, LLM embeddings (Qwen3-Embedding-0.6B) | 0.1091 | 0.0809 |

* LETTER beats the TIGER-style tokenizer on both datasets (+11.8 % R@10 on Beauty, +3.4 % on Instruments).
* More collaborative signal (alpha = 0.1) is the most useful change: it nearly doubles the share of codes
  that collaborative neighbours have in common (0.061 → 0.112).
* Forcing more even code usage (beta = 1e-3) gives the most balanced codebook but hurts recall.
* LLM item embeddings give no gain over mpnet. ID collisions stay below 0.25 % in every run.

### Part II: prompt-based LLM ranking (20 candidates per user, zero-shot)

| N@10 | Instruments | Beauty |
|---|---|---|
| Random order | 0.223 | 0.229 |
| LLM Qwen2.5-3B, recency prompt | 0.267 | 0.256 |
| SASRec | **0.626** | **0.542** |

(Candidates = true item + 19 random items. With hard candidates, SASRec top-19, every prompt is at random level.)

* Strong **position bias**: an item shown last is about 3× more likely to be ranked in the top 5;
  the bootstrapping prompt removes most of it.
* **Popularity bias**: the LLM's first pick is at the 88th popularity percentile; the true item is at the 72nd.
* A larger model (7B) follows the output format better but does not rank better.
* An LLM call costs 0.4–1.8 s to rank 20 items; LETTER-TIGER needs about 0.04 s per user for the whole catalogue.

Full tables: see `results/*/` and `results/prompt_llm_ranking/prompt_tables.md`.

---

## How to run

### Step 1: build the Kaggle input dataset (once)

The notebooks expect one Kaggle dataset (we called it `letter-kush`) that contains the official LETTER
code and the data. To build it:

1. Clone the official LETTER repository:
   ```bash
   git clone https://github.com/HonghuiBao2000/LETTER.git
   ```
   It contains `LETTER-TIGER/`, `RQ-VAE/` and `data/Beauty/` (Beauty data and the released identifier file).
2. Download the **Instruments** data from the LC-Rec Google Drive folder:
   https://drive.google.com/drive/folders/1RcJ2M1l5zWPHYuGd9l5Gibcs5w5aI3y6
   Copy `Instruments.inter.json` and `Instruments.item.json` into `LETTER/data/Instruments/`.
3. Zip the `LETTER` folder (for example `LETTER_Kush.zip`).
4. On Kaggle: **Datasets → New Dataset**, upload the zip, and name it, for example, `letter-kush`.

The notebooks search `/kaggle/input` for the files, so the exact folder name does not matter. The setup cell
checks that all required files exist (for example `LETTER-TIGER/finetune.py`, `LETTER-TIGER/ckpt/TIGER/config.json`,
`RQ-VAE/main.py`, `data/<Dataset>/<Dataset>.inter.json`) and tells you if one is missing.

### Step 2: run a notebook on Kaggle

For notebooks **02, 03 and 04** (one click each):

1. Kaggle → **Create → New Notebook → File → Import Notebook**, and choose the `.ipynb` file.
2. Right sidebar → **Session options**: Accelerator = **GPU T4 x2**, Internet = **On**.
3. **Add Input** → your `letter-kush` dataset.
4. **Save Version → Save & Run All (Commit)**. You can close the tab; it runs on Kaggle's servers.
5. When it finishes: the **Log** tab ends with the result tables, and the **Output** tab has a zip with everything.

| Notebook | What it runs | Approx. time on 2 × T4 |
|---|---|---|
| 02 | prep (embeddings, SASRec, 2 tokenizers) + 3 generator trainings + tests | 8.7 h |
| 03 | 3 new tokenizers + 3 generator trainings + tests | 9.1 h |
| 04 | SASRec candidates + 4 LLM stages (Qwen2.5 1.5B / 3B / 7B) | 3.9 h |

**Notebook 01** (Beauty ablation) runs in stages. Edit only its first cell:

1. `STAGE = "prep"`, `SMOKE = False` → commit. Download `export/prep_bundle.zip` from Output and upload it
   as a new Kaggle dataset (for example `letter-prep-beauty`).
2. Add that dataset as an input. Then for each experiment: `STAGE = "train"`,
   `EXPERIMENT = "<name>"` → commit. Available names: `plain_tau1.0`, `cf_tau1.0`, `div_tau1.0`,
   `letter_tau1.0`, `letter_tau0.7`, `official_tau1.0`, `official_tau0.7` (about 2.5 h each).
3. `SMOKE = True` gives a quick 15–40 minute test of either stage.

### Settings

Each notebook's first code cell holds all settings (seed 42, epochs, alpha/beta, batch size, time limits).
Notebook 04 lists its four stages (dataset, model, number of users, prompts) in the same cell.

---

## Experimental protocol

* **Datasets:** Amazon Beauty (22,363 users, 12,101 items, 198k interactions) and Amazon Instruments
  (24,772 users, 9,922 items, 206k interactions), 5-core.
* **Split:** leave-one-out per user (last item = test, second-to-last = validation, the rest = training).
* **Metrics:** Recall@K (= Hit@K, one test item per user) and NDCG@K. Part I ranks the full catalogue
  with trie-constrained beam search; Part II ranks 20 candidates.
* **Generator:** the LETTER-TIGER T5 model (4 encoder + 4 decoder layers), effective batch 1024, lr 5e-4,
  early stopping on validation loss.
* **Tokenizer:** RQ-VAE with 4 levels × 256 codes, 3,000 epochs (the paper uses 20,000), mpnet text
  embeddings, 32-d SASRec collaborative embeddings.

### Note on data leakage

Leave-one-out splits each user on that user's own timeline, not on one global clock. One user's training
interactions can therefore happen after another user's test interaction, so the model can learn from
"future" data such as popularity trends (Ji et al., ACM TOIS 2023; Sun, SIGIR 2023). Our collaborative
embeddings and popularity counts use only the training part of each user, so there is no direct label leak,
but the global-time leak remains. We keep this protocol to stay comparable with TIGER and LETTER. A global
temporal split needs timestamped data and is left for future work.

---

## Limitations

* Single seed (42); differences below about 0.002 in R@10 may be noise.
* Tokenizers were trained for 3,000 epochs, not 20,000, and with mpnet instead of LLaMA embeddings, which
  explains most of the remaining gap to the paper.
* Part II numbers rank only 20 candidates and are not directly comparable with the full-catalogue numbers of Part I.

---

## Acknowledgements and references

The generator and tokenizer code comes from the official LETTER repository
(https://github.com/HonghuiBao2000/LETTER); the Instruments data comes from LC-Rec
(https://github.com/zhengbw0324/LC-Rec). The notebooks add the experiment pipeline, our tokenizer variants,
the prompt-ranking experiment and the analysis.

* S. Rajput et al. Recommender Systems with Generative Retrieval (TIGER). NeurIPS 2023.
* W. Wang et al. Learnable Item Tokenization for Generative Recommendation (LETTER). CIKM 2024.
* B. Zheng et al. Adapting Large Language Models by Integrating Collaborative Semantics for Recommendation (LC-Rec). ICDE 2024.
* Y. Hou et al. Large Language Models are Zero-Shot Rankers for Recommender Systems. ECIR 2024.
* W.-C. Kang, J. McAuley. Self-Attentive Sequential Recommendation (SASRec). ICDM 2018.
* Y. Ji, A. Sun, J. Zhang, C. Li. A Critical Study on Data Leakage in Recommender System Offline Evaluation. ACM TOIS 2023.
* A. Sun. Take a Fresh Look at Recommender Systems from an Evaluation Standpoint. SIGIR 2023.
