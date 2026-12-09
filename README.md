
# AI Sentinel: Adaptive Cyber Threat Detection System

An AI-powered Network Intrusion Detection System (NIDS) developed to identify malicious network traffic using machine learning, deep learning, and adaptive learning techniques.

AI Sentinel combines network traffic analysis, multiple detection models, real-time monitoring, threat alerts, and model evaluation in an integrated Streamlit dashboard.

## Overview

Traditional Intrusion Detection Systems often rely on predefined rules and signatures, making it difficult to identify evolving or previously unseen threats.

AI Sentinel addresses this limitation through machine learning-based traffic classification and adaptive retraining. It analyses network traffic, identifies suspicious activities, classifies attack categories, and presents detection results through a centralized dashboard.

**Project Area:** Network and Cloud Security  
**Project Type:** Final Year Project (FYP2)  
**Institution:** Multimedia University (MMU)

## Key Features

- **Machine Learning Detection:** Uses multiple ML and deep learning models to classify normal and malicious network traffic.
- **Two-Stage Attack Classification:** Identifies whether traffic is malicious and determines its attack family.
- **Adaptive Learning:** Supports model retraining as new traffic data becomes available.
- **Real-Time Traffic Monitoring:** Captures and analyses network packets using Scapy.
- **Threat Alert Management:** Generates and displays alerts for detected malicious activities.
- **Performance Evaluation:** Compares models using accuracy, precision, recall, F1-score, false positive rate, and AUC.
- **Interactive Dashboard:** Provides monitoring, visualisation, model metrics, and adaptive learning features.
- **Multiple Traffic Monitoring Modes:** Supports different traffic processing and monitoring workflows.

## System Architecture

AI Sentinel follows a modular processing pipeline:

1. **Dataset and Traffic Input** – Loads benchmark datasets and processes network traffic.
2. **Data Preprocessing** – Performs data cleaning, categorical encoding, class balancing, and feature selection.
3. **Model Training** – Trains classical machine learning and advanced deep learning models.
4. **Traffic Classification** – Predicts whether network traffic is normal or malicious.
5. **Attack Classification** – Identifies the corresponding attack family.
6. **Alert Management** – Generates and manages threat alerts.
7. **Adaptive Learning** – Supports retraining using new or updated data.
8. **Dashboard Visualisation** – Displays detection results, alerts, and model performance.

## Datasets

AI Sentinel uses benchmark datasets and live network traffic for model development and evaluation.

| Dataset | Description |
|---|---|
| NSL-KDD | Benchmark dataset containing normal and malicious network traffic. |
| UNSW-NB15 | Network intrusion dataset containing various modern attack categories. |
| Live Network Traffic | Network packets captured and processed using Scapy. |

The NSL-KDD dataset is used for binary classification and attack-family classification. Its attack categories include:

- Normal
- DoS (Denial of Service)
- Probe
- R2L (Remote to Local)
- U2R (User to Root)

## Machine Learning Models

AI Sentinel implements **10 machine learning models**, divided into two groups.

### Classical Machine Learning

- Random Forest
- Support Vector Machine (SVM)
- Multi-Layer Perceptron (MLP)
- XGBoost

### Advanced Models

- Long Short-Term Memory (LSTM)
- Convolutional Neural Network (CNN)
- CNN-LSTM
- Gated Recurrent Unit (GRU)
- Autoencoder Anomaly Detector
- Stacking Ensemble

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Scikit-learn | Classical machine learning |
| TensorFlow | Deep learning models |
| XGBoost | Gradient boosting |
| Pandas & NumPy | Data processing and analysis |
| Streamlit | Interactive dashboard |
| Scapy | Live network packet capture |
| Plotly & Matplotlib | Data visualisation |
| Imbalanced-learn | SMOTE class balancing |
| Joblib | Model serialisation |
| Docker | Containerised deployment |

## Results and Performance

The models were evaluated using accuracy, precision, recall, F1-score, false positive rate (FPR), and area under the ROC curve (AUC).

### Model Evaluation Results

| Model | Accuracy | Precision | Recall | F1-score | FPR | AUC |
|---|---:|---:|---:|---:|---:|---:|
| Random Forest | 78.54% | 96.97% | 64.32% | 77.34% | 2.66% | 0.9638 |
| SVM | 73.87% | 91.11% | 59.95% | 72.31% | 7.73% | 0.9002 |
| MLP | 79.21% | 92.67% | 68.94% | 79.06% | 7.21% | 0.9253 |
| XGBoost | 78.70% | 96.85% | 64.69% | 77.57% | 2.78% | 0.9611 |
| LSTM | 73.09% | 91.78% | 57.92% | 71.02% | 6.86% | 0.9154 |
| CNN | 77.29% | 91.48% | 66.28% | 76.87% | 8.16% | 0.9183 |
| CNN-LSTM | 64.75% | 71.15% | 64.04% | 67.41% | 34.31% | 0.6717 |
| GRU | 69.05% | 91.58% | 50.25% | 64.90% | 6.11% | 0.9271 |
| Anomaly Detector | 70.12% | 66.79% | 94.49% | 78.26% | 62.08% | 0.7604 |
| Stacking Ensemble | 79.72% | 96.90% | 66.49% | 78.87% | 2.81% | 0.9655 |

**Key observations:**
- The Stacking Ensemble achieved the highest accuracy at 79.72%.
- MLP achieved the highest recall among the listed models at 68.94%, excluding the Anomaly Detector.
- Random Forest achieved a low false positive rate of 2.66%.
- The Anomaly Detector achieved the highest recall at 94.49%, but also had a high false positive rate of 62.08%.

These results demonstrate the trade-offs between detection performance and false alarms across different model architectures.

## Dashboard

The Streamlit dashboard provides nine functional tabs for system monitoring and analysis:

1. Overview
2. Live SOC Monitor
3. Model Metrics
4. Visualisations
5. Alerts
6. Adaptive Learning
7. Auto Response
8. Deployment
9. Cloud and Scalability

## Installation

### Prerequisites

- Python 3.11
- Git
- Npcap (Windows, for live packet capture)
- Docker (optional, for containerised deployment)

### 1. Clone the Repository

```bash
git clone https://github.com/Arrini/AI-Sentinel-Cyber-Threat-Detection-System.git
cd AI-Sentinel-Cyber-Threat-Detection-System
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the System

Run the model training pipeline:

```bash
python main.py --all
```

Launch the Streamlit dashboard:

```bash
streamlit run dashboard.py
```

Open the local URL displayed in your terminal to access the dashboard.

> Note: Live packet capture may require administrator/root privileges and the appropriate network capture permissions. Refer to the project configuration for the supported operating system and interface settings.

## Project Structure

The project is organised into modules for:

- Dataset loading and preparation
- Data preprocessing
- Base machine learning models
- Advanced machine learning models
- Real-time traffic processing
- Attack classification
- Alert management
- Adaptive learning
- Dashboard visualisation
- Deployment configuration

Refer to the repository files for the current module names and implementation details.

## Future Improvements

- Improve detection of previously unseen attack patterns.
- Enhance adaptive learning and concept drift handling.
- Reduce false positive rates.
- Improve model performance and computational efficiency.
- Expand live network monitoring capabilities.
- Further develop cloud deployment and scalability.
- Enhance explainability of machine learning predictions.

## Author

**Arrini A/P R Rajan**  
Bachelor of Computer Science (Cybersecurity)  
Multimedia University (MMU)

- GitHub: [@Arrini](https://github.com/Arrini)
- LinkedIn: [Arrini Rajan](https://www.linkedin.com/in/arrini-rajan-440471324)

---

*AI Sentinel: Cyber Threat Detection System was developed as a Final Year Project at Multimedia University, Malaysia.*
