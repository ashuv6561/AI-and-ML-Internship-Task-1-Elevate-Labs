# AI-and-ML-Internship-Task-1-Elevate-Labs
🛳 Titanic Dataset Analysis Report
📌 Dataset Overview
- Source: Seaborn built‑in dataset (sns.load_dataset("titanic"))
- Size: ~891 rows, 15 columns
- Context: Passenger records from the Titanic disaster, including demographics, travel class, and survival outcome.

🔍 Feature Types
- Numerical: age, fare, sibsp, parch
- Categorical: sex, embarked, class, deck, who, adult_male
- Ordinal: class (First, Second, Third), embark_town
- Binary: survived (target), alone

🎯 Target Variable
- survived → Binary classification (0 = did not survive, 1 = survived)

📊 Data Quality Observations
- Missing Values:
- age → ~20% missing
- deck → heavily missing
- embarked → few missing
- Imbalance:
- Survival distribution: ~62% did not survive vs ~38% survived
- Data Types:
- Mix of integers, floats, and categorical strings
- Duplicates: None detected

📈 Suitability for Machine Learning
- Strengths:
- Clear target variable (survived)
- Mix of categorical and numerical features → good for classification models
- Challenges:
- Small dataset size (~891 rows) → risk of overfitting
- Missing values in key features (age, deck) → requires imputation or exclusion
- Class imbalance → may need resampling or weighted metrics

✅ Key Insights
- Passenger class (class) and gender (sex) strongly correlate with survival.
- Age distribution shows children had higher survival rates.
- Fare has wide variance; higher fares often linked to higher survival (First class).
- Deck information is sparse but may indicate cabin location relevance.
