# Patient Drug Classification Project

This project completes a 5-task data science workflow using the Kaggle Drug Classification dataset (`drug200.csv`). The goal is to predict the correct drug for a patient based on health metrics like age, sex, blood pressure, and cholesterol.


## 🚀 Project Tasks

### Task 1: Data Collection & Dataset Understanding
- Loaded the dataset using the `pandas` library.
- Checked the rows, columns, and data types (200 total patient records).

### Task 2: Data Cleaning & Preprocessing
- Confirmed there are no missing (null) values or duplicate records.
- Converted text columns into numbers using manual mapping (`Low = 0`, `Normal = 1`, `High = 2`) so the machine learning model can read them properly.

### Task 3: Exploratory Data Analysis (EDA)
- Used `df.describe()` to find the mean, minimum, and maximum values of the data.
- Checked how many patients belong to each drug category.

### Task 4: Data Visualization
- Created a bar chart showing the distribution of each drug type.
- Built a scatter plot comparing **Age** and **Sodium-to-Potassium Ratio** to find visual patterns.

### Task 5: Predictive Modeling
- Split the dataset into 80% for training and 20% for testing.
- Scaled the features using `StandardScaler`.
- Trained a **K-Nearest Neighbors (KNN)** Classifier to accurately predict the drug types.
## 🛠️ Built With
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn

