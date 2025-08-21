# 🛒 Retail Data Pipeline

## 📌 Project Overview
This project builds a **Retail Data Pipeline** using **Python & Pandas**.  
The goal is to extract, transform, clean, and load sales data into structured outputs that can be analyzed for **business insights** such as **average weekly sales per month**.  

## 📂 Dataset
The dataset includes retail sales information such as:
- `Date` – sales date  
- `Weekly_Sales` – store-level weekly sales  
- `Temperature`, `Fuel_Price`, `MarkDown` variables – store environment indicators  
- `Store`, `Dept`, `Size`, `Type` – store metadata  

> Data is cleaned and filtered (removing irrelevant columns, handling missing values, filtering based on sales threshold).

## ⚙️ Pipeline Steps
1. **Extract**  
   - Load raw sales data and external data (`.csv` & `.parquet` files).  
   - Merge datasets on `index`.  

2. **Transform**  
   - Handle missing values with `mean()`.  
   - Filter rows with `Weekly_Sales > 10,000`.  
   - Convert `Date` column to datetime format (`%Y-%m-%d`).  
   - Extract `Month` using `.dt.month`.  
   - Drop unnecessary columns (`Temperature`, `Fuel_Price`, `MarkDown1-5`, `Type`, `Size`, `Date`, etc.).  

3. **Aggregate**  
   - Group by `Month` and calculate average sales.  
   - Rename `Weekly_Sales` → `Avg_Sales`.  

4. **Load**  
   - Save processed data to **Output folder** as:  
     - `clean_data.csv` → Cleaned data.  
     - `agg_data.csv` → Aggregated monthly sales data.  

5. **Validate**  
   - Check that output files are successfully created in the target folder.  

## 📊 Results
- Generated clean and aggregated datasets.  
- Produced insights on **average monthly sales**.  
- Identified sales trends around **holiday months**.  

## 📁 Project Structure
```
RetailPipeline/
│── RetailPipeline.ipynb    # Jupyter Notebook with full ETL pipeline
│── data/                   # Raw input data (CSV, Parquet)
│── output/                 # Output cleaned & aggregated CSVs
│── README.md               # Project documentation
```

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/RetailPipeline.git
   cd RetailPipeline
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the pipeline in Jupyter Notebook or VS Code:
   ```bash
   jupyter notebook RetailPipeline.ipynb
   ```
4. Check the `output/` folder for generated CSVs.  

## 🛠️ Requirements
- Python 3.8+  
- Pandas  
- NumPy  
- Jupyter Notebook  

Install using:
```bash
pip install pandas numpy jupyter
```

## 📈 Future Enhancements
- Automate pipeline using **Airflow** or **Prefect**.  
- Store outputs in a **SQL database** instead of CSV.  
- Build **Power BI / Tableau dashboard** on top of the aggregated data.  
