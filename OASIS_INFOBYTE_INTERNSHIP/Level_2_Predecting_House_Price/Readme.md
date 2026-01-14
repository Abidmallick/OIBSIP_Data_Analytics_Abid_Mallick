# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

This project predicts house prices using **Machine Learning (Linear Regression)** based on multiple features such as area, number of bedrooms, bathrooms, parking, furnishing status, and other housing attributes.

The goal of this project is to help understand how different factors influence house prices and to build a predictive model that can estimate the price of a house accurately.

This project is developed as part of a **Data Analytics Internship (Level-2 Project)**.

---

## 📊 Dataset

The dataset used in this project is **Housing.csv**, which contains real-world housing data with the following features:

| Column           | Description                          |
| ---------------- | ------------------------------------ |
| price            | Price of the house (Target Variable) |
| area             | Area of the house (in sq ft)         |
| bedrooms         | Number of bedrooms                   |
| bathrooms        | Number of bathrooms                  |
| stories          | Number of floors                     |
| mainroad         | Whether connected to main road       |
| guestroom        | Guest room available or not          |
| basement         | Basement available or not            |
| hotwaterheating  | Hot water heating available          |
| airconditioning  | AC available                         |
| parking          | Number of parking spaces             |
| prefarea         | Located in preferred area or not     |
| furnishingstatus | Furnishing type                      |

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook / VS Code

---

## 🔍 Steps Performed

1. **Data Loading**

   * Loaded the dataset using Pandas.

2. **Data Cleaning**

   * Removed missing values using `dropna()`.
   * Converted categorical variables into numeric format.

3. **Exploratory Data Analysis (EDA)**

   * Visualized relationships between variables.
   * Checked correlation between house features and price.

4. **Feature Selection**

   * Selected independent variables (X) and target variable (y).

5. **Model Training**

   * Split data into training and testing sets.
   * Trained a **Linear Regression** model.

6. **Model Evaluation**

   * Calculated model accuracy using **R² Score**.
   * Compared predicted vs actual prices.

7. **Visualization**

   * Plotted predicted vs actual house prices.

---

## 📈 Output

The model predicts house prices based on the given features and shows:

* Model accuracy (R² score)
* Predicted house prices
* Comparison graphs

This helps analyze how close the predicted prices are to real values.

---

## ▶ How to Run the Project

1. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

2. Open the project in VS Code or Jupyter Notebook.

3. Run the file:

```bash
predicting_house_price.ipynb
```

or click **Run All** in Jupyter Notebook.

---

## 🎯 Conclusion

This project successfully demonstrates how **Linear Regression** can be used to predict house prices using multiple real-world features. It also includes data cleaning, preprocessing, visualization, and evaluation, making it a **complete Level-2 Data Analytics project**.

---

## 👤 Author

**Abid Mallick**
B.Tech Computer Science
Data Analytics Intern
