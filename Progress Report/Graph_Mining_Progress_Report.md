# Progress Report for Graph Mining Course Project

**Submission Date:** 1405/09/28

**Course:** Graph Mining [4051]  
**Instructor:** Dr. Zeinab Maleki  
**Project Title:** Financial Lead–Lag Link Prediction with Temporal and Spatio-Temporal Graph Learning
**Implementation:** [Project implementation files](https://iutbox.iut.ac.ir/index.php/s/Xcg4a5iYkFtniaK)
## Student Information

- **Students:** Mohsen Ahmadi, Hadi Atabakhshian
- **Student IDs:** 40403674, 40410634
- **Emails:** m.ahamadi@ec.iut.ac.ir, h.atabakhshian@ec.iut.ac.ir

## Executive Summary

Since the proposal submission, we have rebuilt and audited the dataset and the public code of the reference paper, trained GraphMixer and GraphMixer-TNF, and also implemented and tested several extended methods. These extensions include historical edge weighting, direct message weighting, two hybrid models (GNN–LSTM and GNN–GRU), the TCSD architecture, pair-specific features, and structural representations based on the Magnetic Laplacian. All experiments were done with time-based splits, multiple seeds, and leakage checks.

**One of the most important results of this project is the Direct Message Weighting method in the Raw Frequency setting.** In the independent V2 experiment, Test AP increased from 0.7121 to 0.7464 and ROC-AUC increased from 0.7472 to 0.7762. This means about **+3.43 percentage points in AP** and **+2.90 percentage points in ROC-AUC**. Recall@5 also improved from 0.4530 to 0.5784. In addition, GNN–LSTM and GNN–GRU were fully implemented and tested with five seeds. These two models were better than the original GraphMixer in some metrics, but the improvement was not the same in all metrics. After that, we also studied TCSD and several extra experiments.

## Progress on Proposal Goals

### Goal 1: Data preparation and reproduction of the GraphMixer baseline

We downloaded, checked, and rebuilt the raw data and the public files released by the paper authors. We audited node features, edge features, graph construction, and the differences between the paper, the public code, and the released data files. Then we trained GraphMixer (GM) and GraphMixer-TNF with five seeds and up to 90 epochs. On the data version that is available in the public repository, GM performed better than GM-TNF in our main experiment. Because the public dataset version is not exactly the same as the paper description, we report this stage as an empirical reproduction based on the available files, not as an exact numerical reproduction of the paper.

### Goal 2: Implement historical weighting and extend it

We implemented both historical weighting versions:

- **Version 1 (Historical V1):** the historical weight was appended to the edge feature vector and then projected back to the original dimension with a linear layer. In total, we ran 40 training jobs in 8 settings.
- **Version 2 (Direct Message Weighting):** the historical weight was multiplied directly into the encoded message, so it could control the effect of each message during aggregation. We tested 15 settings and ran 75 training jobs with five seeds. We studied Beta-based weights, different history lengths, constant weights, and Raw Frequency.

We also ran an identity check: when all message weights were set to one, the new model produced exactly the same output as the original GraphMixer. Also, the second version did not increase the number of trainable parameters compared to the base model.

### Goal 3: Implement and evaluate hybrid GNN–LSTM and GNN–GRU models

This part of the proposal **has been completed**. It is not only a future idea. Both GNN–LSTM and GNN–GRU were implemented and trained with five independent seeds, so we completed 10 training runs for these two architectures.

In this design, for each prediction time, we built 10 temporal graph snapshots using 30-day historical windows. The GNN block combined self-node information with incoming and outgoing neighbor information for each asset. The resulting 1152-dimensional vector was projected to a 100-dimensional representation. Then a 10-step sequence was given to an LSTM or GRU to learn temporal changes in the asset representation. For link prediction, the source vector, destination vector, their difference, and their element-wise product were given to an MLP predictor. So these two models are real graph-and-memory hybrid models and are different from a plain LSTM model.

Training settings were: up to 90 epochs, batch size 128, Adam optimizer, learning rate 0.0001, weight decay 0.000001, and dropout 0.5. The best checkpoint of each run was selected by the lowest validation loss.

### Goal 4: Fair comparison and result analysis

For comparison, we used time-based data splits and the metrics AP, ROC-AUC, Recall@1, Recall@5, Recall@10, and MRR. Historical weights and temporal inputs were built only from events that were observable before the prediction time. Besides the main experiment, we also studied transfer to the positive-only graph, feature ablation, and sensitivity to graph construction parameters.

## Completed Work

### Dataset preparation and analysis

The paper describes **37 assets (29 companies and 8 commodities)**. However, the official node mapping in the public Notebook and the released feature files has only **30 assets (22 stocks and 8 commodities)**. The stock list file names 29 stock symbols, but `close.csv` contains only 23 usable price series. Six symbols — `XOM`, `CVX`, `COP`, `EOG`, `SLB`, and `FMG` — do not have usable closing-price data, and `RIVN` has about 64% missing price values and is not included in the official 30-node mapping. The public Notebook also filters out assets with more than 50% missing dates. We did not add the remaining seven assets artificially. The official static feature has 384 dimensions, and the official temporal tensor has 15 temporal features. The difference between 15 and 16 features is explained in the challenge section. To avoid mixing different graph definitions, we kept three graph versions:

| Graph version | Number of edges | Usage |
|---|---:|---|
| Official graph with both movement directions | 9,440 | Structural statistics and frequent pairs |
| Same-direction graph | 4,442 | Main model training |
| Positive-only graph | 2,604 | Transfer evaluation on positive relations |

The main 4,442-edge graph was split into 4,001 training edges, 256 validation edges, and 185 test edges. We recorded the difference between the official graph and the same-direction graph, and we used them as separate graph versions instead of silently merging them.

### Implementation details and extended experiments

Besides GM and GM-TNF, we also ran the following lines of work:

- **GNN–LSTM and GNN–GRU:** two hybrid graph-and-recurrent-memory models with five seeds. We evaluated both the main setting and positive-transfer setting.
- **TCSD:** a temporal-structural hybrid architecture. Its temporal branch processes recent pair events with a temporal attention encoder, and its structural branch extracts directed neighbor information at 7-day, 30-day, and 120-day scales.
- **TCSD + Pairwise-Hawkes:** pair-specific features and historical event intensity were added to TCSD outputs. Pairwise-13, Hawkes-6, and Direct-10 variants were also tested to study pair-specific information.
- **Temporal Magnetic Laplacian:** studied as a way to inject edge direction and strength into node representations. We tested several parameter combinations and two feature settings, but this method was not better than the baseline in the current setup.
- **Ablation and sensitivity analysis:** we tested different feature groups, Beta priors, historical window lengths, and 18 combinations of event threshold and time lag.

In the GNN–LSTM, GNN–GRU, TCSD, and TCSD + Pairwise-Hawkes experiments, each model was run with five seeds. For these four models, we recorded 20 training runs and 20 positive-transfer evaluations in total. In the pair-specific feature experiments, we also ran a separate benchmark with more seeds. These benchmark results are reported as separate experiments and are not interpreted as direct paired tests against all other models.

## Results from the Reference Paper

To place our work in the right context, we also include the published results of Krstev et al. (2026). The paper reports two scenarios: (1) positive and negative lead–lag relations together, meaning same-direction increases and same-direction decreases; and (2) only positive relations. The values below are mean ± standard deviation over five runs. In the paper, `AAUC` is the same as ROC-AUC. The `CGLR-LLED` method is deterministic, so it has no standard deviation.

### Paper results: positive and negative relations together — Table 1

| Model | AP | ROC-AUC | R@1 | R@5 | R@10 | MRR |
|---|---:|---:|---:|---:|---:|---:|
| ARIMA | 0.559 ± 0.035 | 0.526 ± 0.030 | 0.016 ± 0.007 | 0.188 ± 0.016 | 0.387 ± 0.044 | 0.134 ± 0.008 |
| ARIMA-pairwise | 0.675 ± 0.031 | 0.666 ± 0.033 | 0.145 ± 0.030 | 0.441 ± 0.035 | 0.628 ± 0.048 | 0.275 ± 0.025 |
| LSTM | 0.516 ± 0.010 | 0.511 ± 0.005 | 0.072 ± 0.007 | 0.228 ± 0.011 | 0.383 ± 0.010 | 0.179 ± 0.007 |
| CGLR-LLED | 0.561 | 0.554 | 0.047 | 0.246 | 0.434 | 0.161 |
| APAN | 0.658 ± 0.041 | 0.698 ± 0.041 | 0.136 ± 0.025 | 0.434 ± 0.051 | 0.712 ± 0.037 | 0.239 ± 0.021 |
| JODIE | 0.744 ± 0.026 | 0.773 ± 0.026 | 0.202 ± 0.027 | 0.584 ± 0.056 | 0.829 ± 0.049 | 0.304 ± 0.024 |
| DySAT | 0.724 ± 0.007 | 0.747 ± 0.012 | 0.252 ± 0.010 | 0.563 ± 0.028 | 0.750 ± 0.018 | 0.313 ± 0.008 |
| TGAT | 0.716 ± 0.038 | 0.743 ± 0.034 | 0.266 ± 0.013 | 0.549 ± 0.027 | 0.758 ± 0.015 | 0.318 ± 0.012 |
| TGN | 0.730 ± 0.016 | 0.758 ± 0.020 | 0.213 ± 0.023 | 0.583 ± 0.035 | 0.831 ± 0.022 | 0.313 ± 0.019 |
| CGLR | 0.568 ± 0.029 | 0.506 ± 0.035 | 0.034 ± 0.017 | 0.197 ± 0.028 | 0.377 ± 0.020 | 0.147 ± 0.017 |
| GM-TNF | 0.749 ± 0.005 | 0.814 ± 0.004 | 0.376 ± 0.009 | 0.790 ± 0.004 | 0.956 ± 0.006 | 0.458 ± 0.004 |
| **GraphMixer (GM)** | **0.787 ± 0.002** | **0.845 ± 0.006** | **0.409 ± 0.020** | **0.859 ± 0.024** | **0.993 ± 0.005** | **0.474 ± 0.022** |

### Paper results: positive-only relations — Table 2

| Model | AP | ROC-AUC | R@1 | R@5 | R@10 | MRR |
|---|---:|---:|---:|---:|---:|---:|
| ARIMA | 0.589 ± 0.019 | 0.554 ± 0.016 | 0.052 ± 0.027 | 0.226 ± 0.027 | 0.426 ± 0.031 | 0.174 ± 0.022 |
| ARIMA-pairwise | 0.627 ± 0.030 | 0.631 ± 0.029 | 0.050 ± 0.014 | 0.341 ± 0.066 | 0.602 ± 0.055 | 0.205 ± 0.017 |
| CGLR-LLED | 0.542 | 0.565 | 0.038 | 0.238 | 0.419 | 0.156 |
| LSTM | 0.512 ± 0.008 | 0.508 ± 0.010 | 0.048 ± 0.026 | 0.192 ± 0.022 | 0.354 ± 0.041 | 0.154 ± 0.019 |
| APAN | 0.572 ± 0.047 | 0.621 ± 0.052 | 0.044 ± 0.029 | 0.232 ± 0.103 | 0.497 ± 0.088 | 0.145 ± 0.040 |
| JODIE | 0.718 ± 0.042 | 0.743 ± 0.038 | 0.174 ± 0.028 | 0.517 ± 0.026 | 0.787 ± 0.031 | 0.271 ± 0.021 |
| DySAT | 0.646 ± 0.022 | 0.679 ± 0.018 | 0.179 ± 0.064 | 0.425 ± 0.032 | 0.632 ± 0.032 | 0.249 ± 0.045 |
| TGAT | 0.673 ± 0.031 | 0.694 ± 0.024 | 0.149 ± 0.026 | 0.349 ± 0.029 | 0.606 ± 0.036 | 0.212 ± 0.013 |
| TGN | 0.621 ± 0.038 | 0.672 ± 0.036 | 0.139 ± 0.021 | 0.411 ± 0.054 | 0.710 ± 0.049 | 0.234 ± 0.023 |
| CGLR | 0.524 ± 0.035 | 0.449 ± 0.032 | 0.050 ± 0.019 | 0.202 ± 0.033 | 0.383 ± 0.042 | 0.156 ± 0.021 |
| GM-TNF | 0.762 ± 0.007 | 0.823 ± 0.002 | 0.346 ± 0.001 | 0.832 ± 0.013 | 0.989 ± 0.001 | 0.435 ± 0.002 |
| **GraphMixer (GM)** | **0.791 ± 0.000** | **0.832 ± 0.000** | **0.436 ± 0.027** | **0.910 ± 0.027** | **0.996 ± 0.005** | **0.503 ± 0.017** |

In both paper scenarios, GraphMixer gives the best overall result. The paper also shows that GM-TNF performs well, but still stays below GM in these experiments. It is also important to note that the paper’s LSTM is a **sequence-only model without graph structure**, so it should not be treated as the same architecture as our GNN–LSTM and GNN–GRU models, which first extract information from graph neighborhoods.

### Comparison between the paper’s GraphMixer and our project reproduction

| Scenario | Result | AP | ROC-AUC | R@1 | R@5 | R@10 | MRR |
|---|---|---:|---:|---:|---:|---:|---:|
| Both relation types | GM in the paper | 0.787 ± 0.002 | 0.845 ± 0.006 | 0.409 ± 0.020 | 0.859 ± 0.024 | 0.993 ± 0.005 | 0.474 ± 0.022 |
| Both relation types | GM reproduced in our project | 0.7121 ± 0.0405 | 0.7472 ± 0.0314 | 0.1665 ± 0.0168 | 0.4530 ± 0.0155 | 0.7157 ± 0.0247 | 0.3144 ± 0.0096 |
| Positive-only | GM in the paper | 0.791 ± 0.000 | 0.832 ± 0.000 | 0.436 ± 0.027 | 0.910 ± 0.027 | 0.996 ± 0.005 | 0.503 ± 0.017 |
| Positive-only | GM in our project; checkpoint transfer without retraining | 0.6375 ± 0.0339 | 0.6639 ± 0.0213 | 0.0762 ± 0.0095 | 0.3448 ± 0.0412 | 0.6076 ± 0.0444 | 0.2177 ± 0.0113 |

This comparison is useful to show the gap and the general direction of our reproduction, but it is **not a fully matched comparison**. The number of nodes, the time axis, some features, and some details of the public implementation are different from what the paper describes. So the difference in the numbers should not be explained only by model quality. The reasons are explained in the challenges and reproduction limitations section.

## Our Main Results

### Initial results

The table below shows the final comparison of the main methods on the same-direction graph. The results are extracted from our project reports and benchmarks. Values are shown as mean ± standard deviation.

| Model | AP | ROC-AUC | R@1 | R@5 | R@10 | MRR |
|---|---:|---:|---:|---:|---:|---:|
| Original GM | 0.7121 ± 0.0405 | 0.7472 ± 0.0314 | 0.1665 ± 0.0168 | 0.4530 ± 0.0155 | 0.7157 ± 0.0247 | 0.3144 ± 0.0096 |
| **GNN–LSTM** | **0.7151 ± 0.0132** | **0.7572 ± 0.0136** | 0.0962 ± 0.0345 | **0.4811 ± 0.0175** | **0.7730 ± 0.0066** | 0.2757 ± 0.0227 |
| **GNN–GRU** | 0.7119 ± 0.0235 | **0.7538 ± 0.0146** | 0.0843 ± 0.0440 | **0.4778 ± 0.0197** | **0.7578 ± 0.0193** | 0.2671 ± 0.0318 |
| Historical V1 | 0.7137 ± 0.0104 | 0.7333 ± 0.0156 | 0.1795 ± 0.0263 | 0.4649 ± 0.0376 | 0.6876 ± 0.0505 | 0.3237 ± 0.0189 |
| Historical V2 Beta | 0.7083 ± 0.0251 | 0.7256 ± 0.0151 | 0.1578 ± 0.0579 | 0.4670 ± 0.0222 | 0.6778 ± 0.0272 | 0.3070 ± 0.0391 |
| **Historical V2 Raw Frequency** | **0.7503 ± 0.0155** | **0.7622 ± 0.0184** | **0.1773 ± 0.0173** | **0.5492 ± 0.0156** | **0.7384 ± 0.0335** | **0.3451 ± 0.0180** |
| TCSD | 0.7479 ± 0.0220 | 0.7635 ± 0.0196 | 0.1622 ± 0.0183 | 0.5049 ± 0.0302 | 0.7092 ± 0.0129 | 0.3234 ± 0.0094 |
| TCSD + Pairwise-Hawkes | 0.7425 ± 0.0228 | 0.7631 ± 0.0196 | 0.1578 ± 0.0258 | **0.5200 ± 0.0211** | 0.7124 ± 0.0123 | 0.3201 ± 0.0157 |

**Reading the GNN–LSTM and GNN–GRU results:** both models improved over the original GraphMixer in ROC-AUC, Recall@5, and Recall@10. However, Recall@1 and MRR became lower. So these architectures were better at finding the correct destination somewhere in the ranked list for some metrics, but they were not better at pushing the correct destination to the very top ranks. Between the two, GNN–LSTM achieved higher AP, Recall@5, and Recall@10.

**Important result of the second historical-weight version:** in the final benchmark, Raw Frequency reached AP = 0.7503 and Recall@5 = 0.5492. Compared to the original GM, AP improved by about **3.82 percentage points** and Recall@5 improved by about **9.62 percentage points**. In the separate V2 experiment report, Raw Frequency reached Test AP = **0.7464** and ROC-AUC = **0.7762**. In that independent run, the AP gain was about **3.43 percentage points** and the ROC-AUC gain was about **2.90 percentage points**. These two sets of numbers come from two different reports/benchmarks and should not be merged into a single table. In both reports, Raw Frequency looks promising. However, in the independent experiment its validation AP was lower than GM, and the confidence interval for AP difference still included zero. So we report it as a strong and encouraging finding that needs more study, not as final proof of superiority in every condition.

**Transfer to the positive-only graph:** trained models were evaluated on the positive-only graph without retraining. For GNN–LSTM, AP and ROC-AUC were 0.6508 and 0.6944. For GNN–GRU, they were 0.6398 and 0.6921. Both models were better than GM transfer in AP and ROC-AUC, but their Recall@5, Recall@10, and MRR were lower. This evaluation used 105 test queries and shows that model behavior depends on the metric and on the evaluation scenario.

**Other supporting results:** TCSD reached AP = 0.7479 and ROC-AUC = 0.7635 in the five-seed benchmark. TCSD + Pairwise-Hawkes gave the highest Recall@5 of this group, with 0.5200, but it was lower than TCSD in AP and MRR. Pairwise-13, Hawkes-6, and Direct-10 features also showed limited and non-uniform gains in some metrics. In contrast, Temporal Magnetic Laplacian was weaker than GM in the tested setting. In the epsilon–tau sensitivity study, all 18 time-leakage audits passed; 264,330 query checks were recorded, and 436 events were removed because their observation time crossed a split boundary. One experimental version that had target-edge leakage was detected and excluded from the valid results.

## Challenges and Reproduction Limitations

### 1. Differences between the paper and the released dataset/files

The paper reports 37 assets (29 companies and 8 commodities), but the official node mapping in the public dataset-building Notebook and the released tensors has only 30 assets. Our audit of the raw files showed that six stock symbols do not have usable closing-price data, and `RIVN` has about 64% missing price values. Because of this, the public version is limited to 22 stocks and 8 commodities. This difference directly changes the number of nodes and the graph structure.

### 2. Differences between paper features and official tensors / data-building code

For the full feature setting, the paper describes 16 temporal features for each asset (7 financial features, 7 technical indicators, sentiment, and confidence), which leads to 400 dimensions for nodes and 800 for edges. But the official tensor `node_features_temp_all_features.pt` has shape `[1826, 30, 15]` and stores only 15 temporal features. The absolute price-change feature (`change`) is not present in this tensor.

Also, in the public `build_dataset.ipynb`, the active `get_node_features` function returns only the feature at index `[7]`, which is the price feature, while the path for using all features is left in comments. Although prebuilt `all_features` files exist in the repository, running the Notebook directly from scratch does not fully reproduce the 16-feature path described in the paper. In addition, the public data repository contains technical-indicator files for stocks, but not matching technical-indicator files for commodities. In our reconstruction, commodity technical indicators were built from price data using period 10, and they may not exactly match the authors’ original internal calculation.

### 3. Some paper baselines do not have runnable public code in the repository

The public repository includes GraphMixer code and a Notebook for TGN, JODIE, DySAT, TGAT, and APAN. It also includes a separate Notebook for the sequence-based LSTM/GRU model. However, in the repository structure and file search, we did not find a clear runnable implementation for **CGLR and CGLR-LLED**, and we also did not find reproduction scripts for ARIMA and ARIMA-pairwise, even though their results are reported in the paper tables. So it is not possible to rerun every table in the paper only from the public repository.

### 4. Differences in time axis and data split

The paper reports 1,257 trading time steps. But our audit of the public files found several different time axes: stock prices after filtering have 1,257 dates, the union of stock and commodity dates in the public code gives 1,298 dates, and the official temporal feature tensor has 1,826 dates. The paper also reports a split of 1037/130/130 in Appendix D, while the public code builds a 1039/130/129 split on the 1,298-date axis. These differences affect event timing, train/validation/test boundaries, and the number of samples.

### 5. Seeds and number of runs

The paper reports mean and standard deviation over five runs, but it does not publish the exact seed list. In the public `GraphMixer/train.py`, `set_seed(0)` is called as a fixed value, while in `tgl/train.py` the `set_seed(0)` call is commented out. So we cannot reliably recover the five paper seeds from the released code. For our own reproducible experiments, we used seeds **0, 1, 2, 3, and 4**. These seeds are not necessarily the same as the authors’ seeds, and this is one reason why our numbers are different.

### 6. Differences in graph versions and relation definitions

The public files contain several graph outputs with different edge counts: the 9,440-edge official graph, the 4,442-edge same-direction version that follows same-direction increases and same-direction decreases, and the 2,604-edge positive-only graph. We kept these versions separate and did not mix their results. This was necessary because changing the edge definition directly changes the positive and negative samples, and therefore changes the evaluation metrics.

### 7. Summary of why our results are not exactly the same as the paper

So, our work is an **empirical reproduction based on the public code and the publicly available data**, not a perfectly identical rerun of the authors’ hidden internal setup. Differences in the number of assets, missing data, 15 vs. 16 features, missing runnable code for some baselines, differences in time axis and data split, and unknown paper seeds can all lead to different results. Even with these limits, we audited the data and graph versions, recorded the settings of each experiment, and compared methods inside our project using five fixed seeds and one consistent time-based protocol.

Another challenge was preventing future leakage. A lead–lag event becomes complete only after the follower asset move is observed. Because of this, historical weights and model inputs were built only from events that were observable at query time. In the time-sensitivity experiments, we also ran an independent audit and corrected settings that crossed split boundaries.

Finally, the metrics did not all move in the same direction. GNN–LSTM and GNN–GRU were better in Recall@5 and Recall@10, but worse in Recall@1 and MRR. Also, Raw Frequency gave a stronger Test result, while its validation AP was lower. Because of this, we report the results by metric and by scenario, and we do not claim one method is better in every condition.

## References

1. Krstev, I., Rigoni, D., Mishkovski, I., & Pasa, L. (2026). *A Temporal Graph Learning Framework for Lead-Lag Detection in Financial Markets*. Machine Learning, 115, Article 173. https://doi.org/10.1007/s10994-026-07113-y

2. Cong, W., et al. (2023). *Do We Really Need Complicated Model Architectures for Temporal Networks?* ICLR. https://arxiv.org/abs/2302.11636

3. Xu, D., et al. (2020). *Inductive Representation Learning on Temporal Graphs*. ICLR. https://arxiv.org/abs/2002.07962

4. Rossi, E., et al. (2020). *Temporal Graph Networks for Deep Learning on Dynamic Graphs*. https://arxiv.org/abs/2006.10637

5. Li, Y., Yu, R., Shahabi, C., & Liu, Y. (2018). *Diffusion Convolutional Recurrent Neural Network: Data-Driven Traffic Forecasting*. ICLR. https://arxiv.org/abs/1707.01926

6. Yu, L., Sun, L., Du, B., & Lv, W. (2023). *Towards Better Dynamic Graph Learning: New Architecture and Unified Library*. NeurIPS. https://arxiv.org/abs/2303.13047

7. **Paper dataset:** https://github.com/ivankrstev7/Temporal_Graphs_Lead_Lag_Data

8. **Paper code repository:** https://github.com/ivankrstev7/temporal_graph_lead_lag_detection

9. **Dataset-building Notebook in the public repository:** https://github.com/ivankrstev7/temporal_graph_lead_lag_detection/blob/main/build_dataset.ipynb

10. **GraphMixer training code:** https://github.com/ivankrstev7/temporal_graph_lead_lag_detection/blob/main/GraphMixer/train.py

11. **TGL training code:** https://github.com/ivankrstev7/temporal_graph_lead_lag_detection/blob/main/tgl/train.py

12. **Notebook for TGN, JODIE, DySAT, TGAT, and APAN:** https://github.com/ivankrstev7/temporal_graph_lead_lag_detection/blob/main/TGL_lead_lag.ipynb

13. **Notebook for the sequence-based LSTM/GRU model:** https://github.com/ivankrstev7/temporal_graph_lead_lag_detection/blob/main/Lead_Lag_RNN_No_Graphs.ipynb

14. **Public data repository:** https://github.com/ivankrstev7/Temporal_Graphs_Lead_Lag_Data

---

**Student Signatures:** Mohsen Ahmadi, Hadi Atabakhshian  
**Date:** 1405/09/28
