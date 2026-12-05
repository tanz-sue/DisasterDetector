# DisasterDetector
A research-oriented deep learning project for assessing building damage from pre- and post-disaster satellite imagery.

## 1.Project Overview
DiasterDetector is a research-oriented deep learning project investigating automated building damage assessment using pre-disaster and post-disaster satellite imagery.
This project aims to explore whether combining imagery from before and after a disaster improves damage classification compared with using post-disaster imagery alone.

## 2.Research Question
Does combining pre-disaster and post-disaster satellite imagery improve building image classification performance?

## 3. Objectives
- Explore the xBD satellite imagery dataset.
- Develop reproducible image preprocessing pipelines.
- Implement a post-disaster-only baseline model.
- Develop a model that uses both pre-disaster and post-disaster images.
- Compare performance using macro F1, pre-class precision, recall and confusion matrices.
- Investigate model errors and generalization across disaster events.
- Build a simple demonstration interface.

## 4. Dataset
**Planned Dataset:** xBD / xView2
The dataset contains satellite image pairs and building damage annotations.
Dataset link: https://xview2.org/dataset
Raw data is not distributed through this repository

## 5. Technologies
- Python
- PyTorch and Torchvision
- NumPy and Pandas
- Matplotlib
- Pillow/OpenCV
- Google Colab
- Streamlit

## 6. Project Status
Current stage: Week 1 - Environment setup and preliminary image exploration.4

## 7. Reproducibilty 
Initial exploration is performed in Google Colab.
The repository will include preprocessing scripts, experiment configurations, evaluation codes, and environment dependencies as the project develops.

## 8. Limitations
The initial project will classify damage using labeled building locations. This is not equivalent to an end-to-end disaster response system
Prediction will be experimental and are not intended for real-world emergency decision-making

## 9. Author
Tamanna
Computer Science Undergraduate | AI/ML Enthusiast

