# 🎯 Logistic Regression - Student Pass/Fail Prediction

A beginner-friendly Machine Learning project that demonstrates how to build a **Logistic Regression** model from scratch using Python and Scikit-learn.

This project predicts whether a student will **Pass (1)** or **Fail (0)** based on their study hours and attendance percentage.

---

## 📌 Project Overview

Classification is one of the most important tasks in Machine Learning.

In this project, we will:

- Create a dataset
- Perform data preprocessing
- Train a Logistic Regression model
- Predict student results
- Evaluate model performance using multiple metrics
- Visualize the confusion matrix

---

## 📂 Dataset

The dataset contains the following features:

| Feature | Description |
|----------|-------------|
| Study_Hours | Number of hours studied per day |
| Attendance | Attendance percentage |
| Pass | Target Variable (0 = Fail, 1 = Pass) |

Example:

| Study_Hours | Attendance | Pass |
|-------------|------------|------|
| 2 | 60 | 0 |
| 5 | 85 | 1 |
| 7 | 90 | 1 |
| 1 | 45 | 0 |

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📚 Machine Learning Workflow

### Step 1
Import required libraries

### Step 2
Load the dataset

### Step 3
Separate features and target variable

### Step 4
Split the dataset into Training and Testing sets

### Step 5
Train the Logistic Regression model

### Step 6
Predict on test data

### Step 7
Evaluate the model

---

## 📈 Evaluation Metrics

The project evaluates the model using:

- Accuracy Score
- Confusion Matrix
- Classification Report

Example:

```
Accuracy: 95%

Confusion Matrix

[[8 1]
 [0 9]]
```

---

## 🔍 Sample Prediction

```python
prediction = model.predict([[6, 90]])

print(prediction)
```

Output:

```
[1]
```

Meaning:

**Student is predicted to Pass.**

If you use:

```python
model.predict_proba([[6,90]])
```

Output:

```
[[0.00000184 0.99999816]]
```

Interpretation:

- Probability of Fail → 0.00018%
- Probability of Pass → 99.9998%

---

## 📁 Project Structure

```
Logistic-Regression-Students/
│
├── Logistic Regression-Students.ipynb
├── student_pass_fail_dataset.xlsx
├── README.md
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/Logistic-Regression-Students.git
```

2. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl
```

3. Open Jupyter Notebook

```bash
jupyter notebook
```

4. Run all cells.

---

## 📖 Concepts Covered

- Binary Classification
- Logistic Regression
- Feature Selection
- Train-Test Split
- Model Training
- Prediction
- Probability Prediction
- Accuracy Score
- Confusion Matrix
- Classification Report

---

## 🎓 Learning Outcome

After completing this project, you will understand:

- When to use Logistic Regression
- Difference between Regression and Classification
- How classification models make predictions
- How to evaluate classification performance
- How to predict probabilities using `predict_proba()`

---

## ⭐ Future Improvements

- Add more student features
- Hyperparameter tuning
- Feature scaling
- Cross Validation
- ROC Curve
- Precision-Recall Curve
- Real-world dataset

---

## 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Nithin**

Aspiring Data Scientist | Machine Learning Enthusiast

If you found this project useful, consider giving it a ⭐ on GitHub!
