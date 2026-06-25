# Regression

## Project overview
This project goal is to analyse the Red Wine Quality dataset and identify which variables influence perceived wine quality the most by fitting a statistical model. This is a explanatory model analysis and not a predictive model. 

## Files included
- 'red_wine_quality_analysis.ipynb' - main Jupyter notebooks with complete analysis for dataset
- 'README_regression.md' - this file with project instructions
- 'winequality-red.csv' - dataset

## Getting Started

### Step 1: (optional but recommended) Create virtual environment:
    python -m venv venv

Once created, you need to activate it:

    source venv/bin/activate  # for macOS / Linux
    venv\Scripts\activate     # for Windows

You should now see somehting like this in your terminal: (venv) your-username@your-computer:~/project-directory$

Any Python packages installed now will only be available inside this environment, keeping the project dependencies isolated.

### Step 2: Install Required Packages:

1. Jupyter
2. ipykernel
3. Numpy
4. Pandas
5. Matplotlib
6. Seaborn

For Jupyter notebook:

### Step 3: Register the venv as a Jupyter kernel:
    python -m ipykernel install --user --name regression_venv --display-name "Python (regressionvenv)"

This makes your venv visible to Jupyter & VS Code so the notebook uses the correct environment.

### Step 4: Open the Notebooks
- Navigate to `red_wine_quality_analysis.ipynb` (or another notebook avaialable in the repository) in the Jupyter interface

### Step 5: Select the kernel in VS Code
### Step 6: Run the Analysis

You can run all cells at once by clicking on 'Run All' in the notebook menu bar at the top. 

## Notebook Structure

The notebook is organised into the following setions:

1. **Goal** - outlines objectives of the modelling
2. **About the dataset** - information on the dataset structure
3. **Import Required Libraries** - import necessary packages for data analysis
4. **Data Loading and Inspecting** - load and read the csv file 
5. **Hypotheses** - Hypotheses made for the dataset
6. **Data Holdout split** - split 20% of the dataset for later verifying the fit of the model 
7. **Exploratory Data Analysis** - analysis and visuations to show any relationships between variables
8. **Variable Selection and Transformation** - selection of variables for the model, their transformations where relevant
9. **Model** - model fitting for the training dataset
10. **Residual Analysis** 
11. **Hypotheses Answers** - confirmations on hyptheses answers based on model data
12. **Holdout data analysis** - verificaiton how well the fitted model works on unseen data
13. **Suggestions for Improvement**