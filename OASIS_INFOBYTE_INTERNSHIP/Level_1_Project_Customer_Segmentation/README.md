# 📌 **Customer Segmentation Using Machine Learning**

## 📖 Project Overview

This project focuses on analyzing customer behavior and segmenting customers into meaningful groups using **K-Means Clustering**.
Customer segmentation helps businesses understand different types of customers and create targeted marketing strategies to increase sales and customer satisfaction.

---

## 📂 Dataset

The dataset used is **`ifood_df.csv`**, which contains customer information such as:

* Income
* Age and family information
* Amount spent on different product categories
* Number of purchases (online, catalog, store)
* Website visits
* Campaign responses
* Recency of last purchase

体现 real-world marketing data from a retail company.

---

## 🛠 Tools & Technologies

* **Python**
* **Pandas** – Data handling
* **NumPy** – Numerical processing
* **Matplotlib & Seaborn** – Data visualization
* **Scikit-Learn** – Machine learning (K-Means clustering)
* **VS Code (Jupyter Notebook)**

---

## 📊 Project Workflow

### 1. Data Loading

The dataset is loaded using Pandas.

### 2. Data Exploration

Basic exploration is done using:

* `.head()`
* `.info()`
* `.describe()`

to understand customer features.

### 3. Data Preprocessing

* Only numerical columns are selected
* Missing values are removed
* Data is scaled using **StandardScaler**

### 4. Customer Segmentation

The **K-Means algorithm** is applied to group customers based on spending and behavior.

### 5. Visualization

Clusters are visualized using scatter plots to show customer grouping.

### 6. Interpretation

Each cluster represents a different type of customer such as:

* High spending customers
* Medium spending customers
* Low spending customers

---

## 📈 Result

The model successfully segments customers into different groups, which can help a business:

* Identify valuable customers
* Run better marketing campaigns
* Improve customer retention
* Increase revenue

---

## 📁 Project Files

* `Customer Segmentation.ipynb` – Main project notebook
* `ifood_df.csv` – Dataset
* `README.md` – Project description

---

## 🚀 How to Run

1. Install required libraries:

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

2. Open and run:

```
Customer Segmentation.ipynb
```

---

## 👨‍💻 Author

**Abid Mallick**
B.Tech Computer Science Student
Data Analytics Intern