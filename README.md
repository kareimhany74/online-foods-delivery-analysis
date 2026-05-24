# Online Food Delivery Analysis & Customer Behavior

An end-to-end Data Science and Analysis project that explores consumer behavior in online food delivery platforms using the `onlinefoods.csv` dataset. This project performs deep Exploratory Data Analysis (EDA) to uncover ordering trends and builds predictive models to forecast customer feedback and retention.

---

## Project Overview
With the massive growth of e-commerce, understanding what drives food delivery orders is key for platform optimization. This project analyzes various demographic features (Age, Marital Status, Occupation, Monthly Income, Educational Qualifications) to predict customer satisfaction and whether they will order again.

## Technical Skills & Tools
* **Language:** Python
* **Environment:** Jupyter Notebook
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn

---

## Data Pipeline & Methodology

### 1. Exploratory Data Analysis (EDA) & Demographics Insights
* Analyzed the distribution of orders across different age groups, occupations (Students vs. Professionals), and income brackets using `onlinefoods.csv`.
* Visualized consumer feedback patterns based on marital status and family size.
* Mapped out how geographic factors affect the feedback and volume of online food orders.

### 2. Data Preprocessing & Categorical Encoding
* Cleaned the dataset and handled missing or inconsistent values using SimpleImputer.
* Converted categorical attributes (like Feedback: Positive/Negative) into numerical formats using LabelEncoder and handled scaling with StandardScaler.
* Balanced features to ensure classification algorithms train without bias.

### 3. Machine Learning Framework (Classification)
Implemented classification models to predict user satisfaction and behavior:
* **Naive Bayes (GaussianNB):** Applied as a statistical baseline to classify customer feedback and calculate accuracy scores.
* **Classification Matrix:** Generated Confusion Matrices to evaluate model performance and visual predictions.

---

## Repository Structure
```text
├── Online Food.ipynb              # Full Jupyter Notebook containing EDA, Visualizations, and ML Models
├── onlinefoods.csv                # Online food delivery dataset
└── README.md                      # Project documentation (This file)
