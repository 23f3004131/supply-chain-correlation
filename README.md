# Supply Chain Analytics: Correlation Matrix Visualization

## Contact Information
**Email:** 23f3004131@ds.study.iitm.ac.in

## Project Overview
This project provides a comprehensive correlation analysis and visualization of supply chain metrics for OptimalFlow Logistics. The analysis examines relationships between key supply chain variables from 53 procurement transactions.

## Dataset Metrics
The analysis includes the following supply chain metrics:
- **Supplier_Lead_Time**: Days from order placement to delivery
- **Inventory_Levels**: Current stock quantities (units)
- **Order_Frequency**: Number of orders placed per month
- **Delivery_Performance**: On-time delivery rate (%)
- **Cost_Per_Unit**: Unit cost in dollars ($)

## Repository Contents
- `README.md` - Project documentation and contact information
- `correlation.csv` - Correlation matrix values exported from Excel analysis
- `heatmap.png` - Visual heatmap representation with Red-White-Green color scale
- `q-excel-correlation-heatmap.xlsx` - Excel workbook with supply chain data and analysis
- `process_correlation.py` - Python script for generating correlation analysis

## Key Findings
The correlation analysis reveals important relationships between supply chain variables:
- Strong positive correlation between Supplier Lead Time and Cost Per Unit
- Strong negative correlation between Order Frequency and Delivery Performance
- Moderate positive correlation between Inventory Levels and Supplier Lead Time

## Tools Used
- Microsoft Excel with Data Analysis ToolPak
- Python (pandas, numpy, matplotlib, seaborn) for data processing
- Conditional formatting for heatmap visualization

## Analysis Methodology
1. Data imported into Excel with 53 transactions across 5 metrics
2. Correlation matrix generated using Excel's Data Analysis ToolPak
3. Conditional formatting applied with Red-White-Green color scale
4. Results exported to CSV and visualized as heatmap image

---
*Generated for OptimalFlow Logistics Supply Chain Optimization Project*
