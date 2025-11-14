# PCA using Olivetti Faces

Trained a K Neighbors Classifier on Olivetti Faces Dataset to learn about PCA.

## What is PCA?

Principle Component Analysis is a method to transform a high-dimensional dataset into a lower-dimensional one.

It is commonly performed using SDA, Singular Value Decomposition.

---

## Results:
- 4096 features to just 109 components.
- Time reduction in prediction, of nearly 10 fold.
- This was achieved with just 1 percent lose in F1 score (macro avg) and accuracy.

---

3.43 ms ± 56.7 μs per loop (mean ± std. dev. of 7 runs, 100 loops each)
34.5 ms ± 492 μs per loop (mean ± std. dev. of 7 runs, 10 loops each)

---

Classification reports:

---
```
	No of PCA components 109


	 PCA components report 

               precision    recall  f1-score   support

           0       1.00      0.50      0.67         2
           1       1.00      1.00      1.00         3
           2       0.67      0.67      0.67         3
           3       0.50      0.33      0.40         3
           4       0.25      1.00      0.40         1
           5       1.00      1.00      1.00         2
           6       1.00      0.75      0.86         4
           8       0.50      1.00      0.67         1
           9       1.00      1.00      1.00         1
          10       1.00      1.00      1.00         2
          12       1.00      0.50      0.67         2
          13       1.00      1.00      1.00         3
          14       0.50      1.00      0.67         2
          15       0.00      0.00      0.00         0
          16       1.00      1.00      1.00         1
          17       0.40      1.00      0.57         2
          18       1.00      1.00      1.00         2
          19       1.00      1.00      1.00         1
          20       1.00      1.00      1.00         2
          22       1.00      0.25      0.40         4
          23       1.00      1.00      1.00         3
          24       1.00      0.50      0.67         2
          25       1.00      1.00      1.00         1
          26       1.00      1.00      1.00         3
          27       1.00      1.00      1.00         1
          28       1.00      1.00      1.00         2
          29       0.00      0.00      0.00         0
          30       1.00      0.67      0.80         3
          31       1.00      1.00      1.00         1
          32       1.00      1.00      1.00         5
          33       1.00      1.00      1.00         1
          34       1.00      0.33      0.50         3
          35       1.00      1.00      1.00         2
          36       1.00      1.00      1.00         4
          37       1.00      1.00      1.00         1
          38       1.00      1.00      1.00         4
          39       0.50      0.33      0.40         3

    accuracy                           0.81        80
   macro avg       0.85      0.81      0.79        80
weighted avg       0.91      0.81      0.82        80

	 Without PCA report 

               precision    recall  f1-score   support

           0       1.00      0.50      0.67         2
           1       1.00      1.00      1.00         3
           2       1.00      0.67      0.80         3
           3       0.50      0.33      0.40         3
           4       0.25      1.00      0.40         1
           5       1.00      1.00      1.00         2
           6       1.00      0.75      0.86         4
           8       0.50      1.00      0.67         1
           9       1.00      1.00      1.00         1
          10       1.00      1.00      1.00         2
          12       1.00      0.50      0.67         2
          13       1.00      1.00      1.00         3
          14       0.40      1.00      0.57         2
          15       0.00      0.00      0.00         0
          16       1.00      1.00      1.00         1
          17       0.40      1.00      0.57         2
          18       1.00      1.00      1.00         2
          19       1.00      1.00      1.00         1
          20       1.00      1.00      1.00         2
          22       1.00      0.25      0.40         4
          23       1.00      1.00      1.00         3
          24       1.00      0.50      0.67         2
          25       1.00      1.00      1.00         1
          26       1.00      1.00      1.00         3
          27       1.00      1.00      1.00         1
          28       1.00      1.00      1.00         2
          29       0.00      0.00      0.00         0
          30       1.00      1.00      1.00         3
          31       1.00      1.00      1.00         1
          32       1.00      1.00      1.00         5
          33       1.00      1.00      1.00         1
          34       1.00      0.33      0.50         3
          35       1.00      1.00      1.00         2
          36       1.00      1.00      1.00         4
          37       1.00      1.00      1.00         1
          38       1.00      1.00      1.00         4
          39       0.50      0.33      0.40         3

    accuracy                           0.82        80
   macro avg       0.85      0.82      0.80        80
weighted avg       0.92      0.82      0.83        80
```
---
