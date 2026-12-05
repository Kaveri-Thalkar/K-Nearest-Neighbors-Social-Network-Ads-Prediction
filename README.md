
# K-Nearest Neighbors (KNN) – Social Network Ads Prediction

## 📌 Project Overview

This project implements a Machine Learning classification algorithm called **K-Nearest Neighbors (KNN)** to predict whether a person will purchase a product based on their Age and Estimated Salary.

The model is trained using the Social Network Ads dataset. It uses customer information to classify whether a customer is likely to purchase a product (1) or not purchase a product (0).

## 🎯 Project Objectives

- Understand the K-Nearest Neighbors (KNN) algorithm.
- Build a classification model using Python.
- Predict customer purchasing behavior.
- Apply feature scaling using StandardScaler.
- Evaluate model performance using a Confusion Matrix and Accuracy Score.
- Visualize the classification decision boundary.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 📂 Dataset Information

**Dataset Name:** `Social_Network_Ads.csv`

The dataset contains customer information.

| Feature | Description |
|---|---|
| Age | Age of the customer |
| EstimatedSalary | Estimated salary of the customer |
| Purchased | Purchase status (0 or 1) |

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the Social Network Ads dataset using Pandas.
3. Separate independent and dependent variables.
4. Split the dataset into training and testing sets (75:25).
5. Apply Feature Scaling using StandardScaler.
6. Create a KNN classification model.
7. Train the model using training data.
8. Predict customer purchasing behavior.
9. Evaluate the model using a Confusion Matrix and Accuracy Score.
10. Visualize the KNN classification results.

## 🧠 KNN Model Configuration

The following parameters are used:

| Parameter | Value |
|---|---|
| Algorithm | K-Nearest Neighbors |
| Number of Neighbors (K) | 5 |
| Metric | Minkowski |
| P Value | 2 |
| Distance | Euclidean Distance |
| Train-Test Split | 75:25 |

## 🔮 Sample Prediction

The model predicts whether a customer will purchase a product.

Example input:

```python
classifier.predict(sc.transform([[47, 23000]]))
```

Input:
- Age: 47
- Estimated Salary: 23000

Output: The model predicts the purchase category (0 or 1).

## 📊 Model Evaluation

The model performance is evaluated using:

- Confusion Matrix
- Accuracy Score

These metrics help understand how accurately the model classifies customer purchasing behavior.

## 📈 Visualization

The project includes a KNN classification visualization showing:

- Training data points.
- Different classification regions.
- Decision boundaries.
- Age on the X-axis.
- Estimated Salary on the Y-axis.

## 🚀 How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Navigate to the project directory.

```bash
cd K-Nearest-Neighbors
```

**Step 3:** Install the required libraries.

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

**Step 4:** Keep the dataset `Social_Network_Ads.csv` in the project folder.

**Step 5:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 6:** Open `K_nearest_neighbors.ipynb` and run all cells.

## 📚 What I Learned

- Understanding the KNN classification algorithm.
- Data preprocessing and feature scaling.
- Training Machine Learning classification models.
- Making predictions using Scikit-learn.
- Evaluating models using Confusion Matrix and Accuracy Score.
- Visualizing classification decision boundaries.

## 👩‍💻 Author

**Kaveri Thalkar**

GitHub: [Kaveri-Thalkar](https://github.com/Kaveri-Thalkar)

---

⭐ If you find this project useful, don't forget to star the repository!
