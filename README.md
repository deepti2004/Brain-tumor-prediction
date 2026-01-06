# 🧠 Brain Tumor Classification Using CNN

This project implements a Convolutional Neural Network (CNN) to classify brain tumors from MRI images. A Flask-based web application allows users to upload MRI scans and receive real-time predictions indicating the presence or absence of a brain tumor.

## 🚀 Features
- CNN model trained from scratch (not pre-trained)
- Binary classification: Brain Tumor / No Brain Tumor
- Flask web interface for image upload and prediction
- Real-time inference using a trained `.h5` model

## 🛠️ Tech Stack
- Python
- TensorFlow / Keras
- Flask
- OpenCV
- NumPy
- Scikit-learn
- PIL

## 📂 Project Structure
- `app.py` – Flask web application  
- `train.py` – CNN model training script  
- `maintest.py` – Script to test predictions on a single MRI image  
- `BrainTumor10EpochsCategorical.h5` – Trained CNN model  

## 📊 Dataset
The dataset consists of MRI images categorized into:
- `yes/` – MRI images with brain tumor
- `no/` – MRI images without brain tumor

Dataset source (Kaggle):  
https://www.kaggle.com/datasets/ahmedhamada0/brain-tumor-detection


