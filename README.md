# Artificial Neural Network (ANN) Models on Custom Kaggle Datasets

This repository contains three Jupyter notebooks demonstrating the creation, training, and evaluation of Artificial Neural Network (`ANN`) models on custom datasets sourced from `Kaggle`. Each notebook focuses on a different machine learning task: `binary classification`, `multiclass classification`, and `regression`. The repository showcases practical data preprocessing, model building, and performance evaluation techniques using `Python`, `TensorFlow/Keras`, `scikit-learn`, and `pandas`.

---

## Notebooks Overview

### 1. ANN_bank_churn.ipynb

**Task:** Binary Classification  
**Dataset:** [Credit Card Customer Churn Prediction](https://www.kaggle.com/datasets/rjmanoj/credit-card-customer-churn-prediction)  
**Process:**
- Downloads the dataset using `kagglehub`.
- Loads data with pandas and performs exploratory data analysis (EDA).
- Cleans data by dropping unnecessary columns and encoding categorical variables using one-hot encoding.
- Splits data into train/test sets and scales features with `StandardScaler`.
- Builds a Sequential ANN model with two hidden layers (ReLU activation) and an output layer (`sigmoid` activation).
- Compiles the model with `binary_crossentropy` loss and `adam` optimizer.
- Trains the model and visualizes training/validation loss and accuracy.
- Evaluates model performance using accuracy score and inspects learned weights.

**Impactful Outputs:**
- Achieves high accuracy **(~86%)** in predicting customer churn.
- Visualizations show minimal overfitting.
- Model weights and predictions are available for further analysis.

**Techniques Used:**  
Data cleaning, one-hot encoding, feature scaling, train/test split, ANN architecture design, binary classification, model evaluation, matplotlib visualization.

---

### 2. ANN_mnist_multiclass.ipynb

**Task:** Multiclass Classification  
**Dataset:** [MNIST Handwritten Digits](https://www.kaggle.com/datasets/hojjatk/mnist-dataset)  
**Process:**
- Downloads the MNIST dataset using `kagglehub` and loads it with Keras.
- Normalizes pixel values to `[0, 1]` range.
- Visualizes sample images using matplotlib.
- Builds a Sequential ANN model with a flattening input layer, two hidden layers (`ReLU` activation), and an output layer (`softmax` activation for 10 classes).
- Compiles the model with `sparse_categorical_crossentropy` loss and `adam` optimizer.
- Trains the model and visualizes accuracy and loss curves.
- Predicts test set labels and evaluates accuracy.

**Impactful Outputs:**
- Achieves high accuracy **(~97%)** on digit classification.
- Provides visualizations of training progress and sample predictions.
- Demonstrates effective multiclass classification using ANN.

**Techniques Used:**  
Data normalization, ANN architecture for image data, multiclass classification, model evaluation, matplotlib visualization.

---

### 3. ANN_graduate_regression.ipynb

**Task:** Regression  
**Dataset:** [Graduate Admissions](https://www.kaggle.com/datasets/mohansacharya/graduate-admissions)  
**Process:**
- Downloads the dataset using `kagglehub`.
- Loads and cleans data with pandas (removes duplicates and unnecessary columns).
- Splits data into train/test sets and scales features.
- Builds a Sequential ANN model with two hidden layers (`ReLU` activation) and an output layer (`linear` activation).
- Compiles the model with `mean_squared_error` loss and `adam` optimizer.
- Trains the model and visualizes training/validation loss.
- Predicts admission chances and evaluates model using R² score.

**Impactful Outputs:**
- Predicts graduate admission chances with good accuracy (`R² score`).
- Visualizes loss curves to assess model fit.
- Model can be used for further analysis or feature importance studies.

**Techniques Used:**  
Data cleaning, feature scaling, regression with ANN, model evaluation (R² score), matplotlib visualization.

---

## Technologies Used

- **Python 3.13**
- **Jupyter Notebook**
- **TensorFlow / Keras**
- **scikit-learn**
- **pandas**
- **matplotlib**
- **kagglehub**
- **python-dotenv**

---

## How to Run

1. Clone the repository.
```bash
git clone https://github.com/AbhishekSinghPursuit/learn-deep-learning.git
```
2. Install required packages (see notebook cells for `%pip install ...` commands).
3. Download datasets using the provided notebook code (requires Kaggle API access).
4. Run each notebook in Jupyter or VS Code.

---

## Results & Insights

- **Binary Classification:** The bank churn model demonstrates strong predictive power for customer retention strategies.
- **Multiclass Classification:** The MNIST model achieves near state-of-the-art accuracy for digit recognition.
- **Regression:** The graduate admissions model provides actionable predictions for university admissions.

Each notebook is self-contained and includes code for data loading, preprocessing, model building, training, evaluation, and visualization.

---

## License

This repository is for educational purposes. Please check individual dataset licenses on Kaggle

---

## Contributing
* Fork the repository.
* Create a new branch (`git checkout -b feature-branch`).
* Make your changes.
* Commit your changes (`git commit -m 'Add some feature`).
* Push to the branch (`git push origin feature-branch`).
* Open a pull request.

---

## Contact Me
For any inquiries or support, please reach out to:

* **Author:** [Abhishek Singh](https://github.com/SinghIsWriting/)
* **LinkedIn:** [My LinkedIn Profile](https://www.linkedin.com/in/abhishek-singh-bba2662a9)
* **Portfolio:** [Abhishek Singh Portfolio](https://portfolio-abhishek-singh-nine.vercel.app/)
