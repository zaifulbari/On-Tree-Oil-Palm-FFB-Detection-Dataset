# Annotation Format

## Classes

| Class ID | Class |
|---|---|
| 0 | Unripe |
| 1 | Ripe |

## Bounding Boxes

Each annotation is a text file containing one object
per line:

`class_id x_center y_center width height`

All four coordinates are normalized between 0 and 1.

## Dataset Split

| Split | Images | Boxes |
|---|---:|---:|
| Train | 2850 | 8897 |
| Validation | 353 | 1127 |
| Test | 354 | 1109 |

## Dataset Status

The dataset comprises 3,557 images and 11,133
annotated objects.

Image files and label files are not included in
this documentation package.

Public dataset release remains subject to
applicable funding, institutional, and field-partner
permissions.

## Research Context

The shared held-out test split contains 354 images
and 1,109 annotated objects.

These data support the comparative evaluation
of six deep learning architectures for on-tree
oil palm fresh fruit bunch detection.
