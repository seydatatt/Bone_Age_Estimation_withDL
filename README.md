# 🦴 Bone Age Estimation with Deep Learning

This project is a **deep learning application** designed to estimate
bone age from hand/wrist X-ray images. It uses **transfer learning**
with the **Xception** model as the base.

## 📂 Contents

-   [About the Project](#-about-the-project)
-   [Dataset](#-dataset)
-   [Installation](#-installation)
-   [Model Architecture](#-model-architecture)
-   [Training](#-training)
-   [Prediction and Visualization](#-prediction-and-visualization)
-   [Results](#-results)
-   [License](#-license)

------------------------------------------------------------------------

## 📄 About the Project

In this study, the RSNA (Radiological Society of North America) bone age
dataset is used to predict bone age as a regression problem using a deep
learning model.

-   **Goal:** Predict bone age (in months) from hand/wrist X-ray images.
-   **Approach:** Transfer learning + fine-tuning (Xception model).
-   **Output:** A single numeric value (bone age in months).

------------------------------------------------------------------------

## 📊 Dataset

-   **Source:** [RSNA Bone Age Dataset
    (Kaggle)](https://www.kaggle.com/datasets/kmader/rsna-bone-age)
-   **Files:**
    -   `boneage-training-dataset.csv`: Image IDs, age, gender.
    -   `boneage-training-dataset/`: PNG X-ray images.

The project automatically maps `id` to the `.png` file paths for each
record.

------------------------------------------------------------------------

## ⚙️ Installation

Required packages:

``` bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
```

## 🧠 Model Architecture

-   **Base model:** Xception (ImageNet weights)
-   **Layers:**
    -   Global Max Pooling
    -   Flatten
    -   Dense (5, ReLU)
    -   Dense (1, Linear) → Bone age prediction

The model is compiled with **Mean Squared Error (MSE)** loss and the
`Adam` optimizer.

------------------------------------------------------------------------

## 🏋️‍♂️ Training

-   Images resized to 256x256.
-   **Data Augmentation**:
    -   rotation_range=180°
    -   zoom_range=0.25
    -   brightness_range=\[0.2,0.5\]
    -   width_shift_range=0.2
    -   height_shift_range=0.2
    -   horizontal_flip=True
    -   shear_range=0.05
-   **Batch Size:** 8
-   **Epochs:** 2 (for demonstration)
-   **EarlyStopping:** Monitors `val_loss` and restores the best
    weights.

------------------------------------------------------------------------

## 📈 Results

-   The model's `val_loss` and `loss` curves can be analyzed to evaluate
    overfitting.
-   Predictions are displayed with real and predicted ages on the X-ray
    images.

------------------------------------------------------------------------

## 📝 License

This project is for educational purposes and follows the [Kaggle license
terms](https://www.kaggle.com/datasets/kmader/rsna-bone-age) of the RSNA
Bone Age Dataset.
