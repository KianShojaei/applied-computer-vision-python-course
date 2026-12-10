<div align="center">

# Applied Computer Vision with Python

A hands-on, project-based computer vision course: from the first pixel to detection, tracking, segmentation, VLMs, and deployment.

![Python](https://img.shields.io/badge/Python-3.12%2B-blue)
![Course language](https://img.shields.io/badge/course%20language-Persian%20(Farsi)-green)
![Format](https://img.shields.io/badge/format-Jupyter%20notebooks-orange)
![Status](https://img.shields.io/badge/status-Completed-green)

</div>

## About

This repository contains the Jupyter notebooks of **Applied Computer Vision with Python**, a practical course for people who want to build real computer vision systems rather than study formulas.

- **Learn by building.** Every lesson starts from a result you can see, adds one idea at a time with short code cells, and ends with small challenges. Every chapter closes with a project.
- **Minimal math.** There are no long derivations or proofs. Concepts are explained with pictures, small numeric examples and code. Harder topics (for example U-Net, Vision Transformers, SAM, CLIP, VLMs) are introduced at a high level, with pointers for further study.
- **Honest about limits.** Lessons show where each method fails (for example silent failures, noise, lighting changes) and how to measure results with numbers instead of "it looks good".
- **Language.** The explanations are written in **Persian (Farsi)**. Code, variable names and printed output are in English.

### Who is this for?

- Python programmers (beginner to intermediate) who want to enter computer vision.
- Computer engineering students who want portfolio projects.
- Web and mobile developers who want to add vision features to a product.

**Prerequisite:** basic Python (variables, conditions, loops, functions, lists). Math and NumPy are not required.

### What you will build

A document scanner, a motion-triggered guard camera, hand-gesture control (finger counting, air drawing, virtual mouse), a custom image classifier with transfer learning, an object detector with YOLO, a vehicle and pedestrian counter with ByteTrack, text-prompt segmentation and semantic image search with SAM/CLIP/VLMs, and an end-to-end smart parking & license-plate deployment pipeline (ONNX, FastAPI, Docker).

> **Realistic expectation:** after this course you are an *entry-level applied computer vision developer* with several real projects, not an expert. Advanced topics are introduced, not covered in depth.

## Course status

| Chapter | Topic | Project | Status |
|---|---|---|---|
| [Syllabus](syllabus/CV_Course_Final_Syllabus.ipynb) | Complete Course Syllabus | — | Available |
| [0](#chapter-0-introduction-and-setup) | Introduction and setup | — | Available |
| [1](#chapter-1-image-processing-with-opencv) | Image processing with OpenCV | Document scanner | Available |
| [2](#chapter-2-video-and-real-time-vision) | Video and real-time vision | Guard camera (motion-triggered recording) | Available |
| [3](#chapter-3-face-hands-and-body-with-mediapipe) | Face, hands and body with MediaPipe | Gesture control | Available |
| [4](#chapter-4-deep-learning-for-images) | Deep learning for images | Custom image classifier | Available |
| [5](#chapter-5-object-detection-with-yolo) | Object detection with YOLO | Custom shape & object detection | Available |
| [6](#chapter-6-tracking-and-counting-in-video) | Tracking and counting in video | Vehicle and pedestrian counting | Available |
| [7](#chapter-7-segmentation-and-foundation-models) | Segmentation and foundation models | Text-prompt segmentation and image search | Available |
| [8](#chapter-8-from-model-to-product) | From model to product | Smart parking & OCR plate pipeline (ONNX / FastAPI / Docker) | Available |

## Notebooks

Click any notebook filename to view it directly on GitHub, or click **Open in Colab** to run it in Google Colab.

#### Course Syllabus

| Document | Notebook | Colab |
|---|---|---|
| Full Course Syllabus | [`CV_Course_Final_Syllabus.ipynb`](syllabus/CV_Course_Final_Syllabus.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/syllabus/CV_Course_Final_Syllabus.ipynb) |

#### Chapter 0: Introduction and setup

| Lesson | Notebook | Colab |
|---|---|---|
| L1: What is computer vision and where is it used? | [`Ch00_L01_What_is_Computer_Vision.ipynb`](chapters/Chapter00-Introduction/Ch00_L01_What_is_Computer_Vision.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter00-Introduction/Ch00_L01_What_is_Computer_Vision.ipynb) |
| L2: Environment setup (Colab and local) | [`Ch00_L02_Environment_Setup.ipynb`](chapters/Chapter00-Introduction/Ch00_L02_Environment_Setup.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter00-Introduction/Ch00_L02_Environment_Setup.ipynb) |
| L3: An image is a table of numbers (NumPy) | [`Ch00_L03_Image_as_Numbers.ipynb`](chapters/Chapter00-Introduction/Ch00_L03_Image_as_Numbers.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter00-Introduction/Ch00_L03_Image_as_Numbers.ipynb) |

#### Chapter 1: Image processing with OpenCV

| Lesson | Notebook | Colab |
|---|---|---|
| L1: Reading, showing and saving images (BGR vs RGB) | [`Ch01_L01_Reading_Showing_Saving_Images.ipynb`](chapters/Chapter01-OpenCV/Ch01_L01_Reading_Showing_Saving_Images.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter01-OpenCV/Ch01_L01_Reading_Showing_Saving_Images.ipynb) |
| L2: Resize, crop, rotate and draw | [`Ch01_L02_Resize_Crop_Rotate_Draw.ipynb`](chapters/Chapter01-OpenCV/Ch01_L02_Resize_Crop_Rotate_Draw.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter01-OpenCV/Ch01_L02_Resize_Crop_Rotate_Draw.ipynb) |
| L3: Color spaces (HSV) and isolating a color | [`Ch01_L03_Color_Spaces_Isolate_Color.ipynb`](chapters/Chapter01-OpenCV/Ch01_L03_Color_Spaces_Isolate_Color.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter01-OpenCV/Ch01_L03_Color_Spaces_Isolate_Color.ipynb) |
| L4: Brightness, contrast and noise removal | [`Ch01_L04_Brightness_Contrast_Noise.ipynb`](chapters/Chapter01-OpenCV/Ch01_L04_Brightness_Contrast_Noise.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter01-OpenCV/Ch01_L04_Brightness_Contrast_Noise.ipynb) |
| L5: Thresholding and morphology | [`Ch01_L05_Thresholding_Morphology.ipynb`](chapters/Chapter01-OpenCV/Ch01_L05_Thresholding_Morphology.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter01-OpenCV/Ch01_L05_Thresholding_Morphology.ipynb) |
| L6: Edge detection and contours | [`Ch01_L06_Edges_Contours.ipynb`](chapters/Chapter01-OpenCV/Ch01_L06_Edges_Contours.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter01-OpenCV/Ch01_L06_Edges_Contours.ipynb) |
| L7: Perspective transform and feature matching | [`Ch01_L07_Perspective_Feature_Matching.ipynb`](chapters/Chapter01-OpenCV/Ch01_L07_Perspective_Feature_Matching.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter01-OpenCV/Ch01_L07_Perspective_Feature_Matching.ipynb) |

#### Chapter 2: Video and real-time vision

| Lesson | Notebook | Colab |
|---|---|---|
| L1: Video, webcam and FPS | [`Ch02_L01_Video_Webcam_FPS.ipynb`](chapters/Chapter02-Video/Ch02_L01_Video_Webcam_FPS.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter02-Video/Ch02_L01_Video_Webcam_FPS.ipynb) |
| L2: Real-time color tracking | [`Ch02_L02_Color_Tracking.ipynb`](chapters/Chapter02-Video/Ch02_L02_Color_Tracking.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter02-Video/Ch02_L02_Color_Tracking.ipynb) |
| L3: Motion detection with background subtraction | [`Ch02_L03_Motion_Detection.ipynb`](chapters/Chapter02-Video/Ch02_L03_Motion_Detection.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter02-Video/Ch02_L03_Motion_Detection.ipynb) |

#### Chapter 3: Face, hands and body with MediaPipe

| Lesson | Notebook | Colab |
|---|---|---|
| L1: Ready-made models and MediaPipe Tasks: face | [`Ch03_L01_MediaPipe_Face.ipynb`](chapters/Chapter03-MediaPipe/Ch03_L01_MediaPipe_Face.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter03-MediaPipe/Ch03_L01_MediaPipe_Face.ipynb) |
| L2: Hand tracking and finger counting | [`Ch03_L02_Hand_Finger_Counting.ipynb`](chapters/Chapter03-MediaPipe/Ch03_L02_Hand_Finger_Counting.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter03-MediaPipe/Ch03_L02_Hand_Finger_Counting.ipynb) |
| L3: Pose, joint angles and repetition counting | [`Ch03_L03_Pose_Angles_Reps.ipynb`](chapters/Chapter03-MediaPipe/Ch03_L03_Pose_Angles_Reps.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter03-MediaPipe/Ch03_L03_Pose_Angles_Reps.ipynb) |
| L4: From gesture to action: smoothing, pinch click, virtual mouse | [`Ch03_L04_Gesture_To_Action.ipynb`](chapters/Chapter03-MediaPipe/Ch03_L04_Gesture_To_Action.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter03-MediaPipe/Ch03_L04_Gesture_To_Action.ipynb) |

#### Chapter 4: Deep learning for images

| Lesson | Notebook | Colab |
|---|---|---|
| L1: What is a neural network? (visual intuition) | [`Ch04_L01_Neural_Network_Intuition.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L01_Neural_Network_Intuition.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L01_Neural_Network_Intuition.ipynb) |
| L2: PyTorch essentials | [`Ch04_L02_PyTorch_Essentials.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L02_PyTorch_Essentials.ipynb) · [`Ch04_L02_Codes.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L02_Codes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L02_PyTorch_Essentials.ipynb) / [Codes](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L02_Codes.ipynb) |
| L3: First classifier: an MLP on Fashion-MNIST | [`Ch04_L03_First_Classifier_MLP.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L03_First_Classifier_MLP.ipynb) · [`Ch04_L03_Codes.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L03_Codes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L03_First_Classifier_MLP.ipynb) / [Codes](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L03_Codes.ipynb) |
| L4: Convolutional neural networks (CNN) | [`Ch04_L04_CNN.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L04_CNN.ipynb) · [`Ch04_L04_Codes.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L04_Codes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L04_CNN.ipynb) / [Codes](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L04_Codes.ipynb) |
| L5: Custom datasets and data augmentation | [`Ch04_L05_Custom_Dataset_Augmentation.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L05_Custom_Dataset_Augmentation.ipynb) · [`Ch04_L05_Codes.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L05_Codes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L05_Custom_Dataset_Augmentation.ipynb) / [Codes](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L05_Codes.ipynb) |
| L6: Transfer learning | [`Ch04_L06_Transfer_Learning.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L06_Transfer_Learning.ipynb) · [`Ch04_L06_Codes.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L06_Codes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L06_Transfer_Learning.ipynb) / [Codes](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L06_Codes.ipynb) |
| L7: Evaluating a model | [`Ch04_L07_Evaluation.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L07_Evaluation.ipynb) · [`Ch04_L07_Codes.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L07_Codes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L07_Evaluation.ipynb) / [Codes](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L07_Codes.ipynb) |
| L8: Architecture roadmap (intro) | [`Ch04_L08_Architecture_Roadmap.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L08_Architecture_Roadmap.ipynb) · [`Ch04_L08_Codes.ipynb`](chapters/Chapter04-Deep-Learning/Ch04_L08_Codes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L08_Architecture_Roadmap.ipynb) / [Codes](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter04-Deep-Learning/Ch04_L08_Codes.ipynb) |

#### Chapter 5: Object detection with YOLO

| Lesson | Notebook | Colab |
|---|---|---|
| L1: Object detection basics | [`Ch05_L01_Object_Detection_Basics.ipynb`](chapters/Chapter05-YOLO/Ch05_L01_Object_Detection_Basics.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter05-YOLO/Ch05_L01_Object_Detection_Basics.ipynb) |
| L2: Running pretrained YOLO | [`Ch05_L02_Run_Pretrained_YOLO.ipynb`](chapters/Chapter05-YOLO/Ch05_L02_Run_Pretrained_YOLO.ipynb) · [`Ch05_L02_Codes.ipynb`](chapters/Chapter05-YOLO/Ch05_L02_Codes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter05-YOLO/Ch05_L02_Run_Pretrained_YOLO.ipynb) / [Codes](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter05-YOLO/Ch05_L02_Codes.ipynb) |
| L3: Intersection over Union (IoU) and Non-Maximum Suppression (NMS) | [`Ch05_L03_IoU_NMS.ipynb`](chapters/Chapter05-YOLO/Ch05_L03_IoU_NMS.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter05-YOLO/Ch05_L03_IoU_NMS.ipynb) |
| L4: Dataset preparation and annotation | [`Ch05_L04_Dataset_Annotation.ipynb`](chapters/Chapter05-YOLO/Ch05_L04_Dataset_Annotation.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter05-YOLO/Ch05_L04_Dataset_Annotation.ipynb) |
| L5: Training a custom YOLO model | [`Ch05_L05_Train_Custom_YOLO.ipynb`](chapters/Chapter05-YOLO/Ch05_L05_Train_Custom_YOLO.ipynb) · [`Ch05_L05_Codes.ipynb`](chapters/Chapter05-YOLO/Ch05_L05_Codes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter05-YOLO/Ch05_L05_Train_Custom_YOLO.ipynb) / [Codes](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter05-YOLO/Ch05_L05_Codes.ipynb) |
| L6: Evaluating object detectors (mAP) | [`Ch05_L06_Evaluation_mAP.ipynb`](chapters/Chapter05-YOLO/Ch05_L06_Evaluation_mAP.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter05-YOLO/Ch05_L06_Evaluation_mAP.ipynb) |

#### Chapter 6: Tracking and counting in video

| Lesson | Notebook | Colab |
|---|---|---|
| L1: Multi-object tracking concepts (ByteTrack) | [`Ch06_L01_Tracking_Concepts.ipynb`](chapters/Chapter06-Tracking/Ch06_L01_Tracking_Concepts.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter06-Tracking/Ch06_L01_Tracking_Concepts.ipynb) |
| L2: Line and zone counting | [`Ch06_L02_Line_Zone_Counting.ipynb`](chapters/Chapter06-Tracking/Ch06_L02_Line_Zone_Counting.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter06-Tracking/Ch06_L02_Line_Zone_Counting.ipynb) |
| L3: FPS optimization and real-time HUD | [`Ch06_L03_FPS_Optimization.ipynb`](chapters/Chapter06-Tracking/Ch06_L03_FPS_Optimization.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter06-Tracking/Ch06_L03_FPS_Optimization.ipynb) |

#### Chapter 7: Segmentation and foundation models

| Lesson | Notebook | Colab |
|---|---|---|
| L1: Instance segmentation with YOLO-Seg | [`Ch07_L01_Segmentation_YOLO_Seg.ipynb`](chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L01_Segmentation_YOLO_Seg.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L01_Segmentation_YOLO_Seg.ipynb) |
| L2: Semantic segmentation and U-Net intro | [`Ch07_L02_UNet_Intro.ipynb`](chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L02_UNet_Intro.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L02_UNet_Intro.ipynb) |
| L3: Auto-labeling with SAM | [`Ch07_L03_SAM3_Auto_Labeling.ipynb`](chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L03_SAM3_Auto_Labeling.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L03_SAM3_Auto_Labeling.ipynb) |
| L4: Zero-shot image search with CLIP embeddings | [`Ch07_L04_CLIP_Embeddings.ipynb`](chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L04_CLIP_Embeddings.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L04_CLIP_Embeddings.ipynb) |
| L5: Open-vocabulary detection with Vision-Language Models (VLMs) | [`Ch07_L05_VLM_OpenVocab.ipynb`](chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L05_VLM_OpenVocab.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter07-Segmentation-and-Base-Models/Ch07_L05_VLM_OpenVocab.ipynb) |

#### Chapter 8: From model to product

| Lesson | Notebook | Colab |
|---|---|---|
| L1: License plate OCR pipeline | [`Ch08_L01_OCR_Plates.ipynb`](chapters/Chapter08-Deploy/Ch08_L01_OCR_Plates.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter08-Deploy/Ch08_L01_OCR_Plates.ipynb) |
| L2: End-to-end detection + OCR pipeline | [`Ch08_L02_Pipeline.ipynb`](chapters/Chapter08-Deploy/Ch08_L02_Pipeline.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter08-Deploy/Ch08_L02_Pipeline.ipynb) |
| L3: Exporting models to ONNX | [`Ch08_L03_ONNX_Export.ipynb`](chapters/Chapter08-Deploy/Ch08_L03_ONNX_Export.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter08-Deploy/Ch08_L03_ONNX_Export.ipynb) |
| L4: Serving with FastAPI and Docker | [`Ch08_L04_FastAPI_Docker.ipynb`](chapters/Chapter08-Deploy/Ch08_L04_FastAPI_Docker.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter08-Deploy/Ch08_L04_FastAPI_Docker.ipynb) |
| L5: Monitoring, tracking, ethics and next-step roadmap | [`Ch08_L05_Tracking_Ethics_Roadmap.ipynb`](chapters/Chapter08-Deploy/Ch08_L05_Tracking_Ethics_Roadmap.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python-course/blob/main/chapters/Chapter08-Deploy/Ch08_L05_Tracking_Ethics_Roadmap.ipynb) |

## How to run

### Option 1 (recommended): Google Colab

No installation and a free GPU. For chapters that train models (chapter 4 and later), choose a GPU in Colab: **Runtime > Change runtime type**.

### Option 2: locally

```bash
git clone https://github.com/KianShojaei/applied-computer-vision-python-course.git
cd applied-computer-vision-python-course
python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1      macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Things to know before you install:

- **Install only ONE OpenCV package: `opencv-python`.** Installing `opencv-python` together with `opencv-python-headless` or `opencv-contrib-python` is the most common cause of a broken OpenCV (for example `module 'cv2' has no attribute 'CascadeClassifier'`). Some libraries (for example EasyOCR) pull in `opencv-python-headless` automatically; if that happens, run `pip uninstall -y opencv-python opencv-python-headless` and then `pip install opencv-python`.
- **PyTorch with a GPU:** the default `pip install torch` may give you a CPU-only build on Windows. For an NVIDIA GPU, install PyTorch with the command generated at [pytorch.org](https://pytorch.org/get-started/locally/) first, then the rest of the requirements.
- **Python version:** the course was written for current Python 3 releases. MediaPipe and some other packages publish wheels only for specific Python versions; if `pip install mediapipe` fails, check which Python versions it supports and create the virtual environment with a supported one.
- Webcam code runs only on a local machine with a camera. On Colab those cells print a short message and the notebook continues.

### Models and data

All models and data used in this project are included in this repository, with the exception of the SAM model, which is not stored here due to its large size and is downloaded at runtime from its official source. If the download is blocked on your network, the notebook prints the exact URL so you can download the file manually and place it in the folder it specifies.

## How projects work

Each lesson and project notebook combines Persian explanations, visual intuition, and practical code cells (along with dedicated `*_Codes.ipynb` companion notebooks in deep learning and YOLO chapters) so you can experiment, modify, and verify results step by step.

## Repository structure

```text
applied-computer-vision-python-course/
  README.md
  LICENSE                 # code license
  CITATION.cff
  requirements.txt
  .gitignore
  docs/THIRD_PARTY.md     # tools, models, fonts and images, with their licenses
  syllabus/               # the full course syllabus
  chapters/
    Chapter00-Introduction/
    Chapter01-OpenCV/
    Chapter02-Video/
    Chapter03-MediaPipe/
    Chapter04-Deep-Learning/
    Chapter05-YOLO/
    Chapter06-Tracking/
    Chapter07-Segmentation-and-Base-Models/
    Chapter08-Deploy/
```

## Notebook appearance

The notebooks use a dark, right-to-left design (Vazirmatn font) that renders fully in **Jupyter**, **JupyterLab** and **VS Code**. GitHub's built-in notebook preview strips some of the styling and shows a simpler page. For the full design, open the notebook in Colab or Jupyter.

## Contributing and reporting issues

Found a bug or a confusing explanation? Please open an [issue](https://github.com/KianShojaei/applied-computer-vision-python-course/issues) and include: the notebook and cell, the full error message, your operating system and Python version, and whether you ran it on Colab or locally. Fixes to wording and typos are welcome as pull requests.

## License

- **Code:** [MIT](LICENSE).
- **Course text, explanations and notebook design:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- Third-party tools, models, fonts and images keep their own licenses; see [docs/THIRD_PARTY.md](docs/THIRD_PARTY.md).

## Citation

If you use this material in teaching or research, please cite it using the [CITATION.cff](CITATION.cff) file (GitHub shows a **Cite this repository** button).

## About the author

**Kian Shojaei**: AI researcher and computer vision engineer.
