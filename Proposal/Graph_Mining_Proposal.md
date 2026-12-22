# Graph Mining Course Project Proposal

**Submission Date:** 1405/08/22  
**Course:** Graph Mining [4051]  
**Instructor:** Dr. Zeinab Maleki

## Student Information

- **Student Name(s):** Mohsen Ahmadi, Hadi Atabakhshian
- **Student ID(s):** 40403674, 40410634
- **Email(s):** m.ahamadi@ec.iut.ac.ir, h.atabakhshian@ec.iut.ac.ir

## Project Title

**Financial Lead–Lag Link Prediction via Temporal and Spatio-Temporal Graph Learning**

## Abstract

Financial assets may exhibit *lead–lag relationships*, where a significant price movement in one asset precedes a movement in the same direction in another. As these relationships change over time, they can be represented as directed, time-stamped edges in a dynamic graph. This project formulates the problem as **temporal link prediction**, with assets as nodes and historical relationships as edges. First, the dataset and code of the reference study will be prepared, and GraphMixer will be run to reproduce its main reported results as closely as possible. The primary extension assigns each historical edge a weight based on the smoothed historical frequency with which a qualifying leader movement is followed by an aligned follower movement. The weight will be added to GraphMixer's historical edge features. A GNN–GRU/LSTM alternative may also be investigated if resources permit. The aim is to assess their effects on future-link prediction, without assuming that performance will necessarily improve.

## Problem and Motivation

Financial markets consist of related assets, including stocks and commodities. Their price movements do not always occur simultaneously: a movement in one asset on one trading day may be followed by a movement in the same direction in another asset on the following trading day. This pattern is known as a *lead–lag relationship* and does not, by itself, establish causality between assets. Such relationships may strengthen or weaken over time.

Krstev et al. [1] represent assets as nodes and lead–lag events as directed, time-stamped edges. GraphMixer performed well in their experiments; therefore, we do not assume in advance that the model is inadequate. However, two questions remain worth investigating. First, could combining graph-based structural feature extraction with recurrent models such as GRU or LSTM provide a more suitable representation of changes in relationships over time? Second, could explicitly representing *relationship strength* as an edge weight, rather than considering only whether an edge exists, provide useful information to the model? In the reference framework, edge occurrence is determined by a threshold-based condition, although certain price and financial information has also been considered among model features.

Our main question is whether these proposed changes affect the quality of future directed-link prediction. The project relates to dynamic graphs, link prediction, edge attributes, and graph representation learning. It focuses on relationships between assets, rather than price forecasting or investment advice. The historical-weight extension is the primary planned approach; a recurrent alternative is optional.

## Objectives

- **Baseline reproduction:** Prepare the data, run the reference GraphMixer implementation, and compare the obtained results with those reported in the paper by the progress report.
- **Graph-based extensions:** Implement and evaluate the historical-frequency weighted-edge GraphMixer described below; if feasible, also investigate a GNN–GRU/LSTM alternative.
- **Fair evaluation:** Compare the extended approach with the reproduced GraphMixer baseline using the same chronological splits and evaluation metrics.
- **Result analysis:** Examine the contributions of edge weights or temporal modeling through ablation experiments, and report limitations even if performance does not improve.

## Related Work

Krstev et al. [1] formulate financial lead–lag detection as temporal graph link prediction and compare multiple methods. In their experiments, GraphMixer achieved stronger results than the other evaluated models. GraphMixer [2] uses a relatively lightweight MLP-based architecture to process interaction histories and structural information. TGAT [3] applies time-aware attention, while TGN [4] maintains memory of past interactions. In spatio-temporal learning, DCRNN [5] illustrates the combination of graph operations and recurrent modeling for dynamic data. DyGFormer [6] provides a Transformer-based approach to interaction histories. These methods inform possible design choices, but this project does not commit to implementing all of them. Its proposed direction is to investigate edge weights derived from historical relationship strength and the possible combination of graph representations with GRU or LSTM for this financial task. The precise novelty of these ideas will be checked before final implementation.

### Numerical results of the reference paper

For the main setting, the paper reports the following **test results, mean ± standard deviation over five runs**, for GraphMixer (GM), with $\epsilon = 5\char37$ and $\tau = 1$ day [1, Tables 1–2]. AAUC in the paper denotes area under the ROC curve (ROC-AUC).

| Lead–lag event definition | AP | ROC-AUC | Recall@1 | Recall@5 | Recall@10 | MRR |
|---|---:|---:|---:|---:|---:|---:|
| Aligned increases **or** aligned decreases | 0.787 ± 0.002 | 0.845 ± 0.006 | 0.409 ± 0.020 | 0.859 ± 0.024 | 0.993 ± 0.005 | 0.474 ± 0.022 |
| Aligned increases only | 0.791 ± 0.000 | 0.832 ± 0.000 | 0.436 ± 0.027 | 0.910 ± 0.027 | 0.996 ± 0.005 | 0.503 ± 0.017 |

For context, GM-TNF achieves AP 0.749 ± 0.005 and ROC-AUC 0.814 ± 0.004 in the first setting. The paper selects models using the both-directions setting and applies them as-is to the increases-only setting. These are published reference numbers, **not results already reproduced by this project**. The comparison depends on the paper's negative-sampling and ranking protocol; high Recall@10 is not an estimate of trading profitability or causal strength.

## Proposed Methodology

### Dataset(s)

The project will use the public dataset and code of Krstev et al. [1]. The raw data were collected through CityFalcon APIs from NYSE and CME Group: **37 assets, comprising 29 stocks and 8 commodities**, selected across energy, technology, materials, automotive and industrials. The paper's data-collection section gives **17 June 2019–12 June 2024**, at daily resolution. It reports **1,257 time steps** after omitting market closures; for $\epsilon = 5\char37$ and $\tau = 1$, the mean node degree is 2.99 ± 3.16 and the mean number of links per day is 14.04 ± 34.82 [1, Appendix B]. These figures describe the authors' graph, not results from our own preprocessing.

**Node and edge features.** Each asset has a 384-dimensional description embedding, obtained from GPT-4o-generated descriptions using paraphrase-MiniLM-L6-v2. The collected daily data include close, open, high, low, change, percentage change, VWAP, technical indicators (ADX, RSI, Williams %R, DEMA, TEMA, WMA and standard deviation), and CityFalcon sentiment. The paper evaluates three feature configurations: description embeddings only (384 dimensions per node, 768 per edge); embeddings plus closing price (385/770); and embeddings plus prices, financial indicators and sentiment (400/800). Edge features concatenate the source and destination asset vectors [1, §4.1]. In ordinary GM, description embeddings are used for nodes and time-varying features are incorporated into links; GM-TNF treats temporal node features differently [1, Appendix E]. The exact available columns, missing-value treatment and feature timestamps will be verified against the released files and implementation.

**Event definition and graph parameters.** Let $P_{i,t}$ be the closing price and $r_{i,t} = 100\frac{P_{i,t}-P_{i,t-1}}{P_{i,t-1}}$ the daily percentage return. For $i\ne j$, a directed event $i\to j$ with leader date s exists if, for $\epsilon = 5$ and $\tau = 1$ trading step, either $r_{i,s}\ge\epsilon$ and $r_{j,s+\tau}\ge\epsilon$, or $r_{i,s}\le-\epsilon$ and $r_{j,s+\tau}\le-\epsilon$. The increases-only scenario retains only the first condition. Thus the threshold is **5% for each return**, not a 5% difference between the two; $\tau$ is a lag in daily observations, not an edge weight. The follower need not move by the same magnitude as the leader. The paper timestamps the edge at the leader date s, but its label becomes observable only after the close at $s+\tau$. For sensitivity analysis it considers $\epsilon\in\lbrace 4\char37,5\char37,6\char37 \rbrace$ and $\tau\in\lbrace 1,2,7,10,14,21\rbrace$ days [1, Table 6]. The exact calendar/trading-day interpretation and implementation will be checked before regenerating each graph.

**Chronological split and reporting caveat.** The paper specifies source-event dates of 17 June 2019–19 June 2023 for training, 20 June–18 December 2023 for validation, and 19 December 2023–12 June 2024 for testing. It also reports 1,037, 130 and 130 trading days for these splits [1, Appendix D], which sum to **1,297**, inconsistent with its stated **1,257** total time steps. Appendix B also gives the dataset endpoints in the reverse order to §3.2. We will not silently reconcile these discrepancies: the released timestamps and split code will be checked, actual counts reported, and any deviation from the paper documented. Events crossing split boundaries will be handled by follower-observation time to prevent leakage, with any departure from the reference implementation explicitly reported.

### Techniques and Algorithms

**Phase 1 — Reproduction:** Prepare the data and run the released GraphMixer implementation with the reference chronological splits, feature configurations, negative sampling, and settings, subject to the timestamp checks above. The paper reports batch size 128, `structure_time_gap` 55, `num_neighbors` 1, Adam learning rate 0.0001, binary cross-entropy and 90 epochs [1, Appendix D]. These are model parameters, distinct from event lag $\tau$. Reproduce five runs where feasible and document discrepancies and any implementation differences.

**Phase 2 — Proposed weighted GraphMixer:** The primary extension estimates an ordered pair's historical tendency to repeat an aligned event; it does **not** equate a large single-day price change with a strong lead–lag relationship. For each ordered pair $(i,j)$, let $L=60$ daily observations and let u be the completion time of a historical edge $i\to j$ whose leader date is $s=u-\tau$. Immediately **before** processing the event completed at u, define the eligible historical leader dates

$$
H_{ij,u}=\lbrace d: u-L\le d,\; d+\tau\lt u,\; r_{i,d}\; \text{and}\; r_{j,d+\tau}\; \text{are available}\rbrace.
$$

The strict inequality excludes the event itself and all events completing at the same time. For the both-directions scenario, define

$$
A_{i,d}=\mathbf{1}\lbrace \lvert r_{i,d}\rvert \ge\epsilon\rbrace,
$$

$$
B_{ij,d}=\mathbf{1}\lbrace (r_{i,d}\ge\epsilon\land r_{j,d+\tau}\ge\epsilon)\lor(r_{i,d}\le-\epsilon\land r_{j,d+\tau}\le-\epsilon)\rbrace.
$$

For the increases-only scenario replace A by $\mathbf{1}\lbrace r_{i,d}\ge\epsilon\rbrace$ and B by $\mathbf{1}\lbrace r_{i,d}\ge\epsilon,\; r_{j,d+\tau}\ge\epsilon\rbrace$. Let $n_{ij}(u)=\sum_{d\in H_{ij,u}} A_{i,d}$ and $k_{ij}(u)=\sum_{d\in H_{ij,u}} B_{ij,d}$. The scalar weight assigned to the completed historical edge is

$$
w_{ij}(u)=\frac{k_{ij}(u)+1}{n_{ij}(u)+2}\in[0,1].
$$

This is a Beta(1,1)-smoothed estimate of the frequency of follower alignment conditional on a qualifying leader movement. It includes non-events in the denominator, uses only past completed outcomes, gives 0.5 when there is no eligible history, and is computed separately for $i\to j$ and $j\to i$. At the beginning of the dataset, $H_{ij,u}$ is truncated to available observations; dates with missing required returns are excluded from **both** counts. $L=60$ and the prior are proposed choices, not values from the paper. $L$ may be selected from $\lbrace 30,60,120\rbrace$ using validation only; the prior remains fixed. This score measures empirical recurrence under the threshold definition, not causality or statistical significance, and can be inflated by common market movements or follower volatility.

**Use inside GraphMixer.** For each sampled historical interaction, append its scalar $w_{ij}(u)$, frozen when that event becomes available, to the baseline edge-feature vector $x_{ij}(u)$. Apply a trainable linear projection $P:\mathbb{R}^{d+1}\to\mathbb{R}^{d}$ to $[x_{ij}(u);w_{ij}(u)]$ before the existing GraphMixer temporal encoding and mixer; initialize $P$ as $[I\;0]$, so the initial representation is identical to the baseline. The original temporal encoding, node-mixing and prediction head remain unchanged. At a prediction cutoff q, only edges with completion time $u\lt q$ are available; no weight computed from the candidate's future follower return is supplied. Any current leader features are restricted to information available at q. Implementation details will be checked against the released code, and the original unmodified GM will remain the primary baseline. A constant-weight projection control will distinguish the value of historical weights from the extra projection parameters.

**Optional alternative:** If time and resources permit, use a GNN on consecutive historical graph snapshots followed by GRU or LSTM; compare it on the same prediction cutoff and data. This is optional, not a replacement for specifying or evaluating the weighted model.

### Evaluation Plan

The extended approach will be compared with the **reproduced GraphMixer baseline** using the same chronological cutoffs, feature availability, positive and negative samples, and AP, ROC-AUC, Recall@1/5/10 and MRR. We will reproduce the paper's protocol: one randomly selected negative destination per positive for AP/ROC-AUC and candidate-destination ranking for Recall@K/MRR. The paper notes that its negatives can include other simultaneous true links; this limitation and the exact candidate set will be documented. Model and window selection will use validation only, followed by a single final test evaluation per run; five seeded runs and mean ± standard deviation will be reported where feasible.

Ablations will compare (1) unmodified GM, (2) the same projection with constant weight 0.5, and (3) the proposed historical weight, using matched seeds and samples. We will also report the distribution of pairwise n and weights, and evaluate sensitivity to $\epsilon$ and $\tau$ on regenerated graphs if feasible. All variants will use only completed historical events at the prediction cutoff; if the original reproduction exposes future information through edge timestamps or dynamic features, we will report both the exact reproduction and a leakage-safe comparison rather than presenting them as equivalent.

## Challenges and Resources

The first challenge is **temporal information leakage**: a lead–lag event is complete only after the follower asset's price movement is observed on the next trading day. Therefore, edge weights and model inputs will use only fully observed historical relationships available at prediction time. A second challenge is adapting the proposed architectures to the GraphMixer code under limited computing resources. To reduce this risk, the baseline will be run first, followed by small-scale feasibility tests of the extensions. The project will use Python, PyTorch, and graph-learning libraries. Initial tests will run on a laptop with 16 GB RAM, while more demanding training will use Kaggle T4 GPUs.

## References

[1] Krstev, I., Rigoni, D., Mishkovski, I., & Pasa, L. (2026). *A Temporal Graph Learning Framework for Lead-Lag Detection in Financial Markets*. **Machine Learning, 115**, Article 173. https://doi.org/10.1007/s10994-026-07113-y

[2] Cong, W., et al. (2023). *Do We Really Need Complicated Model Architectures for Temporal Networks?* **ICLR**. https://arxiv.org/abs/2302.11636

[3] Xu, D., et al. (2020). *Inductive Representation Learning on Temporal Graphs*. **ICLR**. https://arxiv.org/abs/2002.07962

[4] Rossi, E., et al. (2020). *Temporal Graph Networks for Deep Learning on Dynamic Graphs*. https://arxiv.org/abs/2006.10637

[5] Li, Y., Yu, R., Shahabi, C., & Liu, Y. (2018). *Diffusion Convolutional Recurrent Neural Network: Data-Driven Traffic Forecasting*. **ICLR**. https://arxiv.org/abs/1707.01926

[6] Yu, L., Sun, L., Du, B., & Lv, W. (2023). *Towards Better Dynamic Graph Learning: New Architecture and Unified Library*. **NeurIPS**. https://arxiv.org/abs/2303.13047

**Dataset:** https://github.com/ivankrstev7/Temporal_Graphs_Lead_Lag_Data  
**Reference implementation:** https://github.com/ivankrstev7/temporal_graph_lead_lag_detection

---

**Student Signature(s):** Mohsen Ahmadi, Hadi Atabakhshian  
**Date:** 1405/08/22