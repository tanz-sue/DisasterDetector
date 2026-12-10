# DisasterSense — Day 2: Dataset Understanding, Exploration & Data Quality Analysis

## Research Problem

Investigate whether using pre-disaster and post-disaster satellite imagery improves building damage classification compared with using post-disaster imagery alone.

## Objective

Understand the xBD dataset, explore real satellite image pairs and their annotations, and evaluate the quality and reliability of the available dataset sample before model development.

## Dataset Information

- **Original dataset:** xBD / xView2
- **Sample source:** DisasterIQ GitHub repository
- **Modality:** Satellite imagery
- **Inputs:** Pre-disaster and post-disaster RGB images
- **Annotations:** Building polygons and damage labels
- **Damage categories:** No damage, minor damage, major damage, destroyed

## Part 1 — Understanding the Dataset

Write your own explanation of:

1. The purpose of disaster damage assessment - Disaster damage assessment helps determine the extent of damage caused by a disaster. Traditional on-site assessments can take 24–48 hours and may put assessment teams at risk. Using satellite imagery allows us to assess affected areas remotely, helping authorities identify damaged buildings and prioritize rescue and recovery efforts more quickly.
   
2. The difference between localization and classification is localization identifies the location and boundaries of a building whereas classification determines whether the building is undamaged, slightly damaged, severely damaged, or destroyed.
   
3.Building polygons are shapes drawn around buildings in satellite images to represent their boundaries. They consist of connected coordinate points that outline the building's footprint. They help identify individual buildings and determine which areas of an image belong to each building.

4. Building annotations are represented using polygons that outline individual buildings in satellite images. Each polygon is associated with information such as its coordinates and damage classification. There are main four damage categories : No damage , Minor damage, Major damage, Destroyed and Un-classified

5. Pre-disaster images show the original condition of buildings before a disaster, while post-disaster images show their condition afterward. Comparing both images helps identify changes caused by the disaster, making it easier to distinguish damaged buildings from buildings that were already in poor condition.

## Part 2 — Dataset Exploration

Explore the available satellite images and annotation files.

### Dataset Summary

- Matched image pairs: 10
- Total annotated buildings: 1,860
- Damage categories observed: no-damage, destroyed, minor-damage, un-classified, major-damage
- Number of scenes analyzed: 10

### Image Characteristics

Investigate:
- Image dimensions and resolutions.
- Visual differences between pre-disaster and post-disaster images.
- Alignment between image pairs.
- Missing or unreadable images.
- Differences in lighting, viewing angles and image quality.

### Annotation Structure

Investigate:
- How building polygons are stored.
- How damage labels are assigned.
- Whether annotations contain missing or invalid polygons.
- Whether any polygons have zero area or unexpected coordinates.

## Part 3 — Data Quality Analysis

Evaluate the reliability and consistency of the sample.

### Image Quality

- Readable image pairs: 10
- Pairs with matching dimensions: 10
- Missing images: 0
- Exact duplicate groups: 0

### Annotation Quality

- Missing annotation files: 0
- Unexpected damage labels: 0
- Missing or invalid polygons: 0
- Empty or zero-area polygons: 0

## Part 4 — Exploratory Data Analysis

### Damage Class Distribution

Create a class-distribution table and chart showing the number of buildings in each damage category.

Discuss:
- Whether the dataset is class-imbalanced.
- Which damage categories are underrepresented.
- How class imbalance could affect model training.

### Visual Observations

Record at least three observations from the satellite images.

Examples:
- Buildings that appear intact before and after a disaster.
- Buildings with visible changes in their surroundings.
- Buildings that are difficult to classify because of image quality or limited visual evidence.

### Scene-Level Analysis

Investigate how damage categories differ between scenes and whether certain scenes contain more examples of particular damage categories.

## Part 5 — Potential Research Challenges

Identify the following challenges:

1. Class imbalance.
2. Differences in lighting and viewing angles.
3. Small or visually ambiguous damage.
4. Generalization to unseen disasters.
5. Dataset leakage between training and testing.

**Data leakage consideration:** Randomly splitting individual building crops may place highly similar observations from the same satellite scene into both training and testing sets. Future evaluation should use scene-level or disaster-event-level separation wherever possible.

## Part 6 — Proposed Initial Experiment

Compare two classification approaches:

**Experiment A: Post-disaster only**
- Input: Post-disaster building crops.
- Objective: Classify building damage using only post-disaster imagery.

**Experiment B: Pre-disaster + Post-disaster**
- Input: Paired pre-disaster and post-disaster building crops.
- Objective: Determine whether historical imagery improves damage classification.

Compare their classification performance using the same data split and evaluation metrics.

## Limitations

The DisasterIQ sample is a small third-party sample derived from xBD-style data. It may not represent the complete xBD dataset.

Its provenance, image alignment and annotations should be verified before using it for formal model evaluation. Results from this sample should be treated as exploratory rather than benchmark performance.

## Next Steps

1. Validate the annotation data.
2. Prepare clean and aligned pre/post building crops.
3. Validate building polygon coordinates and bounding boxes.
4. Create a reproducible preprocessing pipeline.
5. Prepare a scene-level training and testing split.
6. Begin developing the initial classification experiments.

## Reference

Gupta et al. (2019), *xBD: A Dataset for Assessing Building Damage from Satellite Imagery.*

https://arxiv.org/abs/1911.09296
