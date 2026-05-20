# Athlete Motivation and Performance Analysis using Statistical Modelling

This repository contains a comprehensive statistical analysis pipeline implemented in **R** to investigate the relationship between psychological motivation, training protocols, and overall athletic performance. Using a rich dataset of **50,000 athletes**, the project combines descriptive statistics, data visualization, inferential hypothesis testing, predictive modeling, and extensive regression diagnostics.

---

## 📋 Table of Contents
1. [Project Overview](#-project-overview)
2. [Dataset Description](#-dataset-description)
3. [Analysis Pipeline](#-analysis-pipeline)
4. [Prerequisites & Setup](#-prerequisites--setup)
5. [How to Run the Analysis](#-how-to-run-the-analysis)
6. [Statistical Methodologies Used](#-statistical-methodologies-used)
7. [Regression Assumption Diagnostics](#-regression-assumption-diagnostics)

---

## 🔍 Project Overview

In professional and amateur sports, understanding what drives an athlete's peak performance is critical for coaching, training adaptations, and mental health interventions. This project aims to:
- **Quantify the impact of Motivation** (both Intrinsic and Extrinsic) on athletic performance scores.
- **Compare training methodologies and adaptation types** across different motivation profiles.
- **Build robust predictive models** using simple and multiple linear regression to forecast an athlete's performance score based on training adherence, anxiety, experience, confidence, and physiological adaptation.
- **Validate statistical assumptions** to ensure all models are reliable, unbiased, and scientifically sound.

---

## 📊 Dataset Description

The dataset (`Dataset.csv`) contains **50,000 participant records** (50,002 rows, including headers) across **24 distinct variables**, offering a deep, multi-dimensional view of training sessions, psychological traits, and performance metrics.

### Variable Dictionary

| Variable Name | Data Type | Description |
|:---|:---|:---|
| `Participant_ID` | Integer | Unique identifier for each athlete. |
| `Age` | Numeric | Age of the athlete (years). |
| `Gender` | Factor | Gender of the athlete (`Male`, `Female`). |
| `Sport_Type` | Factor | The category of sport (`Athletics`, `Basketball`, `Football`, `Swimming`, `Tennis`). |
| `Experience_Years` | Numeric | Total active years of training/experience. |
| `Training_Method` | Factor | Core mental training protocol used (`Cognitive Restructuring`, `Goal-setting`, `Mindfulness`, `Self-talk`, `Visualization`). |
| `Adaptation_Type` | Factor | Method of adjustment (`AI-guided`, `Coach-adjusted`, `Feedback-based`). |
| `Session_Count` | Numeric | Total training sessions completed. |
| `Session_Duration_Min` | Numeric | Duration per training session in minutes. |
| `Training_Period_Weeks` | Numeric | Training schedule duration in weeks. |
| `Intervention_Intensity_Level` | Ordered Factor | Intensity of the mental/coaching intervention (`Low` < `Medium` < `High`). |
| `Intrinsic_Motivation` | Numeric | Self-driven motivation score (scale 0-100). |
| `Extrinsic_Motivation` | Numeric | Externally driven motivation score (scale 0-100). |
| `Anxiety_Level` | Numeric | Psychological anxiety score measured during competitive stress (scale 0-100). |
| `Stress_Coping_Ability` | Numeric | Measured ability to manage competitive stress (scale 0-100). |
| `Resilience_Index` | Numeric | Trait resilience score (scale 0-100). |
| `Self_Confidence_Score` | Numeric | Level of self-belief/confidence (scale 0-100). |
| `Performance_Score` | Numeric | Standardized athletic performance assessment score (scale 0-100). |
| `Training_Adherence_Rate` | Numeric | Percentage of training sessions successfully completed (scale 0-100). |
| `Post_Session_Satisfaction_Score`| Numeric | Subjective feedback satisfaction score (scale 0-100). |
| `Motivation_Gain` | Numeric | Net improvement in motivation post-intervention. |
| `Confidence_Gain` | Numeric | Net improvement in confidence post-intervention. |
| `Stress_Reduction_Percentage` | Numeric | Percentage reduction in stress levels. |
| `Adaptation_Effectiveness_Score`| Numeric | Objective score measuring how well the athlete adapted to training variations. |

---

## ⚙️ Analysis Pipeline

The R script (`Data Extraction and Analysis.R`) implements a systematic data-science workflow:

```mermaid
graph TD
    A[Raw Data Loading] --> B[Data Cleaning & Typing]
    B --> C[Feature Engineering: Combined Motivation & Binning]
    C --> D[Descriptive Analytics & ggplot2 Plotting]
    D --> E[Hypothesis Testing: Pearson Cor, ANOVA & lm]
    E --> F[Predictive Modeling: Train/Test 80-20 Split]
    F --> G[Regression Diagnostics & Assumptions Validation]
```

1. **Data Preprocessing & Cleaning**:
   - Verification of missing values (`is.na()`) and duplicated rows.
   - Conversion of categorical columns (`Gender`, `Sport_Type`, `Training_Method`, `Adaptation_Type`) to R factors.
   - Conversion of `Intervention_Intensity_Level` to an ordered factor to capture progressive levels (`Low` < `Medium` < `High`).
2. **Feature Engineering**:
   - Creation of a consolidated psychological index `Motivation` = `(Intrinsic_Motivation + Extrinsic_Motivation) / 2`.
   - Discretization of motivation into standard tiers: `Motivation_Group` (`Low` [0, 50], `Medium` (50, 70], `High` (70, 100]).
3. **Exploratory Data Analysis (EDA)**:
   - Aggregated descriptive statistics (Mean and Standard Deviation of Motivation and Performance).
   - Analysis of performance distributions across Motivation levels.
   - Generates high-quality histograms, boxplots, and scatterplots with fitted regression lines using `ggplot2`.
4. **Hypothesis Testing**:
   - Pearson product-moment correlation to evaluate the strength and direction of the linear relationship.
   - Analysis of Variance (ANOVA) to check if athletic performance scores differ significantly across Motivation groups.
5. **Predictive Modeling**:
   - Splitting the dataset into an **80% Training Set** and a **20% Test Set** for out-of-sample evaluation.
   - Fits two competing models:
     - **Simple Linear Regression**: Performance predicted strictly by Motivation.
     - **Multiple Linear Regression**: Performance predicted by Motivation, Confidence, Adherence, Resilience, Anxiety, Experience, and Intensity.
   - Evaluates predictive performance via Mean Squared Error (MSE) and Root Mean Squared Error (RMSE).

---

## 🛠️ Prerequisites & Setup

To run this analysis, you will need **R** (version 4.0.0 or higher recommended) and **RStudio** (optional, but highly recommended for interactive visualization).

### Required R Packages
The script leverages several packages for advanced plotting, diagnostics, and testing. Install them in your R console using:

```R
install.packages(c("dplyr", "ggplot2", "lmtest", "car"))
```

- **`dplyr`**: For efficient data manipulation, grouping, and summarizing.
- **`ggplot2`**: For high-quality, professional statistical graphics.
- **`lmtest`**: For diagnostic testing of linear regression models (e.g., Durbin-Watson test).
- **`car`**: For calculating Variance Inflation Factors (VIF) to assess multicollinearity.

---

## 🚀 How to Run the Analysis

> [!IMPORTANT]
> **File Path Configuration Note**
> In the script `Data Extraction and Analysis.R` (specifically lines 4 and 5), the file loading commands are configured as follows:
> ```R
> setwd("C:\\Users\\Wasika\\Desktop\\TPSM\\GROUP ASSIGNMENT")
> data <- read.csv("psych_training_sports.csv")
> ```
> Since the dataset in this directory is named `Dataset.csv`, you should update the script to match your local setup:
> 1. Set the working directory to this folder.
> 2. Load `Dataset.csv` instead.

### Step-by-Step Execution

1. Open your R terminal or RStudio.
2. Open `Data Extraction and Analysis.R`.
3. Modify line 4 and 5 to point to your current directory and use the local CSV file:
   ```R
   # Example of generic local loading
   data <- read.csv("Dataset.csv")
   ```
4. Run the script line-by-line or source the entire file:
   ```R
   source("Data Extraction and Analysis.R")
   ```

---

## 📊 Statistical Methodologies Used

### 1. Simple Linear Regression
Model to isolate the linear relationship between motivation levels and athletic success:
$$\text{Performance Score} = \beta_0 + \beta_1(\text{Motivation}) + \epsilon$$

### 2. Analysis of Variance (ANOVA)
Tests the hypothesis that athletic performance averages are statistically different across the three Motivation groups (Low, Medium, High):
$$H_0: \mu_{\text{Low}} = \mu_{\text{Medium}} = \mu_{\text{High}}$$
$$H_1: \text{At least one group mean is different}$$

### 3. Multiple Linear Regression
A holistic model incorporating cognitive, protocol-based, and demographic factors:
$$\text{Performance Score} = \beta_0 + \beta_1(\text{Motivation}) + \beta_2(\text{Confidence}) + \beta_3(\text{Adherence}) + \beta_4(\text{Resilience}) - \beta_5(\text{Anxiety}) + \beta_6(\text{Experience}) + \beta_7(\text{Intensity}) + \epsilon$$

---

## 🔍 Regression Assumption Diagnostics

To confirm the validity of our predictive linear inferences, the R script automatically runs testing and visual evaluations of five core Gauss-Markov assumptions:

> [!TIP]
> Always verify these assumptions when building regression models for sports science to prevent over-optimistic or biased conclusions.

- **Linearity**: Evaluated using a scatterplot of Performance vs Motivation mapped with a fitted regression line.
- **Homoscedasticity (Equal Variance)**: Verified visually by plotting the model's fitted values against its residuals. The presence of a random cloud around the reference horizontal line ($y = 0$) validates this.
- **Normality of Residuals**: Analyzed using a Q-Q (quantile-quantile) plot of the model residuals alongside a **Shapiro-Wilk test** (`shapiro.test()`) to mathematically prove normal distribution behavior.
- **Independence (No Autocorrelation)**: Evaluated using the **Durbin-Watson Test** via `dwtest(fit)` from the `lmtest` package to verify that residuals are not serially correlated.
- **Multicollinearity**: Verified using the **Variance Inflation Factor (VIF)** via `vif(fit_multi)` from the `car` package to ensure predictor variables in the multiple regression model are not excessively correlated with one another (VIF values < 5 or 10 indicate acceptable levels).

---

*This statistical analysis is structured for researchers, coaches, and sports science enthusiasts aiming to leverage data-driven insights in athletic training.*
