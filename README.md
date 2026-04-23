# 🎭 Deepfake Image Detection: Real vs. Fake Faces

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://www.tensorflow.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)

## 📌 Overview
This repository contains a deep learning and computer vision pipeline designed to classify facial images as either **Real** or **Fake** (AI-generated/Deepfake). The notebook covers the end-to-end process of data acquisition, image preprocessing, and array normalization, setting the foundation for training a Convolutional Neural Network (CNN) classifier.

## 🗄️ Dataset
The project utilizes the **[140k Real and Fake Faces](https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces)** dataset from Kaggle.
* **Size:** ~140,000 images.
* **Classes:** * `real` (Authentic human faces)
  * `fake` (Synthetically generated faces)
* **Goal:** Binary classification.

## 🛠️ Tech Stack & Libraries
* **NumPy:** Mathematical operations and array formatting.
* **OpenCV (`cv2`):** Image processing and resizing.
* **Matplotlib:** Data visualization.
* **TensorFlow / Keras:** Deep learning framework for model architecture.

## ⚙️ Methodology & Pipeline

1. **Environment Setup:** Configured for Google Colab with essential libraries.
2. **Kaggle API Integration:** Secure, automated dataset downloading using `kaggle.json`.
3. **Data Preprocessing:**
   * **Parsing:** Iterating through the `dataset/real` and `dataset/fake` directories.
   * **Resizing:** Standardizing all images to `128x128` pixels using OpenCV to ensure uniform input shape for the neural network.
   * **Array Conversion:** Converting image data into NumPy arrays.
   * **Normalization:** Scaling pixel values between `0` and `1` (by dividing by `255.0`) to optimize gradient descent and model convergence.

## 🚀 How to Run

### Prerequisites
To run this notebook, you will need a Kaggle account and an API token.
1. Go to your Kaggle account settings and click **"Create New API Token"**. This will download a `kaggle.json` file.
2. Clone this repository and open `Deepseek_Prediction.ipynb` in **Google Colab**.

### Execution
1. Run the first few setup cells to install dependencies (`numpy`, `opencv-python`, `matplotlib`, `tensorflow`).
2. When prompted by the `files.upload()` cell, upload your `kaggle.json` file.
3. The notebook will automatically configure the Kaggle API, download the dataset, unzip it, and process the images.

## 📈 Next Steps (Roadmap)
- [x] Establish Kaggle API connection and download data.
- [x] Process and normalize image data (128x128 resolution).
- [ ] Implement a CNN architecture (e.g., custom CNN or Transfer Learning via ResNet/VGG16).
- [ ] Train the classification model and monitor accuracy/loss metrics.
- [ ] Evaluate the model using a confusion matrix and classification report.
- [ ] Develop an inference script to test single unseen images.
