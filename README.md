# 🧠 CIFAR-10 Image Classification using Convolutional Neural Networks (CNN)

This project builds and trains a Convolutional Neural Network (CNN) to classify images from the CIFAR-10 dataset into 10 object categories.  
It includes full preprocessing, model training, evaluation, and visualization to demonstrate end-to-end deep learning workflow.

---

## 📂 Project Structure


---

## 🧩 Dataset

**CIFAR-10 Dataset**
- 60,000 color images (32x32 pixels)
- 10 classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck  
- Split into:
  - 70% Training
  - 15% Validation
  - 15% Testing

Loaded directly from `tensorflow.keras.datasets`.

---

## ⚙️ Data Preprocessing

- Normalized pixel values to range `[0, 1]`
- Converted labels to one-hot encoding using `to_categorical`
- Split dataset into training, validation, and testing sets
- Visualized sample images before training

---

## 🧠 Model Architecture

**Model Name:** `CIFAR10_Classifier`

| Layer Type       | Filters/Units | Activation | Other |
|------------------|---------------|-------------|--------|
| Conv2D + BN + MaxPooling | 32 | ReLU | Dropout(0.25) |
| Conv2D + BN + MaxPooling | 64 | ReLU | Dropout(0.3)  |
| Conv2D + BN + MaxPooling | 128 | ReLU | Dropout(0.4)  |
| Flatten + Dense | 256 | ReLU | Dropout(0.5) |
| Output Layer | 10 | Softmax | — |

**Optimizer:** Adam (lr=0.001)  
**Loss Function:** Categorical Crossentropy  
**Metrics:** Accuracy  

---

## 📈 Model Training

- Trained for 10 epochs with batch size 64
- EarlyStopping and ReduceLROnPlateau used for optimization
- Saved best model as `cnn_cifar10_model.h5`

---

## 📊 Evaluation Metrics

- **Accuracy:** ~80–85% on test set  
- **Precision, Recall, F1-Score** generated using `classification_report`
- **Confusion Matrix** plotted for class-wise performance
- **Training vs Validation Accuracy/Loss** graphs included

---

## 🖼️ Visualization

- Sample training images with labels
- Training vs Validation curves (Accuracy & Loss)
- Correct (green) and incorrect (red) predictions visualized

---

## 💾 Deliverables

- ✅ `cnn_cifar10_model.h5` — Trained model  
- ✅ `cifar10_cnn.ipynb` — Source notebook  
- ✅ `report.pdf` — Technical summary report  
- ✅ `README.md` — Documentation file  

---

## 📚 Libraries Used

- TensorFlow / Keras  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## ✍️ Author

**Varun Kumar**  
AI & Data Science Enthusiast | Python • Deep Learning • Power BI  
📧 *vkabhi1103@gmail.com
📅 *Project Completed: November 2025*
