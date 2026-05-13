```table-of-contents
```
# Week 8: Linear Regression
## 1. Estimate coeffs
### Given a dataset, calculate the coefficients using **least square method**
**Formula**: $β^​1​=\frac{\sum_{i=1}^n​(xi​−\bar{x})(yi​−\bar{y}​)​}{\sum_{i=1}^n(xi​−\bar{x})^2}​$
Suppose we are predicting a student's quiz score (Y) based on the number of hours they slept (X). We have a tiny dataset of n=3 students:

| Student (i) | Hours Slept (X) | Quiz Score (Y) |
| ----------- | --------------- | -------------- |
| 1           | 2               | 4              |
| 2           | 4               | 7              |
| 3           | 6               | 10             |
$$
\bar{x}= \frac{2+4+6}{3}= 4
$$
$$
\bar{y}= \frac{4+7+10}{3}=7
$$
$$
\frac{(x_i-\bar{x})(y_i-\bar{y})}{(x_i-\bar{x})^2} + ...  = \frac{(2-4)(4-7)}{(2-4)^2} + ... =  6/4 + ...
$$
$$
\hat{\beta}_1= 6/4 + 0 + 6/4 = 12/8=1.5
$$
$$
\hat{\beta}_0 = \bar{y} - \hat{\beta}_1\bar{x} => 7 - (1.5\times4) = 1.0
$$

**Final: $\hat{y} = 1.5x + 1.0$**

## 2. Assessing accuracy
Dataset: of n=3 points:
- **X (Hours Studied):** 1, 2, 3 (Mean xˉ=2)
- **Y (Quiz Score):** 2, 2, 5 (Mean yˉ​=3)
Model (LSS): y^=1.5x
### RSS: Residual Sum of Squares
- **How wrong is our model?**
**Formula:** $RSS=∑(y_i​−\hat{y}_i​)^2 = ∑(e​)^2$
- $e = (y_i - \hat{y}_i)^2$

- Point x=1:  y^​=1.5(1)=1.5
	- e: 2−1.5=0.5. 
		- Squared: 0.25
- Point x=2: y^​=1.5(2)=3.0
	- e: 2−3.0=−1.0. 
		- Squared: 1.0
- Point x=3: y^​=1.5(3)=4.5
	- e: 5−4.5=0.5. 
		- Squared: 0.25
- **RSS=0.25+1.0+0.25=1.5**

### TSS (Total Sum of Squares)
- **How wrong is a 'dumb' baseline?**
	- TSS measures the total variance in the data before we even use X
**Formula:** $TSS=∑(y_i​−\bar{y}​)^2$

- Point 1: (2−3)^2=1
- Point 2: (2−3)^2=1
- Point 3: (5−3)^2=4
- **TSS=1+1+4=6**

### *R² Statistic*
- **The proportion of explained variance**
	- R2 is simply the percentage of the original error (TSS) that our model successfully eliminated.
- **Formula:** $R^2=1−\frac{TSS}{RSS}$
$$R^2= 1−\frac{1.5}{6}​ = 1−0.25 = 0.75$$
- **Interpretation:** *75% of the variance in quiz scores can be explained by the hours studied. The closer to 1, the better.*

### *RSE (Residual Standard Error)*
- **The average error margin**
	- While R2 is a percentage, RSE tells you the error in your actual units (points on the quiz).
	- We divide RSS by the degrees of freedom (n−2) and take the square root.
- **Formula:** $RSE = \sqrt{\frac{RSS}{n-2}}$
$$RSE = \sqrt{\frac{1.5}{3-2}} \approx 1.22$$

- **Interpretation:** *When our model predicts a quiz score, it is off by an average of 1.22 points. The closer to 0, the better.*

### *t-statistic*
- **Is the slope real or a fluke?**
- The t-statistic measures how many standard deviations our slope (β^​1​) is away from 0.
- **Formula:** $t= \frac{\hat{\beta}_1}{SE({\hat{\beta}_1}​)​​}$
	- To get Error of the Slope (${SE({\hat{\beta}_1}​)​​}$), you *divide $RSE^2$ by the sum of squared differences of X*
$$
SE({\hat{\beta}_1}​)​​ = \sqrt{\frac{RSE^2}{\sum(x_i - \bar{x})^2}}
$$
	- Here, $SE({\hat{\beta}_1}​)​​ = \sqrt{1.5/2} \approx .866$
$$
t = \frac{\hat{\beta}_1}{SE({\hat{\beta}_1}​)​​}​
$$
$$
t = \frac{1.5​}{.866​} \approx 1.73​
$$

- **Interpretation:** *A t-statistic near 0 means there is no relationship. Generally, a t-statistic >2 or <−2 indicates a statistically significant relationship (meaning X definitely impacts Y).*

# Week 8: Multiple Linear Regression
## Drawbacks of Simple Linear Regression?
- Simple LR only uses one predictor (X). Its massive drawback is **Omitted Variable Bias** (or confounding). If you try to predict a person's income based _only_ on their age, you ignore *education, industry, and location*. This forces the model to attribute all the variance to age, resulting in wildly inaccurate, biased slope estimates. MLR fixes this by holding other variables constant.

**Context:** When you have multiple features (X1​,X2​,…,Xp​), solving for the coefficients using standard algebra becomes a nightmare of substitution. Linear algebra allows us to calculate all coefficients simultaneously.
**Goal:** Find the vector of coefficients $\hatβ$ ​ that minimizes the Residual Sum of Squares (RSS) across all dimensions at once.
- The computer doesn't have to guess and check; it just crunches the matrices and spits out the perfect line of best fit instantly.

**Formula:** $\hat{β}​=(X^TX)^{-1}X^TY$
**Variable Breakdown:**
- **β^​ (Beta Vector):** A column matrix containing your intercept and all slopes:
- **X (Design Matrix):** A matrix of your dataset. **Crucial rule:** The first column is _always_ 1s. This represents the intercept ($X_0$​). The other columns are your features.
- **$X^T$ (X Transpose):** The X matrix flipped on its side (rows become columns).
- **Y (Target Vector):** A column matrix of your actual target values.
- **−1 (Inverse):** Matrix division. $(X^TX)^{−1}$ is the matrix equivalent of dividing by the variance.

## Ex:
**The Data:**
- Obs 1: Feature $x_1​=1$, Target $y=2$
- Obs 2: Feature $x_1​=2$, Target $y=4$

### **1. Construct the Matrices** 
- Remember, X needs a column of 1s for the intercept.
$$
X = 
\begin{bmatrix}
    1 &1 \\
    1 & 2
\end{bmatrix},
Y = 
\begin{bmatrix}
    2 \\
    4
\end{bmatrix}

$$
### **2. Transpose X ($X^T$)**
- Flip the rows and cols
$$
X^T = 
\begin{bmatrix}
    1&1 \\
    1&2
\end{bmatrix}
$$
### **3. Multiply $X^TX$**
- This creates a square matrix containing the sums of squares (the variance/covariance).
$$X^TX=
\begin{bmatrix}
    1 &1 \\
    1 & 2
\end{bmatrix}
\begin{bmatrix}
    1 &1 \\
    1 & 2
\end{bmatrix} =
\begin{bmatrix}
    (1x1 + 1x1) & (1x1 + 1x2) \\
    (1x1 + 2x1) & (1x1 + 2x2)
\end{bmatrix} = 
\begin{bmatrix}
    2 &3 \\
    3 & 5
\end{bmatrix}$$
### **4. Invert $X^TX$**
Assuming 2x2 matrix:
- **Calculate the determinant:** $det(X) = ad - bc$
- **Verify invertibility:** If $det(X) = 0$, inverse does not exist
- **Swap main diagonal elements:** Swap a and d
- **Change signs of off-diagonal elements:** Make b and c negative (-b, -c).
- **Multiply by $\frac{1}{det(X)}$:  $$X^{-1} = 
\begin{bmatrix}
    d & -b \\
    -c & a
\end{bmatrix}$$
$$\frac{1}{det(X)}X^{-1} = \frac{1}{10-9}
\begin{bmatrix}
    5 & -3 \\
    -3 & 2
\end{bmatrix}$$
### 5. Multiply $X^TY$
$$
X^TY = 
\begin{bmatrix}
    1 &1 \\
    1 & 2
\end{bmatrix}
\begin{bmatrix}
    2 \\
    4
\end{bmatrix}
=
\begin{bmatrix}
    1x2 + 1x4 \\
    1x2 + 2x4
\end{bmatrix}
= 
\begin{bmatrix}
    6\\
    10
\end{bmatrix}
$$

### **6. Multiply $(X^TX)^{−1}$ by $(X^TY)$**
$$
\hat{\beta} =
(X^TX)^{-1}(X^TY) = 
\begin{bmatrix}
    5 & -3 \\
    -3 & 2
\end{bmatrix}
\begin{bmatrix}
    6 \\
    10
\end{bmatrix}
$$
$$
=
\begin{bmatrix}
    5x6 + -3x10\\
    -3x6 + 2x10
\end{bmatrix}
=
\begin{bmatrix}
    0 \\
    2
\end{bmatrix}
= 
\begin{bmatrix}
    \beta_0 \\
    \beta_1
\end{bmatrix}
$$
# Week 9: Logistic Regression
- When we want to predict a **categorical** outcome (e.g., "Will a student pass? Yes/No"), we can't use standard Linear Regression because it can predict values like 1.5 or -0.5, which make no sense for a probability.
- **Goal:** To convert continuous quantitative data to discrete categorical variables
	- We need a way to "squash" a linear equation (y=mx+b) so that the output is always between **0 and 1**.

**Formula:** Log-Odds = β0​+β1​(X)
**Formula:** Odds = $e^{Log−odds}$
**Formula:** $Odds = ​\frac{p}{1-p}$
- The "Odds" is the ratio of success to failure. To get there, we take the exponent of the Log-Odds (elog−odds).
**Formula:** $p=\frac{Odds}{1 + Odds}​$

## 1. CH4: EX 6
**Example:** We are predicting if a student gets an A in a class.
- X1 ​= hours studied
- X2​ = undergrad GPA
- Coefficients given: β^​0​=−6, β^​1​=0.05, β^​2​=1.

### **Part A:** Estimate the probability of an A for a student who studies 40 hours and has a 3.5 GPA.
#### *1. Calculate Log-odds:* Plug everything into the linear equation.
**Formula:** $\text{Log-Odds }=\hat{\beta}_0+\hat{\beta}_1(X_1)+\hat{\beta}_2(X_2) + ...$ 
**Formula:** Odds = e^Log-Odds
#### *2. Convert to Probability (p):*
**Formula:** $p = \frac{e^{Log-odds}}{1 + e^{Log-odds}}$
$$
p \approx \frac{0.606}{1.606} \approx \mathbf{0.377} \text{ or 37.7\%}
$$
### **Part B:** How many hours must a 3.5 GPA student study to have exactly a 50% chance of getting an A?
- **Understand 50% Probability:** If p=0.5, the Odds are 1:1, meaning the **Log-Odds equal exactly 0**.
	- 
- **Set the equation to 0 and solve for X1​:**

$$
0 = -6 + 0.05(X_1) + 1(3.5) = -2.5 + 0.05(X_1)
$$
$$
2.5 / 0.05 = X_1 = \mathbf{\text{50 hours}}
$$
## 2. CH4: EX 9 (Odds vs. Probability)
### **Part A:** On average, a fraction of people with an odds of 0.37 will default on their credit card. What is the probability?
- $p = .37/1.37 \approx .27$
### **Part B:** Suppose the probability of a person defaulting is 16%. What are the odds?
**Formula:** $Odds = ​\frac{p}{1-p}$
- $Odds = .16 / 1-.16 \approx .19$

## 3. Estimating Coefficients using Newton-Raphson
- Unlike Linear Regression, **Logistic Regression does not have a "closed-form" solution** (you can't just plug numbers into one formula and get the exact answer). Instead, the **computer has to guess the coefficients** and *iteratively improve them* to maximize the likelihood function.
- applying Newton-Raphson to Logistic Regression is often called **IRLS (Iteratively Reweighted Least Squares)**
### Estimate the coefficients $β_i​$ at iteration i given $β_{i−1​}$
**Formula:** $β_i​=β_{i−1}​−\frac{f'(β_{i−1}​)}{f''(β_{i−1​})}​$
	*Variable Breakdown:*
	- **βi​**: The new, improved coefficient estimate.
	- **βi−1​**: The old coefficient estimate from the previous step.
	- **f′(βi−1​)**: The first derivative (the gradient, which tells you the slope/direction of the error).
	- **f′′(βi−1​)**: The second derivative (the Hessian, which tells you the curvature, or how big of a step to take).

**Example:** Imagine we are trying to *minimize an error function* for a single coefficient: $f(β)=β^2−6β+10$ 
- *(Note: This is a parabolic equation, very simple. We really only need Linear Regression (set derivative to 0 and solve))*
- **Goal:** which coeff gives lowest error?
#### Take the first and second derivatives
- first derivative:  *$2β - 6$*
- second derivative:  *2*

Let's say our algorithm's initial random guess at iteration 0 is **β0​=1**.
#### Iteration 1 (Finding β1​):
- **Update:**
	- $β_1​ = 1 - \frac{2β-6}{2​} = 1 - \frac{-4}{2} = 1 - (-2)$ = **3**
- *Check if this is lowest error:*
	- set first derivative to 0 and solve:
		- $0 = 2β - 6$
		- $β = 3$
- *When to stop?*
	- Keep looping until the difference between βi​ and βi−1​ is smaller than a threshold (e.g. 0.0001)
### Multivariate Newton-Raphson update:
**Formula:** $β_i​=β_{i−1​}+(X^TWX)^{−1}X^T(Y−P)$
- W is a diagonal matrix of weights based on probabilities 
- P is the vector of predicted probabilities. 

- (Notice how closely this resembles the MLR matrix formula—that's why it's called Iteratively Reweighted _Least Squares_.)
## 4. Naïve Bayes Classifier & Conditional Probabilities
**Goal:** To assign an observation to the most likely class based on its features. We want to find P(Y∣X) — the probability of class Y _given_ the features X.
**Formula:** $P(Y∣X)=\frac{P(X∣Y)×P(Y)}{P(X)}​$
- **P(Y) (Prior):** How common is this class in the dataset overall?
- **P(X∣Y) (Likelihood):** If we know the class is Y, how likely are we to see these exact features X?

**The "Naïve" Assumption:**
- If you have 10 features, finding the exact likelihood of P(X1​,X2​,…,X10​∣Y) requires a massive amount of data because that specific combination might be incredibly rare. **Naïve Bayes solves this by assuming every feature is completely independent of the others.** It breaks the math down to simple multiplication:
$$P(X1​,X2​∣Y)≈P(X1​∣Y)×P(X2​∣Y)$$
### Ex: Calculating the Probability
"Given a dataset, calculate the probability of assigning a particular class label for an observation."
**Dataset:**
- Imagine we are predicting if a student will **Pass (Yes/No)** an exam based on two categorical features: **Attended Class (Yes/No)** and **Studied (Yes/No)**. 
- Training data of 6 past students:

|**Student**|**Attended Class (X1​)**|**Studied (X2​)**|**Passed? (Y)**|
|---|---|---|---|
|1|Yes|Yes|**Yes**|
|2|Yes|No|**Yes**|
|3|No|No|**No**|
|4|Yes|Yes|**Yes**|
|5|No|Yes|**No**|
|6|No|No|**No**|
**Question:** A new student comes in. They **Attended Class (Yes)** but **Studied (No)**. Calculate the exact probability that this student will Pass, and assign a class label.
#### 1: Calculate the "Priors"
What is the overall probability of Passing or Failing in our dataset?
- Total Students: 6
- Total Passed (Yes): 3 → **P(Pass)=3/6=0.5**
- Total Failed (No): 3 → **P(Fail)=3/6=0.5**

#### 2: Calculate the "Likelihoods" for the New Student
Our new student has X1​=Yes, X2​=No. We need to find the probability of these specific traits occurring within each target class.

**For the "Pass" Class:** (Look _only_ at the 3 students who Passed)
- How many of the passing students Attended Class? 3 out of 3. → **P(Attended=Yes∣Pass)=3/3=1.0**
- How many of the passing students Studied=No? 1 out of 3. → **P(Studied=No∣Pass)=1/3≈0.33**

**For the "Fail" Class:** (Look _only_ at the 3 students who Failed)
- How many of the failing students Attended Class? 0 out of 3. → **P(Attended=Yes∣Fail)=0/3=0.0**
- How many of the failing students Studied=No? 2 out of 3. → **P(Studied=No∣Fail)=2/3≈0.67**

#### 3: Multiply to get the Unnormalized Scores
Now we apply the Naïve Bayes formula (Prior × Likelihoods).
$P(Y∣X)=\frac{P(X∣Y)×P(Y)}{P(X)}​$

- **Score for Pass:** P(Pass) × P(Attended=Yes∣Pass) × P(Studied=No∣Pass)
    Score(Pass)= 0.5 × 1.0 × (1/3) = 0.1667
- **Score for Fail:** P(Fail) × P(Attended=Yes∣Fail) × P(Studied=No∣Fail)
    Score(Fail)= 0.5 × 0.0 × (2/3) = 0.0
    _(Concept Note: Because 0 failing students attended class, the math forces the entire probability for failing to 0. This is a known issue in Naïve Bayes called the "Zero Frequency Problem," usually fixed with "Laplace Smoothing" by adding +1 to all counts, but you don't need to do that unless asked!)_

#### Step 4: Normalize to get the Exact Probability
To convert these raw scores into actual percentages that add up to 100%, we **divide the score of the class by the sum of all scores.**

- Total Sum of Scores = 0.1667+0.0= 0.1667
- **Probability of Passing:** 0.1667/0.1667=1.0 (**100%**)    
- **Probability of Failing:** 0.0/0.1667=0.0 (**0%**)

**Final Answer:** We assign the class label **Pass** because it has the highest probability.

### Limitations of Naïve Bayes
- **The "Naïve" assumption of complete independence is almost never true in real life.** For example, if you are predicting housing prices, the "number of bedrooms" (X1​) and "square footage" (X2​) are highly correlated. 
- Assuming they are independent causes the model to become overly confident in its probabilities.


# Week 10: KNN
- **KNN** is a non-parametric classifier. That means it doesn't try to calculate an equation or coefficients like Linear/Logistic regression. Instead, it memorizes the training data. When given a new data point, it looks at the K closest points in the training set and takes a "majority vote" of their classes.

## CH2 Ex.7
- The problem gives us a training dataset with 6 observations. We have three features (X1​,X2​,X3​) and a categorical response (Y).

| Observation | X1​ | X2​ | X3​ | Y (Class) |
| ----------- | --- | --- | --- | --------- |
| 1           | 0   | 3   | 0   | Red       |
| 2           | 2   | 0   | 0   | Red       |
| 3           | 0   | 1   | 3   | Red       |
| 4           | 0   | 1   | 2   | Green     |
| 5           | -1  | 0   | 1   | Green     |
| 6           | 1   | 1   | 1   | Red       |
- **The Goal:** We have a new *test point* at X1​=0, X2​=0, X3​=0. We need to predict whether it is **Red** or **Green**.

- #### Step 1: Calculate the Distances
- To find "nearest" neighbors, we must calculate the distance between our test point `(0, 0, 0)` and every single observation in the table using the **Euclidean Distance** formula:
$$d=\sqrt{(x_1​−a_1​)^2+(x_2​−a_2​)^2+(x_3​−a_3​)^2}$$
- _(Where x is our test point, and a is the observation)._

- Test point: `(0, 0, 0)`. Observation 1: `(0, 3, 0)`.
	- $d_1=\sqrt{(0​−0​)^2+(0​−3​)^2+(0−0​)^2} = \sqrt 9$
	- $d_2=\sqrt{(0​−2​)^2+(0​−0​)^2+(0−0​)^2} = \sqrt 4$
	- $d_3=\sqrt{(0​−0​)^2+(0​−1)^2+(0−3)^2} = \sqrt 10$
	- $d_4=\sqrt{(0​−0​)^2+(0​−1​)^2+(0−2​)^2} = \sqrt 5$
	- $d_5=\sqrt{(0​−(-1)​)^2+(0​−0​)^2+(0−1)^2} = \sqrt 2$
	- $d_6=\sqrt{(0​−1​)^2+(0​-1​)^2+(0−1​)^2} = \sqrt 3$

- Now rank from smallest distances (from test point) to largest:
- K = 3:
	- $\sqrt{2}, \sqrt{3}, \sqrt{4}$
	- 2, 5, 6
	- Red, Green, Red
	- Majority Vote -> **Red**

### "If the Bayes decision boundary in this problem is highly non-linear, then would we expect the best value for K to be large or small?"
**Answer:** The answer is **Small**. A smaller K (like K=1) is highly flexible and will trace a jagged, highly non-linear boundary to perfectly capture local points. A larger K (like K=10) is inflexible and smooths everything out into broader, flatter regions.

# Week 10: Regression Trees
## 1. Basics
### a)  Context & Purpose
Classification trees predict a category (Red vs. Green) using Gini/Entropy. 
**Regression trees** predict a continuous number (e.g., House Price).

- **The Goal:** Divide the predictor space into regions, and predict the **mean (average)** response value of the training observations in that region.
    
- **The Metric:** Instead of Gini, Regression Trees use **RSS (Residual Sum of Squares)**. It greedily searches for the split that creates child nodes with the lowest possible variance (meaning the numbers in the box are as close to their average as possible).
    
## 2. Algo 8.1: Cost Complexity Pruning
If you let Hunt's Algorithm run until every leaf is perfectly pure, you will create a massive tree that perfectly memorizes the training data but fails miserably on new data (severe overfitting). **Pruning** is how we fix this.

**Conceptual Multiple Choice Prep:** We don't just stop the tree from growing early (called "early stopping"). Why? Because a worthless split right now might lead to an amazing split later. Instead, we let it grow massive, and then we prune it backward from the leaves up.

*Step-by-step translation of Algorithm 8.1:*
1. **Grow a massive tree:** Use the greedy method until every terminal node has very few observations. Let's call this giant tree T0​.
2. **Apply Cost Complexity Pruning:** We calculate a score for different subtrees using this formula:
    Minimize: $∑_{m=1}^{∣T∣​}∑_{i∈R_m}​​(y_i​−\hat{y}​_{R_m}​​)^2+α∣T∣$
    
    - **What this formula means (Crucial for conceptual exams):** The left side is just the **RSS** (how wrong the tree is). The right side is a **Penalty**. ∣T∣ is the total number of leaves. α is a tuning parameter.
	    - If α=0, there is no penalty, so we keep the massive tree.
	    - As α increases, the math heavily penalizes trees with too many leaves. The algorithm starts chopping off branches because the complexity penalty outweighs the slight improvement in RSS.
        
3. **Use K-fold Cross-Validation to choose α:** The computer tests different values of α on held-out chunks of data to see which one results in the lowest test error.
4. **Return the final tree:** Once the best α is found, we use it to prune the original giant tree into the final, optimal subtree.

## 3. Calculating the Best Split (using Greedy Approach)
### What makes it "Greedy"?
When building the tree, the algorithm looks at all your data at the current node. It tests every single possible feature, and every single possible split point for that feature. It calculates the error (RSS) for each possible split, picks the one with the lowest error, and splits the data.

It is called "greedy" because it makes the absolute best choice for _right now_, without looking ahead to see if a worse split now might lead to a better split two levels down.

### Ex: Splitting by RSS

Let’s look at exactly how the computer calculates a Regression Tree split.

**The Goal:** Minimize the Residual Sum of Squares (RSS).
**Formula:** $RSS=left∑​(y_i​−\bar{y}​_{left}​)^2+right∑​(y_i​−\bar{y}_{right}​)^2$

**The Dataset:** Imagine we are predicting a student's **Final Exam Score (Y)** based on **Hours Studied (X)**.
- X: 1, 2, 4, 5
- Y: 10, 12, 20, 22

The computer is trying to decide where to make its first cut. Let's test two possible splits to see which one the "Greedy" algorithm chooses.
#### Test Split A: "Is Hours Studied <3?"
If we split at X=3, the data divides into two child nodes:
**Left Child (X<3):** Contains X={1,2}, with target values Y={10,12}.
1. Find the prediction (the mean): $\bar{y}_{left​}=\frac{10+12}{2}​=11$
2. Calculate RSS for this node: $(10−11)^2+(12−11)^2=(−1)^2+(1)^2=2$
**Right Child (X≥3):** Contains X={4,5}, with target values Y={20,22}.
3. Find the prediction (the mean): $\bar{y}_{right}​=\frac{20+22}{2}​=21$
4. Calculate RSS for this node: $(20−21)^2+(22−21)^2=(−1)^2+(1)^2=2$

**Total Error for Split A:** $RSS_{Left}​+RSS_{Right}​=2+2=4$
#### Test Split B: "Is Hours Studied <4.5?"
Now let's test a different cut.
**Left Child (X<4.5):** Contains X={1,2,4}, with target values Y={10,12,20}.
1. Find the prediction (the mean): $\bar{y}_{left}​=310+12+20​=342​=14$
2. Calculate RSS for this node: $(10−14)^2+(12−14)^2+(20−14)^2=16+4+36=56$
**Right Child (X≥4.5):** Contains X={5}, with target values Y={22}.
3. Find the prediction (the mean): $\bar{y}​_{right}​=22$
4. Calculate RSS for this node: $(22−22)^2=0$ (Perfectly pure node!)

**Total Error for Split B:** $RSS_{Left​}+RSS_{Right}​=56+0=56$
#### The Greedy Decision
- Split A Total RSS: **4**
- Split B Total RSS: **56**

The algorithm compares the two and **greedily chooses Split A** (X<3) because it results in a vastly lower overall variance across the two new child boxes. It will then repeat this exact process inside the newly created boxes until it hits the stopping criteria (or pruning α) we discussed earlier!

# Week 10: Classification Trees
## 1. Basics
### a) Context & Purpose
When building a classification tree, the algorithm looks at all your features and asks: _"Which feature, and at what value, should I split the data to separate the classes the best?"_ To answer this, it needs a mathematical score of **Impurity**. A node is "pure" if it contains only one class (e.g., 100% Red). It is "impure" if it's evenly mixed (e.g., 50% Red, 50% Green).

### b) Induction Method (Hunt's Algorithm)
This is the conceptual, foundational, recursive blueprint for growing _any_ decision tree:

1. Let Dt​ be the set of data at node t.
2. If all records in Dt​ belong to the same class/value, stop. It's a leaf node.
3. If Dt​ contains mixed records, find an attribute test condition to partition the data into smaller, purer subsets.
4. Recursively apply this to each subset.

## 2. Methods for expressing test conditions
When Hunt's Algorithm (the induction method we discussed) decides to split a node, **it has to formulate a "test condition"** (the question asked at the node). 
How it formats this question depends entirely on the _type_ of data. This is a prime target for matching or multiple-choice questions on the exam.

- **Binary Attributes:** (e.g., X= "Is Student?")
    - _Condition:_ Generates a simple 2-way split. (True goes left, False goes right).
        
- **Nominal Attributes:** (Categorical with no order, e.g., X= "Car Color: Red, Blue, Green")
    - _Condition (Multi-way):_ Can split into 3 branches (one for each color).
    - _Condition (Binary):_ Can group them. e.g., **Color $\in$ {Red, Green}** vs. **Color $\in$ {Blue}**.
        
- **Ordinal Attributes:** (Categorical with an order, e.g., X= "Size: Small, Medium, Large")
    - _Condition:_ Must respect the order. You can test **Size $\in$ {Small, Medium}** vs **Large**. You **cannot** group **Size $\in$ {Small, Large**} vs **Medium** because that destroys the ordinal sequence.
        
- **Continuous Attributes:** (e.g., X= "Income")
    - _Condition:_ The algorithm tests an inequality, such as **X<$50,000**. (This is the most computationally expensive because it has to test every possible number boundary in the dataset!)

## 3. Measures of Node Impurity
Let $\hat{p}_{mk}$ ​ be the proportion of training observations in the m-th region (node) that belong to the k-th class.

**1. Classification Error Rate (E)**
- **Formula:** $E = 1−max_k​(\hat{p}_{​mk})$
- **What it is:** The fraction of training observations in a region that do not belong to the most common class.
- **The Drawback:** *It is not sensitive enough for tree-growing.* If a split improves purity slightly but doesn't change the majority class, the Error Rate won't change, causing the algorithm to ignore a potentially useful split.

**2. Gini Index (G)**
- **Formula:** $G=∑_{k=1}^K\hat{p}_{​mk}​(1−\hat{p}_{​mk}​)$
- **What it is:** (Gini Impurity). A measure of total variance across the classes. It takes on a small value if all the $\hat{p}_{​mk}$ values are close to 0 or 1.
- **Why use it:** It is highly sensitive to changes in node probabilities. It is the default metric used by the famous CART (Classification and Regression Trees) algorithm.

**3. Cross-Entropy (D)**
- **Formula:** $D=−∑_{k=1}^K ​\hat{p}_{​mk} \log_2​ (\hat{p}_{​mk}​)$
- **What it is:** An alternative to Gini rooted in information theory. Like Gini, it penalizes mixed nodes heavily. In practice, Gini and Entropy almost always yield the exact same tree.

> **Exam Tip:** Why do we use Gini/Entropy to _grow_ the tree, but Classification Error to _evaluate_ or prune it? Because Gini and Entropy mathematically favor creating at least one highly pure child node, which makes subsequent splits easier and creates a better tree overall.

## 4. Step-by-Step: Calculating the Best Split
Suppose we have a parent node with **10 observations (5 Apples, 5 Oranges)**. We are testing a potential split: **"Is weight < 150g?"**
- **Left Child (Yes):** Gets 6 fruits (5 Apples, 1 Orange).
- **Right Child (No):** Gets 4 fruits (0 Apples, 4 Oranges).

**Goal:** Is this a good split? Let's calculate the Gini Index to find out.

**Step 1: Calculate Gini of the Left Child**
	*Formula:* $G=∑_{k=1}^K\hat{p}_{​mk}​(1−\hat{p}_{​mk}​)$
- $p_{Apple}​=5/6, p_{Orange}​=1/6$
- $G_{Left}​=(5/6)(1−5/6)+(1/6)(1−1/6)$
- $G_{Left}​=(5/6)(1/6)+(1/6)(5/6)=10/36≈0.278$

**Step 2: Calculate Gini of the Right Child**
- $p_{Apple}​=0/4, p_{Orange}​=4/4$
- $G_{Right}​=(0)(1−0)+(1)(1−1)=0$ _(A Gini of 0 means perfect purity!)_

**Step 3: Calculate the Weighted Average Gini for the Split** To evaluate the overall split, we weight each child's Gini by the number of observations it received from the parent (10 total).
- $G_{Split}​=(\frac{6}{10}​×0.278)+(\frac{4}{10}​×0)$
- $G_{Split}​=0.1668+0=0.1668$

*(Concept Check: The parent node originally had a Gini of 0.5. Our split reduced the impurity down to 0.1668. The algorithm will compare this score against all other possible splits and choose the one with the lowest final Gini!)*

## 5. CH8 Ex4
![[Final Practice-1.png]]
### Part A: From Partition to Tree
Imagine a 2D scatterplot (X1 on the bottom, X2 on the left).

1. **Find the first cut (Root Node):** Look for the single straight line that goes all the way across the entire plot. This is the vertical line at X1​=1. 
	- **Root Split:** X1​<1
	- **Right Branch (X1​≥1):** This entire right side is an empty box with the number `5`. This is a **Terminal Leaf = 5**
    
2. **Look inside the sub-regions (Inside X1​<1):** Now look _only_ at the left side of that first vertical line. The longest continuous line inside this sub-region is the horizontal line at X2​=1.
	- **Node 2 Split:** X2​<1
	- **False/Upper Branch (X2​≥1):** This is the box labeled `15`. **Terminal Leaf = 15**.
    
3. **Build the branches:** You continue this recursively. Every box in the 2D plot corresponds exactly to a terminal **Leaf** at the bottom of your tree.
    
### Part B: From Tree to Partition
Now do it in reverse.

1. Draw an empty X1/X2 bounding box.
    
2. Look at the top of the tree. If it says X2​<1, draw a horizontal line all the way across your box at 1 on the Y-axis.
    
3. Look at the next level. If the left branch says X1​<1, draw a vertical line at 1 on the X-axis, but **only in the bottom half** of your box (because it's on the X2​<1 branch).
    

> **Exam Tip:** The number of terminal leaves on a tree will **always** perfectly equal the number of distinct partitioned boxes in the 2D plot. If your tree has 5 leaves, your drawing must have 5 boxes.

## 6. Advantages and Disadvantages of Trees (8.1.4)

### Advantages (Pros)
- **Highly interpretable:** Trees are easier to explain to non-technical people than Linear Regression.
- **Mirrors human decision-making:** The logic (if A and B, then C) is highly intuitive.
- **Visual:** Can be displayed graphically.
- **Handles qualitative predictors easily:** Trees can handle categorical variables (like "Color = Red, Green, Blue") without needing to create a bunch of dummy variables (like X1​=1 for Red, X2​=1 for Green).
### Disadvantages (Cons)
- **Poor Predictive Accuracy:** Single trees are rarely competitive with other approaches (like Multiple Linear Regression or SVMs) in terms of sheer accuracy.
- **High Variance (Non-Robust):** _This is the biggest flaw._ A tiny change in the training data can cause the entire tree structure to change completely.
- **Overfitting:** Without aggressive pruning, they memorize noise easily.


# Week 11: Ensemble Methods
## 1. Basics
A single Decision Tree is easy to understand but suffers from **High Variance**. If you take a dataset, split it in half, and train two separate trees, they will look completely different and give different predictions. They are wildly unstable.

**Ensemble Methods** solve this problem using the "Wisdom of the Crowd." Instead of relying on one tree, we build hundreds or thousands of them and combine their predictions.
## 2. Bagging
### a) Context & Purpose
Bagging is designed to take a model with _high variance_ (like a deep, unpruned decision tree) and forcefully reduce its variance by averaging many versions of it together.
### b) The Goal & The Math
In statistics, if you have a set of n independent observations each with variance $σ^2$, the variance of their average is $\frac{σ2}{n}$ ​. Averaging reduces variance! Since we don't have n different training datasets, we fake it using **Bootstrapping**.
### c) Step-by-Step Mechanism
1. **Bootstrap:** From your original training dataset, randomly draw N observations _with replacement_ to create a new dataset of the same size. (Because it's with replacement, some original rows will appear multiple times, and some will be left out).
2. **Train:** Grow a deep, massive, unpruned Decision Tree on this bootstrapped dataset.
3. **Repeat:** Do this B times (e.g., B=500) to create 500 different, fully grown trees.
4. **Aggregate (The Prediction):** 
	- *For Regression:* Average all 500 predictions together: $\hat{f}_​{avg}​(x)=\frac{1}{B}​∑_{b=1}^{B}​\hat{f}^{​*b}(x)$
		- **x:** Yes, this is a single, specific new observation you are trying to predict (e.g., a new student).
		  - **f^​∗b(x):** This is the prediction made by the b-th tree in your forest for that specific student.
		  - **The whole formula:** It just means *"Add up the predictions of all B trees for this student, and divide by B to get the average."*
    - *For Classification:* Take a "Majority Vote" across the 500 trees.

> **Exam Tip (Out-of-Bag Error):** Because bootstrapping draws _with replacement_, math dictates that roughly **1/3 of the observations are left out** of each bootstrap sample. These are called **Out-of-Bag (OOB)** observations. You can use these left-out rows to test the tree's accuracy without needing to do a separate Cross-Validation step! If an exam asks for the fastest way to evaluate a Bagged model, the answer is the **OOB Error**.

#### Ex: Bagging (Regression)
We want to predict their exact Quiz Score (a number). We build B=3 trees on 3 bootstrapped datasets.

- **Tree 1** (trained on Bootstrap 1) greedily splits using RSS. It predicts the student gets an **80**.
- **Tree 2** (trained on Bootstrap 2) greedily splits using RSS. It predicts a **90**.
- **Tree 3** (trained on Bootstrap 3) greedily splits using RSS. It predicts an **85**.
- **Final Bagged Prediction:** *Avg Prediction* =  $\frac{80+90+85​}{3}=85.$
## 2. Random Forests
### a) Context & Purpose
Bagging is great, but it has a fatal mathematical flaw. Suppose your dataset has one incredibly strong predictor feature (e.g., "Has a Pulse" for predicting if someone is alive). In Bagging, _almost all 500 trees_ will use that exact same feature for their very first top split. The trees will all look very similar. **Averaging highly correlated trees does not reduce variance very much.**
### b) The Goal
Random Forests fix this by forcefully **decorrelating** the trees.
### c) Step-by-Step Mechanism
Random Forests work exactly like Bagging (they use bootstrapped datasets), *but with one crucial tweak:*
1. Every time a tree is deciding how to split a node, the algorithm is **NOT** allowed to look at all p features.
2. Instead, it is randomly handed a small subset of m features to choose from.
3. The standard rule of thumb is $m\approx\sqrt{p}$ 
	- *If you have 100 features, the tree is only allowed to look at a random 10 of them at each split!*

> **Conceptual Tie-In:** By forcing the tree to ignore the dominant features most of the time, Random Forests give weaker (but still useful) features a chance to be used at the top of the tree. This ensures all 500 trees are distinctly different (decorrelated), making the final average far more robust and accurate than standard Bagging.

#### Ex: Random Forest (Classification)
We want to predict Pass/Fail. Our dataset has p=9 features. Random Forest restricts the features at each split to $m=\sqrt{9}​=3.$

- **Tree 1:** Wants to split the root node. It is randomly handed [Age, Hours Studied, GPA]. It greedily calculates Gini for those three, ignores the other six, splits on "Hours Studied," and predicts **Pass**.
- **Tree 2:** Wants to split the root node. It is randomly handed [Gender, Income, Sleep]. It greedily calculates Gini, splits on "Sleep," and predicts **Fail**.
- **Tree 3:** Handed [GPA, Sleep, Diet]. Splits on "GPA," predicts **Pass**.
- **Final RF Prediction:** 2 Passes vs 1 Fail. *Majority vote wins.* Prediction: **Pass**.
## 3. Boosting
### a) Context & Purpose
Bagging and Random Forests build hundreds of deep, independent trees _in parallel_. **Boosting** builds shallow trees _sequentially_. Each tree is built to specifically fix the mistakes made by the tree before it.
### b) The Goal
Boosting learns slowly. It combines many "weak learners" (trees that are barely better than guessing) to create one massive, highly accurate model.
### c) Step-by-Step Mechanism
1. **Start small:** Fit a tiny tree (often just a single split, called a "stump") to the original data.
2. **Calculate the Residuals:** See what the tree got wrong. Residual = Actual - Predicted ($r=y−\hat{y}$ ​).
3. **Train the next tree on the MISTAKES:** Fit a new tiny tree, but instead of trying to predict Y, try to predict the _residuals_ (r) from the previous step.
4. **Update the model:** Add this new tree to your overall model, but shrink its impact by multiplying it by a tiny learning rate (λ).
5. **Repeat:** Do this thousands of times.
### d) The Three Tuning Parameters of Boosting
You must know these three variables for the exam:

- **Number of trees (B):** Unlike Bagging, Boosting _can_ overfit if B is too large, although it happens slowly. You must use Cross-Validation to find the best B.
- **The Shrinkage Parameter (λ):** A small positive number (like 0.01 or 0.001). It controls how fast the model learns. Smaller λ means you need a larger B.
- **The Number of Splits (d):** This controls the complexity of the trees. Often, d=1 (stumps) works beautifully. Because each tree only has 1 split, the final model is just adding together main effects.

#### Ex: Boosting (Regression)
We don't use bootstrapped data. We learn sequentially on the original data. We are predicting Quiz Score (Actual = 85).

- **Tree 1 (The Stump):** Fits a tiny tree to the data. It predicts a flat **70**.    
    - _Error (Residual):_ Actual 85 - Predicted 70 = **15**.
- **Tree 2:** We train a new tree _to predict the number 15_. Tree 2 looks at the features and predicts **10**.
- **Tree 3:** _New Residual:_ 15−10 = **5**. We train Tree 3 to predict the number 5. Tree 3 predicts **4**.
- **Final Boosted Prediction:** Sum all the predictions together! 70+10+4=84. (Notice how it slowly crept up to the true value of 85 by fixing mistakes).

## 5. CH8 EX 5
This is a classic exam question testing the difference between taking a "Majority Vote" vs. "Averaging Probabilities" in a classification ensemble.

**The Setup:** Suppose we produce 10 bootstrapped models (a Bagged classifier). We have a new observation X. We want to classify it as **Red** or **Green**. Each of the 10 trees calculates the probability that the class is Red: P(Class is Red∣X). The 10 trees give us these 10 probabilities: `0.1, 0.15, 0.2, 0.2, 0.55, 0.6, 0.6, 0.65, 0.7, 0.75`

**Question A: What is the final classification under the Majority Vote approach?**
1. **Result:** Red wins 6 to 4. The classification is **Red**.
    
**Question B: What is the final classification under the Average Probability approach?**
1. Simply average the raw probability numbers first.
2. Sum the 10 probabilities: $0.1+0.15+0.2+0.2+0.55+0.6+0.6+0.65+0.7+0.75=4.5$
3. Divide by 10 trees: $\frac{4.5}{10}​=0.45$
4. **Result:** The average probability of being Red is 45%. Because 45% is less than 50%, the classification is **Green**.
    
_(Concept Check for the Exam: Why did the two methods give different answers? Because in the Average Probability approach, those four trees that voted Green were highly confident—giving very low numbers like 0.1—which dragged the mathematical average down. The Majority Vote ignores confidence levels; a 0.55 counts exactly the same as a 0.99)._

# Week 12: Support Vector Machines
## 1. Maximal Margin Classifier & Hyperplanes
### a) Context & Purpose
Decision trees chop the feature space into boxes. SVMs take a geometric approach: **they draw a straight line (or a flat plane) directly through the space to separate the classes.**

### b) What is a Hyperplane? (Section 9.1)
A hyperplane is just a flat affine subspace that is exactly one dimension lower than your feature space.
- In 2D space (2 features), a hyperplane is a **flat 1D line**.
- In 3D space (3 features), a hyperplane is a **flat 2D sheet of paper**.
- The general mathematical equation for a hyperplane is:
    β0​+β1​X1​+β2​X2​+⋯+βp​Xp​=0

*If a point (X1​,X2​) perfectly satisfies that equation, it sits exactly on the line.* 
*If the result is >0, the point is on one side of the line (Class A).* 
*If it is <0, it is on the other side (Class B).*

### c) Maximal Margin Classifier (Hard Margin SVM)
Imagine you have two easily separable clusters of points (Red and Blue). You could draw an infinite number of lines between them to separate them. How do you pick the best one?
- **The Goal:** Find the hyperplane that is the _farthest possible distance_ from the training observations.
- **The Margin:** The perpendicular distance from the separating line to the closest training data points. We want to maximize this!
- **Support Vectors:** These are the specific training points that lie exactly on the edge of the margin. They "support" the margin. _Crucial Concept: If you move or delete any data point that is NOT a support vector, the hyperplane will not change at all!_

### d) CH9 EX2 (Non-linear Boundaries)
We have seen that in p = 2 dimensions, a linear decision boundary takes the form $β_0 +β_1X_1 +β_2X_2 = 0$. We now investigate a non-linear decision boundary.

**The Setup:** We are given a non-linear decision boundary:
$(1+X_1​)^2+(2−X_2​)^2=4$

**Step 1: Understand the geometry** If you remember geometry, $(x−h)^2+(y−k)^2=r^2$ is the equation for a **circle**.
- Center of the circle: (−1,2)
- $Radius: \sqrt4​ = 2$
    
**Step 2: Classify points** The problem states that *if the equation is >4, it belongs to the **Red** class*. If it is *≤4, it belongs to the **Blue** class.* Let's test an observation at X1​=0,X2​=0.
- Plug it in: $(1+0)^2+(2−0)^2$
- $1^2+2^2=1+4=5$
- Because $5>4$, the point (0,0) is outside the circle, so it is classified as **Red**.
    
**Step 3: Conceptual Expansion (Feature Expansion)**:
"Argue that while the decision boundary in (c) is not linear in terms of $X_1 and X_2$, it is linear in terms of $X_1, X_1^2 , X2, \text{ and } X_2^2.$"

The problem asks: _Can this non-linear circle be represented as a linear hyperplane?_ Yes, but only if we expand our features! If we multiply out the squares:
$1+2X_1​+X_1^2​+4−4X_2​+X_2^2​=4$

If we create brand new features to substitute the nonlinear features (e.g., let $X_3​=X_1^2$ ​ and let $X_4​=X_2^2$ , plug those back in​) the equation becomes a flat linear hyperplane in 4-dimensional space! _This is the exact mathematical foundation for the "Kernel Trick" we will cover shortly._

## 2. Support Vector Classifiers (SVC / Soft Margin SVM) (9.2)
### a) Context & Purpose
The Maximal Margin Classifier (MMC) from 9.1 is great, but it has a fatal flaw: it requires the two classes to be **perfectly separable** by a line. In the real world, classes overlap. If you try to use MMC on overlapping data, it will either fail completely or it will draw a bizarre, hyper-sensitive line that severely overfits the training data.
### b) The Goal
The **Support Vector Classifier (SVC)** relaxes the rules. It creates a **Soft Margin**. It says: _"I will allow a few data points to be inside the margin, or even on the wrong side of the hyperplane, if it means I get a wider, more robust boundary overall."_
### c) The Variables & The Math
To do this, the math introduces two new concepts: **Slack Variables (ϵi​)** and the **Cost Parameter (C)**.
- **ϵi​ (Epsilon / Slack):** Every single data point gets its own slack variable. It measures where the point is relative to the margin.
    - If ϵi​=0, the point is safely on the correct side of the margin.
    - If ϵi​>0, the point has violated the margin (it is inside the buffer zone).
    - If ϵi​>1, the point has crossed the hyperplane completely (it is misclassified).
- **C (Cost / Budget):** This is a tuning parameter you set via Cross-Validation. It is the total "budget" of slack you allow the model.
    - Mathematically: $∑ϵi​≤C$
    - **Exam Concept:** If C is very small, you are strict. The margin will be very narrow to avoid violations (High Variance / Low Bias). If C is very large, you are lenient. The margin will be very wide, allowing many violations (Low Variance / High Bias).

### d) CH9 EX3 (SVC Mechanics)
This problem tests your ability to manually calculate a hyperplane and identify Support Vectors from raw coordinates.
**The Setup:** We have a tiny dataset of 7 observations in 2D space.
- **Red Points:** (3,4), (2,2), (4,4), (1,4)
- **Blue Points:** (2,1), (4,3), (4,1)
#### Step 1: Sketch the Hyperplane
If you plot these points on graph paper, you will see the Reds sit slightly above the Blues. The gap between them is perfectly diagonal. The optimal separating hyperplane that goes exactly down the middle is:

-  $X1​−X2​-0.5=0$

_(Wait, let's verify: (2,2)→2−2+0.5=0.5, which is >0. (2,1)→2−1+0.5=1.5, which is >0. The correct hyperplane separating them is indeed X1​−X2-0.5=0.)

To separate (2,2) Red and (2,1) Blue, the Y-cut is between 1 and 2. To separate (4,4) Red and (4,3) Blue, the Y-cut is between 3 and 4. The line passes through (2, 1.5) and (4, 3.5).

Because these two pairs of points are the absolute closest points between the two classes, the optimal separating line **must pass exactly through their midpoints** to keep the margin equal on both sides.

- **Slope (m):** $\frac{3.5−1.5}{4-2}​=2/2​=1.$
- **Equation:** $X_2​=X_1​−0.5.$
- **Hyperplane Format:** $X_1​−X_2​−0.5=0.$
#### Step 2: Determine the Margin and Classify
- **Red Rule:** If $X_1​−X_2​−0.5<0$, it is Red. Let's test $(2,2): 2−2−0.5=−0.5$ (Correct, Red).
- **Blue Rule:** If $X_1​−X_2​−0.5>0$, it is Blue. Let's test $(4,3): 4−3−0.5=0.5$ (Correct, Blue).
    
#### Step 3: Identify the Support Vectors
The support vectors are the points closest to this line. If we look at the math, the margin boundaries sit exactly at X1​−X2​=0 and X1​−X2​−1=0. The points that touch these boundaries are:

- Red: (2,2) and (4,4)
- Blue: (2,1) and (4,3)

These four points are the **Support Vectors**.
#### Step 4: The Core Concept Check
The textbook asks: _"Suppose we move observation 7, which is the Blue point at (4,1). Does the hyperplane change?"_
- **Answer:** NO. Observation 7 is not a support vector. It is safely behind the margin. You can move it anywhere you want (as long as it doesn't cross the margin), and the SVM hyperplane will not move a single inch.
## 3. Support Vector Machine (Kernel SVM)
### 1. Feature Extension
#### Context & Purpose
As we just discussed with the circle example, a standard Support Vector Classifier (SVC) can only draw perfectly straight lines (or flat planes). If your data is arranged in a spiral, a circle, or a wave, a straight line will fail miserably.
#### The Goal
To create a non-linear decision boundary by artificially "enlarging" our feature space. We do this by adding polynomials (like X12​, X13​) or interaction terms (like X1​×X2​).
#### The Drawback (Why we need Kernels)
Imagine you have an image with p=10,000 pixels (features). If you try to calculate every possible squared term and interaction term to expand the feature space, you will suddenly have over **50 million features**. Your computer will crash before it even finishes building the dataset.
- This computational nightmare is exactly what the **Kernel Trick** is designed to solve.

### 2. The Kernel Trick (ISL 9.3.2)
#### Context & Purpose
The math behind finding the SVM hyperplane relies entirely on **Inner Products** (also known as dot products).
#### What is a Kernel?
A Kernel is a specialized mathematical function, written as K(xi​,xi′​), that takes two points in your standard 2D space, does a quick calculation, and outputs the exact inner product they _would have_ if they were mapped into the massively expanded million-dimensional space.
- It completely bypasses the computational nightmare. It gives us the non-linear curve for free!

### The 3 Kernels You Must Know for the Exam
**1. The Linear Kernel**
- **Formula:** $K(x_i​,x_{i'})=∑_{j=1}^{p}​x_{ij}​x_{i'j}​$
- **What it does:** This is the standard, flat Support Vector Classifier. It doesn't expand the space at all.
**2. The Polynomial Kernel**
- **Formula:** $K(x_i​,x_{i'}​)=(1+∑_{j=1}^{p}​x_{ij}​x_{i'j}​)^d$
- **Variables:** **d** is the degree of the polynomial.
- **What it does:** If you set d=2, it draws smooth quadratic curves (like the circle/ellipse we saw earlier). If d=3, it draws cubic S-curves.
**3. The Radial Basis Function (RBF) Kernel**
- **Formula:** $K(xi​,xi′​)=exp(−γ∑j=1p​(xij​−xi′j​)2)$
- **Variables:** **γ (Gamma)** is a positive tuning parameter. The term $∑(x_{ij}​−x_{i′j}​)^2$ is just the squared Euclidean distance between two points.
- **What it does (Crucial Conceptual Check):** The RBF kernel measures physical distance. If a test point is very far away from a training point, the squared distance is huge. $e^{\text{−huge number}}$ is practically 0.
    - This means **only training points that are physically nearby have any influence on the classification!** * The RBF kernel creates highly localized, tight circular boundaries (bubbles) around your classes. It actually maps your data into an _infinite-dimensional_ space.

### 3. SVMs w/ More than Two Classes (ISL 9.4)
#### Context & Purpose
The pure math of an SVM hyperplane dictates that one side of the line is +1 and the other side is −1. It is strictly a **binary** classifier. So, what happens if your dataset has 3 classes: Red, Blue, and Green?

Because we can't draw one single line to separate 3 things simultaneously, we use workarounds by training multiple binary SVMs. You need to know both methods for your exam.
#### Method 1: One-Versus-One (OVO) / All-Pairs
- **The Strategy:** You build a separate SVM for every single possible _pair_ of classes.
- **The Math:** If you have K classes, you build $\frac{K(K−1)}{2}​$ SVMs.
    - _Example:_ For 3 classes, you build 3 SVMs: (Red vs. Blue), (Red vs. Green), and (Blue vs. Green).
- **How to Classify:** When a new test point comes in, you run it through all 3 SVMs. You record the prediction from each one. The class that wins the most "Majority Votes" is the final prediction.
#### Method 2: One-Versus-All (OVA) / One-Versus-Rest
- **The Strategy:** You compare one class against _every other class combined_.
- **The Math:** If you have K classes, you build exactly K SVMs.
    - _Example:_ For 3 classes, you build 3 SVMs: (Red vs. [Blue & Green]), (Blue vs. [Red & Green]), and (Green vs. [Red & Blue]).
    
- **How to Classify:** When a new test point comes in, you run it through all 3 SVMs. But instead of just taking a vote, you look at the actual mathematical margin. You choose the class where the test point is the _furthest distance_ on the correct side of the margin. (Essentially, whichever SVM is the "most confident" wins).

# Week 13: Unsupervised Learning
## 1. Goals and Challenges (ISL 12.1)
**Context & Purpose:** In Supervised Learning (Weeks 8–12), we had a target variable (Y). We knew the "correct answer." In **Unsupervised Learning**, we only have features (X1​,X2​,…,Xp​). There is no Y.

**The Goals:**
- **Dimensionality Reduction (PCA):** Can we compress 1,000 features down to 2 or 3 so we can plot them on a screen without losing the core information?
- **Clustering (K-Means/Hierarchical):** Can we find hidden subgroups or patterns in the data? (e.g., segmenting customers based on shopping habits).

**The Major Challenge (Exam Concept):** Unsupervised learning is **highly subjective**. Because there is *no Y*, there is *no* *$R^2$*, *no classification error*, and *no cross-validation* to tell us if our model is "correct." If a clustering algorithm splits customers into 3 groups, there is no mathematical way to prove that 3 is objectively better than 4. You must rely on domain knowledge and intuition.

## 2. Principal Component Analysis (PCA) (ISL 12.2.1-2)
**Context & Purpose:** If you have a dataset with 50 highly correlated features (like a student's grades in 50 different math exams), you don't actually have 50 separate pieces of information. You mostly just have one underlying concept: "Math Intelligence." PCA extracts these underlying concepts.

**The Goal:** Find a low-dimensional representation of the data that captures as much of the **variance** (spread/information) as possible.

**How PCA Works:** PCA creates brand new features called **Principal Components (PCs)**.

- **The First Principal Component (Z1​):** is the single line through the data that captures the absolute maximum variance. It is a linear combination of all original features:
    
    $Z_1​=ϕ_{11}​X_1​+ϕ_{21}​X_2​+⋯+ϕ_{p1}​X_p​$
    
- **The Second Principal Component (Z2​):** captures the maximum remaining variance, with one strict rule: **it must be entirely uncorrelated (orthogonal/perpendicular) to the first PC.**

**The Variables:**
- **Z1​ (The Score):** The new, compressed coordinate for a data point.
- **ϕj1​ (The Loading):** The weight that feature Xj​ contributes to the first principal component. The sum of the squared loadings must always equal 1 (e.g., $∑ϕ_{j1}^2​=1$) so the variance doesn't just inflate to infinity.

### 3. PCA Computation Using SVD (Transforming a Dataset)
_"Transform a given dataset using Principal Components"_. In the real world, the computer calculates the PCA loadings using linear algebra called **SVD (Singular Value Decomposition)**.

**The SVD Formula:**
X=UDV^T
- **X:** Your centered dataset (mean of every column is 0).
- **V (Right Singular Vectors):** A matrix containing your **PCA Loadings** (ϕ).
- **To transform the data:** *You multiply your original data matrix X by the loadings matrix V to get your new scores Z. (Z=XV).*

#### Step-by-Step Example: Transforming a Dataset
_This is exactly how a professor would test this manually on an exam._

**The Setup:** You have a centered dataset (X) with 2 features and 2 observations.
- **Observation 1:** X1​=2, X2​=2
- **Observation 2:** X1​=−2, X2​=−2

The computer ran SVD and gave you the **Loadings (ϕ)** for the First Principal Component. Because X1​ and X2​ move perfectly together, they are weighted equally:
- $ϕ11​=0.707$ (Loading for X1​)
- $ϕ21​=0.707$ (Loading for X2​) _(Check: $0.707^2+0.707^2=0.5+0.5=1$. The rule holds!)_

**The Question:** Transform Observation 1 into its new Principal Component Score ($z_{11}$​).

**Step 1: Apply the linear combination formula.**
$Z_1​=ϕ_{11}​X_1​+ϕ_{21}​X_2​+⋯+ϕ_{p1}​X_p​$
- $z11​=ϕ11​(X1​)+ϕ21​(X2​)$
**Step 2: Plug in the numbers for Observation 1.**
- $z11​=0.707(2)+0.707(2)$
- $z11​=1.414+1.414=2.828$
**Step 3: Transform Observation 2.**
- $z21​=0.707(−2)+0.707(−2)=−2.828$
**The Conceptual Result:** We just took 2D coordinates (2,2) and (−2,−2) and perfectly compressed them onto a single 1D number line at 2.828 and −2.828. We reduced the dimensions from 2 to 1 without losing any information about how far apart they are!

### 4. Proportion of Variance Explained (PVE) (ISL 12.2.3)
**Context & Purpose:** If you start with 10 features, PCA will generate 10 Principal Components. But the goal is dimensionality _reduction_. We only want to keep the first 2 or 3. How do we prove that keeping just 2 components is enough? We calculate the PVE.

**The Goal:** Calculate exactly what percentage of the total information (variance) is captured by each Principal Component.

**The Math (Conceptual):**
$$\text{PVE of Component m}=\frac{\text{Variance of Zm}}{\text{Total Variance of all X}​​}$$
- If you have 10 components, the sum of all 10 PVEs will equal exactly **1.0 (100%)**.
- The First PC will always have the highest PVE (e.g., 60%).
- The Second PC will have the next highest (e.g., 25%).

**The Scree Plot:** To decide how many components to keep, we plot the PVE of each component on a line graph called a **Scree Plot**. We look for the "Elbow" — the point where the line suddenly flattens out. If PC 1, 2, and 3 capture 95% of the variance, and PC 4 through 10 only capture the remaining 5%, we throw away 4 through 10 and only use the first 3 for our modeling!

# Week 13: Clustering (The Search for Hidden Patterns)
## 1. K-Means Clustering (ISL 12.4.1 & Algo 12.2)
**Context & Purpose:** K-means is a partitional clustering algorithm. You tell the computer "I want K clusters" (e.g., K=3). The algorithm then groups your data into 3 distinct, non-overlapping boxes.

**The Math (Within-Cluster Variation / SSE):** K-means has one mathematical goal: Minimize the **Sum of Squared Errors (SSE)** (also called Within-Cluster Variation).

$SSE=∑_{k=1}^K​​∑_{i∈C_k}​(x_i​−μ_k​)^2$
- **μk​:** The centroid (mean coordinate) of cluster k.
- **Meaning:** It measures how tightly packed the data points are around their cluster's center.

### Step-by-Step K-Means (Simulating Chapter 12: Exercise 3)
_The textbook gives you 6 coordinates and asks you to run the algorithm by hand. Let's do it with 4 points to see the exact mechanics._ **Points:** A(1,1), B(2,1), C(4,4), D(5,4). We want K=2 clusters.

- **Step 1: Random Assignment (Initialization).** The computer randomly guesses. Let's say it randomly puts A and C in Cluster 1, and B and D in Cluster 2.
- **Step 2: Calculate Initial Centroids.**
    - Centroid 1 (Mean of A & C): X=21+4​=2.5, Y=21+4​=2.5. Centroid 1 is at (2.5,2.5).
    - Centroid 2 (Mean of B & D): X=22+5​=3.5, Y=21+4​=2.5. Centroid 2 is at (3.5,2.5).
- **Step 3: Reassign Points to the Nearest Centroid.**
    - Calculate Euclidean distance from A to Centroid 1 and Centroid 2. A is closer to Centroid 1.
    - B is closer to Centroid 1.
    - C is closer to Centroid 2.
    - D is closer to Centroid 2.
    - _New Assignments:_ Cluster 1 = {A, B}. Cluster 2 = {C, D}.
- **Step 4: Repeat.** Recalculate centroids for {A, B} and {C, D}. Reassign points. If nobody changes groups, the algorithm **converges** and stops.

**Solutions to the Initial Centroids Problem:** Because K-means starts with a random guess (Step 1), a bad guess can trap the algorithm in a bad grouping (a local minimum).
- _Solution:_ Run the entire algorithm 10 or 20 times with completely different random starting points. Calculate the final SSE for each run, and pick the one with the lowest SSE.
    

## 2. Hierarchical Clustering (ISL 12.4.2)
**Context & Purpose:** K-means requires you to guess K upfront. Hierarchical (Agglomerative) clustering does not. It is a "bottom-up" approach. It starts by assuming every single data point is its own cluster. Then it merges the closest two. Then the next closest, building a tree called a **Dendrogram** until everything is merged into one giant cluster.

### Linkage (Inter-Cluster Distance)
How do you measure the distance b/w two clusters that have multiple points inside them? You use *"Linkage."*

- **Single (Min):** The distance between the two _closest_ points in the two clusters. (Tends to create long, stringy clusters).
- **Complete (Max):** The distance between the two _farthest_ points in the two clusters. (Creates compact, balanced clusters).
- **Group Average:** The average distance of all points in Cluster A to all points in Cluster B.
- **Centroid:** The distance between the centroid of Cluster A and the centroid of Cluster B.

#### Step-by-Step Dendrogram (Simulating Chapter 12: Exercises 2 & 4)
_The exam will give you a Distance Matrix and ask you to draw the dendrogram._

**Distance Matrix:**

|     | **A** | **B** | **C** |
| --- | ----- | ----- | ----- |
| A   | 0.0   | 0.2   | 0.7   |
| B   | 0.2   | 0.0   | 0.9   |
| C   | 0.7   | 0.9   | 0.0   |
**Using Complete Linkage (Max):**
1. **Find the smallest distance:** A and B are the closest (0.2).
2. **Draw the first merge:** Draw lines from A and B that meet at a height of **0.2** on the Y-axis.
3. **Update the matrix:** We now have a new cluster (AB). How far is (AB) from C?
    - Because we are using _Complete (Max)_ linkage, we look at the distance from A to C (0.7) and B to C (0.9). We take the maximum: **0.9**.
4. **Draw the final merge:** Draw a line from (AB) and a line from C that meet at a height of **0.9**.

### 3. Cluster Validity (How good are the clusters?)
We don't have a Y variable, so we must use mathematical scores to grade our clusters.

**1. Cohesion (SSE) and Separation (SSB)**
- **Cohesion (SSE):** How tight the clusters are. (Calculated exactly like K-means SSE). We want this **low**.
	- Imagine we have 4 data points on a number line: X={1,3,8,10}. A K-means algorithm clusters them into K=2 groups
		- **Cluster 1 (C1​):** Points {1,3}. (Centroid μ1​=2)
		- **Cluster 2 (C2​):** Points {8,10}. (Centroid μ2​=9)
		- **Overall Dataset Centroid (μ):** The mean of all 4 points = 41+3+8+10​=5.5
	- We subtract each point from its _own cluster's centroid_, square it, and sum them up.
	- **C1​ Error:** $(1−2)^2+(3−2)^2=(−1)^2+(1)^2=1+1=2$
	- **C2​ Error:** $(8−9)^2+(10−9)^2=(−1)^2+(1)^2=1+1=2$
	- **Total SSE:** $2+2=4$
- **Separation (SSB - Between-cluster sum of squares):** How far apart the cluster centroids are from the overall dataset mean. We want this **high**.
	- For each cluster, we take the distance from its centroid to the overall centroid, square it, and multiply by the number of points in that cluster (Nk​).
	- **Formula:** SSB= $∑N_k​(μ_k​−μ)^2$
	- **C1​ Separation:** $2×(2−5.5)^2=2×(−3.5)^2=2×12.25=24.5$
	- **C2​ Separation:** $2×(9−5.5)^2=2×(3.5)^2=2×12.25=24.5$
	- **Total SSB:** $24.5+24.5=49$

**2. Silhouette Coefficient** A score for a single data point i that balances cohesion and separation.
$$s(i)=\frac{b(i)−a(i)}{max(a(i),b(i))​}$$
- **a(i):** The average distance from point i to all other points in its _own_ cluster (Cohesion).
- **b(i):** The average distance from point i to all points in the _nearest neighboring_ cluster (Separation).
- **Interpretation:** Ranges from −1 to 1.
    - 1 = Perfect (Point is tightly inside its cluster, far from others).
    - 0 = Point is exactly on the boundary between two clusters.
    - −1 = Point was assigned to the wrong cluster!

**3. CoPhenetic Correlation Coefficient (CPCC)** This grades a **Hierarchical Dendrogram**.
- **Cophenetic Distance:** Look at your drawn dendrogram. The height on the Y-axis where two points _first_ join together is their cophenetic distance. (In our Ex 2 example, A and B joined at 0.2. A and C joined at 0.9).
- **CPCC Calculation:** You calculate the standard Pearson correlation between the _original_ distance matrix and the _new_ cophenetic distances on the tree.
- **Interpretation:** A CPCC near 1.0 means your 2D dendrogram perfectly captured the real physical distances between the points. A low CPCC means the dendrogram distorted the data.
