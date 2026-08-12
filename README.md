# AI/ML Engineer – Stage 3: Principal Component Analysis (PCA)

## 📌 Overview

This project demonstrates Principal Component Analysis (PCA), a dimensionality reduction technique used to simplify high-dimensional datasets while retaining most of the important information.

The project was completed as part of the **AI/ML Engineer – Stage 3** learning program conducted by the **Faculty of Computing, SLIIT**.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## 📊 Dataset

The project uses the **Diabetes dataset** available from `scikit-learn`.

- Samples: 442
- Original Features: 10
- Target Variable: 1

## 🔄 PCA Process

The following steps were performed:

1. Loaded the Diabetes dataset
2. Explored the dataset
3. Analyzed feature correlations using a heatmap
4. Standardized the data using `StandardScaler`
5. Separated independent and response data
6. Applied PCA using Scikit-learn
7. Analyzed explained variance
8. Plotted cumulative explained variance
9. Selected 7 Principal Components
10. Reduced the original 10-dimensional data to 7 dimensions
11. Visualized PC1 vs PC2
12. Exported the reduced dataset as a CSV file

## 📈 Results

PCA reduced the dataset from:

**10 Features → 7 Principal Components**

The selected 7 principal components retain approximately **94.79% of the total variance**.

```text
Original Shape : (442, 10)
Reduced Shape  : (442, 7)
Variance Retained : ~94.79%
