# Object Detection Methods Assignment
This repository contains my assignment for **Computer Vision (CV)** on **Object Detection Method**.

The project demonstrates an object detection using segmentation (thresholding) approach without using library. In this project, face detection is performed, along with an analysis of the results in terms of Accuracy and IoU (Intersection over Union).

## Methodology
1. Synthetic Data Creation
We generate controlled test images:
- Image 1: Single white circle → ideal detection case
- Image 2: Two rectangles → multiple object detection
- Image 3: Mixed intensity objects → robustness test

2. Thresholding (Segmentation)
We convert grayscale images into binary images using a threshold value:
- High threshold → fewer detections
- Low threshold → more detections (but noisy)

3. Connected Component Analysis
After segmentation:
- Identify separate object regions
- Label each connected component
- Extract bounding boxes for each object

4. Evaluation Metrics
We measure performance using:
- Accuracy → correctness of detection
- IoU (Intersection over Union) → overlap between prediction and ground truth

5. Real Image Testing
The model is tested on real-world face images to analyze:
- Impact of lighting variation
- Background similarity issues
- Complex features (hair, shadows, textures)

## Result
The method performs well on simple, high-contrast images, successfully detecting objects with good Accuracy and IoU. However, performance decreases on real images due to variable lighting, similar object–background intensities, and complex features such as shadows and textures. To improve the results, several approaches can be applied, including adaptive thresholding, color-based segmentation, and preprocessing techniques such as contrast enhancement and lighting normalization. Additionally, morphological operations can help reduce noise, while machine learning-based methods can provide more robust detection in complex scenarios.

## References
1. AI Generated Image Dataset - https://www.kaggle.com/datasets/fhabibimoghaddam/ai-generated-images
2. What is Face Detection? Ultimate Guide 2025 + Model Comparison - https://learnopencv.com/what-is-face-detection-the-ultimate-guide/
