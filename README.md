# Power Plant Energy Output Prediction

A machine learning project that predicts electrical energy output from combined cycle power plants using environmental and operational parameters. This project demonstrates regression analysis techniques and energy forecasting for industrial applications.

## ⚡ Project Overview

This project addresses a critical industrial challenge: predicting electrical energy output from combined cycle power plants to optimize energy production and resource allocation. Using ambient temperature, pressure, humidity, and exhaust vacuum measurements, we build regression models to forecast power generation, enabling efficient energy management and operational planning.

## 📊 Dataset

- **Source**: Combined Cycle Power Plant Data Set (UCI Machine Learning Repository)
- **Samples**: 9,568 hourly measurements
- **Features**: 4 environmental/operational parameters
- **Target**: Net hourly electrical energy output (PE) in MW
- **Data Quality**: Complete dataset with continuous measurements

### Operational Parameters
- **AT (Ambient Temperature)**: Temperature in the ambient air (°C)
- **AP (Ambient Pressure)**: Ambient pressure in the atmosphere (mbar)
- **RH (Relative Humidity)**: Relative humidity in the air (%)
- **V (Exhaust Vacuum)**: Exhaust vacuum in the turbine (cm Hg)

## 🛠️ Technical Approach

### Data Preprocessing
- **Exploratory Data Analysis**: Statistical analysis of operational parameters
- **Data Visualization**: Distribution plots and correlation analysis
- **Feature Engineering**: Polynomial features and interaction terms
- **Train-Test Split**: Temporal split for realistic evaluation

### Machine Learning Models

1. **Linear Regression**
   - **Ordinary Least Squares (OLS)**: Baseline regression model
   - **Statistical Analysis**: Significance testing and confidence intervals
   - **Residual Analysis**: Model diagnostics and assumption validation
   - **Feature Selection**: Stepwise regression and variable importance

2. **K-Nearest Neighbors Regression**
   - **Distance Metrics**: Euclidean distance for similarity measurement
   - **K Selection**: Cross-validation for optimal neighbor count
   - **Weighted Prediction**: Distance-weighted energy output prediction
   - **Hyperparameter Tuning**: Grid search for optimal parameters

3. **Advanced Techniques**
   - **Polynomial Features**: Non-linear relationship modeling
   - **Feature Scaling**: MinMax scaling for optimal performance
   - **Cross-Validation**: Robust performance estimation
   - **Model Comparison**: Multiple algorithms for best results

### Model Evaluation
- **Mean Squared Error (MSE)**: Primary regression metric
- **R-squared**: Explained variance measurement
- **Residual Analysis**: Model assumption validation
- **Cross-Validation**: Robust performance estimation

## 📈 Key Insights

### Regression Performance
- **High Accuracy**: Reliable prediction of energy output
- **Feature Importance**: Temperature shows strongest correlation with output
- **Non-linear Relationships**: Polynomial features improve performance
- **Operational Insights**: Environmental conditions significantly impact generation

### Industrial Applications
- **Energy Forecasting**: Predicting power plant output
- **Operational Optimization**: Optimizing plant efficiency
- **Resource Planning**: Planning fuel and maintenance schedules
- **Economic Analysis**: Revenue forecasting and cost optimization

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/power-plant-prediction.git
cd power-plant-prediction
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the analysis:
```bash
jupyter notebook notebooks/power_plant_analysis.ipynb
```

## 📁 Project Structure

```
power-plant-prediction/
├── data/
│   └── CCPP/
│       ├── Folds5x2_pp.xlsx       # Main dataset
│       ├── Folds5x2_pp.ods        # OpenDocument format
│       └── Readme.txt             # Dataset description
├── notebooks/
│   └── power_plant_analysis.ipynb    # Complete analysis notebook
├── src/                         # Source code modules
├── results/                     # Generated plots and results
├── requirements.txt             # Python dependencies
└── README.md                   # This file
```

## 🔍 Methodology Highlights

1. **Regression Analysis**: Multiple regression techniques for energy prediction
2. **Feature Engineering**: Polynomial features for non-linear relationships
3. **Statistical Modeling**: OLS with significance testing
4. **Cross-Validation**: Robust model evaluation
5. **Industrial Application**: Real-world energy forecasting

## 📊 Results Summary

### Model Performance
- **High R-squared**: Strong explanatory power for energy output
- **Low MSE**: Accurate prediction of power generation
- **Feature Analysis**: Temperature most predictive parameter
- **Cross-Validation**: Robust performance across different samples

### Technical Achievements
- **Multiple Algorithms**: Linear regression and KNN comparison
- **Feature Engineering**: Polynomial features for non-linearity
- **Statistical Analysis**: Comprehensive model diagnostics
- **Industrial Relevance**: Practical energy forecasting application

## 🎯 Applications

- **Energy Management**: Predicting power plant output
- **Operational Planning**: Optimizing plant efficiency
- **Economic Forecasting**: Revenue and cost prediction
- **Environmental Impact**: Understanding efficiency factors

## 👨‍💻 Author

**Joshua Payapulli**
- GitHub: [@Payapulli](https://github.com/Payapulli)
- USC ID: 3751786221

## 📚 References

- UCI Machine Learning Repository: Combined Cycle Power Plant Data Set
- Scikit-learn Documentation: Regression Analysis
- Energy Engineering: Power Plant Optimization
- Statistical Modeling: Industrial Applications
