# On-Tree Oil Palm FFB Detection Dataset

## Dataset Description

This dataset supports research on on-tree oil palm
fresh fruit bunch detection and ripeness classification
using deep learning and Android edge inference.

## Classes

- Class 0: Unripe
- Class 1: Ripe

## Dataset Distribution

| Split | Images | Unripe boxes | Ripe boxes | Total boxes |
|---|---:|---:|---:|---:|
| train | 2850 | 6080 | 2817 | 8897 |
| val | 353 | 770 | 357 | 1127 |
| test | 354 | 759 | 350 | 1109 |

## Annotation Format

YOLO object detection format:

`class_id x_center y_center width height`

Bounding box coordinates are normalized to the
range 0–1.

## Model Evaluation

The dataset is associated with comparative evaluation
of six deep learning architectures:

- YOLOv8n
- YOLO11n
- CenterNet-ResNet18
- EfficientDet-Lite0
- MobileNetV4-SSDLite
- RF-DETR Nano

## Funding

This research forms part of a two-year research project
supported by the Indonesian Oil Palm Plantation Fund
Management Agency (BPDP) through the Oil Palm
Research Grant Program.

## Release Status

Dataset release is under preparation.
Public accessibility and usage permissions must be
verified before publication.

## Data Integrity

Dataset inventory and annotation validation results
are recorded in dataset_summary.json.

## Citation

The final dataset citation and DOI will be added
after the research dataset is formally published.
