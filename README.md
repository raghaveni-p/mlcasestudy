# 🍄 Mushroom Edibility Classification Using Machine Learning

## 📌 Project Overview

This project uses Machine Learning algorithms to classify mushrooms into two categories: **Edible** and **Poisonous**, based on their physical characteristics.

The project uses the Mushroom Dataset from the UCI Machine Learning Repository and implements three classification algorithms:

- Decision Tree Classifier
- Naive Bayes Classifier
- K-Nearest Neighbors (KNN) Classifier

The performance of these models is evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

## 🎯 Objectives

- Understand and explore the Mushroom Dataset.
- Perform data preprocessing and feature encoding.
- Analyze mushroom characteristics through data visualization.
- Build and train multiple Machine Learning classification models.
- Evaluate and compare model performance.
- Identify important features influencing mushroom classification.

## 📂 Dataset

**Dataset:** Mushroom Dataset (Agaricus and Lepiota)

**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/73/mushroom)

Dataset details:

- Total records: 8,124
- Total columns: 23
- Target variable: `class`
- Edible mushrooms: 4,208
- Poisonous mushrooms: 3,916

The dataset contains features such as:

- Cap shape
- Cap surface
- Cap color
- Odor
- Gill size
- Gill color
- Stalk shape
- Population
- Habitat

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## ⚙️ Project Workflow

### 1. Data Loading
Loaded the Mushroom Dataset using Pandas.

### 2. Data Exploration
- Examined dataset dimensions.
- Checked data types and missing values.
- Analyzed target class distribution.
- Explored categorical features.

### 3. Data Preprocessing
- Separated input features and target variable.
- Converted categorical features into numerical values using One-Hot Encoding (`pd.get_dummies()`).
- Prepared the dataset for model training.

After preprocessing, the dataset contained 117 features.

### 4. Data Visualization

Created visualizations to understand:

- Edible and poisonous mushroom distribution.
- Cap shape distribution.
- Odor distribution.
- Population and habitat distribution.
- Feature-wise class relationships.
- Correlation heatmap.

### 5. Train-Test Split

Split the dataset into training and testing sets.

- Training data: 80% (6,499 records)
- Testing data: 20% (1,625 records)
- Random state: 42

### 6. Model Building

Implemented three Machine Learning algorithms:

**Decision Tree Classifier:** Uses decision rules based on mushroom characteristics to classify mushrooms.

**Naive Bayes Classifier:** Uses probability and Bayes' theorem to predict mushroom classes.

**K-Nearest Neighbors (KNN):** Classifies mushrooms based on the nearest data points. Used 5 neighbors (`n_neighbors=5`).

### 7. Model Evaluation

Evaluated the models using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Also visualized feature importance and compared actual versus predicted classifications.

## 📊 Model Performance

The following results were obtained from the test dataset:

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Decision Tree | 100% | 100% | 100% | 100% |
| Naive Bayes | 96% | 92.33% | 100% | 96.01% |
| KNN | 100% | 100% | 100% | 100% |

### Best Performing Models

Decision Tree and KNN achieved the highest accuracy of 100% on the test dataset.

Naive Bayes achieved an accuracy of 96%.

## 🔍 Feature Importance

The Decision Tree Classifier was used to identify the most important features.

Top features include:

1. Odor
2. Stalk Root
3. Stalk Surface Below Ring
4. Spore Print Color
5. Population
6. Gill Size
7. Cap Surface

Odor was identified as the most important feature in the Decision Tree model.

## 📈 Visualizations

The project includes:

- Mushroom class distribution graph
- Cap shape distribution
- Odor distribution
- Population and habitat distribution
- Feature-wise class analysis
- Correlation heatmap
- Decision Tree visualization
- Feature importance graph
- Confusion matrices
- Model performance comparison graph
- Actual versus predicted comparison

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/mushroom-classification.git
```

### Step 2: Navigate to the Project Folder

```bash
cd mushroom-classification
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open the Mushroom Classification notebook and execute all cells sequentially.

The dataset is loaded directly from the UCI Machine Learning Repository.

## 📁 Project Structure

```text
Mushroom-Classification/
│
├── mushroom_classification.ipynb
│
└── README.md
```

## 📝 Conclusion

This project demonstrates the application of Machine Learning techniques for mushroom edibility classification.

Three classification algorithms were implemented and evaluated. Decision Tree and KNN achieved 100% accuracy, while Naive Bayes achieved 96% accuracy on the test dataset.

The project also demonstrates the importance of data preprocessing, exploratory data analysis, feature importance, and model evaluation in developing Machine Learning solutions.

**Note:** These results are based on the dataset and experimental setup used in this project. Model predictions should not be used as a substitute for expert mushroom identification or as a basis for deciding whether a wild mushroom is safe to eat.

## 👩‍💻 Author

**Your Name**

Machine
