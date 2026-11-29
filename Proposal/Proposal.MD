# Graph Mining Course Project Proposal

**Submission Date:** [1405.08.30]  
**Course:** Graph Mining [4051]  
**Instructor:** [Dr. Zeinab Maleki]  

## Student Information
- **Student Name(s):** [Reza Abdollahi, Morteza Najafi]  
- **Student ID(s):** [40401145, 40502125]  
- **Email(s):** [abddollahi@gmail.com]  

## Project Title
["DUAL-BRANCH POLSAR IMAGE CLASSIFICATION BASED ON GNN AND Distant Neighbors"]

## Abstract
[PolSAR image classification is challenging because accurate annotation is time-consuming and requires domain expertise, resulting in scarce labeled data. This work proposes a dual-branch framework that jointly exploits graph neural networks (GNNs) and convolutional neural networks (CNNs) to enrich feature learning under limited supervision. One branch constructs a superpixel-based graph, where nodes represent superpixels and edges encode special and feature similarity; a GNN performs message passing to learn polarimetric representations at the superpixel level. The second branch operates on individual pixels using a CNN to capture fine-grained polarimetric and spatial features. Expected outcomes include improved PolSAR classification accuracy with few labels, more discriminative and robust representations, and better preservation of region boundaries and spatial consistency.]

## Problem and Motivation
[The central research question of this work is how to achieve reliable PolSAR image classification under extremely scarce labeled data, and whether a dual-branch architecture that couples convolutional neural networks (CNNs) with graph neural networks (GNNs) can exploit the complementary strengths of pixel-level regularity and superpixel-level relational structure to close the performance gap left by limited supervision. This question is important in graph mining because remote sensing images are not naturally graphs; however, constructing a superpixel graph transforms a regular image into an irregular relational structure where graph mining techniques become directly applicable. A CNN sliding window observes only spatial neighborhoods—essentially a graph in which each node connects solely to its immediate spatial neighbors—whereas a GNN over superpixels enables multi-hop message passing across homogeneous regions, allowing the model to aggregate context beyond the local kernel. Real-world PolSAR applications include agricultural monitoring, wetland mapping, and urban land-cover analysis, commonly evaluated on benchmark datasets such as Flevoland (NASA/JPL AIRSAR), Oberpfaffenhofen (E-SAR), San Francisco. The expected outcome is that fusing pixel-level CNN features with superpixel-level GNN representations yields acceptable classification accuracy even when only 1% of samples are labeled, while preserving region boundaries and spatial consistency.]

## Objectives
[State 3-4 specific, measurable objectives in bullet points.]  
- Objective 1: [Graph construction and structural analysis: Build superpixel-based attributed graphs from Flevoland dataset and quantify structural properties including number of nodes and edges, average degree, clustering coefficient.]  
- Objective 2: [Implement and compare dual-branch vs. single-branch models: Implement the proposed dual-branch GNN+CNN framework and compare it against CNN-only and GNN-only baselines under identical 1% labeled-data splits.]  
- Objective 3: [reporting Overall Accuracy (OA), Average Accuracy (AA), and Kappa coefficient.]  

## Related Work
[Key resources include Wang et al. [1], who proposed DB-GC, a dual-branch PolSAR classifier combining a superpixel-level GraphMAE branch with a CNN pixel branch, achieving 98.40% OA using only 1% labeled pixels on Flevoland. Bi et al. [2] tackled label scarcity and speckle noise via 3D-DWT multi-scale features and MRF-based spatial smoothing. Our project builds directly on [1] by adopting the dual-branch GNN+CNN architecture and GraphMAE-based superpixel representation learning, while extending label-efficiency and graph-mining analysis. It builds on [2] by using its 3D-DWT feature extraction to obtain speckle-robust node representations, and replaces [2]’s MRF-based spatial smoothing with multi-hop message passing over SLIC-generated superpixel graphs. To construct a single graph that captures both local spatial context and long-range semantic relationships, we adopt the k-Extended Region Adjacency Graph (k-ERAG) formulation[3] In this construction, each superpixel node is connected to its spatially adjacent regions as well as to its k most similar regions in the 3D-DWT feature space, forming a unified graph for subsequent GNN message passing.]

## Proposed Methodology
[1.	Speckle-Robust Feature Extraction: Following Bi et al. [2], we compute the channel-wise consistent feature set from the PolSAR coherency matrix and apply a 3D discrete wavelet transform (3D-DWT) to extract multi-scale, speckle-robust features at each pixel. These features serve as the basis for both graph node representations and pixel-level learning.
2.	k-ERAG Graph Construction: We segment the image into superpixels using SLIC. Each superpixel becomes a node whose feature is the mean 3D-DWT feature of its pixels. To capture both local and non-local relationships, we construct a single k-Extended Region Adjacency Graph (k-ERAG). Each node is connected to (i) spatially adjacent superpixels (region adjacency) and (ii) its k most similar superpixels in 3D-DWT feature space, regardless of spatial distance. The union of these edge sets yields one unified graph for message passing.
3.	Dual-Branch Representation Learning: The graph feeds a GNN superpixel branch. Multi-hop message passing over the k-ERAG propagates information across local and non-local neighbors. In parallel, a CNN pixel branch learns fine-grained local features from pixel-centered patches to preserve boundaries within superpixels.
]  

### Dataset(s)
[Flevoland 15-class dataset) 750 × 1024, undirected.]

### Techniques and Algorithms
- [Technique 1: dual branch CNN+GNN.]  
- [Technique 2: SLIC.]
- [Technique 2: Clustering using similarity-based methods.]

### Evaluation Plan
[OA, AA]

## Challenges and Resources
[A major contemporary challenge is the scarcity of training data—stemming from the time-consuming and tedious nature of the data collection/labeling process—compounded by the wide range of potential classification categories. To address this, efforts are made to enrich the system, either by enhancing the network architecture itself or by augmenting the available data. Another challenge is "speckle noise," the impact of which can be mitigated through the use of convolutional neural networks (CNNs).
Furthermore, the ability to apply a trained network to the same classes across different datasets presents an additional challenge; employing appropriate features and designing an effective network architecture can serve as a suitable approach to overcoming this issue.
]

## References
[[1] Y. Wang et al., “Dual-branch PolSAR image classification based on GraphMAE and local feature extraction,” in Proc. IGARSS, 2024.

[2] H. Bi et al., “Polarimetric SAR image semantic segmentation with 3D discrete wavelet transform and Markov random field,” IEEE Trans. Image Process., vol. 29, pp. 6601–6614, 2020.
[3] A. Elmoataz, X. Desquesnes, and M. Toutain, "On the game p-Laplacian on weighted graphs with applications in image processing and data clustering," European Journal of Applied Mathematics, vol. 28, no. 6, pp. 1056–1087, 2017.
]

---

**Submission Instructions:**  
- Limit to 2 pages (excluding references), single-spaced, 11-12 pt font.  
- Include figures if helpful (e.g., sample graph).  
- Submit PDF in Github by [due date].  

**Student Signature(s):** [Reza Abdollahi, Morteza Najafi]  
[1405.08.29]
