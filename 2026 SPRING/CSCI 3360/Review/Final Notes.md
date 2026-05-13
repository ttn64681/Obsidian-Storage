**Midterm Exam Results**

**Score:** 44.5 / 50 (B+)

  

**True/False (Multiple Select)**

**Question 1** (3.5 / 5 points)

_Select all statements that are_ **_True_**_:_
- Matrix multiplication is defined only when the inner dimensions match.
- The dot product of two vectors produces another vector. _(Incorrectly Selected)_
- TSV files differ from CSV files primarily because tabs reduce ambiguity when data values contain commas.
- Non‑parametric methods eliminate bias by not assuming a functional form; therefore, their dominant source of error is irreducible error. _(Incorrectly Selected)_
- Eigenvectors can be zero vectors.
- Increasing feature dimensions always improves model performance.
- A system in which the same inputs always produce the same output is called a Deterministic system.
- Matrix rank is defined as the number of non-zero rows in row‑echelon form.
- All square matrices have eigenvalues and eigenvectors. _(Incorrectly Selected)_
- Increasing a model's flexibility typically decreases bias but increases variance.

  

**Multiple Choice**

**Question 2** (1 / 1 point)

Which of the following best describes an **inferential** data question?

**Answer:** A question that restates a hypothesis and evaluates it on new data.

**Question 3** (1 / 1 point)

**Normalization** is primarily used to:

**Answer:** Standardize values into a common scale.

**Question 5** (1 / 1 point)

A climate scientist noticed impossible values like “−200°F.” Which preprocessing operation should be applied?

**Answer:** Outlier removal or smoothing noisy data.

**Question 6** (1 / 1 point)

Which of the following best describes **structured data**?

**Answer:** Data organized into labeled fields that can be easily searched.

**Question 7** (1 / 1 point)

Which dataset type best represents **molecular structures** or **social networks**?

**Answer:** Graph‑based data.

**Question 8** (1 / 1 point)

**“Data munging”** refers to:

**Answer:** Converting raw or messy data into a structured, usable format.

**Question 9** (1 / 1 point)

A grocery chain analyzes combinations of products on receipts (no fixed number of attributes). Which dataset type should they use?

**Answer:** Transaction data.

**Question 10** (1 / 1 point)

What is the primary challenge of **unstructured data**?

**Answer:** It lacks predefined labels, making automated analysis difficult.

**Question 11** (1 / 1 point)

Which of the following is an example of **unstructured data**?

**Answer:** Social media posts containing text and images.

**Question 12** (1 / 1 point)

A researcher wants to keep rows with missing "hours of sleep" data. Which strategy is most appropriate?

**Answer:** Replace missing sleep hours with the average number of hours among all respondents.

**Question 13** (1 / 1 point)

**APIs** provided by social media platforms primarily allow developers to:

**Answer:** Programmatically retrieve structured data such as posts or profiles.

**Question 14** (1 / 1 point)

Which of the following is a hallmark of a **good data question**?

**Answer:** It is specific, answerable, and grounded in a plausible framework.

**Question 15** (1 / 1 point)

Three datasets use different names (“Home_ID,” “HouseNumber,” “PropertyTag”) for the same entity. Which step must be performed **FIRST**?

**Answer:** Schema matching and resolving attribute naming conflicts.

  

**Matching**

**Question 4** (2 / 2 points)

_Match the questions with their appropriate audiences:_

|   |   |
|---|---|
|**Audience**|**Question**|
|**1. City emergency-services**|"Which neighborhoods in the city have the longest average emergency response times?"|
|**2. School administrators**|"How does student attendance vary across different days of the week at the local high school?"|
|**3. Public-health researchers**|"What demographic and lifestyle factors are most strongly associated with high blood‑pressure levels in adults?"|
|**4. Retail marketing teams**|"Which product categories see the highest increase in sales during holiday periods?"|

_Unused options:_
- _5. Arctic fox migration patterns._
- _6. Teenagers playing 1980s arcade games._

  

  

**Epicycle of Data Analysis**

**Question 16** (2.5 / 3 points)

_Match the activities to the steps of the epicycle:_

| **Activity**                                                                               | **Epicycle Step**            |
| ------------------------------------------------------------------------------------------ | ---------------------------- |
| **Formal Modeling:** You anticipate a simple linear model may capture the effect.          | **1. Setting expectations**  |
| **Interpretation:** Compare findings to expectations and external reports.                 | **2. Collecting data**       |
| **EDA:** Load the dataset and check rows, ranges, and missing values.                      | **2. Collecting data**       |
| **Question:** Read industry reports to see if others observed spikes.                      | **2. Collecting data**       |
| **Communication:** Provide segmentation by region based on stakeholders.                   | **2. Collecting data**       |
| **Question:** Update question to: "Under what conditions do sporting events affect sales?" | **3. Revising expectations** |

**Probability & Statistics**

**Question 17** (1 / 1 point)

A random variable has a specific cumulative distribution function (CDF). Compute $P(X \le 1)$.

**[Image: CDF Graph]**

**Answer:** 0.5

**Question 18** (0 / 1 point)
![[Final Notes-8.png]]
**[Image: Histogram]**

Which statement is most accurate?

**Answer:** The correct relationship between the mean and the median of the distribution: Mean > Median. _(Note: This typically indicates right-skewness)._

**Question 19** (1 / 1 point)

You roll two dice ($X_1$ and $X_2$). Which statement is correct?

**Answer:** $X_1$ takes values 1-6.

**Question 20** (1 / 1 point)

A factory tests a machine twice (S=Success, F=Failure, R=Maintenance). What is the correct sample space?

**Answer:** $\{SS, SF, SR, FS, FF, FR, RS, RF, RR\}$

**Question 21** (2 / 2 points)
Consider the dataset:

| Observation | X   | Y   |
| ----------- | --- | --- |
| 1           | 2   | 3   |
| 2           | 4   | 5   |
| 3           | 5   | 7   |
| 4           | 6   | 6   |
| 5           | 8   | 10  |

**[Image: Dataset Table for $X$ and $Y$]**

Select **ALL** that are **True**:

  

- Covariance of $(X, Y) = 4.5$
- Variance of $X = 5.2, Y = 8.5$

  

**Model Evaluation & Error Analysis**

**Question 22** (1 / 1 point)

MSE before retraining = [16,\; 9,\; 25,\; 4,\; 36]; MSE after retraining = [9,\; 4,\; 16,\; 1,\; 25]. By what percentage did the MSE improve? [Hint: Use the formula:] $\text{Percent improvement} = \frac{\text{Old} - \text{New}}{\text{Old}} \times 100\%$

**Answer:** 38.89%

**Question 23** (1 / 1 point)

Calculate expected test MSE given: True response = 10, Average estimate = 12, Variance = 3, Irreducible error = 8.

_(Formula: Bias² + Variance + Irreducible Error)_

**Answer:** 35

**Question 24** (1 / 1 point)

Choose the closest **Weighted MSE** from the provided table:

|Obs|True|Predicted|Weight|
|---|---|---|---|
|1|30|27|1.0|
|2|25|31|1.0|
|3|40|38|1.0|
|4|80|50|0.2|

**Answer:** 71.56

**Question 25** (1 / 1 point)

If an estimated function varies drastically when trained on different samples, this reflects:

**Answer:** High variance.

**Question 26** (1.5 / 2.5 points)

_Match the error types:_

|   |   |
|---|---|
|**Scenario**|**Error Type**|
|**Model Misspecification** (High Bias)|**1. Reducible**|
|**A scale that fluctuates** by ±0.5 pounds|**1. Reducible**|
|**Overfitting** (High Variance)|**2. Irreducible**|
|**Human Behavior Unpredictability**|**2. Irreducible**|
|**Predicting house prices** without knowing owner motivation|**2. Irreducible**|

**Learning Tasks & Variables**

**Question 27** (1 / 1 point)

Select **ALL** variables that are **Qualitative**:
- Temperature level (hot, warm, cold)
- BMI category

**Question 28** (1.5 / 2 points)

_Match the objective of the learning tasks:_

|                                                                                    |                   |
| ---------------------------------------------------------------------------------- | ----------------- |
| **Task**                                                                           | **Objective**     |
| **Traffic Planning:** Building a model for tomorrow's congestion.                  | **1. Prediction** |
| **Churn:** Identifying which users are likely to cancel next month.                | **1. Prediction** |
| **Health Study:** Examining if <6 hours of sleep leads to higher BP.               | **2. Inference**  |
| **Pollution:** Determining if air levels are statistically associated with asthma. | **2. Inference**  |

**Question 29** (1.5 / 2 points)
Consider the plot:
![[Final Notes-7.png]]
**[Image: Polynomial vs Linear Fit Plot]**

Select **ALL** statements that are **True**:
- Actual function is non-linear.
- Polynomial fit has low bias and high variance.
- Polynomial fit is the best estimation of the data points among all fits

**Question 30** (1 / 1 point)

Which statement is true about **parametric methods**?

**Answer:** They reduce estimating $f$ to estimating parameters.

**Question 31** (1 / 1 point)

Consider the plot:

  

**[Image: Training/Test Error Scenario]**

Select the correct MSE plot corresponding to this scenario.
![[Final Notes.png]]
1. ![[Final Notes-1.png]]
2. ![[Final Notes-2.png]]
3. ![[Final Notes-5.png]]
4. ![[Final Notes-6.png]]
**Answer:** [Image showing U-shaped Test MSE curve]

  

**Linear Algebra**

**Question 32** (2 / 2 points)

Compute the transformed matrix given $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 3 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ and original Matrix $M$.

**Answer:** [Calculated Result Matrix]

**Question 33** (2 / 2.5 points)

Given matrix $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$. Select **True** statements:

  

- $\lambda = 0$ is an eigenvalue of $A$.
- The rank of the matrix is non-negative.
- There are 2 eigenvalues of matrix $A$.

**Question 34** (1 / 1 point)

Compute the dot product of $[1, 2, 3]$ and $[0, 1, 1]$.

**Answer:** 5 _(Calculation: (1_0) + (2_1) + (3_1))*

**Question 35** (1 / 1 point)

Which norm can be used for calculating Euclidean distance?

**Answer:** $L_2$ norm

**Question 36** (1 / 1 point)

Sequence data differs from transaction data because:

**Answer:** It includes a strict ordering.