# Credit Default Prediction – Team PRAGYAAN  

## 📌 Problem Statement  
Financial institutions face challenges in predicting whether a customer will default on credit card payments. Incorrect predictions may lead to financial losses, poor risk management, and reduced customer trust. The dataset used here is highly imbalanced, sparse, and high-dimensional, making the problem more complex.  

## 🎯 Our Solution  
We built a robust **Credit Default Prediction System** that leverages advanced preprocessing, dimensionality reduction, and machine learning techniques to accurately identify potential defaulters.  

Key highlights of our solution:  
- Preprocessing to handle missing values and outliers  
- Dimensionality reduction using **Truncated SVD**  
- Addressing class imbalance with **SMOTE**  
- Training a **Random Forest Classifier** for high accuracy and balanced recall  
- Achieved **99% accuracy** with strong precision, recall, and F1-score  

---

## 📊 Dataset Overview  
- **Records:** 77,444 credit card customer profiles  
- **Target Variable:** `bad_flag` (1 = default, 0 = non-default)  
- **Feature Categories:**  
  - On-us attributes (credit limit, account age)  
  - Transaction attributes (volume, frequency, value)  
  - Bureau tradeline attributes (delinquencies, history)  
  - Bureau inquiry attributes (credit inquiries)  

---

## 🔑 Approach  

### 1. Data Preprocessing  
- Dropped columns with >80% missing values  
- Dropped rows with >70% missing values (except default cases)  
- Imputed remaining missing values using **median**  

### 2. Feature Selection  
- Correlation analysis to select **Top 20 important features** related to default risk  

### 3. Dimensionality Reduction  
- Applied **Truncated SVD** to handle sparsity and reduce computational complexity  
- Optimal **40 components** preserved 99.99% variance  

### 4. Handling Class Imbalance  
- Applied **SMOTE (Synthetic Minority Oversampling Technique)**  
- Balanced the dataset by generating synthetic default cases  

### 5. Model Development  
- Used **Random Forest Classifier** due to:  
  - Strong performance on high-dimensional data  
  - Robustness to noise & imbalance  
  - Prevention of overfitting  

---

## ✅ Results  
- **Accuracy:** 99%  
- **Precision:** 0.98–1.00 across classes  
- **Recall:** 0.98–1.00 across classes  
- **F1-Score:** 0.99 for both classes  
- **Observation:** Model is highly reliable in identifying defaulters while minimizing false positives.  

---

## ⚙️ How to Run  

1. Clone the repository:  
   ```bash
   git clone <repo-link>
   cd credit-default-prediction
