
---

# 🏠 HDB Resale Flats Analysis and Price Prediction with Machine Learning

### 📂 Folder Structure
The base folder contains the following files:
- `Resaleflat.ipynb` – Notebook for data cleaning, exploratory data analysis (EDA), and model training  
- `enquiry_menu.ipynb` – Notebook providing a Tkinter-based enquiry menu for interactive data visualization  
- `prediction_tkinter.ipynb` – Notebook for predicting resale prices using the trained model (`model.pkl`)  
- `ResaleflatpricesbasedonregistrationdatefromJan2017onwards.csv` – Dataset of HDB resale flat transactions  
- `model.pkl` – Saved trained machine learning model  
- `Capstone v1.5.ipynb` – Notebook for capstone project on HR dataset  
- `turnover_balance.csv` – Dataset of HR historical records  
- `README.md` – Project documentation  
- `Proposal.docx` – Initial project proposal  
- `Project_report.docx` – Final project report  

---

## 🔄 Logical Steps / Pipeline Flow
The pipeline is designed to follow these steps:

### 1. **Main Program**
**a. Data Cleaning & Preprocessing**  
- Automatically identify categorical data  
- Perform basic checks (null values, duplicates, outliers, data errors, etc.)  
- Apply feature engineering and data wrangling  
- Remove irrelevant or noisy data  

**b. Exploratory Data Analysis (EDA)**  
- Generate visualizations (tables, scatter plots, bar charts, trend lines, boxplots, pie charts)  
- Gain insights into data distribution and relationships  

**c. Model Training**  
- Train multiple models: Linear Regression, Decision Tree, Gradient Boosting Regressor  
- Apply cross-validation for robust evaluation  
- Use feature importance to select optimal features  
- Perform one-hot encoding for categorical variables  
- Evaluate models using **R² score**  
- Save the best-performing model as `model.pkl`  

---

### 2. **Enquiry Tool**
- Run `enquiry_menu.ipynb` for interactive visualization via Tkinter  
- **Input:** Select plot type (scatter, boxplot, bar, pie, trend) and variables  
- **Output:** Display the chosen plot for analysis  

---

### 3. **Prediction Tool**
- Run `prediction_tkinter.ipynb` to predict resale prices  
- **Input:** Enter flat details (e.g., location, flat type, floor area, lease remaining)  
- **Output:** Predicted resale price based on the trained model  

---

### 4. **HR Capstone Project**
- In `Capstone v1.5.ipynb` HR project automates selection optimal *k* with feature selection in the KNN model with a line chart.

---

### ✅ Notes
- The project combines **data cleaning, visualization, and machine learning** into a complete workflow.  
- The enquiry tool helps users explore resale flat trends interactively.  
- The prediction tool provides practical price estimates for new resale flat enquiries.  
- The HR capstone project automates selection of categorical fields and optimal *k* with feature selection in the KNN model with a graph.  

---

<!-- CONTACT -->
## Contact

Koh Pee Sim - kohps2014@gmail.com

---


 