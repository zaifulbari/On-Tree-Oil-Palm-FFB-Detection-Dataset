# On-Tree Oil Palm Fresh Fruit Bunch Detection Dataset

## Overview

This repository documents a research dataset and experimental framework for automated on-tree oil palm fresh fruit bunch (FFB) detection and ripeness classification using deep learning models deployed on Android devices.

The research focuses on detecting two ripeness categories directly from field images and evaluating the trade-offs among detection accuracy, inference latency, model size, and memory consumption.

## Research Objectives

- Develop an image-based detection system for oil palm fresh fruit bunches.
- Classify detected bunches into Ripe and Unripe categories.
- Evaluate six deep learning architectures using a common held-out test dataset.
- Assess inference performance on Android devices.
- Support reproducible research in edge artificial intelligence for precision agriculture.

## Object Classes

| Class ID | Class Name | Description |
|---|---|---|
| 0 | Unripe | Oil palm fresh fruit bunch classified as unripe |
| 1 | Ripe | Oil palm fresh fruit bunch classified as ripe |

## Dataset Information

The comparative model evaluation uses a common held-out test set comprising:

- **Test images:** 354
- **Annotated test objects:** 1,109
- **Annotation type:** Object-detection bounding boxes
- **Evaluation classes:** Unripe and Ripe

The complete dataset inventory, partition details, image acquisition procedures, and annotation metadata will be documented alongside the released dataset files.

## Evaluated Deep Learning Models

Six architectures are investigated:

1. YOLOv8n
2. YOLO11n
3. CenterNet–ResNet18
4. EfficientDet-Lite0
5. MobileNetV4–SSDLite
6. RF-DETR Nano

Model performance is evaluated using mAP@0.50, mAP@0.75, mAP@0.50:0.95, inference latency, frames per second (FPS), model size, and peak proportional set size (PSS).

## Deployment

The research evaluates twelve deployment configurations using FP32 and reduced-precision model formats.

The experimental framework includes TensorFlow Lite and ONNX Runtime models, depending on architecture compatibility.

## Repository Contents

The planned repository organization includes:

- `dataset/` — Image datasets and bounding box annotations.
- `models/` — Trained and exported model artifacts.
- `evaluation/` — Model evaluation and analysis scripts.
- `android_benchmarks/` — Android inference benchmarking results.
- `figures/` — Research figures and visualizations.

**Release status:** Dataset files and research artifacts are being prepared for repository deposit. Their presence and accessibility should be verified before this repository is cited as a public data release.

## Funding

This research forms part of a two-year research project supported by the Indonesian Oil Palm Plantation Fund Management Agency (BPDP) through the Oil Palm Research Grant Program.

The authors acknowledge the administrative and institutional support provided by the Institute for Research and Community Service (LPPM), Universitas Riau.

## Data Access and Usage

The availability of image data, annotations, model weights, evaluation scripts, and Android benchmark logs is subject to applicable grant agreements, institutional policies, and permissions from field partners.

Materials will be shared only after verification of ownership, release authorization, and applicable usage conditions.

## Citation

A formal citation for the associated research publication and dataset archive will be provided when the relevant bibliographic information and repository identifiers are available.

## Contact

For research inquiries and data access requests, please contact the corresponding author through the associated research publication.


