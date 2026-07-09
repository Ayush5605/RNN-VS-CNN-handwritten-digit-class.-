# 📝 Handwritten Digit Recognition using CNN and RNN

A Deep Learning project that compares the performance of **Convolutional Neural Networks (CNN)** and **Recurrent Neural Networks (RNN)** for handwritten digit classification using the **MNIST dataset**.

The objective of this project is to analyze how CNNs and RNNs perform on image classification tasks and compare their accuracy, architecture, and learning capabilities.

---

## 📌 Project Overview

This project implements two different deep learning models:

- **Convolutional Neural Network (CNN)** for extracting spatial features from images.
- **Recurrent Neural Network (RNN)** by treating each image row as a sequence.

Both models are trained and evaluated on the MNIST handwritten digit dataset.

---

## 📂 Dataset

- **Dataset:** MNIST
- **Training Images:** 60,000
- **Testing Images:** 10,000
- **Image Size:** 28 × 28 pixels
- **Classes:** 10 (Digits 0–9)

---

## 🛠️ Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 🧠 Models Implemented

### 1. Convolutional Neural Network (CNN)

**Architecture**

- Conv2D
- ReLU Activation
- Max Pooling
- Fully Connected Layers
- Softmax (via CrossEntropyLoss)

### Performance

- **Test Accuracy:** **98.96%**

---

### 2. Recurrent Neural Network (RNN)

**Architecture**

- Simple RNN Layer
- Fully Connected Layer

The 28×28 image is treated as a sequence of 28 rows, where each row contains 28 pixel values.

### Performance

- **Test Accuracy:** **95.65%**

---

## 📊 Model Comparison

| Model | Test Accuracy |
|--------|--------------:|
| CNN | **98.96%** |
| RNN | **95.65%** |

CNN outperformed the RNN by effectively learning spatial features such as edges, curves, and shapes, making it more suitable for image classification tasks.

---

## 🚀 Project Workflow

1. Load the MNIST dataset
2. Preprocess images using PyTorch transforms
3. Create DataLoaders
4. Build CNN and RNN architectures
5. Train both models
6. Evaluate model performance
7. Compare accuracy and results

---

## 📈 Results

- CNN achieved higher accuracy due to its ability to capture local spatial features.
- RNN successfully classified handwritten digits but was less effective since it processes images as sequential data rather than spatial data.
- The comparison demonstrates why CNNs are the preferred choice for computer vision tasks.

---

## 📷 Sample Prediction

The trained models can predict handwritten digits from unseen MNIST images with high accuracy.

---

## ▶️ How to Run

```bash
git clone <repository-url>

cd Handwritten-Digit-Recognition

pip install -r requirements.txt

jupyter notebook
```

Run the CNN and RNN notebooks to train and evaluate the models.

---

## 📌 Future Improvements

- Implement LSTM and GRU models
- Experiment with deeper CNN architectures
- Add confusion matrix and classification report
- Apply data augmentation
- Deploy the model using Streamlit or Flask

---

## 👨‍💻 Author

**Ayush Auti**

Computer Engineering Student | Full Stack Developer | AI/ML Enthusiast