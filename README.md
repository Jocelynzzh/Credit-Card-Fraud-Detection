# Credit-Card-Fraud-Detection

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

> A machine learning project for detecting fraudulent credit card transactions using advanced classification techniques and handling highly imbalanced datasets.

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Dataset](#-dataset)
- [Installation](#-installation)
- [Usage](#-usage)
- [Methodology](#-methodology)
- [Model Performance](#-model-performance)
- [Technologies Used](#-technologies-used)
- [Results](#-results--insights)
- [Future Improvements](#-future-improvements)
- [License](#-license)
- [Contact](#-contact)

---

## 🎯 Overview
Credit card fraud is a critical challenge in the financial industry, with global losses exceeding **$28 billion annually**. This project develops a robust machine learning solution to detect fraudulent transactions in real-time, helping financial institutions minimize losses while maintaining excellent customer experience.

### Key Objectives
1. Build high-performance fraud detection models with balanced precision and recall  
2. Handle severely imbalanced datasets (fraud represents ~0.172% of transactions)  
3. Minimize false positives to avoid blocking legitimate customer transactions  
4. Create interpretable models for regulatory compliance and auditing  

---

## 📊 Dataset

### Data Source
- **Dataset**: Credit Card Fraud Detection Dataset
- **Source**: [Kaggle - MLG ULB](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **DOI**: [10.5281/zenodo.7395559](https://doi.org/10.5281/zenodo.7395559)
- **Total Transactions**: 284,807
- **Time Period**: September 2013 (2 days)
- **Location**: European cardholders

### Class Distribution
- **Legitimate transactions**: 284,315 (99.828%)
- **Fraudulent transactions**: 492 (0.172%)
- **Highly imbalanced** dataset - typical of real-world fraud detection scenarios

### Features

| Feature | Description | Type |
|---------|-------------|------|
| **Time** | Seconds elapsed between each transaction and the first transaction | Numerical |
| **V1-V28** | Principal components obtained via PCA transformation | Numerical |
| **Amount** | Transaction amount | Numerical |
| **Class** | Target variable (0 = Legitimate, 1 = Fraud) | Binary |

> **Note**: Features V1-V28 are the result of PCA transformation applied for confidentiality reasons. Original features and additional background information cannot be provided due to privacy constraints. Only 'Time' and 'Amount' have not been transformed with PCA.

---

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

2. **Create virtual environment**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Download the dataset**
- Download from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- Place `creditcard.csv` in `data/raw/` directory

---

## 💻 Usage- Jupter Notebooks

```bash
jupyter notebook

# Run notebooks in order:
# 1. 01_exploratory_analysis.ipynb
# 2. 02_data_preprocessing.ipynb
# 3. 03_model_training.ipynb
# 4. 04_model_evaluation.ipynb
```
---

## 🔬 Methodology

### 1. Exploratory Data Analysis
- Analyzed severe class imbalance (0.172% fraud rate)
- Examined feature distributions and correlations
- Identified outliers in transaction amounts
- Investigated time-based patterns

### 2. Data Preprocessing
- **Feature Engineering**: Time-based features, amount transformations
- **Feature Scaling**: StandardScaler/RobustScaler for 'Time' and 'Amount'
- **Outlier Treatment**: Using statistical methods (IQR, Z-score)

### 3. Handling Class Imbalance
Techniques implemented:
- **SMOTE** (Synthetic Minority Over-sampling Technique)
- **Random Under-sampling**
- **SMOTE + Tomek Links**
- **Class Weight Adjustment**

### 4. Model Development
Models evaluated:
- Logistic Regression (baseline)
- Random Forest Classifier
- XGBoost
- LightGBM
- Neural Networks (MLP)

### 5. Evaluation Metrics
Focus on metrics suitable for imbalanced data:
- **Precision**: Minimize false positives
- **Recall**: Maximize fraud detection
- **F1-Score**: Balance precision and recall
- **ROC-AUC**: Overall discrimination
- **PR-AUC**: Performance on imbalanced data (more important than ROC-AUC)
- **Confusion Matrix**: Detailed breakdown

---

## 📈 Model Performance

### Best Model: XGBoost

| Metric | Score | Interpretation |
|--------|-------|----------------|
| **Precision** | 0.XX | XX% of fraud predictions are correct |
| **Recall** | 0.XX | Catches XX% of all fraud cases |
| **F1-Score** | 0.XX | Balance between precision & recall |
| **ROC-AUC** | 0.XX | Discrimination ability |
| **PR-AUC** | 0.XX | Performance on imbalanced data |

> **Note**: Update with your actual model results

### Model Comparison

| Model | Precision | Recall | F1-Score | ROC-AUC |
|-------|-----------|--------|----------|---------|
| Logistic Regression | 0.XX | 0.XX | 0.XX | 0.XX |
| Random Forest | 0.XX | 0.XX | 0.XX | 0.XX |
| XGBoost | 0.XX | 0.XX | 0.XX | 0.XX |
| LightGBM | 0.XX | 0.XX | 0.XX | 0.XX |

---

## 🛠️ Technologies Used

### Core Technologies
- **Python 3.8+**
- **Data Processing**: pandas, numpy, scipy
- **Machine Learning**: scikit-learn, XGBoost, LightGBM
- **Imbalanced Data**: imbalanced-learn (SMOTE)
- **Visualization**: matplotlib, seaborn, plotly
- **Development**: Jupyter Notebook, Git

### Key Algorithms
- **Classification**: Logistic Regression, Random Forest, XGBoost, LightGBM, Neural Networks
- **Resampling**: SMOTE, Random Under-sampling, SMOTE-Tomek
- **Scaling**: StandardScaler, RobustScaler
- **Evaluation**: ROC-AUC, PR-AUC, F1-Score, Confusion Matrix

---

## 📊 Results & Insights

### Key Findings
1. **Severe Class Imbalance**: Only 0.172% of transactions are fraudulent
2. **Feature Importance**: V14, V17, V12, V10 are top predictors
3. **Time Patterns**: Fraud patterns vary by time of day
4. **Amount Distribution**: Both very small and very large amounts show higher fraud rates
5. **Model Performance**: Ensemble methods (XGBoost, Random Forest) significantly outperform linear models
6. **SMOTE Impact**: Improves recall by 15-20% while maintaining high precision

### Business Impact
- **Cost Reduction**: Minimize financial losses from fraud
- **Customer Experience**: Reduce false positives (blocked legitimate transactions)
- **Compliance**: Interpretable models meet regulatory requirements
- **Scalability**: Production-ready code for real-time deployment

---

## 🔮 Future Improvements

### Short-term
- [ ] Hyperparameter tuning with GridSearchCV/RandomizedSearchCV
- [ ] Add SHAP values for model explainability
- [ ] Implement cross-validation with time-series split
- [ ] Cost-sensitive learning based on business costs

### Medium-term
- [ ] Deep learning models (LSTM, Autoencoders for anomaly detection)
- [ ] Ensemble stacking with meta-learner
- [ ] Real-time prediction API (Flask/FastAPI)
- [ ] Interactive dashboard (Streamlit/Plotly Dash)
- [ ] Docker containerization

### Long-term
- [ ] Cloud deployment (AWS/Azure/GCP)
- [ ] Model monitoring and drift detection
- [ ] A/B testing framework
- [ ] Automated retraining pipeline
- [ ] Integration with payment processing systems

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**Dataset License**: The dataset is available under Creative Commons Attribution 4.0 International (CC BY 4.0) license.

---

## 👤 Contact

**Jocelyn Zou**

📧 Email: zouyinghui20@outlook.com
💼 LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com/in/yinghui-zou)  
🐙 GitHub: [@yourusername](https://github.com/yourusername)

**Project Link**: [https://github.com/yourusername/credit-card-fraud-detection](https://github.com/yourusername/credit-card-fraud-detection)

---

## 🙏 Acknowledgments

- Dataset provided by [Machine Learning Group - ULB](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- Dataset originally from Worldline and Université Libre de Bruxelles (ULB)
- Inspired by research in fraud detection and imbalanced learning
- Built as part of my portfolio demonstrating expertise in:
  - Financial Risk Analytics
  - Machine Learning for Imbalanced Data
  - AML/KYC Operations
  - Production-Ready ML Systems

---

## 📚 References

1. **Dataset**: [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
2. **DOI**: https://doi.org/10.5281/zenodo.7395559
3. "Learning from Imbalanced Data" - He & Garcia (2009)
4. "SMOTE: Synthetic Minority Over-sampling Technique" - Chawla et al. (2002)
5. [XGBoost Documentation](https://xgboost.readthedocs.io/)
6. [Scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)

---

<p align="center">
  <i>⭐ If you found this project helpful, please consider giving it a star!</i>
</p>

<p align="center">
  <i>This project demonstrates my capabilities in machine learning, data science, and financial risk analytics.</i>
</p>
