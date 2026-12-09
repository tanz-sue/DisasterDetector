# Day 2 — Understanding the xBD Dataset

## Research Problem
Investigate whether using pre-disaster and post-disaster satellite imagery improves building damage classification compared with post-disaster imagery alone.

## Dataset
- Name: xBD / xView2
- Modality: Satellite imagery
- Inputs: Pre-disaster and post-disaster RGB images
- Annotations: Building polygons and damage labels
- Main damage classes: No damage, minor damage, major damage, destroyed

## What I Learned
1. The purpose of disaster damage assessment - Disaster damage assessment is important because traditional damage assessment can take 24-48 hours or even longer, as analysts may need to visit the disaster affected area physically.
This can be dangerous for them and delay the response. Using remote sensing, satellite images and AI/ML damage can be assessed remotely and potentially much faster.
This helps emergency response teams identify affected areas, prioritize resources teams identify affected areas, prioritize resources and provide assistance to people more quickly. 

2. Localization and Classification are two different tasks in computer vision. Localization - Identifies where an object is located in an image whereas Classification- Identifies what the object is or which category it belongs to.

3. Building polygons are shapes drawn around buildings in an image using a series of coordinate points.
These polygons represent the building's boundaries, dimensions, position and approximate shape. They can be used to identify and mark disaster-related information, such as building damage.
Environmental Factors likes smoke, fire and floodwater.

4. Annotations are represented using coordinates, labels and categories that describe objects or regions in an image. These annotations helps provide structured information that can later be used to train AI/ML models to recognize and classify building damages.

## Potential Research Challenges
- Class imbalance
- Differences in lighting and viewing angles
- Small or visually ambiguous damage
- Generalization to unseen disasters
- Dataset leakage between training and testing

## Proposed Initial Experiment
Compare a post-disaster-only classifier with a classifier that uses both pre-disaster and post-disaster building crops.

## Next Steps
Inspect actual xBD image pairs and annotation files, then create a small exploratory dataset.

## Reference
Gupta et al. (2019), xBD: A Dataset for Assessing Building Damage from Satellite Imagery.
https://arxiv.org/abs/1911.09296
