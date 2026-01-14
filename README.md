# 🌸 Iris Flower Dataset

The **Iris Flower Dataset** is one of the most famous and canonical datasets in the field of statistics and machine learning. Originally introduced by Britain's Ronald Fisher in his 1936 paper, *"The use of multiple measurements in taxonomic problems"*, it remains a staple for testing classification algorithms.

---

## 📊 Dataset Overview

This dataset consists of **150 samples** from three different species of the Iris flower. Each sample is characterized by four morphological features, providing a perfect playground for exploratory data analysis (EDA) and introductory machine learning.

| Feature Name | Description | Units |
| :--- | :--- | :--- |
| **Sepal Length** | Length of the sepal | centimeters (cm) |
| **Sepal Width** | Width of the sepal | centimeters (cm) |
| **Petal Length** | Length of the petal | centimeters (cm) |
| **Petal Width** | Width of the petal | centimeters (cm) |

---

## 🌿 Species Classification

The samples are evenly distributed across three target species (50 samples each):

1.  **Iris Setosa** (Linearly separable from the other two)
2.  **Iris Versicolour**
3.  **Iris Virginica**

---

## 🚀 Quick Start (Python)

You can easily load this dataset using popular libraries like `scikit-learn` or `seaborn`.

### Using Scikit-Learn
```python
from sklearn.datasets import load_iris
import pandas as pd

# Load dataset
iris = load_iris()
df = pd.DataFrame(data=iris.data, columns=iris.feature_names)
df['target'] = iris.target

print(df.head())
```

### Using Seaborn
```python
import seaborn as sns
import matplotlib.pyplot as plt

# Load dataset
iris = sns.load_dataset('iris')

# Visualize the relationship
sns.pairplot(iris, hue='species', markers=["o", "s", "D"])
plt.show()
```

---

## 🔬 Key Characteristics

- **Instance Count:** 150
- **Attribute Count:** 4 numeric, predictive attributes and the class
- **Missing Values:** None
- **Statistical Complexity:** 
    - *Setosa* is perfectly separable.
    - *Versicolour* and *Virginica* have slight overlap, making them a good test for non-linear classifiers.

---

## 📜 Citation
Fisher, R. A. (1936). "The use of multiple measurements in taxonomic problems". *Annals of Eugenics*. 7 (2): 179–188.