# CNN-Based Facial Emotion Recognition

CNN-based facial emotion recognition on the FER-2013 dataset, with a comparative study of transfer-learning and custom deep learning architectures.

This repository was prepared as an assignment for the course **Neural Networks** at the **University of Macedonia, Department of Applied Informatics**.

The project was developed in collaboration with **Phaedra Theocharidi** ([github.com/Phaedra-T](https://github.com/Phaedra-T)).

## Overview

The project focuses on automatic facial emotion recognition from grayscale facial images.  
Using the FER-2013 dataset, the notebook covers the full workflow from data acquisition and preprocessing to model training, evaluation, and export of training artifacts.

The main implementation is provided in [cnn_fer.ipynb](cnn_fer.ipynb).

## Implemented Models

The project evaluates multiple CNN-based approaches under a common experimental setup:

- `InceptionV3`
- `VGG16`
- `MobileNetV2`
- `SE-SResNet18`
- `DLSVM-inspired CNN`

## Workflow

The notebook includes:

- environment setup for Google Colab
- FER-2013 download through the Kaggle API
- preprocessing pipelines with TensorFlow `tf.data`
- exploratory data analysis and sample visualization
- 5-fold cross-validation for each model
- accuracy and weighted F1-score evaluation
- export of training curves and fold metrics

## Repository Structure

- [cnn_fer.ipynb](cnn_fer.ipynb): main project notebook
- [Emotion Recognition Through Photographs [ics22069-ics22115].pdf](Emotion%20Recognition%20Through%20Photographs%20%5Bics22069-ics22115%5D.pdf): accompanying report
- `README.md`: repository documentation

## Running The Project

The notebook is intended to run in **Google Colab**.

Requirements:

- a Google account for Colab and Drive access
- Kaggle API credentials
- internet access for downloading dependencies and pretrained weights

Execution notes:

- add your Kaggle username and key in the dataset-download cell
- mount Google Drive when prompted
- run the notebook cells sequentially
- exported plots and metric files are saved under `models_output/` and copied to Google Drive

## Dataset

The experiments use the **Facial Expression Recognition 2013 (FER-2013)** dataset, which contains labeled facial images across seven emotion classes:

- Angry
- Disgust
- Fear
- Happy
- Sad
- Surprise
- Neutral

Kaggle source: `msambare/fer2013`

## Academic Context

This repository documents coursework developed for the **Neural Networks** course in the 8th semester of the **Department of Applied Informatics, University of Macedonia**.
