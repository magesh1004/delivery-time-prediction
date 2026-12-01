# Delivery Time Prediction using Linear Regression

## Project Overview
This project predicts food delivery time based on delivery distance and other factors using Machine Learning.

Two regression approaches are explored:

1. **Simple Linear Regression:** Predicts delivery time using distance in kilometres.
2. **Multiple Linear Regression:** Predicts delivery time using distance, traffic level, and rainy conditions.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Dataset Description

### Dataset 1: Simple Linear Regression
- `distance_km`: Delivery distance in kilometres.
- `delivery_time_min`: Delivery time in minutes.

### Dataset 2: Multiple Linear Regression
- `distance_km`: Delivery distance in kilometres.
- `trafic_lavel`: Traffic level (numerically encoded).
- `raining`: Rain condition (0 or 1).
- `delivery_time_min`: Delivery time in minutes.

## Machine Learning Workflow
1. Data loading
2. Data exploration
3. Data visualization
4. Data preprocessing
5. Model training
6. Prediction
7. Model evaluation

## How to Run

1. Clone this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Open Jupyter Notebook.
4. Run the notebooks in order.

## Project Purpose
This project was developed for learning and practicing the fundamentals of Linear Regression and Multiple Linear Regression.

**Note:** The datasets contain synthetic sample data created for educational purposes. Model performance should not be interpreted as real-world delivery accuracy.