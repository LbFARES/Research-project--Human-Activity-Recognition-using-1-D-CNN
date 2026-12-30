# Human Activity Recognition Using 1D Convolutional Neural Networks

## Overview 

This project focuses on developing a deep learning-based classifier for Human Activity Recognition (HAR) using a 1-Dimensional Convolutional Neural Network (1D-CNN) implemented with TensorFlow.

The objective is to automatically classify human activities based on sensor data into six different categories:

   - Jogging
   - Standing
   - Sitting
   - Walking
   - Upstairs
   - Downstairs

The model is trained and evaluated using the WISDM (Wireless Sensor Data Mining) dataset, which contains smartphone sensor measurements collected during different human activities.


## Research Objective

The main objective of this study is to investigate the effectiveness of a 1D-CNN architecture for time-series sensor data classification and evaluate its ability to distinguish between different human activity patterns.

## Dataset

The experiments are conducted using the WISDM dataset, which contains accelerometer-based sensor data representing six categories of human activities.

The dataset consists of sequential time-series measurements that require preprocessing before being used for deep learning.




WISDM dataset are avaible using on https://www.cis.fordham.edu/wisdm/dataset.php,


## Methodoly

The project pipeline includes :

1. Data preprocessing and preparation
2. Time-series segmentation
3. Training a 1D-CNN based classification model
4. Model evaluation using standard classification metrics

The implemented deep learning architecture learns temporal patterns from sensor signals to improve activity recogntion performance.

## Model Evaluation 

The performance of the proposed model is evaluated using state-of-the-art classification metrics:

   - Accuracy
   - Precision
   - Recall
   - F1-score

These metrics provide a comprehensive evaluation of the model's ability to correctly classify different human activities.

## Future Improvements

Future work could focus on improving the performance through:

   - Hyperparameter optimization
   - Architecture modifications
   - Changing the batch size/ learning rate.
   - Comparison with other state-of-the-art approaches

