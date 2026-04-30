# 🧠 PCA on MNIST Dataset (Dimensionality Reduction + KNN)

## 📌 Overview
This project explores the use of Principal Component Analysis (PCA) to reduce the dimensionality of image data from the MNIST dataset and evaluates its impact on classification performance using K-Nearest Neighbors (KNN).

- Original Features: 784 (28×28 images)
- Objective: Reduce dimensions while maintaining high accuracy

---

## ⚙️ Tech Stack
- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Plotly  
- Scikit-learn  

---

## 🚀 Workflow

### 1. Data Preprocessing
- Loaded dataset
- Train-test split (80/20)
- Standardized features using StandardScaler

---

### 2. Baseline Model (Without PCA)
- Model: KNN  
- Accuracy: ~96%

---

### 3. PCA + KNN
- Reduced dimensions: 784 → 200
- Accuracy: ~95%

Insight: Significant reduction in features with minimal loss

---

### 4. Loop Method (Experimental)
- Iterated over components (step size = 50)
- Best observed accuracy: ~95.5% at ~51 components

Notes:
- Computationally expensive  
- Coarse search (not exact optimal)  
- Used only for rough estimation  

---

### 5. Optimal Components via Explained Variance

plt.plot(np.cumsum(pca.explained_variance_ratio_))

- ~220 components retain ~90% variance
- Preferred method for selecting PCA components

---

## 📊 Results

Components | Accuracy | Remarks
---------- | -------- | --------
784        | ~96%     | No PCA
200        | ~95%     | Balanced
~50        | ~95.5%   | Efficient

---

## 📉 Visualization

### 2D Projection
- PCA with 2 components
- Visualized digit clusters

### 3D Projection
- PCA with 3 components
- Observed overlapping classes:
  - 0, 6, 9  
  - 3, 5, 8  
  - 4, 7  

Reason: PCA is a linear method and cannot fully separate complex patterns

---

## 🧠 Key Learnings
- PCA reduces dimensionality effectively  
- Explained variance is better than brute-force search  
- Trade-off between accuracy and efficiency  
- Linear transformations cannot fully separate complex patterns  

---

## 🔥 Future Work
- PCA + Logistic Regression  
- PCA + SVM  
- Kernel PCA (non-linear)  
- Training time comparison  
- Hyperparameter tuning  

---

## 📂 Project Structure

.
├── mnist_dataset.csv
├── pca_knn.ipynb
├── README.md

---

## 🚀 How to Run

pip install numpy pandas matplotlib plotly scikit-learn

jupyter notebook pca_knn.ipynb

---

## ⭐ Support
If you found this useful, consider giving a star to the repository.