# Real_State_Vauation
This project analyzes a real estate valuation dataset to predict property prices based on various features. The analysis includes data exploration, variable selection, model training using Linear Regression (Ordinary Least Squares, Lasso, and Ridge), and Polynomial Regression.
Dataset
The dataset used in this project is the Real Estate Valuation Data Set from the UCI Machine Learning Repository. It contains historical market information on real estate valuation in Sindian District, New Taipei City, Taiwan.

Source: https://archive.ics.uci.edu/dataset/477/real+estate+valuation+data+set

Owner : 
Camilo Velasco
Bradley Ocampo

Variables
X1: Transaction date (year)
X2: House age (unit: year)
X3: Distance to the nearest MRT station (unit: meter)
X4: Number of convenience stores nearby (integer)
X5: Geographic coordinate, latitude (unit: degree)
X6: Geographic coordinate, longitude (unit: degree)
Y: House price of unit area (unit: 10000 New Taiwan Dollar/Ping)
Project Structure
The notebook covers the following steps:

Data Exploration:
Loading and inspecting the dataset.
Descriptive statistics and data types.
Correlation analysis using a heatmap.
Outlier identification using box plots and IQR method.
Visualization of relationships between variables using scatter plots.
Distribution of the target variable (Price).
Geospatial visualization of price, distance to MRT, and house age.
Variable Selection:
Identification of independent variables with significant correlation to the target variable (Price).
Creation of NumPy arrays for selected variables.
Data Splitting:
Splitting the data into training and testing sets (70% training, 30% testing).
Linear Regression (Ordinary Least Squares):
Implementation using the Normal Equation.
Training a Linear Regression model using scikit-learn.
Making predictions on the test set.
Evaluating the model using Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R-squared.
Comparison of training and testing metrics to check for overfitting.
Regularization (Lasso and Ridge):
Training Lasso and Ridge regression models.
Evaluating their performance using the same metrics.
Comparison of training and testing metrics for both models.
Polynomial Regression:
Implementing Polynomial Regression with degree 2.
Training the polynomial model.
Evaluating its performance using MSE, RMSE, and R-squared.
Comparison of training and testing metrics to check for overfitting.
Gradient Descent Example:
A simple example demonstrating the concept of Gradient Descent for a linear model.
Conclusions:
Discussion on the possibility and presence of overfitting in linear regression.
Analysis of outliers and their impact on the model.
Explanation of data scaling (normalization) and its necessity.
Comparison of Gradient Descent and Normal Equation scenarios.
Setup and Usage
Clone the repository.
Ensure you have Python and the necessary libraries installed (pandas, numpy, seaborn, matplotlib, scikit-learn).
Download the dataset from the provided UCI link and place it in the specified path (/content/drive/MyDrive/Colab Notebooks/Datasets/Real estate valuation data set.xlsx) or update the path in the notebook.
Run the Jupyter Notebook or Google Colab notebook cells sequentially to reproduce the analysis.
Results
The notebook presents the evaluation metrics for each model (Linear Regression, Lasso, Ridge, and Polynomial Regression) on both the training and testing sets, allowing for a comparison of their performance and generalization capabilities.

Contributing
Feel free to fork the repository and contribute to the project.

License
[Specify your license here, e.g., MIT License]
