# Lithium-Ion Conductivity Prediction Using Machine Learning

## Project Overview
Solid-state electrolytes are an important area of research in the development of next-generation lithium-ion batteries for various reasons such asl enhancing their safety, increasing energy density as well as expanding operating temperature range and lifespan. However, predicting their ionic conductivity can be challenging because of the influence of material composition, temperature and underlying chemical properties.

This project explores how machine learning can be used to predict the lithium-ion conductivity of solid-state electrolyte materials using their chemical composition and experimental conditions.

The aim is to develop, train and evaluate different machine learning models to investigate how accurately conductivity can be predicted from available material data.

## Project Objectives
- investigate and prepare datasets containing experimental lithium-ion conductivity measurements
- clean and process the data to make it suitable for machine learning
- extract meaningful numerical features from material compositions
- explore relationships between material properties, temperature and ionic conductivity
- train and compare different machine learning regression models
- optimise model performance and evaluate predictions using appropriate metrics
- develop a tool capable of predicting conductivity for new material compositions

## Methodology
The project will follow 8 main stages:

1. **Dataset Inspection** – identify and investigate suitable datasets, understanding their structure, measurements and available material properties

2. **Data Cleaning** – handle missing values, duplicates and inconsistencies to ensure the data is suitable for modelling

3. **Dataset Separation and Prevention of Data Leakage** – use separate datasets for training, validation and independent testing. Check for overlapping compositions, duplicate measurements and shared records to minimise data leakage and evaluate how well the models generalise to unseen experimental data

4. **Feature Engineering** – convert chemical compositions and experimental conditions into numerical features, including relevant compositional descriptors and temperature

5. **Exploratory Data Analysis** – investigate distributions, correlations and patterns in the data to better understand the factors influencing ionic conductivity

6. **Model Development** – train and compare different regression algorithms to identify suitable approaches for predicting conductivity

7. **Optimisation and Evaluation** – tune model parameters and assess performance using metrics such as MAE, RMSE and R², with particular attention to performance on independent test data

8. **Prediction Tool** – develop a tool capable of generating conductivity predictions for new material compositions and temperatures

## Technologies and Libraries
**Development Environment**
- **Jupyter Notebook** – development, experimentation and documentation
- **VS Code** – project development and version control through Git and GitHub

**Data Processing and Visualisation**
- **Pandas & NumPy** – data manipulation, cleaning and numerical calculations
- **Matplotlib & Seaborn** – data visualisation and exploratory analysis

**Machine Learning and Modelling**
- **Scikit-learn** – regression models, including Linear Regression, Random Forest, Extra Trees and Support Vector Regression, alongside model evaluation and optimisation
- **XGBoost** – gradient-boosted decision tree models
- **TensorFlow / Keras** – development and training of neural network models

**Materials Science and Feature Engineering**
- **Matminer / Pymatgen** – chemical composition processing and generation of material descriptors

additional libraries may be introduced as the project develops!

## Repository Structure
The repository will be organised into separate notebooks for each stage of the project, alongside datasets, trained models and results

## Project Status
Currently setting up the project and preparing the datasets for inspection. The data preparation, feature engineering and modelling stages will follow as the project develops