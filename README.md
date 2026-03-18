# Project Name: Sign Language Recognition System

A robust pipeline for gesture recognition using **MediaPipe** for feature extraction and **Google Colab (T4 GPU)** for cloud-based model training.

## 🛠️ Technical Workflow

### 1. Data Collection & Preprocessing

To ensure model variance and robustness, the dataset was built using the following pipeline:

* **Video Acquisition:** Recorded multiple subjects performing the same sign repeatedly across various angles and lighting conditions.
* **Segmentation:** Raw videos were sliced into individual action clips.
* **Frame Extraction:** Clips were decomposed into constituent frames.
* **Optimization:** All images were resized and compressed to **256x256 px** to optimize storage and training speed.

### 2. Training Strategy

The project differentiates between static and dynamic gesture recognition:

* **Static Training:** Focuses on sub-action components that construct complex words. This reduces computational overhead and increases detection accuracy compared to full-word recognition.
* **Dynamic Training:** Sequences of frames are categorized into temporal segments to train the model on movement patterns.

### 3. Feature Extraction & Cloud Training

Since local hardware is limited, the following stack is utilized:

* **Feature Extraction:** MediaPipe is used locally to convert raw frames into hand gesture coordinate data (landmarks) for both hands.
* **Compute:** Data is uploaded to the cloud for training on **Google Colab** using an **NVIDIA T4 GPU**.

## 💻 Hardware Limitations (Local)

The local environment is utilized for preprocessing and inference testing only:

* **CPU:** 12th Gen Intel(R) Core(TM) i5-12450H
* **RAM:** 8GB
* **GPU:** Integrated Intel UHD Graphics (No dedicated GPU)