# 🚗 Car Price Prediction ML Project

## Project Overview

This is a machine learning project that predicts the selling price of used cars based on various features like present price, fuel type, transmission type, number of owners, and kilometers driven. It's a regression-based project where we analyze car data, clean it, and train models to make accurate price predictions.

## Objective of the Project

The main goal is to build a machine learning model that can predict the selling price of a used car given its features. This helps in:
- Understanding which factors affect car prices the most
- Making informed decisions about car valuations
- Learning the complete ML workflow from data to predictions

## Technologies Used

- **Python** - Programming language
- **Jupyter Notebook** - For interactive coding and analysis
- **Git** - Version control (optional)

## Libraries Used

Here are the main Python libraries used in this project:

```
pandas      - Data manipulation and analysis
numpy       - Numerical computations
matplotlib  - Creating visualizations
seaborn     - Statistical data visualization
scikit-learn - Machine learning models and tools
```

## Dataset Information

**Dataset:** car data.csv

**Features in the dataset:**
- `Car_Name` - Name of the car model
- `Year` - Manufacturing year
- `Selling_Price` - Target variable (price in Lakhs)
- `Present_Price` - Current market price in Lakhs
- `Driven_kms` - Total kilometers driven
- `Fuel_Type` - Type of fuel (Petrol, Diesel, CNG)
- `Selling_type` - Type of sale (Dealer, Individual)
- `Transmission` - Type of transmission (Manual, Automatic)
- `Owner` - Number of previous owners

**Dataset Size:** Around 301 records with 9 columns

## Workflow / Steps Performed

### 1. **Import Libraries**
Loaded all necessary Python libraries for data analysis, visualization, and machine learning.

### 2. **Load Dataset**
Read the CSV file and checked the basic shape and structure of the data.

### 3. **Basic Dataset Information**
- Examined column names and data types
- Checked for missing values
- Looked at unique values in categorical columns

### 4. **Data Cleaning**
- Removed duplicate rows
- Checked for missing values (there were none)
- Analyzed the range of numerical features
- Verified data quality

### 5. **Exploratory Data Analysis (EDA)**
Created visualizations to understand the data:
- **Histogram** - Distribution of selling prices
- **Scatterplot** - Relationship between present price and selling price (by fuel type)
- **Boxplot** - Selling price distribution across different transmission types
- **Summary Statistics** - Mean, median, std dev, etc.

### 6. **Feature Engineering**
- Created a new feature `Car_Age` by subtracting the year from 2020
- Removed `Car_Name` (not useful for prediction)
- Removed `Year` (since we already have Car_Age)

### 7. **Encoding Categorical Features**
Used one-hot encoding to convert categorical variables into numerical format:
- Fuel_Type → Fuel_Type_Diesel, Fuel_Type_Petrol
- Selling_type → Selling_type_Individual
- Transmission → Transmission_Manual

### 8. **Train-Test Split**
Split the data into:
- **Training set:** 80% of data (used to train the models)
- **Testing set:** 20% of data (used to evaluate the models)

### 9. **Model Training**
Trained two different machine learning models:
- **Linear Regression** - A simple model that assumes a linear relationship
- **Random Forest** - An ensemble model that handles non-linear patterns better

### 10. **Model Evaluation**
Evaluated both models using three metrics (explained below).

### 11. **Feature Importance**
Analyzed which features had the most impact on price predictions using the Random Forest model. Created a bar chart to visualize this.

### 12. **Prediction on New Data**
Made predictions on a sample input to show how the models work with new, unseen data.

## Models Used

### 1. Linear Regression
- Simple model that learns a linear relationship between features and price
- Fast to train
- Works well for simpler datasets

### 2. Random Forest Regressor
- Ensemble model that combines multiple decision trees
- Can capture non-linear patterns
- Generally performs better on complex data
- Used 100 trees for training

## Evaluation Metrics

We used three metrics to evaluate how well our models perform:

### 1. **Mean Absolute Error (MAE)**
- Average of the absolute differences between predicted and actual prices
- Easier to interpret (in same units as target)
- Formula: `MAE = (1/n) × Σ|actual - predicted|`

### 2. **Root Mean Squared Error (RMSE)**
- Square root of average squared differences
- Penalizes larger errors more heavily
- Useful for understanding typical prediction error

### 3. **R² Score**
- Measures how well the model explains the variance in the data
- Ranges from 0 to 1 (1 is perfect prediction)
- Formula: `R² = 1 - (SS_res / SS_tot)`

## Key Insights

- **Present Price is the strongest predictor** - The current market price of the car is the most important factor in determining its selling price
- **Car Age matters** - Older cars tend to have lower selling prices
- **Fuel Type affects price** - Different fuel types have different price ranges
- **Random Forest generally outperforms Linear Regression** - This suggests there are non-linear relationships in the data
- **Missing features** - Adding more features like mileage per year, service history, condition grade, etc., could improve predictions


### Prerequisites
Python 

### Step 1: Install Required Libraries
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Step 2: Prepare the Dataset
- Place the `car data.csv` file in the same directory as the notebook

### Step 3: Run the Notebook
- Open `Car_Price_Prediction.ipynb` in Jupyter Notebook
- Run the cells one by one, or use "Run All" to execute the entire notebook
- View outputs, visualizations, and model predictions

```bash
jupyter notebook Car_Price_Prediction.ipynb
```

### Step 4: View Results
- Model evaluation metrics will be printed
- Visualizations will be displayed
- Predictions on new data will show estimated car prices

## Project Structure

```
Car-Price-Prediction-ML/
│
├── car data.csv                  # Dataset (input)
├── Car_Price_Prediction.ipynb    # Main notebook with all code
├── README.md                     # This file
│
```


## Conclusion

This project demonstrates the end-to-end machine learning workflow:
-  Data loading and cleaning
-  Exploratory data analysis
-  Feature engineering and encoding
-  Model training and evaluation
-  Making predictions on new data

The Random Forest model showed better performance than Linear Regression, suggesting that car price prediction involves complex, non-linear relationships. With more data and features, we could build even more accurate models.

This is a practical example of how machine learning can be applied to real-world problems like price prediction. It covers all the important steps that any ML project should follow!

---

**Author:** Shivani (Internship Project)  
**Date:** May 2026  
**Dataset:** Used Car Sales Data
