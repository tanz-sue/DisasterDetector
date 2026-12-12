# DisasterSense — Day 3: Multi-Scene Preprocessing & Research Dataset Development

## Objective

Develop and validate a reproducible, scalable preprocessing pipeline for paired pre-disaster and post-disaster satellite imagery, extracting building-level image crops for damage classification and establishing a dataset strategy for future model development.

## Research Question

Does combining pre-disaster and post-disaster satellite imagery improve building damage classification compared with using post-disaster imagery alone?

## Dataset

- **Source:** DisasterIQ xBD-style sample
- **Matched image pairs:** 10
- **Total annotated buildings:** 1,860
- **Classified building annotations:** 1,860
- **Currently identified damaged buildings:** 40
- **Initial exploratory scene:** mexico-earthquake_00000076

## Preprocessing Methodology

1. Identify and load matched pre-disaster and post-disaster satellite images.
2. Parse post-disaster building annotations and extract WKT polygon geometries.
3. Validate polygon geometry and identify invalid annotations.
4. Calculate building bounding boxes with 16-pixel padding.
5. Extract corresponding pixel windows from both pre-disaster and post-disaster images.
6. Resize image crops to 224 × 224 pixels.
7. Convert RGB image crops into PyTorch tensors.
8. Concatenate pre-disaster and post-disaster tensors to create six-channel inputs.
9. Preserve building damage labels and scene identifiers.
10. Generate building-level metadata and implement a PyTorch Dataset and DataLoader.

## Results

- Successful crop pairs: 295
- Invalid crops / skipped annotations: 0
- Valid matched image pairs: 10
- Total annotated buildings: 1,860
- Classified annotations: 1,850
- Tensor dimensions: `(6, 224, 224)`
- Damage class distribution:
    - no-damage : 283
    - minor-damage : 7
    - major-damage : 4
    - destroyed : 1

## Dataset Splitting

A preliminary scene-level train/validation/test split was created using a fixed random seed.

- Training scenes: 1
- Validation scenes: 0
- Testing scenes: 0

The split was designed for pipeline validation and is not an official xBD benchmark split.

Scene-level splitting helps reduce data leakage between related image samples. However, multiple scenes may originate from the same disaster event, meaning event-level independence is not guaranteed.

## Key Research Findings

### 1. Class Imbalance

The initial dataset contains 1,850 classified buildings, but only 40 are labeled as damaged.

This creates a substantial class imbalance. Consequently, accuracy alone would provide a misleading measure of model performance, as a classifier could achieve high accuracy while failing to identify damaged buildings effectively.

### 2. Event-Level Generalization

Scenes from the same disaster event may share geographical and environmental characteristics.

Therefore, scene-level splitting alone may not sufficiently evaluate whether a model generalizes to previously unseen disaster events.

### 3. Dataset Expansion

The current dataset is suitable for validating the preprocessing pipeline but is too limited for meaningful model comparisons.

A larger, verified xBD dataset containing multiple disaster events is required for more reliable evaluation.

## Planned Experiments

The following experiments will investigate the contribution of pre-disaster imagery to building damage classification:

1. **Post-disaster-only baseline:** Train a ResNet18 classifier using post-disaster RGB imagery.
2. **Pre/post imagery model:** Train a six-channel ResNet18 using both pre-disaster and post-disaster imagery.
3. **Class-weighted loss ablation:** Investigate whether class-weighted loss improves the recognition of underrepresented damage categories.

## Evaluation Strategy

**Primary metric:**
- Macro F1-score.

**Secondary metrics:**
- Per-class precision.
- Per-class recall.
- Confusion matrix.
- Performance across different disaster events.

Macro F1 is prioritized because it gives equal importance to each class, making it more informative when evaluating an imbalanced dataset.

## Research Limitations

- Severe class imbalance and limited damaged-building examples.
- Very limited representation of major-damage and destroyed categories.
- Bounding-box crops contain background pixels alongside buildings.
- Rectangular resizing may distort building proportions.
- Potential alignment errors between pre-disaster and post-disaster imagery.
- Limited diversity across disaster events.
- Ground-truth building locations are used; automated building localization is not implemented.
- Scene-level splitting does not guarantee event-level independence.

## Reproducibility

Record the following experimental details:

- Dataset source and version/commit.
- Python version.
- PyTorch version.
- Preprocessing parameters.
- Random seed.
- Dataset split assignments.
- Model and experiment configurations.

## Next Steps

1. Acquire a larger and more diverse labeled dataset.
2. Verify annotation and damage-label coverage across disaster events.
3. Establish event-level train/validation/test evaluation protocols.
4. Test dataset loading and preprocessing consistency.
5. Implement the post-disaster-only ResNet18 baseline.
6. Compare post-disaster-only and six-channel pre/post models.
7. Evaluate the effect of class-weighted loss on minority damage classes.
