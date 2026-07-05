# 💧 Water Level Classification

A deep learning project that classifies the water level in a plastic bottle using TensorFlow and Keras.

## 📌 Project Overview

This model predicts one of three water-level categories from an input image:

* 🟢 Full Water Level
* 🟡 Half Water Level
* 🔴 Overflowing

The project uses **transfer learning with MobileNetV2** to achieve accurate image classification on a custom dataset.

## 🛠️ Technologies

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib
* Pillow
* Jupyter Notebook

## 📂 Dataset

The dataset contains **486 images** divided into three classes:

| Class            | Images |
| ---------------- | -----: |
| Full Water Level |    308 |
| Half Water Level |    139 |
| Overflowing      |     39 |

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Water-Level-Classification.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
WaterBottle.ipynb
```

## 📷 Example Prediction  

Full bottle of water:
![alt text](image.png)

Half bottle of water:
![alt text](image-1.png)

Overflow:
![alt text](image-2.png)

## 👨‍💻 Author
Made by VahagnAvanesyan - https://github.com/VahagnAvanesyan

## ⭐ If you like this project
Give it a star ⭐ on GitHub