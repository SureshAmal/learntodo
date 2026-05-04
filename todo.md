# ML / AI / Data Science — Complete Learning Path

> Structured from 13 curated resources. Follow the stages in order. Parallel and optional tracks are clearly marked.

---

## How to Use This Guide

- **Follow stages 1–5 in order** — each builds on the previous.
- **Always-open references** (Stage 0) are bookmarks, not courses — use them throughout.
- **Parallel tracks** within a stage can be done simultaneously or skipped based on your goals.
- **Specialist tracks** (Stage 5) are chosen based on your career direction — you don't need both.

---

## Stage 0 — Always-Open References

> Keep these open at all times. Dip in whenever you need a quick lookup or deep-dive article.

### 📖 Python Data Science Handbook
- **Resource 6** · All levels · Reference
- **URL:** https://jakevdp.github.io/PythonDataScienceHandbook/
- **What it covers:** NumPy, Pandas, Matplotlib, Scikit-Learn — all in one place with runnable notebooks.
- **How to use:** Bookmark it. When you hit a concept in any other resource (e.g. broadcasting, groupby, cross-validation), look it up here for clean, focused explanations and code.

### 📖 Pythonic Perambulations (Blog)
- **Resource 7** · All levels · Reference
- **URL:** https://jakevdp.github.io/blog/
- **What it covers:** Deep-dive articles on Python, NumPy internals, statistical computing, and interactive visualisation.
- **How to use:** Read articles whenever you want to go deeper on a specific topic. Not a linear course — browse by interest.

### 📖 Microsoft AI for Beginners
- **Resource 9** · Beginner · Structured 12-week curriculum
- **URL:** https://microsoft.github.io/AI-For-Beginners/
- **What it covers:** Symbolic AI → Neural Networks → CNNs → NLP → Computer Vision → Ethics, in a 12-week format with labs.
- **How to use:** Optional alternative to Stage 2 if you prefer a structured weekly format. Good companion resource alongside mlcourse.ai.

---

## Stage 1 — Foundations (Start Here)

> Build your statistical intuition and Python workflow before touching ML models.

### Step 1 — Inferential Thinking
- **Resource 4** · Beginner
- **URL:** https://inferentialthinking.com/
- **Focus:** Statistical thinking, causality, hypothesis testing, probability
- **Authors:** UC Berkeley Data 8 course (Adhikari, DeNero, Wagner)

**Key topics to cover:**
- Ch 1–2: What is data science? Causality vs. association, randomised experiments
- Ch 3–5: Python basics, arrays, sequences
- Ch 6–8: Tables, visualisation, functions
- Ch 9–10: Randomness, sampling, empirical distributions
- Ch 11–13: Hypothesis testing, A/B testing, permutation tests, bootstrap confidence intervals
- Ch 14: Central Limit Theorem, standard deviation, Chebyshev's Inequality
- Ch 15–16: Correlation, linear regression, inference on regression
- Ch 17–18: Classification (k-NN), Bayes' Theorem, posterior updating

**Why first:** Most beginners jump into sklearn before understanding *why* a model is right or wrong. This book fixes that. You'll understand p-values, confidence intervals, and A/B tests — concepts that matter far more in real jobs than most algorithms.

---

### Step 2 — Data Science: A First Introduction (Python)
- **Resource 5** · Beginner
- **URL:** https://python.datasciencebook.ca/
- **Focus:** Full Python data science workflow — reading, cleaning, visualising, modelling
- **Authors:** UBC (Timbers, Campbell, Lee et al.) · License: CC-BY-NC-SA 4.0

**Key topics to cover:**
- Ch 1–2: Python, Pandas DataFrames, reading CSV/Excel/web data
- Ch 3: Cleaning — missing values, reshaping, groupby, merging
- Ch 4: Visualisation with Altair — bar, histogram, scatter, faceting
- Ch 5–6: Classification with k-NN, train/test split, confusion matrix, cross-validation, pipelines
- Ch 7–8: Regression with k-NN and linear regression, RMSE, R²
- Ch 9–10: Clustering (k-means), model selection, bootstrapping
- Ch 11: Inference for regression

**Why second:** Gives you the practical Python/Pandas/sklearn workflow that the rest of the path assumes. After this, you can load a dataset, clean it, visualise it, and run a baseline model without looking anything up.

---

## Stage 1 — Parallel Tracks (Do Alongside Step 2)

> These run in parallel with Step 2. Pick one or both based on your goals.

### Track A — Hello Algo *(recommended for everyone)*
- **Resource 1** · Beginner
- **URL:** https://www.hello-algo.com/en/
- **Focus:** Data Structures & Algorithms (DSA) for interviews and programming foundations
- **Languages:** Python, Java, C++, JS, Go, Rust, and more — animated illustrations + runnable code

**Key topics to cover:**
- Ch 2: Complexity analysis — time/space, Big-O notation
- Ch 3–6: Arrays, linked lists, stacks, queues, hash tables
- Ch 7–9: Trees (BST, AVL), heaps, graphs (BFS, DFS)
- Ch 10–11: Binary search, sorting algorithms (quicksort, mergesort, heapsort)
- Ch 12–15: Divide & conquer, backtracking, dynamic programming, greedy algorithms

**After finishing:** Practice on LeetCode Hot 100 or Sword for Offer (as the book recommends).

**Why parallel:** DSA doesn't depend on ML knowledge, so you can work through it while building your Python/DS skills. Essential for technical interviews.

---

### Track B — Data Science Live Book *(optional — use if working with R or messy real-world data)*
- **Resource 8** · Beginner
- **URL:** https://livebook.datascienceheroes.com/
- **Focus:** Applied ML in R — EDA, feature engineering, messy data, model evaluation
- **Skip if:** You are Python-only and comfortable with data wrangling after Step 2.
- **Use if:** You need R skills, work with messy enterprise datasets, or want a practical applied-ML mindset before diving into theory.

---

## Stage 2 — Core Machine Learning

> The practical ML phase. Assignments, Kaggle competitions, and real datasets.

### mlcourse.ai
- **Resource 3** · Intermediate
- **URL:** https://mlcourse.ai/book/index.html
- **Format:** Article + video lecture + demo assignment + bonus assignment per topic
- **Prerequisites:** Python (NumPy, Pandas), basic math (linear algebra, probability), Jupyter/Git

**Topics in order:**
1. Exploratory Data Analysis with Pandas (reading, filtering, groupby, pivot tables)
2. Visual Data Analysis (Seaborn, Matplotlib, Plotly — histograms, heatmaps, pairplots)
3. Classification — Decision Trees & k-NN (information gain, Gini, overfitting, bias-variance)
4. Linear Models — OLS regression, logistic regression, regularisation (L1/L2/ElasticNet)
5. Bagging & Random Forests (bootstrap aggregation, feature importance: MDI, permutation)
6. Feature Engineering & Selection (polynomial features, encoding, mutual information)
7. Unsupervised Learning (PCA, k-means, DBSCAN, t-SNE)
8. SGD & Large Datasets (online learning, hashing trick, Vowpal Wabbit)
9. Time Series (stationarity, ARIMA overview, Facebook Prophet)
10. Gradient Boosting (GBM, XGBoost, LightGBM, CatBoost — the Kaggle workhorse)

**Do the assignments.** The demo assignments (with solutions) + bonus assignments (without) are where the real learning happens. Aim to participate in at least one Kaggle competition before moving on.

---

## Stage 3 — Deep Learning Theory

> Rigorous theory with code side-by-side. CNNs → RNNs → Transformers → LLMs.

### Dive into Deep Learning (D2L)
- **Resource 2** · Intermediate
- **URL:** https://d2l.ai/
- **Format:** Jupyter notebooks (PyTorch primary), math + code side-by-side. Used at 70+ universities.

**Topics in order:**
- Ch 1–2: Introduction, preliminaries — tensors, linear algebra, calculus, autograd, probability
- Ch 3–4: Linear neural networks — regression, classification (softmax, cross-entropy)
- Ch 5–6: MLPs — activation functions, backprop, dropout, Xavier initialisation, GPU setup
- Ch 7–8: CNNs — convolution, pooling, LeNet, AlexNet, VGG, ResNet, DenseNet, batch normalisation
- Ch 9–10: RNNs — sequence models, LSTMs, GRUs, seq2seq, beam search
- Ch 11: Attention & Transformers — queries/keys/values, multi-head attention, positional encoding, ViT, BERT/GPT pretraining
- Ch 12: Optimisation — SGD, momentum, Adam, learning rate scheduling
- Ch 14–16: Computer vision (fine-tuning, SSD, Faster R-CNN, semantic segmentation, style transfer) and NLP applications (BERT fine-tuning, sentiment, NLI)
- Ch 17: Reinforcement learning — MDP, value iteration, Q-learning

**Do not skip the math.** The derivations in Ch 2 (autograd, probability) are foundational to everything after Ch 10.

---

## Stage 4 — Build Everything from Scratch + Fast Deployment

> Two resources in sequence: first understand by building from scratch, then learn to deploy fast and go deep.

### Step 1 — Neural Networks: Zero to Hero (Karpathy)
- **Resource 10** · Advanced
- **URL:** https://karpathy.ai/zero-to-hero.html
- **Format:** YouTube video series — Andrej Karpathy (former Tesla AI Director)

**Topics in order:**
1. **micrograd** — build backpropagation from scratch; understand autograd at the scalar level
2. **makemore (bigram)** — character-level language model; bigram counts
3. **makemore (MLP)** — Bengio 2003 MLP; batch normalisation; weight initialisation
4. **makemore (WaveNet)** — dilated causal convolutions; hierarchical processing
5. **GPT from scratch** — build a full GPT (decoder-only Transformer) from scratch; train on Shakespeare
6. **Tokenisation** — BPE tokeniser from scratch; understand GPT-2/4 tokenisation
7. **Building GPT-2** — reproduce GPT-2 (124M) from scratch on a GPU

**Why this:** After D2L you know the concepts. Karpathy makes you *feel* them by building every component from nothing. After this series, you will never be confused about what a neural network is doing.

---

### Step 2 — Practical Deep Learning (fast.ai)
- **Resource 12** · Advanced
- **URL:** https://course.fast.ai/
- **Format:** Two parts — Part 1 (top-down, deploy fast), Part 2 (go deep into foundations)

**Part 1 — Practical applications first:**
- Lesson 1: Image classification with fastai — train & deploy in minutes
- Lesson 2: Production deployment (HuggingFace Spaces, Gradio)
- Lesson 3: NLP, tabular, collaborative filtering
- Lesson 4: NLP deep dive — fine-tuning, ULMFiT
- Lessons 5–8: From scratch — gradient descent, neural nets, training loop, convolutions, ResNets, transformers

**Part 2 — Go deep:**
- Stable Diffusion from scratch (UNet, DDPM, DDIM, guidance)
- The forward and backward passes in detail
- Accelerated training, mixed precision
- Building the fastai library itself

**Why after Karpathy:** Karpathy builds from the bottom up. fast.ai builds from the top down. Together, they give you the complete picture — you can both deploy a model in a day and explain every gradient that trained it.

---

## Stage 5 — Specialist Tracks

> Choose based on your career direction. You don't need both.

---

### Track A — LLM Engineering *(if building AI products, chatbots, RAG systems, agents)*

#### LLM Engineer's Handbook
- **Resource 11** · Advanced
- **URL:** https://llmworkbook.com/ *(or publisher link)*
- **Focus:** Production LLM systems — training, fine-tuning, RAG, deployment, evaluation

**Key topics:**
- LLM fundamentals (transformer architecture, tokenisation, pretraining objectives, scaling laws)
- Instruction tuning & RLHF (SFT, PPO, DPO, preference datasets)
- Efficient fine-tuning (LoRA, QLoRA, PEFT, quantisation)
- Retrieval-Augmented Generation (RAG) — chunking, embeddings, vector stores, reranking
- LLMOps — serving (vLLM, TGI), monitoring, evaluation pipelines
- Building LLM applications (chains, agents, tool use, memory, multi-turn dialogue)
- Dataset curation and synthetic data generation

**Prerequisites:** Completed Stages 1–4. Comfortable with PyTorch and the Transformer architecture.

---

### Track B — Time Series Forecasting *(if working in finance, supply chain, energy, demand forecasting)*

#### Forecasting: Principles & Practice (Python)
- **Resource 13** · Advanced (specialist)
- **URL:** https://otexts.com/fpppy/
- **Authors:** Hyndman, Athanasopoulos et al. · Updated May 2026
- **Tools:** Nixtlaverse (statsforecast, neuralforecast, TimeGPT)

**Topics in order:**
1. Getting started — what can be forecast, the forecasting workflow
2. Time series graphics — time plots, seasonal plots, ACF/correlogram
3. Decomposition — moving averages, classical, X11, SEATS, STL
4. Time series features — ACF features, STL features, spectral entropy
5. Forecaster's toolbox — naïve methods, residual diagnostics, accuracy metrics (MAE, RMSE, MASE), cross-validation
6. Judgmental forecasting — Delphi method, scenario forecasting, adjustments
7. Regression models — linear model, seasonal dummies, Fourier terms, AIC/BIC selection
8. Exponential smoothing — SES, Holt's method, Holt-Winters, ETS state space models
9. ARIMA — stationarity, AR/MA/ARIMA, SARIMA, Box-Jenkins, AutoARIMA in Python
10. Dynamic regression — ARIMA errors, harmonic regression, lagged predictors
11. Hierarchical forecasting — bottom-up, top-down, optimal reconciliation (MinT)
12. Advanced methods — complex seasonality, TBATS, intermittent demand
13. Practical issues — weekly/daily data, forecast combinations, backcasting
14. *(New)* Neural networks for time series — NBEATS, NHITS, TiDE, PatchTST, iTransformer
15. *(New)* Foundation forecasting models — TimeGPT, Chronos, Moirai, fine-tuning vs. classical

**Prerequisites:** Stage 2 (mlcourse.ai Topic 9 — Time Series), basic statistics from Stage 1.

---

## Quick Reference: All 13 Resources

| # | Resource | Level | Focus | Stage |
|---|---|---|---|---|
| 4 | Inferential Thinking | Beginner | Statistics & causal thinking | 1 |
| 5 | DS: A First Introduction (Python) | Beginner | Python, Pandas, full DS workflow | 1 |
| 1 | Hello Algo | Beginner | DSA, algorithms, interviews | 1 (parallel) |
| 8 | Data Science Live Book | Beginner | Applied ML in R | 1 (optional) |
| 3 | mlcourse.ai | Intermediate | Practical ML + Kaggle | 2 |
| 2 | Dive into Deep Learning (D2L) | Intermediate | DL theory + code | 3 |
| 10 | Neural Networks: Zero to Hero | Advanced | Build everything from scratch | 4 |
| 12 | Practical Deep Learning (fast.ai) | Advanced | Deploy fast, then go deep | 4 |
| 11 | LLM Engineer's Handbook | Advanced | LLM engineering & products | 5A |
| 13 | Forecasting: PPP (Python) | Advanced | Time series & forecasting | 5B |
| 6 | Python Data Science Handbook | All levels | Reference — NumPy, Pandas, sklearn | Always open |
| 7 | Pythonic Perambulations | All levels | Deep-dive articles | Always open |
| 9 | Microsoft AI for Beginners | Beginner | 12-week AI curriculum | Always open |

---

## Estimated Time Investment

| Stage | Resources | Estimated Hours | Notes |
|---|---|---|---|
| Stage 0 | References 6, 7, 9 | Ongoing | Use throughout, not in sequence |
| Stage 1 | Resources 4, 5 + parallel | 80–120 hrs | Core foundation — don't rush |
| Stage 2 | Resource 3 | 60–100 hrs | Do all assignments + one Kaggle comp |
| Stage 3 | Resource 2 | 100–150 hrs | Heavy math — budget extra time |
| Stage 4 | Resources 10, 12 | 60–100 hrs | Extremely hands-on — build everything |
| Stage 5A | Resource 11 | 60–80 hrs | LLM engineering track |
| Stage 5B | Resource 13 | 50–70 hrs | Time series track |
| **Total (one track)** | | **~450–570 hrs** | ~6–9 months part-time |

---

## Key Principles

**Do the work.** Every resource has exercises, assignments, or a project. Do them. Reading without coding is not learning.

**Don't skip the math.** Linear algebra, calculus, and probability show up in every stage. If D2L Ch 2 is hard, slow down — it will pay off in Ch 11.

**Build things.** By Stage 4, you should have: a Kaggle submission, a fine-tuned classifier, a character-level language model, and a deployed image classifier. If you don't have these, go back.

**Use the references.** Every time you encounter a concept and feel fuzzy, open the Python Data Science Handbook and find the exact page. It is the clearest single reference in this list.
