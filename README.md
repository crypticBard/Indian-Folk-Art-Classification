# Classification of Indian Folk Art Using Deep Learning

![Python](https://img.shields.io/badge/Python-3.10-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![YOLOv8](https://img.shields.io/badge/YOLO-v8-purple)
![License](https://img.shields.io/badge/License-MIT-green)

A comparative analysis of Indian Folk Art classification using Classical Computer Vision (SVM + Texture Features) vs. Deep Learning (ResNet-50, EfficientNet-B0, InceptionV3). This project also implements object detection for specific art entities using YOLOv8.

## 📄 Project Overview
* **Objective:** Digital preservation of cultural heritage by classifying 7 distinct Indian art styles: *Gond, Kalighat, Madhubani, Phad, Warli, Tanjore, and Pattachitra*.
* **Methods:**
    * **Classical:** HSV Histograms + Generalized Co-occurrence Matrix (GCM) + LBP/Center-Symmetric LBP + Canny Edge Detection → SVM (Linear Kernel).
    * **Deep Learning:** Transfer Learning with Fine-Tuning on ImageNet-pretrained models.
    * **Object Detection:** YOLOv8 for entity tagging (e.g., "Deity", "Human") in Kalighat paintings.

## 📊 Performance Results

### 1. Classification (Test Set)
| Model | Epochs | Test Accuracy | Notes |
| :--- | :--- | :--- | :--- |
| **EfficientNet-B0** | 25 | **95.96%** | **Best Performing Model** (Superior Generalization) |
| **InceptionV3** | 25 | 91.65% | High training accuracy but observed overfitting |
| **ResNet-50** | 25 | 90.51% | Stable baseline performance |
| **SVM (Classical)** | N/A | 74.03% | Baseline reference (10-fold CV) |

### 2. Object Detection (Kalighat Paintings)
Comparison of YOLOv8 variants trained for 25 epochs:

| Model | mAP@50 | Precision | Verdict |
| :--- | :--- | :--- | :--- |
| **YOLOv8-Small** | **0.439** | **0.637** | **Optimal Balance** |
| YOLOv8-Nano | *Lower* | - | Faster but less accurate |
| YOLOv8-Medium | *Lower* | - | Suffered from data scarcity relative to size |

> **Note:** Deep Learning experiments were capped at 25 epochs. The provided notebooks allow for extended training if resources permit.

## 📂 Repository Structure
* `data/`: Placeholder for datasets. See download instructions below.
* `docs/`: Contains the full **Project Report (PDF)**.
* `models/`: Contains download links for the trained `.keras` and `.pt` models.
* `notebooks/`: Contains the complete training pipelines.
    * `01_Classical_CV_SVM.ipynb`: Feature extraction (HSV/GCM/LBP) and SVM training.
    * `02_EfficientNet_FineTuning.ipynb`: EfficientNet pipeline (**Best Model**).
    * `03_Inception_FineTuning.ipynb`: InceptionV3 pipeline.
    * `04_ResNet_Experiment.ipynb`: ResNet-50 pipeline.
    * `05_YOLO_Object_Detection.ipynb`: YOLOv8 training and inference.

## 💾 Dataset & Usage
To run these notebooks, you must place the required zip files into the **root directory** or upload them to your Colab session. The notebooks will automatically extract them to `data/`.

### 1. Datasets
Download these files (links provided in `data/README.md`) and place them in the **Root Directory**:
* `final_dataset.zip` (Classification Images)
* `kalighat_paintings_annotated.zip` (YOLO Annotations)

### 2. Trained Models
You can download the trained weights directly to skip training.
* Navigate to the **`models/`** folder and follow the links in the README there.

### 3. Execution
1.  Upload the zip files to your environment.
2.  Run the desired notebook from `notebooks/`.
3.  The script will detect the zip, extract it to `data/`, and begin training.

## 📚 References
This project builds upon the following research:
1. "FOLKTALENT: Enhancing Classification and Tagging of Indian Folk Paintings." [arXiv:2405.08776](https://arxiv.org/abs/2405.08776)
2. Bhatt, M., & Mehta, A. "Folk art classification using support vector machine." [ResearchGate](https://www.researchgate.net/publication/382785688)

## 🛡️ Acknowledgements & Licenses
* **Indian Paintings Dataset:** Portions of the dataset used in this project were sourced from [Kaggle (Indian Paintings Dataset)](https://www.kaggle.com/datasets/ajg117/indian-paintings-dataset) and [Roboflow (IndianArt1)](https://universe.roboflow.com/indianart/indianart1) licensed under the **MIT License**.
* **Object Detection:** The Kalighat annotations were manually created using Roboflow.
* **Project License:** This repository is licensed under the MIT License.

---
*Authors: Anay Singh & Lokesh Pareek*
