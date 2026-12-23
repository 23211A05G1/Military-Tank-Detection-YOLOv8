# Military Tank Detection Using YOLOv8

## Project Overview
An academic group project focused on detecting and classifying military vehicles in images using YOLOv8, deep learning, and computer vision. The project aims to simplify image analysis through automated object detection.

## Objectives
- Automate military vehicle identification in images.
- Identify multiple vehicle categories.
- Visualize detected objects using bounding boxes.
- Evaluate object detection performance.

## Technologies Used
- Python
- YOLOv8
- Ultralytics
- OpenCV
- Deep Learning
- Google Colab

## Project Features
- Image dataset preprocessing
- Pascal VOC to YOLO annotation conversion
- Multi-class object detection
- Bounding box visualization
- Model training and evaluation

## Model Evaluation

The model was evaluated on a test dataset containing 37 images and 50 object instances across three vehicle categories.

| Metric | Initial Model | Latest Model |
|---|---:|---:|
| Precision | 66.5% | 85.4% |
| Recall | 65.8% | 93.6% |
| mAP@0.5 | 66.5% | 95.2% |
| mAP@0.5:0.95 | 42.2% | 70.4% |

The initial results are documented in the project report, while the latest results are recorded in the original notebook's saved test evaluation outputs. These historical results have not been independently reproduced.

## Open in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/23211A05G1/Military-Tank-Detection-YOLOv8/blob/main/Military_tank_Detection.ipynb)

The notebook contains the original code and saved execution outputs. Re-execution requires the original dataset and model files.

## Project Status
Academic minor project. Original evaluation results are documented. Dataset and trained model availability are currently being verified.

## Project Team

This project was collaboratively developed as an academic minor project by a team of three students from the Department of Computer Science and Engineering, B V Raju Institute of Technology (BVRIT).

### Team Members
- Lakkaram Rajasri
- Harshitha Kodurupaka
- Okthulapalli Deekshitha Reddy

## Acknowledgements

This project represents the collective efforts of all three team members in exploring deep learning, computer vision, and object detection using YOLOv8.

This repository is forked from the original group project repository maintained by Harshitha Kodurupaka to preserve the original project history and acknowledge the team's contributions.
