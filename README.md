# A Lesion-Based Diabetic Retinopathy Detection Through Hybrid Deep Learning Model

## 📌 About the Project

Diabetic Retinopathy (DR) is a retinal disease caused by diabetes that can lead to vision loss if it is not detected at an early stage.

This project develops a **deep learning-based system for retinal disease detection using fundus images**. The system analyzes retinal images and predicts the corresponding disease class.

The project uses the **RFMiD (Retinal Fundus Multi-Disease Image Dataset)** and focuses on four classes:

* **Normal**
* **Diabetic Retinopathy (DR)**
* **Optic Disc Cupping (ODC)**
* **Macular Hemorrhage (MH)**

The project compares an existing CNN model, a ResNet50-based model, and an extended model using **Adam optimization and optimized padding**.

The extension model achieved the best reported accuracy of **95%**.

---

## 🎯 Objectives

The main objectives of this project are:

* To automatically detect retinal diseases from fundus images.
* To reduce dependency on completely manual retinal image analysis.
* To use deep learning for automatic feature extraction.
* To handle class imbalance using data augmentation.
* To compare different deep learning models.
* To improve classification accuracy and computational efficiency.
* To provide a simple interface for training and prediction.

---

## 🩺 Why This Project?

Traditional retinal disease detection requires examination by an experienced ophthalmologist. This can be time-consuming and may not always be easily accessible.

An automated system can help by:

* Processing retinal images quickly.
* Providing consistent predictions.
* Supporting early screening.
* Helping in large-scale retinal image analysis.

The proposed system is intended as a **diagnostic support system**, not a replacement for a medical professional.

---

## 📊 Dataset

The project uses the **RFMiD (Retinal Fundus Multi-Disease Image Dataset)**.

The original dataset contains many retinal disease categories. For this project, four classes are selected:

| Class  | Meaning               |
| ------ | --------------------- |
| Normal | Healthy retinal image |
| DR     | Diabetic Retinopathy  |
| ODC    | Optic Disc Cupping    |
| MH     | Macular Hemorrhage    |

The selected classes have an unequal number of images. Therefore, data augmentation is used to create additional training samples and improve model learning.

---

## 🔄 Data Augmentation

To improve the model's ability to handle different retinal image variations, the following augmentation techniques are used:

* Rotation
* Shear transformation
* Horizontal flipping

The project uses a rotation range of **15°** and a shear range of **0.8**, along with horizontal flipping.

---

## ⚙️ Data Preprocessing

Before training, retinal images are processed to make them suitable for the deep learning models.

The main preprocessing steps are:

1. Load the retinal images.
2. Resize the images to the required input size.
3. Normalize pixel values between 0 and 1.
4. Shuffle the dataset.
5. Convert class labels into categorical form.
6. Apply data augmentation.
7. Split the data into training, validation, and testing sets.

---

## 🧠 Models Used

### 1. Existing CNN

A custom Convolutional Neural Network is used as the baseline model.

It contains:

* Convolution layers
* Batch Normalization
* Max Pooling
* ReLU activation
* Fully Connected layers
* Dropout
* Softmax output layer

The model is trained using the **SGD optimizer**.

### 2. ResNet50 Model

A ResNet50-based configuration is used to improve the classification performance.

The model is trained using the **Adam optimizer**.

### 3. Extended Hybrid Model

The extension model is the main improvement introduced in this project.

The model uses:

* Convolution layers
* Max Pooling
* Batch Normalization
* Fully Connected layers
* Dropout
* Softmax
* Adam optimizer
* SAME and VALID padding

The main idea of the extension is to use **VALID padding in selected layers** to reduce feature-map size and unnecessary parameters.

This can help improve computational efficiency while retaining useful features.

---

## 🏗️ System Workflow

```text
              RFMiD Dataset
                    ↓
             Upload Dataset
                    ↓
          Image Preprocessing
                    ↓
            Data Augmentation
                    ↓
             Dataset Splitting
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
   Existing CNN   ResNet50   Extension Model
        ↓           ↓           ↓
        └───────────┼───────────┘
                    ↓
             Model Evaluation
                    ↓
       Accuracy / Precision / Recall
              / F1-Score
                    ↓
             Disease Prediction
```

---

## 📈 Performance

The project compares the performance of three models:

| Model           | Accuracy |
| --------------- | -------: |
| Existing CNN    |      80% |
| ResNet50        |      84% |
| Extension Model |  **95%** |

The extension model gives the highest reported accuracy among the three approaches.

---

## 📊 Evaluation Metrics

The models are evaluated using:

### Accuracy

Measures the percentage of correctly classified images.

### Precision

Measures how many of the predicted positive cases are actually correct.

### Recall

Measures how many of the actual positive cases are correctly detected.

### F1-Score

Provides a balance between precision and recall.

### Confusion Matrix

Shows correct and incorrect predictions for each disease class.

The project generates confusion matrices and comparison graphs for the different models.

---

## 🖥️ Application Features

The project provides a simple graphical interface that allows the user to:

* Upload the dataset.
* Preprocess the images.
* Train the CNN model.
* Train the ResNet50 model.
* Train the extension model.
* View model comparison graphs.
* View accuracy graphs.
* Upload a test image.
* Predict the retinal disease.

The implemented application contains functions for dataset upload, preprocessing, CNN training, ResNet50 training, hybrid-model training, graph generation, and prediction.

---

## 📂 Project Structure

```text
A-Lesion-Based-Diabetic-Retinopathy-Detection-Through-Hybrid-Deep-Learning-Model/
│
├── Main.py
├── test.py
├── test1.py
├── requirements.txt
├── run.bat
│
├── SelectedImages/
│   └── Selected retinal images
│
├── testImages/
│   └── Test retinal images
│
└── README.md
```

### Main Files

**Main.py**
Contains the main application, preprocessing, model training, evaluation, and prediction functions.

**test.py**
Contains testing-related code.

**test1.py**
Contains additional testing code.

**requirements.txt**
Contains the Python libraries required by the project.

**run.bat**
Windows batch file used to launch the application.

**SelectedImages/**
Contains retinal images used by the project.

**testImages/**
Contains images used for testing and prediction.

---

## 🛠️ Technologies Used

### Programming Language

* Python

### Deep Learning

* TensorFlow
* Keras
* CNN
* ResNet50

### Machine Learning

* Scikit-learn

### Image Processing

* OpenCV
* NumPy

### Visualization

* Matplotlib
* Seaborn

### GUI

* Tkinter

---

## 💻 Requirements

The project is designed to run on a system with:

* Windows 10 or above
* Python
* Minimum 4 GB RAM
* At least 500 GB storage recommended
* Required Python libraries from `requirements.txt`

The project documentation specifies Python 3.7.0 for the original implementation.

---

## 🚀 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/ParinitaMalisetty/A-Lesion-Based-Diabetic-Retinopathy-Detection-Through-Hybrid-Deep-Learning-Model.git
```

### Step 2: Open the Project Folder

```bash
cd A-Lesion-Based-Diabetic-Retinopathy-Detection-Through-Hybrid-Deep-Learning-Model
```

### Step 3: Install the Required Libraries

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

### Windows

The easiest way is to run:

```bash
run.bat
```

### Or run using Python

```bash
python Main.py
```

---

## 🧪 How to Use the Application

After launching the application:

### 1. Upload Dataset

Click **Upload Dataset** and select the retinal image dataset.

### 2. Preprocess Dataset

Click **Preprocess Dataset** to:

* Resize images
* Normalize images
* Shuffle data
* Apply augmentation
* Split the dataset

### 3. Train CNN

Click **Train CNN** to train the baseline CNN model.

### 4. Train ResNet50

Click **Train ResNet50** to train the ResNet50-based model.

### 5. Train Extension Model

Click **Train with Adam & ResNet50** to train the extended model.

### 6. Compare Models

Click **Comparison Graph** to compare the performance of the models.

### 7. View Training Graph

Click **Accuracy & Loss Graph** to view the training performance.

### 8. Predict

Click **Predict from Test**, select a retinal image, and view the predicted disease class.

---

## 📌 Results

The project produced the following reported results:

```text
Existing CNN       → 80%
ResNet50           → 84%
Extension Model    → 95%
```

The extension model achieved the highest accuracy and showed better prediction performance than the other evaluated models.

---

## ✅ Advantages

* Automated retinal disease classification.
* Reduces manual image analysis.
* Supports multi-class retinal disease detection.
* Uses data augmentation to address class imbalance.
* Provides model comparison.
* Provides graphical performance analysis.
* Provides image-based disease prediction.
* Improved performance using the extension model.

---

## ⚠️ Limitations

* Performance depends on the quality and diversity of the training data.
* The model may not perform equally well on unseen retinal diseases.
* Training deep learning models can require significant computational resources.
* Image quality can affect prediction performance.
* The system should not be used as a replacement for professional medical diagnosis.

---

## 🔮 Future Enhancements

The system can be improved in the future by:

* Adding more retinal disease classes.
* Using larger and more diverse datasets.
* Improving lesion detection and localization.
* Using advanced models such as EfficientNet or newer CNN architectures.
* Adding Explainable AI techniques such as Grad-CAM.
* Developing a web or mobile application.
* Optimizing the model for real-time prediction.
* Testing the system on independent clinical datasets.


---

## ⚠️ Medical Disclaimer

This project is intended **only for academic and research purposes**.

The predictions generated by the system should not be considered a medical diagnosis. A qualified ophthalmologist should always make the final clinical decision.

---


