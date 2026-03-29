# Eigenvalues and Eigenvectors Report

**Name:** Karahan Ballı  
**Student ID:** 23291194

---

## 1. Matrix Manipulation, Eigenvalues and Eigenvectors in Machine Learning

Matrix manipulation is a fundamental part of machine learning because data is usually represented as matrices. Rows represent samples and columns represent features. Many machine learning operations such as transformations, optimization, and learning algorithms rely on matrix operations.

For a square matrix (A), if there exists a non-zero vector (v) and a scalar (\lambda) such that

$$
Av = \lambda v
$$

then (v) is called an eigenvector and (\lambda) is called an eigenvalue.

Eigenvalues and eigenvectors help us understand how data behaves under linear transformations. They are used in:

* Principal Component Analysis (PCA)
* Spectral Clustering
* Singular Value Decomposition (SVD)

In PCA, eigenvectors define the principal directions and eigenvalues represent the variance along those directions.

---

## 2. NumPy `linalg.eig` Function

NumPy provides the `numpy.linalg.eig` function to compute eigenvalues and eigenvectors of a square matrix.

```python
eigenvalues, eigenvectors = np.linalg.eig(A)
```

This function:

* takes a square matrix as input
* returns eigenvalues
* returns eigenvectors as columns

According to the NumPy documentation, this function is implemented using LAPACK routines and is efficient for numerical computations.

---

## 3. Manual Eigenvalue Calculation and Comparison

Eigenvalues can also be computed using the characteristic equation:

$$
\det(A - \lambda I) = 0
$$

In this assignment, the following matrix is used:

$$
A =
\begin{bmatrix}
6 & 1 & -1 \
0 & 7 & 0 \
3 & -1 & 2
\end{bmatrix}
$$

First, the characteristic polynomial is formed and its roots are calculated. These roots correspond to the eigenvalues.

Then, the same matrix is evaluated using NumPy’s `eig` function.

Both methods produce the same eigenvalues (the order may differ), which confirms that the manual calculation is correct.

---

## References

* https://numpy.org/doc/2.1/reference/generated/numpy.linalg.eig.html
* https://github.com/numpy/numpy/tree/main/numpy/linalg
* https://github.com/LucasBN/Eigenvalues-and-Eigenvectors
