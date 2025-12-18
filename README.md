
# GAN Meets GNN: Brain Tumor Segmentation in MRI

## Overview
This repository contains a Master's-level academic project that proposes and implements a **hybrid deep learning architecture for brain tumor segmentation** from MRI images. The system integrates:

- **Convolutional Neural Networks (CNNs)** for pixel-level semantic segmentation,
- **Graph Neural Networks (GNNs)** to enforce global spatial and structural consistency,
- **Generative Adversarial Networks (GANs)** to improve boundary realism and segmentation quality.

The project is motivated by the limitations of CNN-only models, such as spatial incoherence, fragmented tumor regions, and imprecise boundaries.

---

## Problem Statement
Accurate brain tumor segmentation is essential for diagnosis, treatment planning, and disease monitoring. While CNN-based architectures like U-Net are effective, they:
- lack explicit modeling of long-range spatial dependencies,
- often produce noisy or disconnected tumor regions,
- struggle with sharp and anatomically plausible boundaries.

This project addresses these challenges by incorporating **graph-based reasoning** and **adversarial learning** into the segmentation pipeline.

---

## Dataset
- **BraTS 2020 – Brain Tumor Segmentation Challenge**
- Multi-modal MRI scans: T1, T1ce, T2, FLAIR
- Expert-annotated pixel-wise ground truth tumor masks

---

## System Architecture

### High-Level Pipeline
```
MRI Volumes (BraTS)
        ↓
Preprocessing & Augmentation
        ↓
U-Net (CNN Segmentation)
        ↓
Initial Segmentation Mask
        ↓
Graph Construction (Mask → Graph)
        ↓
GNN Refinement (Spatial Consistency)
        ↓
GAN-based Boundary Enhancement
        ↓
Final Tumor Segmentation
```

---

### 1. Preprocessing
- Intensity normalization
- Resizing and resampling
- Data augmentation (rotation, flipping)
- Noise reduction and skull stripping (optional)

---

### 2. CNN Segmentation (U-Net)
- Encoder–decoder architecture with skip connections
- Loss functions:
  - Dice Loss
  - Categorical Cross-Entropy
- Optimizer: Adam
- Output: Initial tumor segmentation masks

---

### 3. Graph Construction
- Segmentation masks are converted into graphs
- **Nodes**: pixels (current implementation)
- **Edges**: spatial adjacency (4-neighborhood)
- Graphs built using NetworkX

> Note: The project report proposes region- or superpixel-based graphs with richer node features (intensity, texture, spatial coordinates). The current pixel-level graph is simpler but computationally expensive.

---

### 4. Graph Neural Network (GNN)
- GCN-style layers (`GCNConv`)
- Message passing improves:
  - spatial coherence
  - structural consistency
  - reduction of fragmented predictions

> Limitation: GNN models are instantiated dynamically during training, which is inefficient and should be refactored.

---

### 5. GAN-based Boundary Refinement
- **Generator**: refines segmentation masks
- **Discriminator**: distinguishes real vs generated masks
- Losses:
  - Adversarial loss (Binary Cross-Entropy)
  - Structural loss using GNN embeddings

The GAN encourages sharper boundaries and more realistic tumor shapes.

---

## Training Strategy
1. Train U-Net for baseline segmentation
2. Integrate GNN-based refinement
3. Apply GAN adversarial training for boundary enhancement
4. Optimize combined objective:
   - Segmentation loss
   - Adversarial loss
   - Graph consistency loss

---

## Evaluation Metrics
- Dice Coefficient
- Intersection over Union (IoU)

These metrics are standard for medical image segmentation.

---

## Project Structure
```
├── GAN_meet_GNN.ipynb     # Main implementation notebook
├── ASE_Report.pdf        # Detailed project report
├── README.md             # Project documentation
```

---

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- scikit-image
- nibabel
- NetworkX
- scikit-learn

> GNN layers may require additional libraries such as **Spektral**.

---

## Known Limitations
- Pixel-level graphs are computationally expensive
- GNN loss computation is inefficient
- Minimal node features
- GCN dependency not explicitly handled in environment setup

---

## Future Work
- Superpixel or region-based graph construction
- Rich node features (CNN embeddings, texture, intensity)
- End-to-end unified training
- 3D volumetric GNNs
- Ablation studies (CNN vs CNN+GNN vs CNN+GNN+GAN)

---

## How to Run
1. Install dependencies (see below)
2. Download BraTS 2020 dataset
3. Update dataset paths in the notebook
4. Run `GAN_meet_GNN.ipynb`

---

## Example Requirements
```
tensorflow
numpy
opencv-python
scikit-image
scikit-learn
nibabel
networkx
spektral
```

---

## Conclusion
This project demonstrates a multi-paradigm deep learning approach to brain tumor segmentation by combining CNNs, GNNs, and GANs. The architecture highlights a promising direction for achieving spatially coherent, structurally consistent, and visually realistic medical image segmentations.
