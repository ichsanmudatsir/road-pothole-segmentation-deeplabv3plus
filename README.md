# Road Pothole Segmentation Using Modified DeepLabV3+

## Overview

This repository presents a semantic segmentation approach for road pothole detection using a modified DeepLabV3+ architecture. The model is designed to improve segmentation accuracy under challenging real-world road conditions, including varying illumination, surface noise, and irregular pothole shapes.

The implementation focuses on the core experimental pipeline and qualitative evaluation of segmentation results using deep learning–based computer vision techniques.

---

## Methodology

The proposed model is based on the DeepLabV3+ architecture with a lightweight backbone and enhanced feature representation using multiple attention mechanisms. These modules improve spatial awareness and boundary refinement during pothole segmentation.

Key characteristics:
- Architecture: DeepLabV3+
- Backbone: Lightweight CNN (e.g., ResNet-18)
- Attention mechanisms: CBAM, SE, ECA, and Feature Cross Attention
- Input: Road surface images
- Output: Binary pothole segmentation mask
- Framework: PyTorch

---

## Dataset

This project uses a **private road pothole image dataset collected by the author**.

The dataset consists of **374 road surface images** captured in real-world urban environments in **Makassar, Indonesia**. Each image is manually annotated to generate pixel-level segmentation masks for pothole detection.

Due to privacy and data ownership considerations, the dataset is not publicly released. Please refer to the `data/README.md` file for additional information regarding dataset access.

---

## Implementation Notes

- The implementation is provided as a **single Jupyter Notebook** focusing on the main experimental workflow.
- The notebook covers preprocessing, model construction, training, evaluation, and visualization.
- This repository is intended for **research demonstration and experimental analysis**, rather than production deployment.

Main notebook:
