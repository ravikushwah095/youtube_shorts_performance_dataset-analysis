# 📺 YouTube Shorts Performance Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting the performance of YouTube Shorts using Supervised Machine Learning and Advanced Analytics. By analyzing video characteristics, publishing behavior, and title features, the model predicts whether a Short is likely to achieve **Low**, **Medium**, or **High** engagement. The project provides actionable insights that help content creators optimize their videos for maximum reach, audience engagement, and channel growth.

---

## 🎯 Project Objective

The objective of this project is to build a predictive machine learning model capable of estimating the engagement level of YouTube Shorts based on video metadata and engineered features. The insights generated support creators in making data-driven decisions to improve content performance and increase the likelihood of creating viral Shorts.

---

## 📂 Dataset

The dataset contains metadata for YouTube Shorts, including:

- Video Duration
- Video Category
- Upload Hour
- Title
- Views
- Likes
- Comments
- Engagement Rate
- Engineered Title Features

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP (Model Explainability)
- Jupyter Notebook

---

## 🔍 Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Target Variable Creation
6. Data Preprocessing
7. Model Training
8. Model Evaluation
9. Feature Importance Analysis
10. Business Recommendations

---

## 📊 Business Questions Solved

### Engagement Analysis
- Calculated Engagement Rate
- Categorized videos into Low, Medium, and High performance
- Analyzed class distribution and imbalance

### Video Duration Analysis
- Relationship between duration and engagement
- Identified optimal duration range
- Measured feature importance

### Upload Time Analysis
- Best upload hours for engagement
- Performance comparison across time slots
- Upload hour feature contribution

### Content Category Analysis
- Highest and lowest performing categories
- Category-wise engagement trends
- Content strategy recommendations

### Title Feature Engineering
- Title length analysis
- Word count impact
- Question mark usage
- Characteristics of high-performing titles

### Feature Importance
Identified the most influential features used by the prediction model, including both raw and engineered variables.

### Model Comparison
Compared multiple classification algorithms using:

- Cross Validation
- Test Set Performance
- F1-Macro Score
- ROC-AUC Score
- Precision
- Recall

Selected the best-performing model for deployment.

---

## 🤖 Machine Learning Models

Models evaluated include:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- Gradient Boosting

The best-performing model was selected based on overall classification performance and generalization capability.

---

## 📈 Model Evaluation

Performance was measured using:

- Accuracy
- Precision
- Recall
- F1-Macro Score
- ROC-AUC
- Confusion Matrix
- Cross-Validation Score

---

## 📊 Visualizations

The project includes:

- Engagement Distribution
- Duration vs Engagement
- Upload Hour Analysis
- Category Performance
- Feature Correlation Heatmap
- Feature Importance Plot
- SHAP Summary Plot
- Confusion Matrix
- ROC Curve

---

## 🔑 Key Insights

- Video duration significantly impacts engagement.
- Upload timing influences the probability of higher performance.
- Certain content categories consistently outperform others.
- Optimized titles with appropriate length and structure improve engagement.
- Feature engineering substantially enhances predictive performance.
- Explainable AI identifies the key drivers behind viral content prediction.

---

## 💼 Business Value

This project enables YouTube creators and digital marketing teams to:

- Predict video performance before publishing.
- Optimize upload schedules.
- Improve title effectiveness.
- Focus on high-performing content categories.
- Increase audience engagement.
- Support channel growth using data-driven strategies.

---

## 📁 Project Structure

```
YouTube-Shorts-Performance-Prediction/
│
├── Dataset/
├── Notebook.ipynb
├── Models/
├── Images/
├── Results/
└── README.md
```

---

## ▶️ How to Run

### Clone the Repository

```bash
git clone https://github.com/your-username/YouTube-Shorts-Performance-Prediction.git
```

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Run all notebook cells to preprocess the data, train the models, evaluate performance, and generate business insights.

---

## 📚 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Supervised Machine Learning
- Classification
- Model Evaluation
- Explainable AI (SHAP)
- Business Analytics
- Data Visualization
- Predictive Analytics

---

## 🚀 Future Improvements

- Incorporate thumbnail image analysis.
- Add NLP-based title sentiment analysis.
- Integrate trending keyword detection.
- Build a real-time prediction web application using Streamlit.
- Deploy the trained model using Flask or FastAPI.
- Continuously retrain the model with fresh YouTube data.

---

## 👨‍💻 Author

**Ravi Kushwah**

GitHub: https://github.com/ravikushwah095

⭐ If you found this project useful, consider giving it a star on GitHub!
