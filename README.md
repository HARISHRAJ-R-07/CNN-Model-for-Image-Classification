<div align="center">

# 🌸 Flower Classification using a CNN

### Deep learning model that identifies 5 types of flowers from images

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)
![Task](https://img.shields.io/badge/Task-Image%20Classification-8A2BE2)
![Val Accuracy](https://img.shields.io/badge/Validation%20Accuracy-68.8%25-2E8B57)

🌼 Daisy &nbsp;•&nbsp; 🌿 Dandelion &nbsp;•&nbsp; 🌹 Roses &nbsp;•&nbsp; 🌻 Sunflowers &nbsp;•&nbsp; 🌷 Tulips

*Assignment 9 · Module 5 · Data Scientist Course*  
**Author: Harishraj**

</div>

---

## 📑 Table of Contents

1. [Problem Statement](#-problem-statement)
2. [Dataset](#-dataset)
3. [Project Structure](#-project-structure)
4. [Approach](#-approach)
5. [Model Architecture](#-model-architecture)
6. [Results](#-results)
7. [Analysis](#-analysis)
8. [Possible Improvements](#-possible-improvements)
9. [How to Run](#-how-to-run)
10. [Tools Used](#-tools-used)
11. [What I Learned](#-what-i-learned)

---

## 🎯 Problem Statement

A horticulture company wants to **automate flower identification** using deep learning.
The goal of this project is to build a **Convolutional Neural Network (CNN)** that looks at a flower image and predicts which of the **5 categories** it belongs to.

## 🗂️ Dataset

| Item | Details |
|---|---|
| Source | TensorFlow Flower Photos dataset |
| Total images | **3,670** |
| Classes | **5** (daisy, dandelion, roses, sunflowers, tulips) |
| Training images | **2,936** (80%) |
| Validation images | **734** (20%) |
| Image size | 180 × 180 pixels |
| Batch size | 32 |

🔗 Download link: <https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz>

The dataset is downloaded automatically when you run the notebook. More details are in [`dataset/README.md`](dataset/README.md).

### 🖼️ Sample training images

<p align="center">
  <img src="output_images/sample_training_images.png" width="500" alt="Sample training images">
</p>

## 📁 Project Structure

```
CNN_Image_Classification/
│
├── 📂 dataset/              # dataset download info
├── 📓 cnn_model.ipynb       # complete implementation (Tasks 1 to 5)
├── 🤖 trained_model.h5      # trained CNN model
├── 📄 requirements.txt      # Python libraries
├── 📘 README.md             # project documentation
└── 📂 output_images/        # sample images, predictions, training curves
```

## 🛠️ Approach

| Step | What was done |
|---|---|
| **1. Data preparation** | Loaded images, resized to 180×180, split 80/20 (`seed=123`), used `cache`, `shuffle` (training only) and `prefetch` |
| **2. Build CNN** | Keras `Sequential` model with Convolution, ReLU, Pooling, Flatten and Dense layers |
| **3. Compile & train** | Adam optimizer, sparse categorical cross-entropy loss, accuracy metric, 10 epochs |
| **4. Evaluate** | Validation loss and accuracy, plus predictions on sample images |
| **5. Analyze** | Training vs validation curves, discussion, and improvement ideas |

> 💡 **Normalization:** pixel values are scaled from 0–255 to 0–1 using a `Rescaling(1./255)` layer inside the model.

## 🧠 Model Architecture

| # | Layer | Output Shape | Parameters |
|---|---|---|---|
| 1 | Rescaling (1/255) | 180 × 180 × 3 | 0 |
| 2 | Conv2D (16 filters, 3×3, ReLU) | 178 × 178 × 16 | 448 |
| 3 | MaxPooling2D | 89 × 89 × 16 | 0 |
| 4 | Conv2D (32 filters, 3×3, ReLU) | 87 × 87 × 32 | 4,640 |
| 5 | MaxPooling2D | 43 × 43 × 32 | 0 |
| 6 | Conv2D (64 filters, 3×3, ReLU) | 41 × 41 × 64 | 18,496 |
| 7 | MaxPooling2D | 20 × 20 × 64 | 0 |
| 8 | Flatten | 25,600 | 0 |
| 9 | Dense (128, ReLU) | 128 | 3,276,928 |
| 10 | Dropout (0.5) | 128 | 0 |
| 11 | Dense (5, Softmax) | 5 | 645 |

**Total parameters: 3,301,157**

## 📊 Results

| Metric | Value |
|---|---|
| Training accuracy (epoch 10) | **93.43%** |
| Validation accuracy (epoch 10) | **68.80%** |
| Validation loss (epoch 10) | 1.1173 |
| Best validation accuracy | 70.44% (epoch 7) |
| Lowest validation loss | 0.9049 (epoch 6) |

### 📈 Training and validation curves

<p align="center">
  <img src="output_images/training_validation_curves.png" width="700" alt="Training and validation curves">
</p>

### 🔍 Sample predictions

Five validation images were tested. The model got **3 out of 5** correct.
This is only a small demo sample, not a measure of the model's overall accuracy.

| Image | Actual | Predicted | Result |
|---|---|---|---|
| <img src="output_images/sample_prediction_1.png" width="150"> | dandelion | roses | ❌ |
| <img src="output_images/sample_prediction_2.png" width="150"> | daisy | dandelion | ❌ |
| <img src="output_images/sample_prediction_3.png" width="150"> | sunflowers | sunflowers | ✅ |
| <img src="output_images/sample_prediction_4.png" width="150"> | roses | roses | ✅ |
| <img src="output_images/sample_prediction_5.png" width="150"> | tulips | tulips | ✅ |

## 🔬 Analysis

- 📈 Training accuracy keeps rising to about **93%**, but validation accuracy stays around **65–70%**.
- 📉 Validation loss is lowest at **epoch 6**, then goes up while training loss keeps going down.
- ⚠️ This is **overfitting**: the model memorizes the training images and does not generalize well to new ones.
- 📦 The dataset is small (about 2,900 training images), and a model with about 3.3 million parameters can easily memorize it.
- 🧹 A few images in the dataset are noisy (for example, photos with people), which also limits accuracy.

## 🚀 Possible Improvements

| # | Improvement | Why it helps |
|---|---|---|
| 1 | **Data augmentation** (flip, rotate, zoom) | Gives the model varied images, so it cannot just memorize |
| 2 | **Early stopping** | Stops training when validation loss stops improving |
| 3 | **Transfer learning** (for example MobileNetV2) | Uses features already learned from millions of images |
| 4 | Different optimizer or learning rate | Can change how smoothly the model learns |
| 5 | Keras Functional API | Allows more flexible architectures, such as transfer learning models |

## ▶️ How to Run

**1. Clone the repository**
```bash
git clone <your-repository-link>
cd CNN_Image_Classification
```

**2. Install the libraries**
```bash
pip install -r requirements.txt
```

**3. Run the notebook**

Open `cnn_model.ipynb` in Jupyter Notebook or Google Colab and run all cells from top to bottom.
A GPU runtime in Colab makes training much faster.

**4. Load the trained model**
```python
import tensorflow as tf

model = tf.keras.models.load_model("trained_model.h5")
```

## 🧰 Tools Used

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/-Keras-D00000?logo=keras&logoColor=white)
![NumPy](https://img.shields.io/badge/-NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557C)
![Colab](https://img.shields.io/badge/-Colab-F9AB00?logo=googlecolab&logoColor=white)
![GitHub](https://img.shields.io/badge/-GitHub-181717?logo=github&logoColor=white)

## 🎓 What I Learned

- Loading and preprocessing an image dataset with `tf.data`
- Building a CNN with Convolution, ReLU, Pooling, Flatten and Dense layers
- Compiling, training and evaluating a deep learning model
- Reading training and validation curves to detect overfitting
- Suggesting practical improvements to a model

---

<div align="center">

⭐ *If you found this project useful, feel free to star the repository.*

</div>
