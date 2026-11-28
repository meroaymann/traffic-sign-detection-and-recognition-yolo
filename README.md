
# Traffic Sign Detection and Recognition using YOLO

## Overview

This project was developed as part of the Computer
Vision course at the German International University
(GIU).

The project focuses on real-time traffic sign
detection and recognition using the YOLO
(You Only Look Once) object detection algorithm.

The system explores the application of deep learning
and computer vision to traffic sign recognition
in autonomous driving environments.

The project also includes a bonus task investigating
simulated traffic sign spoofing scenarios using
DeepSORT object tracking and detection filtering.

## Project Objectives

- Develop a real-time traffic sign detection system.
- Train YOLO on a traffic sign dataset.
- Apply image preprocessing and data augmentation.
- Utilize transfer learning for object detection.
- Detect and recognize different traffic sign classes.
- Evaluate detection accuracy and inference speed.
- Investigate detection under partial occlusion.
- Explore object tracking using DeepSORT.
- Investigate simulated traffic sign spoofing.
- Apply filtering logic to reduce spoofed detections.

## Dataset

The project uses a traffic sign dataset obtained
from Kaggle.

The dataset provides traffic sign images for
training and evaluating the object detection model.

Examples of detected traffic signs include:

- Speed Limit 50
- Yield

## Data Preprocessing and Augmentation

The dataset was prepared for YOLO model training
using preprocessing and data augmentation techniques.

These techniques were applied to improve the
model's ability to recognize traffic signs under
different visual conditions, including variations
in lighting and motion.

## Model Architecture

### YOLO Object Detection

YOLO (You Only Look Once) is an object detection
approach that predicts object locations and
class labels within images.

YOLO was selected for its suitability for
real-time object detection applications.

The model was trained to identify traffic signs
and localize them within images and video frames.

### Transfer Learning

Transfer learning was applied during model
development to adapt pretrained model knowledge
to the traffic sign detection task.

## Project Workflow

1. Traffic sign dataset acquisition
2. Data preprocessing
3. Data augmentation
4. YOLO model training using transfer learning
5. Model evaluation
6. Traffic sign detection and recognition
7. Real-time video inference
8. DeepSORT tracking and spoofing analysis

## Traffic Sign Detection

The trained model detects traffic signs and
predicts their corresponding classes.

The system was evaluated on traffic sign detection
scenarios involving:

- Different traffic sign categories
- Lighting variations
- Motion conditions
- Partial occlusion
- Video-based object detection

The model successfully recognized traffic signs
such as Speed Limit 50 and Yield in the
reported project experiments.

## Model Performance

The following results were reported during
the project evaluation:

| Evaluation Metric | Reported Result |
|---|---|
| mAP@0.5 | 85% |
| GPU Inference Speed | Over 30 FPS |

### Mean Average Precision (mAP)

Mean Average Precision evaluates object detection
performance across object classes.

The reported mAP@0.5 uses an Intersection over
Union (IoU) threshold of 0.5.

### Frames Per Second (FPS)

FPS measures the number of video frames processed
per second.

The reported GPU inference speed demonstrates
the potential for real-time video processing
under the project testing conditions.

## Bonus Task: Traffic Sign Spoofing Detection

The bonus task investigated simulated traffic sign
spoofing scenarios in which pedestrians wore
clothing displaying fake stop signs.

Such scenarios explore potential limitations
of traffic sign detection systems when visual
patterns resemble genuine traffic signs.

### DeepSORT Object Tracking

DeepSORT (Deep Simple Online and Realtime Tracking)
was used to track detected objects across
consecutive video frames.

Object tracking was combined with filtering logic
to investigate whether spoofed traffic sign
detections could be reduced.

### Objectives

- Investigate simulated traffic sign spoofing.
- Analyze object detection behavior.
- Track detected objects across video frames.
- Apply filtering logic to spoofing scenarios.
- Explore limitations of visual recognition systems.

The bonus task represents an experimental approach
to traffic sign spoofing mitigation rather than
a validated automotive safety mechanism.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Model development and experimentation |
| YOLO | Traffic sign object detection |
| DeepSORT | Multi-object tracking |
| Transfer Learning | Model adaptation |
| Data Augmentation | Training data enhancement |
| Kaggle | Dataset acquisition |
| GPU | Model inference acceleration |

## Applications

Potential application areas include:

- Intelligent transportation systems
- Traffic sign recognition
- Autonomous driving research
- Advanced driver assistance research
- Real-time object detection
- Computer vision robustness research

## Project Outcomes

- Developed a YOLO-based traffic sign detector.
- Applied preprocessing and data augmentation.
- Utilized transfer learning for model training.
- Achieved a reported mAP@0.5 of 85%.
- Achieved a reported GPU inference speed above 30 FPS.
- Demonstrated traffic sign recognition under
  partial occlusion.
- Integrated DeepSORT object tracking.
- Investigated simulated traffic sign spoofing
  and detection filtering.

## Limitations and Future Work

Potential future improvements include:

- Evaluating additional traffic sign categories.
- Testing across more environmental conditions.
- Evaluating performance on independent datasets.
- Investigating nighttime and adverse weather conditions.
- Measuring false positive and false negative rates.
- Evaluating spoofing detection on larger test sets.
- Comparing different object detection architectures.
- Optimizing inference performance.
- Investigating more robust spoofing mitigation methods.

## Disclaimer

This project was developed for academic and
educational purposes.

The system is an experimental computer vision
prototype and has not been validated for deployment
in autonomous vehicles or safety-critical
transportation systems.

## Skills Developed

- Computer Vision
- Deep Learning
- Object Detection
- Object Tracking
- YOLO
- DeepSORT
- Transfer Learning
- Data Augmentation
- Image Preprocessing
- Model Training
- Model Evaluation
- Real-Time Video Processing
- Adversarial Robustness Analysis
- Python

## Project Information

- University: German International University (GIU)
- Course: Computer Vision
- Date: May 2025
- Project Type: Academic Deep Learning Project
- Domain: Computer Vision and Autonomous Driving
- Detection Algorithm: YOLO
- Tracking Algorithm: DeepSORT

## References

- YOLO: You Only Look Once
- https://arxiv.org/abs/1506.02640

- DeepSORT Research Paper
- https://arxiv.org/abs/1703.07402

- Kaggle Datasets
- https://www.kaggle.com/datasets

