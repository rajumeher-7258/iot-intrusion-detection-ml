# 🛡️ Machine Learning-Based Attack Detection in IoT Using Network Traffic Analysis

A Machine Learning-based Intrusion Detection System (IDS) that detects malicious network traffic in IoT environments using the **NF-UQ-NIDS-v2** dataset. This project compares multiple machine learning algorithms and uses **SHAP Explainable AI** to interpret model predictions.

---

## 📖 Project Overview

With the rapid growth of IoT devices, network security has become a major challenge. Traditional signature-based Intrusion Detection Systems (IDS) struggle to identify unknown and evolving cyber threats.

This project develops an intelligent IDS capable of classifying network traffic as **Benign** or **Attack** using machine learning techniques. The system is trained on more than **1 million NetFlow records** and evaluates the performance of four different machine learning models.

---

## 🎯 Objectives

- Build an IoT Intrusion Detection System using Machine Learning.
- Detect malicious network traffic with high accuracy.
- Compare the performance of multiple ML algorithms.
- Interpret model predictions using SHAP Explainable AI.
- Save the trained model for future deployment.

---

## 📊 Dataset

**Dataset:** NF-UQ-NIDS-v2

| Property | Value |
|----------|-------|
| Records | 1,048,575 |
| Features | 39 |
| Labels | Binary (Benign / Attack) |
| Train-Test Split | 80 : 20 |

---

## ⚙️ Machine Learning Models

- 🌲 Random Forest
- ⚡ XGBoost
- 💡 LightGBM
- 📈 Support Vector Machine (SVM)

---

## 📈 Performance

| Model | Accuracy |
|--------|-----------|
| Random Forest | **98%** |
| XGBoost | **98%** |
| LightGBM | **98%** |
| SVM | **88%** |

Tree-based ensemble models achieved excellent detection performance with high Precision, Recall, and F1-score.

---

## 🔍 Explainable AI

This project uses **SHAP (SHapley Additive Explanations)** to explain model predictions and identify the most influential network traffic features.

Important features include:

- Flow Duration
- Throughput
- TCP Flags
- Packet Size
- Byte Count
- TCP Window Size

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- LightGBM
- SHAP
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook

---

## 📂 Project Structure

```text
Machine-Learning-IoT-IDS/
│
├── dataset/
├── notebook/
├── models/
├── images/
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/your-username/iot-intrusion-detection-ml.git
```

Navigate to the project

```bash
cd iot-intrusion-detection-ml
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook

```bash
jupyter notebook
```

---

## 📌 Key Features

- IoT Network Intrusion Detection
- Machine Learning Classification
- Large-Scale Network Traffic Analysis
- Data Preprocessing Pipeline
- Feature Scaling
- Model Comparison
- SHAP Explainability
- Learning Curve Analysis
- Confusion Matrix
- Saved Trained Model (.joblib)

---

## 🔮 Future Work

- Multi-class attack classification
- Real-time intrusion detection
- CNN/LSTM-based deep learning models
- Edge deployment for IoT devices
- Federated learning
- SIEM integration
- Lightweight model optimization

---

## 👨‍💻 Author

**Girish Chandra Meher**

**M.Sc. Computer Science**

Department of Computer Science and Applications

Sambalpur University, Odisha

---

## 📄 License

This project is licensed under the MIT License.

---

## ⭐ If you found this project helpful, please consider giving it a star!