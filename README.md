# 🩺 PulseVision: Machine Learning Approach to Nadi Pariksha

## Detecting Dosha Imbalances Using Machine Learning

**PulseVision** is an exploratory machine learning approach that combines traditional **Nadi Pariksha** concepts with artificial intelligence to classify Ayurvedic **Dosha types** based on pulse-related physiological features.

The study uses a simulated **Nadi Pariksha dataset** and a **Random Forest classifier** to identify **Vata, Pitta, Kapha, and combined Dosha categories**. The model is evaluated using **5-fold cross-validation** and achieves an average classification accuracy of **98.47%** across the five folds.

> **Research Note:** This work is exploratory and does not constitute a clinically validated diagnostic system. The dataset used in the study is synthetic/simulated rather than real patient data.

---

## 📌 Overview

Nadi Pariksha is a traditional Ayurvedic approach in which pulse characteristics are interpreted in relation to the three primary Doshas:

* **Vata**
* **Pitta**
* **Kapha**

Traditional Nadi Pariksha relies heavily on practitioner expertise. PulseVision explores how machine learning can provide a structured, computational approach to analyzing pulse-related features and classifying Dosha categories.

The objective is not to replace traditional Ayurvedic expertise, but to explore how computational methods could support more objective and consistent analysis.

---

## 🎯 Objectives

The main objectives of this research are:

* To explore the application of machine learning to Nadi Pariksha.
* To classify Dosha categories using pulse-related physiological features.
* To preprocess and analyze pulse-derived data.
* To identify informative features for Dosha classification.
* To train a Random Forest classification model.
* To evaluate model performance using 5-fold cross-validation.
* To visualize feature distributions and correlations.
* To investigate the potential of AI-assisted approaches in Ayurvedic research.

The paper identifies preprocessing, combined feature selection, Random Forest classification, visualization, and cross-validation as key contributions of the study.

---

## 🧠 Dosha Classification

The system considers the following Dosha categories:

| Dosha           | Description                               |
| --------------- | ----------------------------------------- |
| **Vata**        | One of the three primary Dosha categories |
| **Pitta**       | One of the three primary Dosha categories |
| **Kapha**       | One of the three primary Dosha categories |
| **Vata-Pitta**  | Combined Dosha category                   |
| **Kapha-Pitta** | Combined Dosha category                   |
| **Vata-Kapha**  | Combined Dosha category                   |

The dataset contains individual and combined Dosha classifications represented as target labels.

---

## 📊 Dataset

The research uses a dataset named:

```text
Nadi_Pariksha_Dataset.csv
```

The dataset was created using **statistical modeling and domain knowledge** to represent physiological variations associated with different Dosha categories.

The research describes the data as **simulated/synthetic pulse-related data**, rather than real patient measurements.

### Dataset Features

The main features include:

| Feature                   | Description                                                       |
| ------------------------- | ----------------------------------------------------------------- |
| **Pulse Rate**            | Number of pulse beats occurring within one minute                 |
| **Pulse Pressure**        | Difference between systolic and diastolic blood pressure          |
| **Amplitude Variability** | Variation in the amplitude of the pulse signal                    |
| **Waveform Frequency**    | Primary frequency component of the pulse waveform                 |
| **Skin Temperature**      | Temperature measured at the skin surface                          |
| **Skin Conductance**      | Electrical conductivity of the skin                               |
| **Dosha Type**            | Target classification such as Vata, Pitta, Kapha, or combinations |

---

## 🔬 Methodology

The proposed workflow follows these major stages:

```text
Dataset Creation
       ↓
Data Preprocessing
       ↓
Feature Selection
       ↓
Train/Test Split
       ↓
5-Fold Cross-Validation
       ↓
Random Forest Training
       ↓
Dosha Prediction
       ↓
Performance Evaluation
       ↓
Data Visualization & Interpretation
```

The block diagram in the paper illustrates the flow from data collection and preprocessing through training, testing, classification, and comparison of predicted and actual outputs.

---

## ⚙️ Data Generation

The study creates simulated pulse data using synthetic statistical distributions.

Physiological variations such as:

* Age
* Gender
* Health status
* Time of day

are incorporated to make the simulated data more representative.

The study also introduces simulated noise and sensor-related artifacts using Gaussian noise and considers calibration errors.

---

## 🧹 Data Preprocessing

The preprocessing stage includes:

* Noise removal
* Missing-value handling
* Data normalization
* Label encoding
* Feature-target separation
* Training/testing dataset partitioning

Dosha categories are converted into numerical labels so that they can be processed by the machine learning model.

---

## 🔄 5-Fold Cross-Validation

To evaluate the robustness of the model, the research applies **5-fold cross-validation**.

The dataset is divided into five subsets:

```text
Fold 1 → Testing | Folds 2–5 → Training
Fold 2 → Testing | Folds 1,3–5 → Training
Fold 3 → Testing | Folds 1,2,4,5 → Training
Fold 4 → Testing | Folds 1–3,5 → Training
Fold 5 → Testing | Folds 1–4 → Training
```

The process is repeated five times and the results are averaged to obtain the final performance measure.

---

## 🌲 Random Forest Classification

The primary machine learning algorithm used in the study is **Random Forest**.

Random Forest is an ensemble learning method that constructs multiple decision trees and combines their predictions to improve robustness and classification performance.

In PulseVision, Random Forest is trained using the selected pulse-related features to classify Dosha imbalance categories.

---

## 📈 Model Evaluation

The model is evaluated by comparing predicted Dosha labels against the actual labels.

The primary metric reported in the research is **classification accuracy**.

The study also discusses metrics such as:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC

where applicable.

---

## 🏆 Results

The Random Forest model achieved an average classification accuracy of:

# **98.47%**

This value represents the average classification accuracy across the five cross-validation folds.

### Result Summary

| Parameter            | Result                    |
| -------------------- | ------------------------- |
| **Model**            | Random Forest             |
| **Validation**       | 5-Fold Cross-Validation   |
| **Dataset**          | Nadi_Pariksha_Dataset.csv |
| **Data Type**        | Synthetic / Simulated     |
| **Classification**   | Dosha Types               |
| **Average Accuracy** | **98.47%**                |

---

## 📊 Data Visualization

The research includes several visualization techniques to understand the dataset and model inputs.

### Feature Distribution

The feature distribution plots show the distribution of pulse-related attributes such as:

* Pulse Rate
* Pulse Pressure
* Amplitude Variability
* Waveform Frequency
* Skin Temperature
* Skin Conductance

These visualizations can help identify distributions, potential outliers, and possible data imbalance.

### Correlation Heatmap

The correlation heatmap is used to examine relationships between the dataset features.

It can help identify:

* Highly correlated features
* Redundant information
* Potential multicollinearity
* Informative features for model training

### Dosha Distribution

The research also visualizes the distribution of predicted Dosha categories to understand the representation of different Dosha types in the dataset.

---

## 💡 Key Findings

The research demonstrates that:

* Machine learning can be explored for computational analysis of Nadi Pariksha-related data.
* Random Forest achieved **98.47% average accuracy** on the simulated dataset.
* Pulse-related physiological features can be used as inputs for Dosha classification.
* Data visualization helps understand feature relationships and distributions.
* 5-fold cross-validation provides a more robust evaluation of model performance.
* Combining traditional knowledge with machine learning presents an interesting research direction.


## 🔮 Future Scope

The research proposes several areas for future development.

### Real-World Pulse Data

Future research should collect real-world pulse data in clinical settings to evaluate the model's robustness and generalizability.

### Real-Time Pulse Monitoring

Integration with real-time pulse monitoring devices could provide continuously collected physiological data for analysis.

### Deep Learning

More advanced AI and deep learning approaches could be investigated to improve classification performance using larger datasets and real-time measurements.

### Clinical Validation

The involvement of Ayurvedic practitioners and clinical validation will be necessary before such approaches can be considered for medical applications.

### IoT Integration

The paper also discusses the potential integration of IoT-based devices with Nadi Pariksha to enable improved pulse-data acquisition and analysis.


## 🛠️ Technologies & Concepts

* **Python**
* **Machine Learning**
* **Random Forest**
* **Data Preprocessing**
* **Feature Selection**
* **5-Fold Cross-Validation**
* **Data Visualization**
* **Statistical Data Modeling**
* **Nadi Pariksha**
* **Ayurvedic Dosha Classification**

---

## 📚 Research Paper

**Title:**
*A Machine Learning Approach to Nadi Pariksha: Detecting Dosha Imbalances*

**Authors:**

* Justina J
* Dr. Raghav Mehra
* Nandani Agarwal
* Gagandeep Kaur


**Department of Computer Science and Engineering**
Apex Institute of Technology
Chandigarh University, Mohali, Punjab, India

---

## 👩‍💻 Research Contribution

This research explores the intersection of **traditional Ayurvedic knowledge and machine learning**, focusing on computational classification of Dosha categories from pulse-related features.

The work demonstrates the potential of machine learning as a research tool for structured analysis while emphasizing the need for real-world datasets, clinical validation, and expert involvement before practical medical use.

---

## ⚕️ Disclaimer

This repository is intended for **research and educational purposes only**.

The PulseVision approach is **not a clinically validated medical diagnostic system**. The research uses synthetic/simulated data and should not be used to diagnose, treat, or make healthcare decisions for individuals.

---

## ⭐ Keywords

`Machine Learning` `Nadi Pariksha` `Pulse Analysis` `Ayurveda` `Dosha Detection` `Vata` `Pitta` `Kapha` `Random Forest` `Artificial Intelligence` `5-Fold Cross Validation` `Healthcare AI` `Feature Selection` `Data Visualization`
