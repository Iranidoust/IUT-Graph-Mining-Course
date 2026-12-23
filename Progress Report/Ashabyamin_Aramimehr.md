# Graph Mining Course Project Progress Report

**Submission Date:** December 23, 2026\
**Course:** Graph Mining \[4051\]\
**Instructor:** Dr. Zeinab Maleki

**Project Title:** Healthy-Only Multiplex Graph Learning with
Contrastive Embeddings and Deep SVDD for Detecting Atypical EEG
Connectivity in Autism Spectrum Disorder

## Student Information

-   **Armita Ashabyamin** --- 40404084 --- a.ashabyamin@ec.iut.ac.ir
-   **Alireza Arammehr** --- 40415314 --- a.aramimehr@ec.iut.ac.ir

## Executive Summary

Since submitting the proposal, we have worked on the EEG data
preparation and graph-construction stages of the project. We conducted
experiments using the primary Healthy Brain Network (HBN) dataset and
also applied the processing and graph-construction pipeline to the
SFARI/OpenNeuro EEG dataset. The preliminary results from the two
datasets showed broadly similar patterns. We used the SFARI dataset as
an additional dataset to check the pipeline and examine whether the
initial findings were consistent across datasets.

The completed work includes EEG quality checks, frequency-band
processing, orthogonalized amplitude-envelope connectivity estimation,
construction of frequency-specific graphs, and preliminary graph
analysis. The available SFARI outputs include 33 participants, five
frequency-band graphs per participant, and 64 nodes per graph. Initial
statistical comparisons of graph measures did not remain significant
after false-discovery-rate correction. The next stage is to complete the
multiplex graph encoder, contrastive representation learning, and Deep
SVDD anomaly-scoring model, then evaluate the proposed method against
the planned baselines. The project has therefore made progress on its
data and graph-representation objectives, while model development and
final evaluation remain ongoing.

## Progress on Objectives

### Objective 1 --- Data and graph representation

**Status: Substantially completed.**

We inspected and processed resting-state EEG data from the primary HBN
dataset and also applied the pipeline to the SFARI/OpenNeuro dataset.
The preprocessing and quality-control workflow was used to prepare the
EEG recordings for connectivity analysis. Connectivity representations
were generated for five frequency bands: delta, theta, alpha, beta, and
gamma.

In the available SFARI outputs, 33 participants were retained. Each
participant was represented by five 64 × 64 adjacency matrices,
resulting in 165 participant-band graph views. Graph density was set to
approximately 15%, and graph-level and node-level summary files were
generated. HBN was also used in the project experiments; the detailed
HBN-specific numerical results are not included in the current summary
table because the corresponding output files are being consolidated
separately.

### Objective 2 --- Healthy-only learning pipeline

**Status: Partially completed.**

The data organization and preliminary analysis follow the
healthy-reference setting described in the proposal. Typically
developing participants are used to establish the reference, while ASD
participants are kept separate from the healthy reference data. The
graph-construction and feature-extraction components are available.

The main learning components are still in progress. In particular, the
multiplex graph neural-network encoder, graph contrastive pre-training,
and Deep SVDD anomaly-scoring objective have not yet been completed and
evaluated together as the proposed model. These are the main tasks for
the next stage.

### Objective 3 --- Baseline comparison

**Status: Partially completed.**

We have conducted preliminary statistical comparisons and graph-measure
analyses. In the available SFARI graph analysis, 20 graph-metric
comparisons were evaluated; none remained statistically significant
after false-discovery-rate correction. The planned evaluation of anomaly
scores using ROC-AUC, PR-AUC, and sensitivity at a 5% false-positive
rate has not yet been completed.

The planned comparisons---including a single-band model, a multiplex
model without contrastive pre-training, one-class SVM,
reconstruction-based scoring, and distance-based scoring---remain to be
implemented and evaluated.

### Objective 4 --- Ablation and analysis

**Status: Not yet completed.**

We have not yet completed controlled ablation experiments to measure the
contribution of multiplex integration, contrastive pre-training, and
individual frequency bands. These experiments will be carried out after
the main healthy-only model has been implemented and validated.

## Work Accomplished

### Dataset Preparation and Analysis

We established an EEG-to-graph processing workflow and used it in
experiments on both HBN, the primary dataset in the proposal, and
SFARI/OpenNeuro as an additional dataset. The two datasets were
processed and analyzed separately. The preliminary results were broadly
similar, but their participant-level measurements were not pooled
because the datasets have different recording configurations, channel
counts, and participant characteristics.

The currently available detailed output package is from the SFARI
analysis. It contains 33 participants: 9 ASD participants, 19 typically
developing participants in the training group, and 5 typically
developing participants in the test group. The report also records 835
ten-second EEG epochs. One participant was excluded during cleaning, and
three recording runs did not pass the quality checks.

### Implementation Details

The workflow uses Python and EEG/graph-analysis tools, including MNE,
NumPy/SciPy, and NetworkX. Frequency-specific connectivity is estimated
using orthogonalized amplitude-envelope correlation (AEC). Five
frequency bands are included: delta, theta, alpha, beta, and gamma.

For the available SFARI graph outputs, each participant is represented
by five undirected, weighted graphs with 64 EEG-channel nodes. The
adjacency matrices are sparsified to retain approximately the strongest
15% of connections. The resulting graph tensor has the dimensions
participant × frequency band × node × node (33 × 5 × 64 × 64).

We have also generated node-level and graph-level summaries. The
calculated measures include degree/strength-related measures, clustering
coefficient, betweenness, weighted global efficiency, and
connected-component information. Statistical comparisons with
multiple-comparison correction have also been performed.

### Preliminary Results

In the SFARI normative-score report, the mean Z-score for the held-out
TD group was 0.108 and its standard deviation was 1.117. The proportion
of feature scores outside the \|Z\| \> 2 range was 7.50% for the single
split and 10.16% in cross-validation for TD test participants. These
values are higher than the 4.55% expected under a standard normal
distribution and indicate that the calibration of the normative scores
needs further examination.

For the spectral deviation-count comparisons, none of the ten
ASD-versus-held-out-TD comparisons remained significant after
Benjamini--Hochberg correction. In the available SFARI graph-metric
analysis, none of the 20 comparisons remained significant after FDR
correction.

Experiments on HBN and SFARI showed broadly similar preliminary
patterns. However, the numerical results reported above are specifically
from the available SFARI outputs and should not be interpreted as HBN
measurements. The current findings are exploratory and do not establish
diagnostic performance.

### Preliminary Graph-Analysis Summary (SFARI outputs)

  ------------------------------------------------------------------------
  Item                                         Value Notes
  --------------------- ---------------------------- ---------------------
  Participants / graph                      33 / 165 33 participants × 5
  views                                              frequency bands

  Graph size                                 64 × 64 64 EEG-channel nodes
                                                     per band

  Graph density                    Approximately 15% Strongest connections
                                                     retained

  Spectral deviation           0 of 10 passed BH-FDR No corrected group
  contrasts                                          difference

  Graph-metric                    0 of 20 passed FDR No corrected
  comparisons                                        graph-metric
                                                     difference

  Held-out TD             7.50% single split; 10.16% Calibration requires
  extreme-score rate                              CV further assessment
  ------------------------------------------------------------------------

## Challenges Encountered and Resolutions

### Differences between datasets

HBN is the primary dataset specified in the proposal, and
SFARI/OpenNeuro has also been used for additional experiments and
pipeline checks. The datasets differ in recording configuration, channel
count, participant composition, and available metadata. We therefore
processed and analyzed them separately rather than combining their
participant-level measurements directly. This allowed us to examine
whether the pipeline produced broadly consistent preliminary patterns
while keeping dataset-specific results distinct.

### Sample size and calibration

The available SFARI analysis includes a relatively small ASD group and a
small held-out TD group. This limits statistical power and makes the
results more sensitive to individual participants. The held-out TD
extreme-score rate is also higher than the 4.55% expected under a
standard normal distribution. We will examine calibration plots,
participant-level stability, and the effect of individual observations
before drawing stronger conclusions.

### Remaining model development

The graph-construction stage is in place, but the proposed learning
framework requires additional implementation. The multiplex graph
encoder, contrastive learning objective, Deep SVDD scoring, baseline
comparisons, and ablation experiments remain to be completed. We will
first implement and validate the healthy-only model, then compare it
with the planned baselines and conduct the ablation experiments.

## References

\[1\] A. Ebadi et al., "Beyond homogeneity: charting the landscape of
heterogeneity in neurodevelopmental and psychiatric
electroencephalography," *Translational Psychiatry*, vol. 15, art. 223,
2025, doi: 10.1038/s41398-025-03441-0.

\[2\] L. Ruff et al., "Deep one-class classification," in *Proceedings
of the 35th International Conference on Machine Learning (ICML)*, PMLR,
vol. 80, 2018, pp. 4393--4402.

\[3\] C. Qiu, M. Kloft, S. Mandt, and M. Rudolph, "Raising the bar in
graph-level anomaly detection," in *Proceedings of the International
Joint Conference on Artificial Intelligence (IJCAI)*, 2022.

\[4\] Y. You et al., "Graph contrastive learning with augmentations," in
*Advances in Neural Information Processing Systems*, vol. 33, 2020.

\[5\] Y. Ren, Z. Xia, Y. Zhang, and Z. Jiao, "Brain-Shapelet: A
framework for capturing instantaneous abnormalities in brain activity
for autism spectrum disorder diagnosis," *IEEE Transactions on Neural
Systems and Rehabilitation Engineering*, vol. 33, 2025.

\[6\] N. Wang, D. Yao, L. Ma, and M. Liu, "Multi-site clustering and
nested feature extraction for identifying autism spectrum disorder with
resting-state fMRI," *Medical Image Analysis*, vol. 75, art. 102279,
2022.

## Student Signatures

**Armita Ashabyamin:**
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Alireza Arammehr:**
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Date:** December 23, 2026
