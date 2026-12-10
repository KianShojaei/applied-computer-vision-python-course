<div align="center">

# Applied Computer Vision with Python

A hands-on, project-based computer vision course: from the first pixel to detection, tracking and deployment.

![Python](https://img.shields.io/badge/Python-3.12%2B-blue)
![Course language](https://img.shields.io/badge/course%20language-Persian%20(Farsi)-green)
![Format](https://img.shields.io/badge/format-Jupyter%20notebooks-orange)
![Status](https://img.shields.io/badge/status-Completed-green)

</div>

## About

This repository contains the Jupyter notebooks of **Applied Computer Vision with Python**, a practical course for people who want to build real computer vision systems rather than study formulas.

- **Learn by building.** Every lesson starts from a result you can see, adds one idea at a time with short code cells, and ends with small challenges. Every chapter closes with a project.
- **Minimal math.** There are no long derivations or proofs. Concepts are explained with pictures, small numeric examples and code. Harder topics (for example U-Net, Vision Transformers, SAM, CLIP) are introduced at a high level, with pointers for further study.
- **Honest about limits.** Lessons show where each method fails (for example silent failures, noise, lighting changes) and how to measure results with numbers instead of "it looks good".
- **Language.** The explanations are written in **Persian (Farsi)**. Code, variable names and printed output are in English.

### Who is this for?

- Python programmers (beginner to intermediate) who want to enter computer vision.
- Computer engineering students who want portfolio projects.
- Web and mobile developers who want to add vision features to a product.

**Prerequisite:** basic Python (variables, conditions, loops, functions, lists). Math and NumPy are not required.

### What you will build

A document scanner, a motion-triggered guard camera, hand-gesture control (finger counting, air drawing, virtual mouse), a custom image classifier with transfer learning, and (in the upcoming chapters) a PPE detector with YOLO, a vehicle and pedestrian counter, and a smart parking system.

> **Realistic expectation:** after this course you are an *entry-level applied computer vision developer* with several real projects, not an expert. Advanced topics are introduced, not covered in depth.

## Course status

| Chapter | Topic | Project | Status |
|---|---|---|---|
| 0 | Introduction and setup | - | Available |
| 1 | Image processing with OpenCV | Document scanner | Available |
| 2 | Video and real-time vision | Guard camera (motion-triggered recording) | Available |
| 3 | Face, hands and body with MediaPipe | Gesture control | Available |
| 4 | Deep learning for images | Custom image classifier | Available |
| 5 | Object detection with YOLO | PPE detection | Available |
| 6 | Tracking and counting in video | Vehicle and pedestrian counting | Available |
| 7 | Segmentation and foundation models | Text-prompt segmentation and image search | Available |
| 8 | From model to product | Smart parking system (final project) | Available |

## Notebooks

Click **Open in Colab** to run a notebook in Google Colab.


#### Chapter 0: Introduction and setup

| Lesson | Notebook | Colab |
|---|---|---|
| L1: What is computer vision and where is it used? | [`Ch00_L01_What_is_Computer_Vision.ipynb`](chapters/ch00-introduction/Ch00_L01_What_is_Computer_Vision.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch00-introduction/Ch00_L01_What_is_Computer_Vision.ipynb) |
| L2: Environment setup (Colab and local) | [`Ch00_L02_Environment_Setup.ipynb`](chapters/ch00-introduction/Ch00_L02_Environment_Setup.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch00-introduction/Ch00_L02_Environment_Setup.ipynb) |
| L3: An image is a table of numbers (NumPy) | [`Ch00_L03_Image_as_Numbers.ipynb`](chapters/ch00-introduction/Ch00_L03_Image_as_Numbers.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch00-introduction/Ch00_L03_Image_as_Numbers.ipynb) |

#### Chapter 1: Image processing with OpenCV

| Lesson | Notebook | Colab |
|---|---|---|
| L1: Reading, showing and saving images (BGR vs RGB) | [`Ch01_L01_Reading_Showing_Saving_Images.ipynb`](chapters/ch01-opencv/Ch01_L01_Reading_Showing_Saving_Images.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch01-opencv/Ch01_L01_Reading_Showing_Saving_Images.ipynb) |
| L2: Resize, crop, rotate and draw | [`Ch01_L02_Resize_Crop_Rotate_Draw.ipynb`](chapters/ch01-opencv/Ch01_L02_Resize_Crop_Rotate_Draw.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch01-opencv/Ch01_L02_Resize_Crop_Rotate_Draw.ipynb) |
| L3: Color spaces (HSV) and isolating a color | [`Ch01_L03_Color_Spaces_Isolate_Color.ipynb`](chapters/ch01-opencv/Ch01_L03_Color_Spaces_Isolate_Color.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch01-opencv/Ch01_L03_Color_Spaces_Isolate_Color.ipynb) |
| L4: Brightness, contrast and noise removal | [`Ch01_L04_Brightness_Contrast_Noise.ipynb`](chapters/ch01-opencv/Ch01_L04_Brightness_Contrast_Noise.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch01-opencv/Ch01_L04_Brightness_Contrast_Noise.ipynb) |
| L5: Thresholding and morphology | [`Ch01_L05_Thresholding_Morphology.ipynb`](chapters/ch01-opencv/Ch01_L05_Thresholding_Morphology.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch01-opencv/Ch01_L05_Thresholding_Morphology.ipynb) |
| L6: Edge detection and contours | [`Ch01_L06_Edges_Contours.ipynb`](chapters/ch01-opencv/Ch01_L06_Edges_Contours.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch01-opencv/Ch01_L06_Edges_Contours.ipynb) |
| L7: Perspective transform and feature matching (intro) | [`Ch01_L07_Perspective_Feature_Matching.ipynb`](chapters/ch01-opencv/Ch01_L07_Perspective_Feature_Matching.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch01-opencv/Ch01_L07_Perspective_Feature_Matching.ipynb) |
| Project 1: Document scanner (student version) | [`Ch01_P1_Document_Scanner_Student.ipynb`](chapters/ch01-opencv/Ch01_P1_Document_Scanner_Student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch01-opencv/Ch01_P1_Document_Scanner_Student.ipynb) |

#### Chapter 2: Video and real-time vision

| Lesson | Notebook | Colab |
|---|---|---|
| L1: Video, webcam and FPS | [`Ch02_L01_Video_Webcam_FPS.ipynb`](chapters/ch02-video/Ch02_L01_Video_Webcam_FPS.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch02-video/Ch02_L01_Video_Webcam_FPS.ipynb) |
| L2: Real-time color tracking | [`Ch02_L02_Color_Tracking.ipynb`](chapters/ch02-video/Ch02_L02_Color_Tracking.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch02-video/Ch02_L02_Color_Tracking.ipynb) |
| L3: Motion detection with background subtraction | [`Ch02_L03_Motion_Detection.ipynb`](chapters/ch02-video/Ch02_L03_Motion_Detection.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch02-video/Ch02_L03_Motion_Detection.ipynb) |
| Project 2: Guard camera, automatic recording on motion (student version) | [`Ch02_P2_Guard_Camera_Student.ipynb`](chapters/ch02-video/Ch02_P2_Guard_Camera_Student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch02-video/Ch02_P2_Guard_Camera_Student.ipynb) |

#### Chapter 3: Face, hands and body with MediaPipe

| Lesson | Notebook | Colab |
|---|---|---|
| L1: Ready-made models and MediaPipe Tasks: face | [`Ch03_L01_MediaPipe_Face.ipynb`](chapters/ch03-mediapipe/Ch03_L01_MediaPipe_Face.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch03-mediapipe/Ch03_L01_MediaPipe_Face.ipynb) |
| L2: Hand tracking and finger counting | [`Ch03_L02_Hand_Finger_Counting.ipynb`](chapters/ch03-mediapipe/Ch03_L02_Hand_Finger_Counting.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch03-mediapipe/Ch03_L02_Hand_Finger_Counting.ipynb) |
| L3: Pose, joint angles and repetition counting | [`Ch03_L03_Pose_Angles_Reps.ipynb`](chapters/ch03-mediapipe/Ch03_L03_Pose_Angles_Reps.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch03-mediapipe/Ch03_L03_Pose_Angles_Reps.ipynb) |
| L4: From gesture to action: smoothing, pinch click, virtual mouse | [`Ch03_L04_Gesture_To_Action.ipynb`](chapters/ch03-mediapipe/Ch03_L04_Gesture_To_Action.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch03-mediapipe/Ch03_L04_Gesture_To_Action.ipynb) |
| Project 3: Gesture control (student version) | [`Ch03_P3_Gesture_Control_Student.ipynb`](chapters/ch03-mediapipe/Ch03_P3_Gesture_Control_Student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch03-mediapipe/Ch03_P3_Gesture_Control_Student.ipynb) |

#### Chapter 4: Deep learning for images

| Lesson | Notebook | Colab |
|---|---|---|
| L1: What is a neural network? (visual intuition) | [`Ch04_L01_Neural_Network_Intuition.ipynb`](chapters/ch04-deep-learning/Ch04_L01_Neural_Network_Intuition.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch04-deep-learning/Ch04_L01_Neural_Network_Intuition.ipynb) |
| L2: PyTorch essentials | [`Ch04_L02_PyTorch_Essentials.ipynb`](chapters/ch04-deep-learning/Ch04_L02_PyTorch_Essentials.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch04-deep-learning/Ch04_L02_PyTorch_Essentials.ipynb) |
| L3: First classifier: an MLP on Fashion-MNIST | [`Ch04_L03_First_Classifier_MLP.ipynb`](chapters/ch04-deep-learning/Ch04_L03_First_Classifier_MLP.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch04-deep-learning/Ch04_L03_First_Classifier_MLP.ipynb) |
| L4: Convolutional neural networks | [`Ch04_L04_CNN.ipynb`](chapters/ch04-deep-learning/Ch04_L04_CNN.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch04-deep-learning/Ch04_L04_CNN.ipynb) |
| L5: Custom datasets and data augmentation | [`Ch04_L05_Custom_Dataset_Augmentation.ipynb`](chapters/ch04-deep-learning/Ch04_L05_Custom_Dataset_Augmentation.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch04-deep-learning/Ch04_L05_Custom_Dataset_Augmentation.ipynb) |
| L6: Transfer learning | [`Ch04_L06_Transfer_Learning.ipynb`](chapters/ch04-deep-learning/Ch04_L06_Transfer_Learning.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch04-deep-learning/Ch04_L06_Transfer_Learning.ipynb) |
| L7: Evaluating a model | [`Ch04_L07_Evaluation.ipynb`](chapters/ch04-deep-learning/Ch04_L07_Evaluation.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch04-deep-learning/Ch04_L07_Evaluation.ipynb) |
| L8: Architecture roadmap (intro) | [`Ch04_L08_Architecture_Roadmap.ipynb`](chapters/ch04-deep-learning/Ch04_L08_Architecture_Roadmap.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch04-deep-learning/Ch04_L08_Architecture_Roadmap.ipynb) |
| Project 4: Custom image classifier (student version) | [`Ch04_P4_Image_Classifier_Student.ipynb`](chapters/ch04-deep-learning/Ch04_P4_Image_Classifier_Student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KianShojaei/applied-computer-vision-python/blob/main/chapters/ch04-deep-learning/Ch04_P4_Image_Classifier_Student.ipynb) |

## How to run

### Option 1 (recommended): Google Colab

No installation and a free GPU. For chapters that train models (chapter 4 and later), choose a GPU in Colab: **Runtime > Change runtime type**.

### Option 2: locally

```bash
git clone https://github.com/KianShojaei/applied-computer-vision-python-course.git
cd applied-computer-vision-python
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

Each project comes as a **student version**: explanations of the concepts, cells where you write your own code (between `YOUR CODE START` and `YOUR CODE END`) and automatic check cells that print `PASS` or `FAIL` with a short hint. The instructor solutions are not published in this repository.

## Repository structure

```text
applied-computer-vision-python/
  README.md
  LICENSE                 # code license
  CITATION.cff
  requirements.txt
  .gitignore
  docs/THIRD_PARTY.md     # tools, models, fonts and images, with their licenses
  syllabus/               # the full course syllabus
  chapters/
    ch00-introduction/
    ch01-opencv/
    ch02-video/
    ch03-mediapipe/
    ch04-deep-learning/
```

## Notebook appearance

The notebooks use a dark, right-to-left design (Vazirmatn font) that renders fully in **Jupyter**, **JupyterLab** and **VS Code**. GitHub's built-in notebook preview strips some of the styling and shows a simpler page. For the full design, open the notebook in Colab or Jupyter.

## Contributing and reporting issues

Found a bug or a confusing explanation? Please open an [issue](https://github.com/KianShojaei/applied-computer-vision-python/issues) and include: the notebook and cell, the full error message, your operating system and Python version, and whether you ran it on Colab or locally. Fixes to wording and typos are welcome as pull requests.

## License

- **Code:** [MIT](LICENSE).
- **Course text, explanations and notebook design:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- Third-party tools, models, fonts and images keep their own licenses; see [docs/THIRD_PARTY.md](docs/THIRD_PARTY.md).

## Citation

If you use this material in teaching or research, please cite it using the [CITATION.cff](CITATION.cff) file (GitHub shows a **Cite this repository** button).

## About the author

**Kian Shojaei**: AI researcher and computer vision engineer, computer engineering student at Shahid Bahonar University of Kerman. [GitHub](https://github.com/KianShojaei)
