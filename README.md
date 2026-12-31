# OP-FFB-3427: Lineage-Aware On-Tree Oil Palm Fresh Fruit Bunch Maturity Detection Dataset

**Version 2.0** | YOLO object detection dataset | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Zaiful Bahri · Joko Risanto · Haji Gussyafri · Aulia Septielvira (annotation contribution)

## Download

After the research team publishes the versioned release, open [GitHub Releases](https://github.com/zaifulbari/On-Tree-Oil-Palm-FFB-Detection-Dataset/releases),
download `OP-FFB-3427-v2.0.zip` and its SHA-256 file, check the archive hash, and extract the ZIP.
If that asset is not visible, the release is not yet public. The ZIP root contains
the images, labels, configuration and accompanying documentation. The repository
itself is intended to host lightweight documentation rather than duplicated image binaries.

## Dataset at a glance

| Split | Images | Unripe objects | Ripe objects | Total objects |
|---|---:|---:|---:|---:|
| train | 2,852 | 6,006 | 2,823 | 8,829 |
| val | 290 | 614 | 289 | 903 |
| test | 285 | 608 | 296 | 904 |
| all | 3,427 | 7,228 | 3,408 | 10,636 |

Class IDs: `0 = Unripe`, `1 = Ripe`. Each image has one text annotation file. Positive-image counts are available in `dataset_statistics.csv`; the two class-positive counts overlap for mixed-class images.

## Dataset structure

```text
OP-FFB-3427-v2.0/
  images/
    train/
    val/
    test/
  labels/
    train/
    val/
    test/
  data.yaml
```

`data.yaml` describes the local dataset layout; the repository documentation and downloadable dataset archive are separate. No DOI or model performance is claimed.

## What changed from v1.0?

All 3,427 image-label pairs and 10,636 annotated objects were retained with identical encoded image and label bytes as verified by the construction process. Split counts changed from 2,850/291/286 to 2,852/290/285. 1,047 individual image assignments changed. The 2,037 allocation groups keep confirmed lineage and precautionary relations indivisible. Known L01 links spanning splits declined from 452 to zero; L02/L03 links from 98 to zero. Weak and unexamined retrieval candidates retain residual risk.

## Documentation

- [Dataset card](DATASET_CARD.md): composition, methodology and limitations.
- [Statistics](dataset_statistics.csv) and [cross-split evidence](cross_split_evidence_summary.csv).
- [Split manifest](split_manifest.csv) and [data checksums](DATA_SHA256SUMS.txt).
- [License](LICENSE), [attribution](ATTRIBUTION.md), and [citation metadata](CITATION.cff).
- [Data access and rights](DATA_ACCESS_AND_RIGHTS.md) and [changelog](CHANGELOG.md).
- [Documentation checksums](SHA256SUMS.txt).

## Use and limitations

The dataset images and annotations are offered under CC BY 4.0. Cite all four
creators, link the license, and indicate any modifications as required by the license.

The allocation removes all known confirmed L01 cross-split links and co-locates
L02/L03 and Group B precautionary links. It does **not** establish that the dataset
is leakage-free or that the held-out images originate from fully independent capture
families. Remaining weak geometric evidence and unexamined retrieval leads are documented
in the dataset card. Results from the original v1.0 split cannot be reported as results
for v2.0. Training, evaluation and external validation require a separately approved protocol.
