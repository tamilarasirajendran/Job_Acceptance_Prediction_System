🎯 Job Acceptance Prediction System
📊 Project Overview

An end-to-end HR Analytics & Machine Learning project that predicts whether a candidate will accept a job offer and identifies high-risk dropout candidates using data-driven insights.

Business Problem:
Recruitment teams face frequent offer dropouts, unpredictable candidate decisions, and difficulty identifying high-risk candidates early.

Solution:
Built a complete pipeline using Python, SQL, Machine Learning, and Streamlit to analyze candidate profiles, predict job acceptance probability, and support smarter hiring decisions.

📁 Project Structure
Job_Acceptance_Prediction_System/
│
├── dashboard/
│   └── app.py                  # Streamlit Dashboard
│
├── data/
│   ├── raw/                    # Original dataset
│   └── processed/
│       └── hr_data_engineered.csv
│
├── models/
│   └── best_model.pkl    # Trained ML model
│
├── notebooks/
│   ├── 01_data_overview.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda_hr_insights.ipynb
│   ├── 04_feature_engineering.ipynb
│   └── 05_ml_modeling.ipynb
│
├── database/
│   ├── job_acceptance.sql      # SQL schema & queries
│
├── requirements.txt
└── README.md

🎯 Key Features
🔍 Data Cleaning & Preparation

Cleaned 51,000+ candidate records

Removed duplicates and handled missing values

Corrected data types for academic, experience, and salary fields

Target imbalance identified (Placed vs Not Placed)

📊 Exploratory Data Analysis (EDA)

Key observations:

Interview score strongly influences placement

Skills match percentage is a major success factor

Higher CTC gaps increase offer rejection risk

Experience level impacts acceptance probability

⚙️ Feature Engineering

Created meaningful features such as:

academic_index

skills_match_level

experience_category

ctc_gap_percentage

interview_avg_score

risk_score

These features improved model interpretability and prediction quality.

🤖 Machine Learning Modeling

Algorithms used:

Random Forest

XGBoost

LightGBM

Handled class imbalance using SMOTE

Evaluated using:

Accuracy

Precision

Recall

F1-score

Best-performing model saved as pickle file for deployment

🗄️ SQL Database Integration

Designed MySQL-compatible schema

Stored:

Candidate profile data

Placement status (real-world outcome)

Placement probability scores

Risk scores

Used SQL queries for:

Placement distribution

High-risk candidate identification

Experience vs acceptance analysis

📈 Interactive Streamlit Dashboard

Dashboard features:

KPI cards:

Total candidates

Placement rate

Offer dropout rate

High-risk candidates %

Filters:

Company tier

Experience category

Competition level

Visualizations:

Interview score vs placement

Skills match vs outcome

Business recommendations section

📊 Key Business Insights

Interview performance is the strongest predictor of placement

Candidates with high skills match show significantly higher acceptance rates

Large CTC expectation gaps increase dropout probability

High-risk candidates can be identified early using ML scores

🧠 Use Cases
For HR Teams

Predict job acceptance probability

Reduce offer dropouts

Identify high-risk candidates early

Improve hiring efficiency

For Recruiters

Prioritize high-quality candidates

Optimize interview and salary discussions

Support data-backed decisions

🛠️ Technology Stack
Component	Tools
Programming	Python
Data Analysis	Pandas, NumPy
Visualization	Plotly
Machine Learning	Scikit-learn, XGBoost
Dashboard	Streamlit
Database	MySQL / SQL
Version Control	Git, GitHub
📚 Dataset Summary

Records: ~51,500

Features: Academic, technical, experience, salary, and preference data

Target variable: Placement status (Placed / Not Placed)

🔮 Future Enhancements

REST API for live predictions

Real-time database updates from dashboard

Cloud deployment

Automated model retraining

Advanced ensemble models


👤 Author

Tamil Arasi Rajendran
Data Science & Analytics Enthusiast