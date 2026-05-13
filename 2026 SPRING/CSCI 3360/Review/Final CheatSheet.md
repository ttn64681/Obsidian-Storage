```table-of-contents
```
###  Exam Cheat Sheet

#### **Week 8: Linear Regression**
- **Simple LR Model:** $\hat{y} = \hat{\beta}_0 + \hat{\beta}_1 x$
- **Least Squares Slopes:** $\hat{\beta}_1 = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}$ | **Intercept:** $\hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}$
- **Accuracy Metrics:**
    - **RSS (Total Error):** $\sum (y_i - \hat{y}_i)^2$
    - **TSS (Total Variance):** $\sum (y_i - \bar{y})^2$
    - **R² (Proportion of Variance Explained):** $1 - \frac{RSS}{TSS}$ (Higher is better, max 1.0)
    - **RSE (Avg Error in Y units):** $\sqrt{\frac{RSS}{n-2}}$ (Lower is better)
    - **t-statistic:** $\frac{\hat{\beta}_1}{SE(\hat{\beta}_1)}$ (Measures significance; higher magnitude = lower p-value)
- **Multiple Linear Regression (MLR):** Uses matrix math to solve all coefficients simultaneously to fix **Omitted Variable Bias**.
- **MLR Matrix Formula:** $\hat{\beta} = (X^T X)^{-1} X^T Y$ (Requires a column of 1s in $X$ for the intercept).
#### **Week 9: Logistic Regression & Naïve Bayes**
- **Logistic Regression Goal:** Predicts probabilities for classification by modeling the Log-Odds as a linear equation. Output squashed between 0 and 1 via Sigmoid.
- **Log-Odds Equation:** $\text{Log-Odds} = \beta_0 + \beta_1 X$
- **Conversions:** Log-odds to Odds: $e^{\text{Log-Odds}}$
    - Odds to Probability: $p = \frac{\text{Odds}}{1 + \text{Odds}}$
    - Probability to Odds: $\text{Odds} = \frac{p}{1 - p}$
- **Newton-Raphson Update (Iterative Solver):** $\beta_{i} = \beta_{i-1} - \frac{f'(\beta_{i-1})}{f''(\beta_{i-1})}$ (Subtract first derivative divided by second derivative to find log-likelihood minimum).
- **Naïve Bayes Classifier:** Uses Bayes Theorem: $P(Y|X) \propto P(Y) \times P(X_1|Y) \times P(X_2|Y)$
- **"Naïve" Assumption & Limitation:** Assumes all features $X_i$ are 100% statistically independent given the class. **Limitation:** In reality, features are almost always correlated (e.g., bedrooms and square footage), making probabilities overconfident.
#### **Week 10: KNN & Decision Trees**
- **KNN (K-Nearest Neighbors):** Non-parametric. Predicts class based on majority vote of $K$ closest points.
    - **Distance metric:** Euclidean $\sqrt{(x_1-a_1)^2 + (x_2-a_2)^2 + \dots}$        
    - **K Selection:** Small K (e.g., 1) = Highly flexible, jagged non-linear boundary. Large K = Inflexible, smooth boundary.
- **Decision Tree Basics:** Top-down, **Greedy** approach (Recursive Binary Splitting). Finds immediate best split; doesn't look ahead.
- **Node Impurity Metrics (Classification):**
    - **Classification Error:** $E = 1 - \max_k(\hat{p}_{mk})$ (Not sensitive enough for growing trees).
    - **Gini Index:** $G = \sum_{k=1}^K \hat{p}_{mk}(1 - \hat{p}_{mk})$ (Default for CART. heavily penalizes mixed nodes).
    - **Cross-Entropy:** $D = -\sum_{k=1}^K \hat{p}_{mk} \log_2(\hat{p}_{mk})$
- **Regression Trees:** Split by minimizing **RSS** to create child nodes with the lowest variance.
- **Test Conditions:** Binary (2-way), Nominal (Multi-way or grouped binary), Ordinal (Respects order), Continuous (Inequalities $X < c$).
- **Cost Complexity Pruning:** Grow a massive tree, then prune upward by minimizing $\sum RSS + \alpha|T|$. $\alpha$ is the complexity penalty; $|T|$ is number of terminal leaves. Evaluated via Cross-Validation.
- **Tree Geometry:** Every terminal leaf corresponds to exactly one distinct partitioned region in the feature space.
- **Pros:** Interpretable, mimics human logic, visual, handles categorical data easily without dummy variables.
- **Cons:** Poor predictive accuracy alone, **High Variance** (small data changes cause entirely different trees), prone to overfitting.
