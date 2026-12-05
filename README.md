# AI-Based Milk Production Forecasting and Dairy Productivity Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-green)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-TensorFlow-orange)
![AIS](https://img.shields.io/badge/Optimization-AIS-red)
![PSO](https://img.shields.io/badge/Optimization-PSO-purple)
![Domain](https://img.shields.io/badge/Domain-Dairy%20Analytics-yellow)

## Project Overview

AI-Based Milk Production Forecasting and Dairy Productivity Analysis is an intelligent predictive analytics framework designed to analyze historical milk production patterns and forecast future dairy production using Machine Learning, Deep Learning, Artificial Immune System (AIS), and Particle Swarm Optimization (PSO).

The project utilizes historical milk production data to identify production trends, analyze annual growth rates, evaluate forecasting performance, and investigate the effectiveness of bio-inspired optimization algorithms in agricultural forecasting.

The framework integrates conventional regression models with Artificial Neural Networks (ANNs) and nature-inspired hyperparameter optimization techniques to support data-driven dairy production analysis and agricultural planning.

---

## Project Objectives

- Analyze historical milk production trends in India.
- Predict milk production using machine learning algorithms.
- Develop an Artificial Neural Network for production forecasting.
- Optimize model hyperparameters using Artificial Immune System.
- Implement Particle Swarm Optimization for intelligent model tuning.
- Compare conventional and bio-inspired machine learning approaches.
- Analyze annual milk production growth rates.
- Identify correlations between production-related variables.
- Generate five-year historical trend extrapolations.
- Develop a reproducible agricultural forecasting framework.
- Generate research-oriented visualizations and evaluation reports.
- Save trained models for future deployment.

---

## Problem Statement

Milk production plays an important role in agricultural development, food security, rural employment, and economic growth.

Accurate milk production forecasting can support dairy supply chain management, resource allocation, agricultural policy development, and production planning.

Conventional forecasting techniques may have limitations when modeling complex production patterns or selecting appropriate model hyperparameters.

This project investigates the application of artificial intelligence and bio-inspired optimization techniques to historical milk production forecasting.

The proposed framework combines:

- Machine Learning
- Artificial Neural Networks
- Artificial Immune System
- Particle Swarm Optimization
- Time-Series Validation
- Statistical Data Analysis
- Predictive Analytics

The objective is to evaluate whether intelligent optimization can improve forecasting performance compared with conventional regression approaches.

---

## Dataset Description

The project uses the following historical dataset:

**Dataset Name:** PRODUCTION_OF_MILK.xls

The workbook contains historical milk production information, including national and statewise production data.

### Dataset Information

| Attribute | Description |
|---|---|
| Dataset format | Microsoft Excel (.xls) |
| Domain | Agriculture and Dairy Production |
| Geographic coverage | India |
| Data type | Historical production records |
| Learning type | Supervised Learning |
| Problem type | Regression |
| Forecasting type | Annual production forecasting |
| Historical period | 2000-01 to 2010-11 |
| Target variable | Total Milk Production |

### Workbook Sheets

- Production of milk - Statewise
- Production of milk - All India

The implemented forecasting pipeline primarily utilizes the All India production sheet.

The statewise sheet provides additional opportunities for regional dairy production analysis.

### Available Production Categories

- Cow Milk Production
- Buffalo Milk Production
- Goat Milk Production
- Total Milk Production
- Financial Year
- State and Union Territory information

### Engineered Features

The preprocessing pipeline generates the following analytical variables:

| Feature | Description |
|---|---|
| Year | Starting year of the financial period |
| Total_Milk_Production | Historical national milk production |
| Growth_Rate_Percent | Annual percentage change in production |
| Previous_Year_Production | Production during the previous year |
| Production_Change | Absolute annual production change |
| Financial_Year | Formatted financial year |

The current forecasting models use Year as the independent variable and Total_Milk_Production as the dependent variable.

Other engineered features are used for exploratory analysis and visualization.

---

## System Architecture

```mermaid
flowchart TD

    A[Historical Milk Production Dataset] --> B[Excel Data Extraction]

    B --> C[Data Cleaning and Preprocessing]

    C --> D[Exploratory Data Analysis]

    C --> E[Feature Engineering]

    E --> F[Chronological Train-Test Split]

    F --> G[Baseline Machine Learning]

    F --> H[Artificial Immune System]

    F --> I[Particle Swarm Optimization]

    G --> J[Regression Models and ANN]

    H --> K[AIS Hyperparameter Optimization]

    I --> L[PSO Hyperparameter Optimization]

    K --> M[AIS Optimized Models]

    L --> N[PSO Optimized Models]

    J --> O[Model Evaluation]

    M --> O

    N --> O

    O --> P[Performance Comparison]

    P --> Q[Milk Production Forecasting]

    Q --> R[Graphs and CSV Reports]

    Q --> S[Model Serialization]

    S --> T[H5 PKL YAML JSON Files]
```

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical computation |
| Pandas | Dataset processing |
| Scikit-learn | Machine learning implementation |
| TensorFlow | Deep learning framework |
| Keras | Artificial Neural Network development |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Joblib | Machine learning model serialization |
| PyYAML | Configuration management |
| JSON | Metadata and evaluation storage |
| XLRD | Legacy Excel dataset extraction |
| OpenPyXL | Modern Excel support |
| Jupyter Notebook | Experimentation and development |

---

## Machine Learning Algorithms

### 1. Linear Regression

Linear Regression establishes a linear relationship between historical years and milk production.

It serves as a conventional forecasting baseline and supports extrapolation beyond the historical training period.

Mathematical representation:

$$
\hat{y} = \beta_0 + \beta_1x
$$

Where:

- x represents the financial year.
- y represents milk production.
- β0 represents the intercept.
- β1 represents the regression coefficient.

### 2. Ridge Regression

Ridge Regression introduces L2 regularization to reduce excessive model coefficients.

The objective function is:

$$
J(\beta) =
\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
+
\lambda\sum_{j=1}^{p}\beta_j^2
$$

AIS and PSO optimize the regularization parameter alpha.

### 3. Random Forest Regression

Random Forest Regression combines multiple decision trees to generate ensemble predictions.

The final prediction is calculated as:

$$
\hat{y} =
\frac{1}{T}
\sum_{t=1}^{T}f_t(x)
$$

Optimized parameters include:

- Number of estimators
- Maximum tree depth
- Minimum samples required for splitting

### 4. Gradient Boosting Regression

Gradient Boosting sequentially develops weak learners to minimize prediction errors.

$$
F_m(x) =
F_{m-1}(x) + \eta h_m(x)
$$

Optimized parameters include:

- Number of estimators
- Learning rate
- Maximum tree depth

### 5. Extra Trees Regression

Extra Trees Regression uses randomized decision trees to investigate nonlinear relationships and ensemble forecasting performance.

Optimized parameters include:

- Number of estimators
- Maximum depth
- Minimum samples split

### 6. Support Vector Regression

Support Vector Regression attempts to estimate a regression function within a specified error tolerance.

The implementation utilizes a linear kernel.

Optimized parameters include:

- Regularization parameter C
- Epsilon tolerance

### 7. K-Nearest Neighbors Regression

KNN Regression estimates production using neighboring historical observations.

It is included in the AIS and PSO optimization pipelines.

Optimized parameters include:

- Number of neighbors
- Distance metric parameter

### 8. Artificial Neural Network

An Artificial Neural Network is implemented to investigate nonlinear forecasting capabilities.

The ANN consists of:

- Input layer
- First hidden dense layer
- Second hidden dense layer
- Linear output layer

The baseline architecture uses:

```text
Input Layer
     |
Dense Layer - 8 Neurons
     |
Tanh Activation
     |
Dense Layer - 4 Neurons
     |
Tanh Activation
     |
Dense Layer - 1 Neuron
     |
Milk Production Prediction
```

AIS and PSO optimize the ANN architecture and training hyperparameters.

---

## Artificial Immune System Optimization

Artificial Immune System is a bio-inspired computational technique based on the adaptive behavior of biological immune systems.

The project implements the Clonal Selection Algorithm (CLONALG) to optimize machine learning and ANN hyperparameters.

### AIS Workflow

1. Initialize a population of antibodies.
2. Represent each antibody as a hyperparameter vector.
3. Evaluate antibody affinity using validation RMSE.
4. Select high-affinity antibodies.
5. Generate clones of selected antibodies.
6. Apply affinity-dependent hypermutation.
7. Evaluate mutated antibodies.
8. Preserve high-quality solutions.
9. Introduce random antibodies to maintain diversity.
10. Repeat until the maximum number of generations.
11. Return the best hyperparameter configuration.

### AIS Architecture

```mermaid
flowchart TD

    A[Initialize Antibody Population] --> B[Evaluate Affinity]

    B --> C[Select Best Antibodies]

    C --> D[Clonal Expansion]

    D --> E[Somatic Hypermutation]

    E --> F[Evaluate Mutated Antibodies]

    F --> G[Immune Memory Selection]

    G --> H[Random Antibody Replacement]

    H --> I{Maximum Generations Reached?}

    I -->|No| B

    I -->|Yes| J[Optimized Hyperparameters]

    J --> K[Train AIS Optimized Model]

    K --> L[Evaluate Forecasting Performance]
```

### AIS Configuration

| Parameter | Value |
|---|---:|
| Population size | 12 |
| Maximum generations | 15 |
| Selected antibodies | 4 |
| Clones per antibody | 3 |
| Initial mutation rate | 0.25 |
| Random replacements | 2 |
| ANN population size | 6 |
| ANN generations | 5 |
| Fitness function | Validation RMSE |
| Random seed | 42 |

### AIS Fitness Function

The objective is to minimize the average validation RMSE across chronological validation folds.

$$
Fitness(\theta) =
\frac{1}{K}
\sum_{k=1}^{K}RMSE_k(\theta)
$$

Where:

- θ represents the model hyperparameters.
- K represents the number of validation folds.
- RMSE represents the forecasting error.

Lower fitness values indicate better validation performance.

### Advantages of AIS

- Adaptive hyperparameter exploration.
- Affinity-dependent mutation.
- Preservation of high-quality solutions.
- Population diversity maintenance.
- Automated model configuration.
- Support for nonlinear optimization problems.

---

## Particle Swarm Optimization

Particle Swarm Optimization is a population-based optimization algorithm inspired by the collective movement of birds and fish.

Each particle represents a possible machine learning hyperparameter configuration.

Particles explore the search space by updating their positions and velocities using personal and global best solutions.

### PSO Workflow

1. Initialize particle positions and velocities.
2. Evaluate particle fitness.
3. Update personal best positions.
4. Identify the global best particle.
5. Calculate adaptive inertia weight.
6. Update particle velocities.
7. Update particle positions.
8. Apply search-space constraints.
9. Repeat until the maximum iterations.
10. Return the optimized hyperparameters.

### PSO Architecture

```mermaid
flowchart TD

    A[Initialize Particle Swarm] --> B[Evaluate Particle Fitness]

    B --> C[Update Personal Best]

    C --> D[Update Global Best]

    D --> E[Calculate Inertia Weight]

    E --> F[Update Particle Velocity]

    F --> G[Update Particle Position]

    G --> H{Maximum Iterations Reached?}

    H -->|No| B

    H -->|Yes| I[Optimized Hyperparameters]

    I --> J[Train PSO Optimized Model]

    J --> K[Evaluate Forecasting Performance]
```

### PSO Mathematical Formulation

#### Velocity Update

$$
v_i^{t+1} =
wv_i^t +
c_1r_1(p_i-x_i^t) +
c_2r_2(g-x_i^t)
$$

#### Position Update

$$
x_i^{t+1} = x_i^t + v_i^{t+1}
$$

Where:

- v represents particle velocity.
- x represents particle position.
- w represents inertia weight.
- c1 represents the cognitive coefficient.
- c2 represents the social coefficient.
- r1 and r2 represent random values.
- p represents personal best position.
- g represents global best position.

### Adaptive Inertia Weight

$$
w_t =
w_{max} -
\frac{(w_{max}-w_{min})t}{T-1}
$$

The adaptive inertia mechanism balances exploration and exploitation during optimization.

### PSO Configuration

| Parameter | Value |
|---|---:|
| Swarm size | 12 |
| Maximum iterations | 15 |
| Maximum inertia weight | 0.9 |
| Minimum inertia weight | 0.4 |
| Cognitive coefficient | 1.5 |
| Social coefficient | 1.5 |
| Velocity limit | 0.2 |
| ANN swarm size | 6 |
| ANN iterations | 5 |
| Fitness function | Validation RMSE |
| Random seed | 42 |

### Advantages of PSO

- Population-based hyperparameter search.
- Personal and global best solution tracking.
- Adaptive exploration and exploitation.
- Gradient-free optimization.
- Automated parameter selection.
- Applicability to multiple forecasting models.

---

## Hyperparameter Search Space

| Model | Parameter | Search Range |
|---|---|---|
| Ridge Regression | Alpha | 0.0001 - 10 |
| Random Forest | Estimators | 30 - 200 |
| Random Forest | Maximum depth | 1 - 8 |
| Random Forest | Minimum samples split | 2 - 5 |
| Gradient Boosting | Estimators | 20 - 150 |
| Gradient Boosting | Learning rate | 0.005 - 0.3 |
| Gradient Boosting | Maximum depth | 1 - 4 |
| Extra Trees | Estimators | 30 - 200 |
| Extra Trees | Maximum depth | 1 - 8 |
| Extra Trees | Minimum samples split | 2 - 5 |
| SVR | C | 1 - 1,000,000 |
| SVR | Epsilon | 0.001 - 1 |
| KNN | Neighbors | Based on validation fold size |
| KNN | Distance parameter | 1 - 2 |
| ANN | First hidden layer | 4 - 16 |
| ANN | Second hidden layer | 2 - 8 |
| ANN | Learning rate | 0.0005 - 0.02 |
| ANN | Epochs | 30 - 100 |

---

## Data Preprocessing

The preprocessing pipeline performs the following operations:

1. Load the legacy Excel workbook.
2. Identify the national milk production sheet.
3. Detect horizontal or vertical dataset structure.
4. Extract financial years.
5. Extract total milk production values.
6. Convert numerical values into appropriate data types.
7. Remove missing and invalid records.
8. Remove duplicate financial years.
9. Sort observations chronologically.
10. Generate production growth variables.
11. Calculate previous-year production.
12. Calculate annual production changes.
13. Apply feature scaling where required.
14. Save the cleaned dataset.

### Annual Production Growth

$$
Growth_t =
\frac{P_t-P_{t-1}}{P_{t-1}}
\times 100
$$

Where:

- Pt represents current-year milk production.
- Pt-1 represents previous-year milk production.

### Production Change

$$
\Delta P_t = P_t-P_{t-1}
$$

### Standardization

$$
z = \frac{x-\mu}{\sigma}
$$

Standardization is performed using training-period statistics during model evaluation to avoid future-data leakage.

---

## Training and Validation Strategy

The project uses chronological splitting instead of random splitting because milk production observations are time-dependent.

### Training Configuration

| Parameter | Configuration |
|---|---|
| Training data | Approximately 80% |
| Testing data | Approximately 20% |
| Splitting method | Chronological |
| Optimization validation | TimeSeriesSplit |
| Validation folds | 2 |
| Random seed | 42 |
| Forecast horizon | 5 years |
| Optimization objective | Minimum validation RMSE |

The AIS and PSO pipelines perform hyperparameter optimization using only the training-period validation folds.

The final historical test period is reserved for performance evaluation.

After evaluation, selected deployment models are retrained using all available historical observations.

The original baseline implementation selects its best regression model using holdout RMSE. Therefore, its reported performance should be interpreted as comparative holdout performance rather than an entirely independent final evaluation.

---

## Model Evaluation Metrics

### 1. R-Squared Score

R² measures the proportion of variation explained by a regression model relative to a mean-based reference.

$$
R^2 =
1 -
\frac{\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}
{\sum_{i=1}^{n}(y_i-\bar{y})^2}
$$

A higher R² score generally indicates better regression performance.

Negative R² values are possible and are retained in the evaluation results.

### 2. Mean Absolute Error

$$
MAE =
\frac{1}{n}
\sum_{i=1}^{n}|y_i-\hat{y}_i|
$$

### 3. Mean Squared Error

$$
MSE =
\frac{1}{n}
\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

### 4. Root Mean Squared Error

$$
RMSE =
\sqrt{
\frac{1}{n}
\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
}
$$

### 5. Mean Absolute Percentage Error

$$
MAPE =
\frac{100}{n}
\sum_{i=1}^{n}
\left|
\frac{y_i-\hat{y}_i}{y_i}
\right|
$$

MAPE is calculated for observations with nonzero actual production values.

### Metric Interpretation

| Metric | Preferred Value |
|---|---|
| R² | Higher, ideally close to 1 |
| MAE | Lower |
| MSE | Lower |
| RMSE | Lower |
| MAPE | Lower |

---

## Results and Visualization

### Model Performance Visualization

The following graph presents the regression performance of the implemented baseline machine learning and deep learning models.

<p align="center">
  <img src="accuracy_graph.png" alt="Milk Production Forecasting Model Performance" width="900">
</p>

The visualization compares the R² scores obtained by different forecasting models.

Although the filename is accuracy_graph.png, the graph represents R² multiplied by 100 rather than classification accuracy.

### Feature Correlation Heatmap

![Feature Correlation Heatmap](heatmap.png)

The heatmap illustrates statistical relationships between historical production, annual growth, previous-year production, and production changes.

### Model Comparison

![Model Comparison](comparison_graph.png)

The comparison graph evaluates the forecasting errors of different regression models using MAE and RMSE.

### Model Performance Ranking

![Model Performance Ranking](results_graph.png)

The results graph compares models according to their RMSE values.

### Actual vs Predicted Production

![Actual vs Predicted Production](prediction_graph.png)

This visualization compares actual historical milk production with model predictions during the evaluation period.

### Prediction Scatter Plot

![Prediction Scatter Plot](prediction_scatter.png)

The scatter plot illustrates the relationship between actual and predicted production values.

### Residual Error Analysis

![Residual Error Analysis](residual_graph.png)

Residual analysis helps identify prediction errors and potential systematic deviations.

### Historical Milk Production

![Historical Milk Production](historical_production_graph.png)

This graph illustrates historical national milk production trends.

### Annual Production Growth

![Annual Production Growth](growth_rate_graph.png)

This visualization presents annual percentage changes in milk production.

### ANN Training Loss

![ANN Training Loss](ann_loss_graph.png)

The graph illustrates changes in neural network training loss across epochs.

### Future Production Forecast

![Future Production Forecast](future_prediction_graph.png)

The forecasting graph presents historical production observations and five-year trend extrapolations.

---

## AIS Optimization Results

### AIS Model Performance

![AIS Accuracy Graph](ais_accuracy_graph.png)

### AIS Feature Correlation

![AIS Heatmap](ais_heatmap.png)

### AIS Model Comparison

![AIS Comparison Graph](ais_comparison_graph.png)

### AIS Results Ranking

![AIS Results Graph](ais_results_graph.png)

### AIS Production Prediction

![AIS Prediction Graph](ais_prediction_graph.png)

### AIS Convergence Analysis

![AIS Convergence Graph](ais_convergence_graph.png)

The convergence graph illustrates the best validation RMSE obtained across successive AIS generations.

### AIS Future Forecast

![AIS Future Forecast](ais_future_prediction_graph.png)

---

## PSO Optimization Results

### PSO Model Performance

![PSO Accuracy Graph](pso_accuracy_graph.png)

### PSO Feature Correlation

![PSO Heatmap](pso_heatmap.png)

### PSO Model Comparison

![PSO Comparison Graph](pso_comparison_graph.png)

### PSO Results Ranking

![PSO Results Graph](pso_results_graph.png)

### PSO Production Prediction

![PSO Prediction Graph](pso_prediction_graph.png)

### PSO Convergence Analysis

![PSO Convergence Graph](pso_convergence_graph.png)

The convergence graph illustrates the best validation RMSE obtained across successive PSO iterations.

### PSO Future Forecast

![PSO Future Forecast](pso_future_prediction_graph.png)

---

## Comparative Analysis

The project investigates three different forecasting approaches.

| Feature | Baseline ML | AIS | PSO |
|---|---|---|---|
| Regression models | Yes | Yes | Yes |
| Artificial Neural Network | Yes | Yes | Yes |
| Automated hyperparameter search | No | Yes | Yes |
| Population-based optimization | No | Yes | Yes |
| Clonal selection | No | Yes | No |
| Somatic hypermutation | No | Yes | No |
| Particle velocity update | No | No | Yes |
| Personal best tracking | No | No | Yes |
| Global best tracking | No | No | Yes |
| Convergence analysis | No | Yes | Yes |
| Chronological testing | Yes | Yes | Yes |
| Future production forecasting | Yes | Yes | Yes |
| Model serialization | Yes | Yes | Yes |
| CSV result generation | Yes | Yes | Yes |
| Visualization generation | Yes | Yes | Yes |

Actual numerical performance values are stored in:

- results.csv
- ais_results.csv
- pso_results.csv

The best-performing approach should be determined using the generated evaluation results rather than assuming that an optimization algorithm necessarily improves performance.

---

## Project Directory Structure

```text
AI-Based Milk Production Forecasting and Dairy Productivity Analysis/
│
├── PRODUCTION_OF_MILK.xls
├── README.md
│
├── train_model.py
├── visualization.py
├── ais_model.py
├── pso_model.py
│
├── milk_production_model.h5
├── milk_production_model.pkl
├── config.yaml
├── metadata.json
│
├── accuracy_graph.png
├── heatmap.png
├── comparison_graph.png
├── results.csv
├── results_graph.png
├── predictions.csv
├── prediction_graph.png
├── prediction_scatter.png
├── residual_graph.png
├── historical_production_graph.png
├── growth_rate_graph.png
├── ann_loss_graph.png
├── ann_mae_graph.png
├── future_predictions.csv
├── future_prediction_graph.png
├── model_performance_heatmap.png
├── cleaned_dataset.csv
├── evaluation_summary.json
│
├── ais_milk_production_model.h5
├── ais_milk_production_model.pkl
├── ais_config.yaml
├── ais_metadata.json
├── ais_accuracy_graph.png
├── ais_heatmap.png
├── ais_comparison_graph.png
├── ais_results.csv
├── ais_results_graph.png
├── ais_predictions.csv
├── ais_prediction_graph.png
├── ais_best_model_predictions.csv
├── ais_all_model_predictions.png
├── ais_prediction_scatter.png
├── ais_residual_graph.png
├── ais_convergence_graph.png
├── ais_convergence_results.csv
├── ais_optimized_parameters.csv
├── ais_historical_production_graph.png
├── ais_growth_rate_graph.png
├── ais_ann_loss_graph.png
├── ais_ann_mae_graph.png
├── ais_future_predictions.csv
├── ais_future_prediction_graph.png
├── ais_model_performance_heatmap.png
├── ais_cleaned_dataset.csv
├── ais_evaluation_summary.json
│
├── pso_milk_production_model.h5
├── pso_milk_production_model.pkl
├── pso_config.yaml
├── pso_metadata.json
├── pso_accuracy_graph.png
├── pso_heatmap.png
├── pso_comparison_graph.png
├── pso_results.csv
├── pso_results_graph.png
├── pso_predictions.csv
├── pso_prediction_graph.png
├── pso_best_model_predictions.csv
├── pso_all_model_predictions.png
├── pso_prediction_scatter.png
├── pso_residual_graph.png
├── pso_convergence_graph.png
├── pso_convergence_results.csv
├── pso_optimized_parameters.csv
├── pso_historical_production_graph.png
├── pso_growth_rate_graph.png
├── pso_ann_loss_graph.png
├── pso_ann_mae_graph.png
├── pso_future_predictions.csv
├── pso_future_prediction_graph.png
├── pso_model_performance_heatmap.png
├── pso_cleaned_dataset.csv
└── pso_evaluation_summary.json
```

The Python script names shown above are suggested names for saving the corresponding implementation code.

Output files are generated when the respective scripts execute successfully.

---

## Installation and Setup

### Step 1: Open the Project Directory

```bash
cd "C:\Users\sagni\Downloads\AI-Based Milk Production Forecasting and Dairy Productivity Analysis"
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib seaborn joblib pyyaml xlrd openpyxl
```

### Step 5: Configure the Dataset Path

Update the project directory in each Python script if required.

```python
BASE_DIR = (
    r"C:\Users\sagni\Downloads"
    r"\AI-Based Milk Production Forecasting and Dairy Productivity Analysis"
)
```

Ensure that the dataset is available inside the project directory.

```text
PRODUCTION_OF_MILK.xls
```

### Step 6: Train Baseline Models

```bash
python train_model.py
```

### Step 7: Generate Baseline Visualizations

```bash
python visualization.py
```

### Step 8: Execute AIS Optimization

```bash
python ais_model.py
```

### Step 9: Execute PSO Optimization

```bash
python pso_model.py
```

All generated models, reports, configurations, and graphs will be saved inside the configured project directory.

---

## Requirements

Create a requirements.txt file containing:

```text
numpy
pandas
scikit-learn
tensorflow
matplotlib
seaborn
joblib
pyyaml
xlrd
openpyxl
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```

For reproducible experiments, record the exact installed package versions after successful execution.

```bash
pip freeze > requirements-lock.txt
```

---

## Model Serialization

The project saves trained models and experiment configurations in multiple formats.

### H5 Model

The H5 file stores the trained Artificial Neural Network.

```text
milk_production_model.h5
ais_milk_production_model.h5
pso_milk_production_model.h5
```

### PKL Model

The PKL file stores:

- Trained regression model
- Selected model name
- Forecasting model
- Feature information
- Target information
- ANN input scaler
- ANN output scaler
- Historical training period
- Optimized hyperparameters where applicable

```text
milk_production_model.pkl
ais_milk_production_model.pkl
pso_milk_production_model.pkl
```

### YAML Configuration

The YAML file stores:

- Dataset configuration
- Training configuration
- Model parameters
- Optimization settings
- Forecasting configuration

```text
config.yaml
ais_config.yaml
pso_config.yaml
```

### JSON Metadata

The JSON file stores:

- Model evaluation results
- Historical production statistics
- Forecasting results
- ANN training history
- Optimized hyperparameters
- Optimization convergence history where applicable
- Experiment limitations

```text
metadata.json
ais_metadata.json
pso_metadata.json
```

---

## Loading Saved Machine Learning Models

```python
import joblib
import pandas as pd

bundle = joblib.load(
    "milk_production_model.pkl"
)

model = bundle["model"]

forecast_model = bundle["forecast_model"]

prediction_year = bundle["training_year_max"] + 1

sample = pd.DataFrame({
    "Year": [prediction_year]
})

prediction = forecast_model.predict(sample)

print("Selected Model:", bundle["model_name"])
print("Financial Year:", prediction_year)
print("Predicted Milk Production:", prediction[0])
```

Only load PKL files from trusted sources.

---

## Loading the Artificial Neural Network

```python
import joblib
import pandas as pd

from tensorflow.keras.models import load_model

bundle = joblib.load(
    "milk_production_model.pkl"
)

model = load_model(
    "milk_production_model.h5",
    compile=False
)

x_scaler = bundle["ann_x_scaler"]
y_scaler = bundle["ann_y_scaler"]

prediction_year = bundle["training_year_max"] + 1

sample = pd.DataFrame({
    "Year": [prediction_year]
})

scaled_input = x_scaler.transform(sample)

scaled_prediction = model.predict(
    scaled_input,
    verbose=0
)

prediction = y_scaler.inverse_transform(
    scaled_prediction
)

print("ANN Prediction:", prediction[0][0])
```

---

## Comparing Baseline, AIS and PSO Results

The following code combines the generated evaluation CSV files for comparative analysis.

```python
import pandas as pd
import matplotlib.pyplot as plt

baseline = pd.read_csv("results.csv")
ais = pd.read_csv("ais_results.csv")
pso = pd.read_csv("pso_results.csv")

baseline["Approach"] = "Baseline"
ais["Approach"] = "AIS"
pso["Approach"] = "PSO"

combined = pd.concat(
    [baseline, ais, pso],
    ignore_index=True
)

combined.to_csv(
    "combined_model_results.csv",
    index=False
)

print(combined.to_string(index=False))

# Compare Ridge Regression across approaches

ridge_results = combined[
    combined["Model"].str.contains(
        "Ridge Regression",
        case=False,
        regex=False
    )
].copy()

plt.figure(figsize=(10, 6))

plt.bar(
    ridge_results["Approach"],
    ridge_results["RMSE"]
)

plt.title("Ridge Regression - Baseline vs AIS vs PSO")
plt.xlabel("Optimization Approach")
plt.ylabel("Test RMSE")

plt.tight_layout()

plt.savefig(
    "combined_optimization_comparison.png",
    dpi=300,
    bbox_inches="tight"
)

plt.show()
```

Comparisons should use the same historical records, target variable, measurement units, and test period.

For a stronger research evaluation, all approaches should also follow an identical model-selection protocol and comparable optimization budgets.

---

## Forecasting Strategy

The framework generates production forecasts for five financial years following the last available historical observation.

The baseline forecasting pipeline uses Linear Regression for trend extrapolation.

The AIS and PSO pipelines use optimized Ridge Regression and ANN models for forecasting comparisons.

Tree-based models are evaluated for historical prediction performance but are not relied upon for long-term trend extrapolation because their predictions generally cannot extend learned trends beyond the training feature range.

The forecast outputs are stored in:

```text
future_predictions.csv
ais_future_predictions.csv
pso_future_predictions.csv
```

These forecasts represent historical trend extrapolations rather than verified current or future production statistics.

---

## Research Contributions

The project provides an experimental framework integrating agricultural forecasting with bio-inspired computational intelligence.

The main contributions include:

- Integration of conventional regression and deep learning models.
- Application of Artificial Immune System optimization to milk production forecasting.
- Application of Particle Swarm Optimization to forecasting hyperparameters.
- Comparative evaluation of baseline and optimized models.
- Chronological validation for time-dependent production data.
- Affinity-dependent hypermutation in AIS.
- Adaptive inertia weight in PSO.
- Automated generation of model evaluation reports.
- Optimization convergence analysis.
- Reusable model serialization.
- Historical production growth analysis.
- Reproducible agricultural predictive analytics workflow.

The framework investigates the potential benefits of bio-inspired optimization. Claims of improved performance or research novelty require experimental evidence and comparison with existing literature.

---

## Potential Applications

### Agricultural Planning

Historical production forecasting can support exploratory analysis of agricultural production trends.

### Dairy Supply Chain Management

Production estimates may assist in studying potential supply and distribution requirements.

### Resource Allocation

Forecasting models can provide preliminary insights for resource planning.

### Dairy Industry Analytics

The framework supports historical production analysis and comparative predictive modeling.

### Agricultural Policy Research

Production trends can contribute to exploratory research on dairy sector development.

### Academic Research

The project can serve as an experimental platform for:

- Machine Learning
- Deep Learning
- Swarm Intelligence
- Artificial Immune Systems
- Evolutionary Computation
- Agricultural Informatics
- Predictive Analytics
- Time-Series Forecasting

---

## Limitations

- The historical dataset contains a limited number of annual observations.
- The current forecasting pipeline focuses on national production rather than statewise prediction.
- The forecasting models primarily use Year as the input feature.
- External factors such as rainfall, livestock population, feed availability, disease outbreaks, and economic conditions are not incorporated.
- Production volume alone does not directly measure productivity per animal.
- Complex neural networks may overfit small historical datasets.
- AIS and PSO do not guarantee improved forecasting performance.
- The baseline and optimized implementations have differences in model-selection procedures.
- The historical test period is small, limiting the reliability of performance estimates.
- R² values should not be interpreted as classification accuracy.
- Five-year forecasts are unvalidated historical trend extrapolations.
- Updated datasets are required for reliable present-day forecasting.
- Automatic Excel extraction should be verified against the original workbook before interpreting the results.

---

## Future Enhancements

- Statewise milk production forecasting.
- District-level dairy production analysis.
- Cow, buffalo, and goat milk production prediction.
- Livestock population integration.
- Milk yield per animal estimation.
- Weather and climate feature integration.
- Feed availability and cost analysis.
- Dairy production risk assessment.
- ARIMA and SARIMA forecasting.
- Prophet-based forecasting.
- LSTM and GRU neural networks.
- Transformer-based time-series forecasting.
- Hybrid AIS-PSO optimization.
- Genetic Algorithm optimization.
- Bayesian hyperparameter optimization.
- Multi-objective optimization.
- Forecast uncertainty estimation.
- Explainable Artificial Intelligence using SHAP.
- Interactive Streamlit dashboard.
- Flask or FastAPI deployment.
- Real-time agricultural data integration.
- Cloud-based forecasting services.
- Geographic Information System integration.
- Automated research report generation.

---

## Suggested Research Paper Title

**An Intelligent Milk Production Forecasting Framework Using Machine Learning, Artificial Immune Systems, and Particle Swarm Optimization**

### Alternative Research Titles

1. Bio-Inspired Hyperparameter Optimization for Intelligent Dairy Production Forecasting.

2. Comparative Analysis of Artificial Immune System and Particle Swarm Optimization for Milk Production Prediction.

3. A Machine Learning-Based Framework for Historical Dairy Production Analysis and Forecasting.

4. Intelligent Agricultural Forecasting Using Bio-Inspired Optimization and Artificial Neural Networks.

5. An Adaptive Predictive Analytics Framework for Milk Production Forecasting Using AIS and PSO.

---

## Conclusion

The AI-Based Milk Production Forecasting and Dairy Productivity Analysis project presents an integrated computational framework for historical dairy production analysis and predictive modeling.

The framework combines conventional machine learning algorithms, Artificial Neural Networks, Artificial Immune System optimization, and Particle Swarm Optimization.

Through chronological validation, statistical analysis, model comparison, and convergence visualization, the project enables systematic investigation of different forecasting approaches.

The generated models, evaluation reports, prediction files, and visualizations provide a foundation for agricultural analytics and future dairy production research.

The framework can be extended using larger datasets, additional agricultural variables, regional production records, advanced time-series models, and hybrid optimization techniques.

---

## References

1. Kennedy, J., and Eberhart, R. (1995). Particle Swarm Optimization. Proceedings of the IEEE International Conference on Neural Networks.

2. de Castro, L. N., and Von Zuben, F. J. (2002). Learning and Optimization Using the Clonal Selection Principle. IEEE Transactions on Evolutionary Computation.

3. Breiman, L. (2001). Random Forests. Machine Learning, 45, 5-32.

4. Friedman, J. H. (2001). Greedy Function Approximation: A Gradient Boosting Machine. Annals of Statistics.

5. Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research.

6. TensorFlow Documentation: https://www.tensorflow.org/

7. Scikit-learn Documentation: https://scikit-learn.org/

8. Pandas Documentation: https://pandas.pydata.org/

9. Matplotlib Documentation: https://matplotlib.org/

10. Seaborn Documentation: https://seaborn.pydata.org/

---

## License

A software license has not yet been specified.

The project owner may add an appropriate license before public distribution.

Dataset usage and redistribution are subject to the original dataset provider's terms.

---

## Acknowledgements

This project acknowledges the contributions of the open-source machine learning, deep learning, scientific computing, and agricultural research communities.

Special acknowledgement is extended to the developers and contributors of Python, TensorFlow, Scikit-learn, Pandas, NumPy, Matplotlib, and Seaborn.

---

## Keywords

Artificial Intelligence, Machine Learning, Deep Learning, Milk Production Forecasting, Dairy Productivity Analysis, Artificial Immune System, AIS, Particle Swarm Optimization, PSO, CLONALG, Artificial Neural Network, ANN, Agricultural Analytics, Predictive Analytics, Regression, Time-Series Forecasting, Bio-Inspired Optimization, Hyperparameter Optimization, Smart Agriculture, Dairy Industry.

---

<p align="center">
  <b>AI-Based Milk Production Forecasting and Dairy Productivity Analysis</b>
</p>

<p align="center">
  Machine Learning | Deep Learning | AIS | PSO | Agricultural Intelligence
</p>

<p align="center">
  If you find this project useful, consider giving the repository a star.
</p>
