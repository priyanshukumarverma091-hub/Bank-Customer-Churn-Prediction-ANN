# Bank Customer Churn Prediction using ANN

This project uses an **Artificial Neural Network (ANN)** to predict whether a bank customer is likely to leave the bank.

The model is trained on the **Churn Modelling Dataset** and uses customer information such as credit score, age, balance, geography, gender, tenure, number of products, and activity status to predict customer churn.

## Project Overview

Customer churn is an important problem for banks because losing customers can directly affect revenue.

In this project, machine learning and deep learning techniques are used to:

* Load and explore the customer churn dataset
* Clean and preprocess the data
* Convert categorical features into numerical values
* Scale numerical features using StandardScaler
* Split the dataset into training and testing sets
* Build an Artificial Neural Network
* Train the model
* Evaluate the model on unseen data
* Predict customer churn

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* TensorFlow
* Keras
* Jupyter Notebook

## Dataset

The project uses the **Churn Modelling Dataset**.

The dataset contains information about bank customers, including:

* Credit Score
* Geography
* Gender
* Age
* Tenure
* Balance
* Number of Products
* Has Credit Card
* Is Active Member
* Estimated Salary
* Exited

The target variable is:

`Exited`

where:

* `0` = Customer stayed
* `1` = Customer left

## Data Preprocessing

The following preprocessing steps were performed:

1. Removed unnecessary columns such as:

   * RowNumber
   * CustomerId
   * Surname

2. Converted categorical features such as Geography and Gender into numerical features using one-hot encoding.

3. Split the dataset into training and testing sets.

4. Applied `StandardScaler` to normalize the input features.

## Artificial Neural Network

The ANN model consists of multiple dense layers.

### Architecture

* Input Layer
* Dense Layer: 32 neurons, ReLU activation
* Dense Layer: 16 neurons, ReLU activation
* Dense Layer: 8 neurons, ReLU activation
* Output Layer: 1 neuron, Sigmoid activation

The sigmoid output is used for binary classification.

## Model Training

The model is trained using the processed training dataset and evaluated using the test dataset.

The model learns patterns in customer data that can help identify customers who are more likely to churn.

## Results

The model achieved approximately **85% test accuracy**.

This demonstrates that an ANN can effectively learn customer churn patterns from structured banking data.

## Project Structure

```text
Bank-Customer-Churn-Prediction-ANN/
│
├── bank.ipynb
└── README.md
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/Bank-Customer-Churn-Prediction-ANN.git
```

### 2. Open the notebook

Open:

```text
bank.ipynb
```

using Jupyter Notebook, JupyterLab, or Google Colab.

### 3. Install required libraries

```bash
pip install pandas numpy scikit-learn tensorflow
```

### 4. Run the notebook

Execute the notebook cells from top to bottom.

## Key Concepts Learned

Through this project, I practiced:

* Data preprocessing
* Exploratory data handling
* Categorical encoding
* Feature scaling
* Train-test splitting
* Artificial Neural Networks
* Binary classification
* TensorFlow and Keras
* Model evaluation
* Customer churn prediction

## Future Improvements

Possible improvements include:

* Hyperparameter tuning
* Handling class imbalance
* Adding more evaluation metrics
* ROC-AUC analysis
* Confusion matrix visualization
* Trying different ANN architectures
* Comparing ANN with other machine learning models
* Deploying the model using Flask or Streamlit

## Author

**Priyanshu Kumar Verma**

B.Tech Computer Science Engineering

---

If you found this project useful, feel free to star the repository.
# Bank-Customer-Churn-Prediction-ANN
Bank Customer Churn Prediction using Artificial Neural Network (ANN) with Python, TensorFlow, Pandas, and Scikit-learn
