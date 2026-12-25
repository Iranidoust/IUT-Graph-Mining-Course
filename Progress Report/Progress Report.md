# Graph Mining Course Project Progress Report 

**Submission Date:** 25/12/2026
**Course:** Graph Mining [4051]  
**Instructor:** [Dr. Zeinab Maleki]  
**Project Title:** Neuro-Symbolic Graph Neural Networks: Enhancing Imbalanced Node Classification via Rule-Based Feature Augmentation and Semantic Graph Rewiring  
**Code Repository:** [GitHub Repository](https://github.com/HosseinKarimy/GraphMiningProject/)

## Student Information
- **Student Name(s):** Hossein Ghorbani , Hossein Karimy Moghaddam
- **Student ID(s):** 40411654,40412294 
- **Email(s):** h.ghorbanikahrizsangi@ec.iut.ac.ir , h.karimy@ec.iut.ac.ir

## Executive Summary

Since the proposal, significant progress has been made toward developing a neuro-symbolic approach for graph-based node classification. First, the REFUEL framework was implemented and evaluated on the Elliptic dataset to establish a baseline for subsequent comparisons. The dataset was divided into training and testing subsets using a 70:30 split. Two feature representations were prepared: continuous features and discretized features obtained through entropy-based discretization. Several experiments were conducted to investigate the effects of feature representation, unlabeled neighbor nodes, and the number of training epochs on model performance. The preliminary results showed that discretized features achieved better overall performance than continuous features under the tested configurations, while including unlabeled neighbors resulted in only marginal improvements. In parallel, RACER was applied to the dataset to extract classification rules, which were subsequently saved for reuse in the proposed architecture. This step establishes the foundation for replacing the Random Forest-based rule extraction component of REFUEL with RACER. Overall, the work remains aligned with the original project objectives. The next phase will focus on integrating the extracted RACER rules with the Graph Attention Network (GAT), followed by systematic experiments and comparisons against the REFUEL baseline.

## Progress on Objectives

### Objective 1: Implementation and Reproduction of the REFUEL Framework
The first objective was to implement the REFUEL framework as a baseline for neuro-symbolic node classification. The framework was implemented and evaluated using the Elliptic dataset. The dataset was divided into training and testing subsets using a 70:30 split, resulting in 32,594 training nodes and 13,970 test nodes. Two feature representations were prepared to investigate their impact on model performance: continuous features and entropy-based discretized features. Initial experiments were conducted under different configurations, including the presence or absence of unlabeled neighboring nodes and different numbers of training epochs. The best preliminary result was obtained using discretized features without unlabeled neighbors after 300 epochs, achieving 98.35% accuracy and 95.15% macro-F1. These experiments established a baseline and provided insights into the influence of feature representation and graph context on REFUEL performance.
![Overall architecture of the REFUEL framework, illustrating rule extraction, rule refinement, rule-based feature representation, and GAT-based node classification.](Screenshot.jpg)
*Figure 1. Overall architecture of the REFUEL framework, illustrating rule extraction, rule refinement, rule-based feature representation, and GAT-based node classification.*




### Objective 2: Extraction and Preparation of RACER Rules for Feature Augmentation

The second objective was to employ RACER as an alternative rule extraction method to generate interpretable knowledge for feature augmentation. RACER was applied to the dataset to extract classification rules, and the resulting rules were saved for subsequent use in the proposed architecture. This step is important because it separates rule extraction from the GAT training process and allows the extracted rules to be reused without repeating the extraction procedure. The extracted rules will serve as the basis for constructing rule-based feature representations. This objective has been partially completed, as rule extraction and storage have been accomplished, while their integration into the feature augmentation pipeline remains to be implemented.

### Objective 3: Integration of RACER-based Feature Augmentation with GAT and Evaluation

The third objective is to integrate RACER-derived rule representations with the original node features and use the augmented features as input to a Graph Attention Network (GAT). The main purpose is to investigate whether RACER-based feature augmentation can improve node classification performance compared with the REFUEL baseline. The initial implementation and evaluation of REFUEL provide a reference point for this comparison. However, the complete RACER-GAT integration and its experimental evaluation are still in progress. The next stage will focus on constructing rule-based feature vectors, combining them with the original node features, and evaluating the resulting architecture using Accuracy, Macro-F1, and other class-sensitive metrics. This objective remains aligned with the original project goal of improving node classification through rule-based feature augmentation.
![future work](Screenshot2.jpg)

*Figure 2. Feature works.*

## Work Accomplished

### Dataset Preparation and Analysis
The Elliptic dataset was selected to evaluate node classification methods in an imbalanced graph setting. The dataset contains transaction nodes, their associated feature vectors, class labels, and relationships between transactions. The labeled data were divided into training and test sets using a 70:30 split, resulting in 32,594 training nodes and 13,970 test nodes. Each transaction was represented by 166 features, and the original labels were mapped to binary class labels.

A data preprocessing and graph construction pipeline was developed to prepare the dataset for graph neural network experiments. The pipeline handles feature and label loading, transaction ID mapping, edge list processing, and the construction of a graph using the Deep Graph Library (DGL). Self-loops were added to the graph to allow each node to retain its own information during message passing.

Two feature representations were considered: continuous features and discretized features. In addition, two graph configurations were investigated: one containing only labeled nodes and another incorporating additional unlabeled neighboring nodes. The latter configuration allows unlabeled nodes to participate in message passing while excluding them from the training and test masks.
### Implementation Details
The REFUEL framework was implemented as the baseline for the proposed research. Its rule extraction component uses a Random Forest-based procedure to generate decision rules from training data. The extracted rules are subsequently refined, and each node is represented through a rule-based feature vector indicating its relationship with the selected rules.

The rule-based representations are integrated with the original node features and supplied to a Graph Attention Network (GAT). Specifically, a linear attention layer transforms the rule vectors into a lower-dimensional representation. This representation is concatenated with the original node features before being processed by the GAT layers. The implemented architecture uses four attention heads in the first GAT layer, followed by a second attention layer. A Random Forest classifier with 100 estimators is then applied to the resulting node representations for final classification.

The implementation was developed using Python, PyTorch, DGL, and Scikit-learn. Several experiments were conducted by varying the feature representation, the inclusion of unlabeled neighboring nodes, and the number of training epochs (100 and 300).

Among the evaluated configurations, the discretized-feature setting without additional unlabeled neighbors and with 300 epochs achieved the best preliminary performance, with 98.35% accuracy, 95.15% macro-F1, and 91.22% F1-score for the minority class. The results also indicated that discretized features provided a modest improvement over continuous features in the tested configuration, whereas adding unlabeled neighboring nodes resulted in only marginal changes.

In parallel, the RACER algorithm was applied to extract classification rules from the Elliptic data. The extracted rules were saved for subsequent experiments. This provides the foundation for the next development stage, which will integrate RACER-derived rule representations into the existing feature augmentation pipeline and evaluate their contribution to GAT-based node classification.

The codebase builds upon reference implementations of REFUEL and RACER, adapted and extended for our experimental pipeline, and is available in our project repository ([GitHub](https://github.com/HosseinKarimy/GraphMiningProject/)).

### Preliminary Results

The table compares the overall performance of REFUEL across five experimental configurations, considering feature representation, the inclusion of unlabeled neighbors, and the number of training epochs. Configuration E1 achieved the best results, with an accuracy of 98.35% and a Macro-F1 score of 95.15%.

**Table 1. Overall Performance of REFUEL under Different Experimental Configurations**

| Experiment | Feature Type | Unlabeled Neighbors | Epochs | Accuracy (%) | Macro-F1 (%) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| E1 | Discretized | No | 300 | 98.35 | 95.15 |
| E2 | Continuous | No | 300 | 98.22 | 94.81 |
| E3 | Continuous | Yes | 300 | 98.22 | 94.85 |
| E4 | Discretized | Yes | 100 | 97.89 | 93.61 |
| E5 | Discretized | Yes | 300 | 98.20 | 94.71 |

The table presents the Precision, Recall, and F1-score of each class under the best-performing configuration (E1). The model achieved an F1-score of 91.22% for the minority class (Class 0) and 99.09% for the majority class (Class 1), indicating its ability to identify both classes despite the imbalanced class distribution.

**Table 2. Class-wise Performance of the Best Configuration**

| Class | Precision (%) | Recall (%) | F1-score (%) |
| :--- | :---: | :---: | :---: |
| Class 0 (Minority) | 94.71 | 87.98 | 91.22 |
| Class 1 (Majority) | 98.71 | 99.47 | 99.09 |
| Macro Average | — | — | 95.15 |
| Weighted Average | — | — | 98.32 |

The figure presents the Precision, Recall, and F1-score for both classes (Class 0 and Class 1) under the best REFUEL configuration (E1). The results show stronger performance on the majority class, while the model also achieves a relatively high F1-score of 91.22% on the minority class.

![Class-wise precision, recall, and F1-score of the best REFUEL configuration.](class_performance.png)

*Figure 3. Class-wise precision, recall, and F1-score of the best REFUEL configuration.*


## Challenges Encountered and Resolutions

- **Challenge 1: Computational Complexity and Execution Time of RACER**

  **Resolution:** One of the main challenges was the high computational cost of the RACER algorithm, particularly during the rule-learning process on the Elliptic dataset. Its execution time was considerably high when processing the entire training dataset at once. To address this issue, the training data were divided into two separate subsets, and RACER was executed on each subset independently. This modification reduced the computational burden of individual executions and made the rule extraction process more manageable. However, processing the subsets separately may result in a slight reduction in classification accuracy compared with training on the complete dataset. Therefore, this approach represents a trade-off between computational efficiency and predictive performance.

- **Challenge 2: Hardware Requirements of the REFUEL Framework**

  **Resolution:** Another challenge was the computational resources required to train the REFUEL framework, particularly its GAT component. Running a large number of training epochs placed considerable pressure on the available hardware and increased execution time. To mitigate this issue, the number of training epochs was reduced in some experiments. This adjustment made the experiments more feasible under the available hardware constraints while allowing the main implementation and evaluation procedures to continue. Nevertheless, the effect of reducing the number of epochs on model convergence and classification performance remains an important consideration for subsequent experiments.


## References
- Markwald, M., & Demidova, E. (2024). REFUEL: rule extraction for imbalanced neural node classification. Machine Learning, Springer.
- Basiri, J., Taghiyareh, F., & Faili, H. (2017). RACER: accurate and efficient classification based on rule aggregation approach. Neural Computing and Applications, 29, 93-104.
- Wang, Z., et al. (2021). Relaxed Graph Convolutional Networks.
- Zhao, J., et al. (2021). GraphSMOTE: Imbalanced Node Classification on Graphs with Directed Graphs. WSDM.
- Weber, M., et al. (2019). Anti-Money Laundering in Bitcoin: Experimenting with Graph Convolutional Networks for Financial Forensics. KDD.

**Student Signature(s):** Hossein Ghorbani , Hossein Karimy Moghaddam
25/12/2026
