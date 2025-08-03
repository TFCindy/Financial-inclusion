# Financial Inclusion in Africa: Data Analysis & Power BI Dashboard

## Overview
This project analyzes financial inclusion in Sub-Saharan Africa and MENA using the Global Findex dataset. The workflow includes data cleaning, exploratory data analysis (EDA), machine learning modeling, clustering, and preparation of Power BI-ready exports. The goal is to uncover patterns in financial access, highlight key demographic and financial indicators, and provide actionable insights for visualization and reporting.

## Key Features
- Data cleaning and preprocessing (missing values, outliers, encoding)
- Exploratory Data Analysis (EDA) with descriptive statistics and visualizations
- Machine learning (Decision Tree) and clustering (KMeans) to identify patterns
- Export of cleaned and decoded data for Power BI
- Modular, well-documented Jupyter notebook with step-by-step explanations

## Getting Started
1. **Clone the repository**
   ```bash
   git clone <https://github.com/TFCindy/Financial-inclusion.git>
   ```
2. **Install dependencies**
   - Python 3.8+
   - Install required packages:
     ```bash
     pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
     ```
3. **Run the notebook**
   - Open `Final(1).ipynb` in Jupyter Notebook or VS Code.
   - Follow the step-by-step workflow and run each cell in order.

## Power BI Dashboard
- Exported Excel files (`cleaned_data.xlsx`, `cleanedd_data.xlsx`) can be imported into Power BI for visualization.
- A sample dashboard can include:
  - Account ownership distribution
  - Mobile ownership vs. account ownership
  - Payment methods distribution
  - Correlation heatmap

## Example Visualizations

![Account Ownership Bar Chart](screenshots/account_ownership.png)
![Mobile vs Account Ownership](screenshots/mobile_vs_account.png)
![Payment Methods Distribution](screenshots/payment_methods.png)
![Correlation Heatmap](screenshots/correlation_heatmap.png)

## Project Structure
```
├── Untitled42 (1).ipynb         # Main analysis notebook
├── cleaned_data.xlsx            # Cleaned data for Power BI
├── cleanedd_data.xlsx           # Decoded data for Power BI
├── screenshots/                 # Folder for PPT/README images
└── README.md                    # Project documentation
```

## Instructions for Screenshots
- Run the notebook cells that generate key plots.
- Save each plot as a PNG (e.g., `plt.savefig('screenshots/account_ownership.png')`).
- Place images in the `screenshots/` folder for easy reference in the README and presentations.

## License
MIT License

## Author
MUNEZERO Cindy
