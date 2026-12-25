# Machine Learning for Lithium-Ion Conductivity Prediction
# Project Overview

Aim of the project is to develop a machine learning model capable of predicting the ionic conductivity of solid-state lithium-ion electrolyte materials using their chemical composition and measurement temperature 

The project will investigate different machine learning algos, compare their predictive performance and develop a tool that is capable of estimating conductivity for new material compositions

## Coding Roadmap (general path for myself to follow throughout the project)

### 1-project setup and data
- setup Python environment and neccessary libraries
- import and inspect the lithium-ion conductivity dataset
- understand dataset structure the columns and material compositions
- investigate the no. of measurements, unique compositions and temperature ranges

### 2-data cleaning and preparation
- identify and investigate missing values and duplicate records where needed
- check consistency of conductivity measurements and their units
- validate chemical fomrulas and numerical values
- investigate distribution and scale of the target variable
- prepare a clean daatset for modelling

### 3-train/test split (dont want data leakage!!!)
- identify and select seperate datasets for model training, validation and independent testing 
- use one dataset to train the machine learning models and separate datasets to evaluate their performance on unseen data
- check for overlapping compositions or duplicate experimental measurements between datasets to minimise data leakage
- ensure that data preprocessing and feature engineering are fitted using training data only, before being applied to validation and test datasets
- assess how well the trained models generalise to measurements from independent data sources

### 4-feature engineering
- convert chemical compositions into numerical features using Matminer 
- generate eleental descriptors using composition-based feature generators
- calculate stoichiometric features, including lithium fraction
- incorporate measurement temperature as a model input
- construct a numerical feature matrix for ML

### 5-exploratory data analysis 
- investigate the distribution of ionic conductivity
- examine relationships between temperature and conductivity
- compare conductivity across different material families
- investigate correlations between composition features and conductivity
- visualise important patterns and potential relationships

### 6–model development
- establish a baseline prediction model
- develop and train linear regression models
- investigate nonlinear models, including Support Vector Regression
- develop ensemble models, including Random Forest and Gradient Boosting
- compare initial model performance

### 7-hyperparameter optimisation and evaluation
- select the most promising machine-learning algorithms
- optimise model hyperparameters using cross-validation
- compare tuned model performance
- evaluate the selected model on the untouched test set
- assess performance using MAE, RMSE and R²
- analyse prediction errors and model limitations

### 8–prediction tool and practical assessment
- Save the final trained model and preprocessing pipeline
- Develop a system for accepting new chemical compositions and temperatures
- Generate numerical composition features for new materials
- Predict lithium-ion conductivity using the trained model
- Assess the practical usefulness and limitations of the prediction tool