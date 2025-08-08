# 🧠 Customer Churn Prediction Using Artificial Neural Networks

This project implements an Artificial Neural Network (ANN) to predict customer churn in a bank using Python and Keras. Churn prediction helps businesses proactively retain customers by identifying those likely to leave.

## 📊 Dataset

- **File**: `Churn_Modelling.csv`
- **Description**: Contains data on 10,000 bank customers, including:
  - Demographics: Geography, Gender, Age
  - Financial data: Credit Score, Balance, Estimated Salary
  - Customer activity: Tenure, Number of Products, Active Membership
  - Target column: `Exited` (1 = churned, 0 = retained)

## 🛠️ Technologies Used

- Python 🐍
- Pandas & NumPy
- Scikit-learn
- TensorFlow / Keras

## 📂 Project Structure

```
📁 Customer_Churn_ANN/
│
├── Artificial_neural_network(CUSTOMER_CHURN_PREDICTION).ipynb  # Main ANN model notebook
├── Churn_Modelling.csv                                         # Dataset
└── README.md                                                   # Project documentation
```

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/Customer_Churn_ANN.git
   cd Customer_Churn_ANN
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebook:
   ```
   jupyter notebook Artificial_neural_network(CUSTOMER_CHURN_PREDICTION).ipynb
   ```

> Make sure the dataset `Churn_Modelling.csv` is in the same folder.

## 🧠 Model Overview

- **Preprocessing**: Encoding categorical variables, feature scaling
- **Model Architecture**:
  - Input Layer (11 features)
  - Two Hidden Layers with ReLU activation
  - Output Layer with Sigmoid activation (binary classification)
- **Loss Function**: Binary Crossentropy
- **Optimizer**: Adam
- **Metric**: Accuracy

## 📈 Results

- Achieved ~86% accuracy on the test set.
- Predicts customer churn with good performance using a basic ANN model.

## ✅ Improvements & Suggestions

- Add Dropout layers to reduce overfitting
- Use GridSearchCV for hyperparameter tuning
- Compare ANN with tree-based models (e.g., Random Forest, XGBoost)

## 👨‍💻 Author

- **Name**: Sambit Bhattacharjee
- **GitHub**: [sambitbhattacharjee2204](https://github.com/sambitbhattacharjee2204)

---

⭐ *Feel free to star this repository if you find it useful!*
