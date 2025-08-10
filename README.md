# Gold Prices EDA & Visualization 💰📊

## 📌 Project Overview
This project performs **Exploratory Data Analysis (EDA)** on gold prices data, including:
- Data cleaning & preprocessing
- Missing value analysis
- Outlier detection
- Correlation analysis
- Time-series visualization
- Seasonal decomposition

The dataset used is: **`Gold_Prices.csv`**

---

## 📂 Project Structure
```
├── data/
│   └── Gold_Prices.csv                     # Dataset
├── visuals/
│   ├── missing_data_heatmap.png             # Missing values heatmap
│   ├── local_outliers.png                   # Outliers in local gold prices
│   ├── global_outliers.png                  # Outliers in global gold prices
│   ├── Correlation Matrix.png               # Correlation matrix
│   ├── Distribution of Gold Prices.png      # Price distributions
│   ├── Sell Trends for Different Karats.png # Local gold price trends
│   ├── Gold Global Price Trends for Different Karats.png # Global gold price trends
│   └── 24K Price for local , global.png     # Local vs global 24K prices
├── notebooks/
│   └── gold_prices_analysis.ipynb           # Main analysis notebook
├── README.md                                # Project description and instructions
└── requirements.txt                         # Python dependencies
```

---

## 🔍 Key Steps in the Analysis
1. **Data Loading & Inspection**  
   - Load CSV data into Pandas DataFrame  
   - Check data types, null values, and basic statistics

2. **Missing Data Analysis**  
   - Visualize missing values with a heatmap  
   - Drop columns with > 50% missing values  
   - Forward fill for remaining nulls

3. **Outlier Detection**  
   - Identify outliers using IQR  
   - Replace with median values

4. **Exploratory Visualizations**
   - Boxplots for local & global prices  
   - Correlation matrix for numeric features  
   - Price distribution histograms  
   - Time-series trends for different gold karats

---

## 📊 Results & Visualizations

### Missing Data Heatmap
<img src="visuals/missing_data_heatmap.png" width="600">

### Outliers
<p float="left">
  <img src="visuals/local_outliers.png" width="400">
  <img src="visuals/global_outliers.png" width="400">
</p>

### Correlation Matrix
<img src="visuals/Correlation%20Matrix.png" width="600">

### Price Distributions
<img src="visuals/Distribution%20of%20Gold%20Prices.png" width="600">

### Local vs Global Trends
<p float="left">
  <img src="visuals/Sell%20Trends%20for%20Different%20Karats.png" width="400">
  <img src="visuals/Gold%20Global%20Price%20Trends%20for%20Different%20Karats.png" width="400">
</p>

### Local vs Global 24K Prices
<img src="visuals/24K%20Price%20for%20local%20%2C%20global.png" width="600">

---

## 📈 Insights
- Significant correlation between different karat prices.
- Local and global 24K prices follow similar trends with slight deviations.
- Missing data in some features required removal or forward-filling.
- Outliers detected in both local and global price datasets.

---

## 💡 Future Work
- Add predictive modeling for price forecasting  
- Integrate macroeconomic indicators for deeper analysis  
- Automate report generation with interactive dashboards

---

## ⚙️ Requirements
Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn statsmodels
```

---

## 🏃‍♂️ How to Run
```bash
# Clone repository
git clone https://github.com/USERNAME/gold-prices-eda.git

# Navigate to folder
cd gold-prices-eda

# Run Jupyter Notebook
jupyter notebook
```

---

## 👤 Author
**Name:** Your Name  
**Email:** your.email@example.com  
**GitHub:** [Your GitHub Profile](https://github.com/USERNAME)  
**LinkedIn:** [Your LinkedIn Profile](https://linkedin.com/in/USERNAME)
