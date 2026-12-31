# Dataset Card — OP-FFB-3427 v2.0

Version: **2.0** (lineage-aware allocation). Intended domain: visual object detection of on-tree oil palm FFB maturity. Format: YOLO normalized bounding boxes, two class IDs (0 Unripe; 1 Ripe). The source collection and acquisition protocol, dates, locations, original capture IDs, and source-family identifiers require documentation from the research team; they are not inferred from image appearance.

## Composition

| Split | Images | Unripe objects | Ripe objects | Total objects |
|---|---:|---:|---:|---:|
| train | 2,852 | 6,006 | 2,823 | 8,829 |
| val | 290 | 614 | 289 | 903 |
| test | 285 | 608 | 296 | 904 |
| all | 3,427 | 7,228 | 3,408 | 10,636 |

There are 3,427 nonempty paired annotations, 7,228 unripe objects, and 3,408 ripe objects. More than one class can appear in a single image.

## Version and allocation methodology

Version 1.0 is preserved. Version 2.0 is a separately constructed copy. The construction used seed 42 and group-level heuristic allocation, with a proposed tolerance of 0.02 absolute share (2 percentage points) for image count, positive images per class, and objects per class. All 15 reported balance metrics passed. The original split-proportion target was retained. 664 existing manual decisions were preserved without new adjudications: L01 454, L02 28, L03 70 and L05 112. L01 confirmed same-capture lineage, L02 probable augmentation and L03 same acquisition/scene were co-located; 1,161 Group B within-split strong/moderate candidates were also co-located as a precaution, not relabeled as confirmed lineage. The resulting allocation has 2,037 groups, maximum group size 58.

Group C/D insufficient-support candidates were soft allocation risks, not hard links. The 103,087 unexamined retrieval leads were measured but were not treated as confirmed links. This is a heuristic with no claim of global optimum.

## Cross-split evidence (pair counts, not independent source families)

| Evidence stratum | Pair count | v1.0 cross-split | v2.0 cross-split | v1.0 train-test | v2.0 train-test |
|---|---:|---:|---:|---:|---:|
| CONFIRMED_L01 | 454 | 452 | 0 | 201 | 0 |
| PRECAUTIONARY_L02_L03 | 98 | 98 | 0 | 38 | 0 |
| PRECAUTIONARY_GROUP_B | 1,161 | 0 | 0 | 0 | 0 |
| SOFT_GEOMETRIC_RISK | 2,844 | 1,361 | 304 | 700 | 105 |
| PRESERVE_NON_LINK_DECISION | 112 | 112 | 34 | 49 | 1 |
| EXACT_ENCODED_IMAGE_HASH_STAR_EDGES | 0 | 0 | 0 | 0 | 0 |
| UNEXAMINED_RETRIEVAL_LEADS | 103,087 | 56,616 | 24,386 | 26,839 | 11,746 |

The counts for the 4,669 geometrically examined pairs are derived from pair-level records. The unexamined-lead aggregates are carried forward from the G construction report; those individual lead rows are not included in the public documentation. L05 is non-link evidence and its remaining cross-split count is not evidence of leakage.

## Integrity and reproducibility

Construction report SHA-256: `9455f67fa0e6c1f56968d063d46e27afafff9ee5cc8c7d01caa188f9256b56f0`. The construction reported 20 checks passed. The local packaging stage independently verifies the frozen split assignments, exact file population, matching image/annotation bytes, class mapping and consistency of the frozen label-count records. See the split manifest and data checksums. Raw reviewer notes, reviewer identity, original local paths and adjudication histories are not included in the public repository; the full report is retained separately.

## Intended use and limitations

Intended research use: research on on-tree FFB maturity detection, computer vision methods and reproducible dataset analysis. Neither annotation semantics nor individual image decoding were independently re-audited by this stage. Source-family identification is incomplete; the 2,037 allocation groups are not proven independent capture families. The 304 weak geometric cross-split pairs and 24,386 unexamined cross-split leads remain unresolved risks (not counts of confirmed leaks). Of these strata, 105 and 11,746, respectively, span train and test. Five provenance requirements and 12 prior execution requirements remain unchanged; training and evaluation remain separately gated; creation of a release archive does not itself establish a public release. Image-domain biases, environmental coverage, acquisition conditions and population representativeness have not been independently established. External validation and performance claims require a separately approved protocol.

## Rights and citation

The research team declares that it owns all dataset images and has full
redistribution rights; it has approved CC BY 4.0 for the images and annotations.
This is a team declaration, not an independent legal or provenance determination.
See [LICENSE](LICENSE) and [ATTRIBUTION.md](ATTRIBUTION.md).
The creators are Zaiful Bahri, Joko Risanto, Haji Gussyafri and Aulia Septielvira
(annotation contribution). No release date or DOI is asserted until one exists.
