# 📩 Message Intelligence System by KNN, SVM, Naive bayes Model
### Machine Learning-Based Spam Message Classification

## 📌 Project Overview
The **Spam Message Intelligence System** is a machine learning project that classifies messages into two categories: **Spam** and **Legitimate (Not Spam)**.

The project uses three machine learning algorithms — K-Nearest Neighbors (KNN), Support Vector Machine (SVM), and Naive Bayes — to identify spam messages based on message characteristics and sender-related features.

## 🎯 Objectives
- Build a machine learning model to detect spam messages.
- Apply different classification algorithms.
- Compare model performance using evaluation metrics.
- Understand the working principles of distance-based, probabilistic, and margin-based classifiers.

## 📂 Dataset Information
The dataset contains **5,200 records and 16 columns**.

Important features include:
- `message_length`
- `word_count`
- `num_urls`
- `num_digits`
- `num_special_chars`
- `spam_keyword_score`
- `legit_keyword_score`
- `sender_activity_score`
- `sender_account_age_days`
- `messages_sent_last_24h`
- `hour_of_day`
- `day_of_week`

**Target Variable:**
- `spam_label = 0` → Legitimate Message
- `spam_label = 1` → Spam Message

## ⚙️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔄 Project Workflow

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Understanding:** Examined dataset structure, data types, and missing values.
3. **Feature Selection:** Selected relevant numerical features and removed unnecessary columns.
4. **Data Splitting:** Divided the dataset into 80% training and 20% testing data.
5. **Missing Value Handling:** Used median imputation to handle missing numerical values.
6. **Feature Scaling:** Applied StandardScaler to standardize numerical features.
7. **Model Training:** Trained KNN, SVM, and Naive Bayes classifiers.
8. **Model Evaluation:** Compared models using accuracy, precision, recall, and F1-score.

## 🤖 Machine Learning Algorithms

### 1. K-Nearest Neighbors (KNN)
- Distance-based classification algorithm.
- Classifies messages based on their nearest data points.
- Used K = 5.

### 2. Support Vector Machine (SVM)
- Margin-based classification algorithm.
- Finds an optimal decision boundary to separate classes.
- Implemented using Linear and RBF kernels.

### 3. Naive Bayes
- Probabilistic classification algorithm.
- Uses Bayes' Theorem to predict the class.
- Gaussian Naive Bayes was used because the selected features are numerical.

## 📊 Model Performance

The following results were obtained during model evaluation:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| KNN (K=5) | 100% | 100% | 100% | 100% |
| SVM (Linear) | 100% | 100% | 100% | 100% |
| SVM (RBF) | 100% | 100% | 100% | 100% |
| Naive Bayes | 100% | 100% | 100% | 100% |

**Observation:** All four model configurations achieved 100% on the test dataset. Further validation on independent, unseen messages is recommended before real-world deployment.

## 📈 Key Learnings
- Understanding supervised machine learning and classification.
- Handling missing values using SimpleImputer.
- Applying feature scaling using StandardScaler.
- Understanding KNN, SVM, and Naive Bayes algorithms.
- Evaluating classification models using performance metrics.
- Comparing different machine learning classifiers.

## 🚀 Future Improvements
- Include text-based features using NLP techniques.
- Apply TF-IDF and CountVectorizer.
- Test models on larger and more diverse datasets.
- Deploy the model using Streamlit or Flask.
- Evaluate performance on real-world messages.

⭐ If you find this project useful, consider giving the repository a star!
