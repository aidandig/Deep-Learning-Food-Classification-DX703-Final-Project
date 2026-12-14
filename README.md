# Deep Learning Food Classification

![](https://raw.githubusercontent.com/aidandig/Deep-Learning-Food-Classification-DX703-Final-Project/refs/heads/main/imgs/food-101.jpg)

*Image Source: Bossard et. al., ["Food-101 - Mining Discriminative Components with Random Forests"](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/) (ECCV 2014)*

## Project Summary:
This project develops a deep learning image classifier for the Food-101 dataset (101 food classes and 101,000 total images) to serve as an image recognition engine for a photo-based recipe search application. The data was cleaned with ImageLab and an EfficientNetB2 + DBSCAN outlier workflow to uncover non-food, ambiguous, and mislabeled images, leaving 100,478 images in a stratified 80/10/10 train/validation/test splits. This project compares three approaches during validation and fine-tuning: shallow two-block CNN, deeper four-block CNN, and a pre-trained Vision Transformer (fit-base-patch16-224) with its last two encoder blocks unfrozen and a custom classification head. The Vision Transformer was both the most accurate and fastest to train, so it was selected as the final model. Retrained on the combined training and validation data, it reached 82.10% test accuracy and an 82.16% macro F1-score on the held-out test set. Error analysis showed that most of its mistakes came from visually similar classes (e.g., filet mignon vs. steak).

## Repository Contents:

This repository includes:
  
  - [EDA, Data Cleaning, and Baseline CNN](https://github.com/aidandig/Deep-Learning-Food-Classification-DX703-Final-Project/blob/main/Analysis%20%26%20Modeling/Final_Project_Milestone.ipynb)
  - [Full Modeling Experiment & Selection](https://github.com/aidandig/Deep-Learning-Food-Classification-DX703-Final-Project/blob/main/Analysis%20%26%20Modeling/DX703_Final_Project_Notebook%20(Part%20A).ipynb)
  - [Technical Report](https://github.com/aidandig/Deep-Learning-Food-Classification-DX703-Final-Project/blob/main/Report/DiGregorio_Aidan_DX703_Technical_Report.pdf)
  - [Archived Evaluation Results & Outliers Flagged by EfficientNetB2 + DBSCAN outlier workflow](https://github.com/aidandig/Deep-Learning-Food-Classification-DX703-Final-Project/tree/main/Saved%20Results%20Data)
  - [Final Model Analysis: Per-Class Evaluations and Most Confused Pairs](https://github.com/aidandig/Deep-Learning-Food-Classification-DX703-Final-Project/tree/main/final_model_artifacts)
  - [Example Training/Validation Curve Visualizations](https://github.com/aidandig/Deep-Learning-Food-Classification-DX703-Final-Project/tree/main/imgs)

## Topics Covered:

  - Neural Networks
  - Limiting Overfitting
  - Hypertuning
  - Transfer Learning
  - Image Preprocessing
  - Image Classification
  - Pre-trained Machine Learning Models
  - Exploratory Data Analysis
  - Translating Machine Learning Models into Domain-Specific Recommendations and Insights
  - Anomaly Detection
  - Mislabeled Data Detection

## Potential Future Use-Case:
The final fine-tuned Vision Transformer is reliable enough to start prototyping an image-search recipe application. A user could photograph an unfamiliar dish, the model would predict which of the 101 food categories it belongs to, and the app would retrieve matching recipes from a database. The trained model was saved to disk for handoff to software engineers.

## Final Model Limitations:

![](https://raw.githubusercontent.com/aidandig/Deep-Learning-Food-Classification-DX703-Final-Project/refs/heads/main/imgs/top_10_misclassifications.png)

As for the model limitations, the most obvious one is that there are only 101 foods the model would be able to recognize. Further expanding classes, using multiple levels of models (e.g. first stage: general food group, second stage: specific dishes from first stage's predictions), and additional training data will likely be needed to train a more accurate model for deployment. Additionally, the model struggled with visually similar classes which will eventually lead to inaccurate recipe retrieval. To resolve this issue, adding additional training data could help the model distinguish finer-detail features between similar classes. Fine-tuning of the model may also be required. 

A roughly 1 in 5 error rate (based on 82.10% test accuracy) will cause issues at scale if the current model is used in deployment. After a prototype software is complete, the main recommendation is to fine-tune the existing model or create a multi-model approach to increase image recognition accuracy in terms of accuracy and macro F1-score.

## Data Source:
- [Food-101](https://huggingface.co/datasets/ethz/food101)

## Author

Aidan DiGregorio
