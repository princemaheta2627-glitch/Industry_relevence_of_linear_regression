# 📺 Media Company Show Views Prediction using Linear Regression

A Machine Learning project that predicts daily TV show views for a media streaming company using **Ordinary Least Squares (OLS) Linear Regression**. The project demonstrates a complete predictive analytics workflow including feature engineering, iterative model building, statistical validation, and business interpretation.

---

## 📌 Project Overview

This project analyzes daily platform data from a media company to predict the number of views for its flagship TV show. Instead of building a single regression model, the project systematically develops **10 Linear Regression models**, comparing different feature combinations to identify the most accurate and interpretable model.

The final model achieved an **R² Score of 0.803**, explaining over **80% of the variation** in daily show views while using only three significant features.

---

## 🎯 Project Objective

The objective of this project is to:

- Predict daily TV show views
- Identify the factors that drive audience engagement
- Build and compare multiple regression models
- Perform feature engineering
- Evaluate statistical significance using OLS Regression
- Select the best-performing model

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

---

# 📂 Dataset Information

- **Dataset:** Media Company Daily Performance
- **Observations:** 80 Daily Records
- **Time Period:** March 1 – May 19, 2017

### Target Variable

- Views_show (Daily TV Show Views)

### Features

- Visitors
- Views Platform
- Ad Impression
- Character_A
- Cricket Match Indicator
- Date

---

# 🧹 Data Preprocessing & Feature Engineering

The project includes several feature engineering techniques:

- Date conversion
- Day Number creation
- Weekday calculation
- Weekend dummy variable
- Lag Views feature
- Ad Impression scaling (Millions)
- Feature selection
- Statistical validation

---

# 🔍 Exploratory Data Analysis (EDA)

Performed analysis including:

- Statistical summaries
- Correlation analysis
- Feature relationship analysis
- Trend visualization
- Time-series plots
- Heatmap visualization

---

# 🤖 Machine Learning Workflow

Unlike traditional regression projects, this project builds **10 different Linear Regression models**, gradually improving predictive performance through iterative experimentation.

### Model Progression

| Model | Description | R² |
|------|-----------------------------|------:|
| Model 1 | Visitors + Weekday | 0.485 |
| Model 2 | Weekend Encoding | 0.500 |
| Model 3 | Add Character_A | 0.586 |
| Model 4 | Add Lag Views | 0.740 |
| Model 5 | Replace Visitors | 0.602 |
| Model 6 | Validation Model | 0.586 |
| Model 7 | Add Ad Impression | 0.803 |
| Model 8 | Remove Visitors | 0.803 |
| Model 9 | Add Cricket Match | 0.803 |
| ⭐ Model 10 | Final Optimized Model | **0.803** |

---

# 📊 Final Model

### Algorithm

- Ordinary Least Squares (OLS) Linear Regression

### Final Features

- Weekend
- Character_A
- Ad_Impression (Million)

### Final Performance

| Metric | Value |
|---------|-------:|
| R² Score | **0.803** |
| Adjusted R² | **0.795** |
| F-Statistic | **103.0** |
| MSE | **4,677,651,616** |
| RMSE | **≈68,000 Views** |

---

# 📈 Feature Engineering Highlights

This project demonstrates practical feature engineering techniques including:

- Weekend Dummy Variable
- Lag Feature Creation
- Feature Scaling
- Temporal Feature Extraction
- Feature Elimination
- Multicollinearity Handling

---

# 📊 Visualizations

The project includes:

- Correlation Heatmap
- Actual vs Predicted Plot
- Residual Analysis
- Multi-Axis Trend Chart
- Feature Comparison Charts
- R² Improvement Analysis
- Model Comparison Tables

---

# 💡 Key Business Insights

- Ad Impression is the strongest predictor of TV show views.
- Episodes featuring **Character_A** significantly increase audience engagement.
- Weekend releases consistently generate higher viewership.
- Lag Views improved prediction but introduced data leakage risk and was excluded from the final model.
- Cricket Match indicators did not significantly improve model performance.
- Removing redundant variables improved model simplicity while maintaining prediction accuracy.

---

# 🧠 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Ordinary Least Squares Regression
- Linear Regression
- Model Comparison
- Feature Selection
- Statistical Analysis
- Hypothesis Testing
- Correlation Analysis
- Residual Analysis
- Multicollinearity Detection
- Business Intelligence
- Data Visualization

---

# 📁 Repository Structure

```
Industry-Relevance-of-Linear-Regression/
│
├── mediacompany.csv
├── Linear_Regression_Media_Company.ipynb
├── Linear_Regression_Media_Company_Report.pdf
├── README.md
└── Images/
    ├── correlation_heatmap.png
    ├── actual_vs_predicted.png
    ├── residual_plot.png
    ├── model_comparison.png
    ├── feature_importance.png
    └── trend_analysis.png
```

---

# 🚀 Future Improvements

- Compare Linear Regression with Random Forest and Gradient Boosting.
- Apply Regularization techniques (Ridge & Lasso).
- Develop Time Series Forecasting models (ARIMA, Prophet, LSTM).
- Deploy the model as an interactive Streamlit web application.
- Automate feature selection using Recursive Feature Elimination (RFE).

---

# 🎯 Learning Outcomes

Through this project, I learned how to:

- Build predictive models using OLS Linear Regression.
- Engineer meaningful features from raw business data.
- Compare multiple machine learning models.
- Evaluate models using R², Adjusted R², F-statistics, MSE, and RMSE.
- Detect multicollinearity and reduce redundant features.
- Interpret regression coefficients for business decision-making.
- Communicate analytical findings using professional visualizations and reports.

---

# 👨‍💻 Author

**Prince**

Aspiring Data Analyst | Data Scientist | Machine Learning Enthusiast

### Skills

- Python
- SQL
- Excel
- Power BI
- Machine Learning
- Data Visualization

🔗 **GitHub:** https://github.com/princemaheta2627-glitch

🔗 **LinkedIn:** https://linkedin.com/in/your-linkedin-profile

---

## ⭐ Support

If you found this project helpful, please consider giving this repository a **Star ⭐**.
