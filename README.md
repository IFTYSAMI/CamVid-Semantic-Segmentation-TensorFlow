# CamVid Semantic Segmentation using TensorFlow

## Overview
This project implements a semantic image segmentation pipeline using the CamVid dataset and TensorFlow/Keras. The model learns to classify each pixel in an image into predefined semantic categories, enabling scene understanding for autonomous driving and computer vision applications.

## Features
- CamVid dataset preprocessing
- RGB mask encoding and decoding
- TensorFlow Dataset pipeline
- Semantic segmentation model training
- Model evaluation using:
  - Accuracy
  - Dice Coefficient
  - Intersection over Union (IoU)
- Prediction and visualization of segmented images

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- OpenCV
- Matplotlib

## Dataset
The project uses the CamVid (Cambridge-driving Labeled Video Database) dataset.

Dataset Link:
https://www.kaggle.com/datasets/carlolepelaars/camvid

## Project Workflow
1. Data Loading
2. Data Preprocessing
3. Mask Encoding
4. Dataset Pipeline Creation
5. Model Training
6. Performance Evaluation
7. Prediction Visualization

## Evaluation Metrics
- Pixel Accuracy
- Dice Coefficient
- Intersection over Union (IoU)

## Results
The trained model successfully performs pixel-level semantic segmentation and generates visualized predictions for road-scene understanding tasks.

## Applications
- Autonomous Driving
- Intelligent Transportation Systems
- Scene Understanding
- Computer Vision Research

## Author
IFTY SAMI

## License
MIT License
