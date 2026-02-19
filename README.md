# Retail Sales Analytics & Market Basket Analysis

This repository contains a complete end-to-end Retail Analytics project designed to transform raw transaction data into actionable business intelligence.

## ✅ Key Features
* **Data Engineering:** Data cleaning, transformation, and Star Schema implementation.
* **Customer Segmentation:** RFM (Recency, Frequency, Monetary) analysis to categorize customer behavior.
* **Market Basket Analysis:** Utilizing the **FP-Growth** algorithm to identify cross-selling opportunities.
* **Business Intelligence:** Interactive Power BI dashboard for executive-level insights.
* **Workflow Automation:** Python-based pipeline scheduled for weekly data refreshes.

---

## 📁 Repository Structure

```text
Retail-Sales-Analytics-Market-Basket-Analysis/
│
├── code/
│   ├── rfm_marketbasket_pipeline.py    # Automation script
│   └── Retail_Analytics.ipynb         # Exploratory Data Analysis
│
├── data/
│   ├── retail_sales.csv               # Raw data
│   └── cleaned_retail_sales.csv       # Processed data
│
├── outputs/
│   ├── rfm_customer_segments.csv      # Segmented customer list
│   ├── powerbi_final_sales_data.csv   # Dashboard source
│   └── market_basket_strong_rules.csv # Association rules
│
├── powerbi/
│   ├── Retail_Dashboard.pbix          # Power BI file
│   └── Retail_Dashboard.pdf           # Dashboard preview
│
└── README.md

```

🧠 Project Overview<br>
📊 Customer Behavior (RFM)<br>
The project segments customers into groups such as Champions, Loyal, At Risk, and Lost based on their purchasing patterns. This allows for targeted marketing strategies.<br>
🛍 Market Basket
AssociationBy extracting association rules, we identify which product categories are frequently purchased together. This helps in optimizing shelf placement and "Frequently Bought Together" recommendations.
📈 Power BI DashboardThe interactive dashboard tracks:<br>
KPIs: Total Revenue, Transaction Volume, and Unique Customers.<br>
Segmentation: Revenue contribution by customer segment.<br>
Trends: <br>
Monthly sales growth and seasonal patterns.<br>
Product Performance: Top-selling items and preferred payment methods.<br>
🛠 How to Run1. 
Install Dependencies
Ensure you have Python installed, 
then run:
``` bash
pip install pandas numpy mlxtend
```
2. Run the Analytics PipelineExecute the Python script to process the raw data and update the analysis:
```Bash
python code/rfm_marketbasket_pipeline.py
```
4. Update the DashboardOpen powerbi/Retail_Dashboard.pbix in Power BI Desktop.
Click Refresh to import the newly generated CSVs from the outputs/ folder.<br>
📊 Data Outputs ReferenceFileDescriptionrfm_customer_segments.csvRFM scores and designated segment labels.powerbi_final_sales_data.csvTransformed dataset optimized for BI tools.market_basket_strong_rules.csvRules with Support, Confidence, and Lift metrics.<br>
⚙️ AutomationThe pipeline is designed for weekly execution. On Windows, this is managed via Task Scheduler, pointing to the rfm_marketbasket_pipeline.py script to ensure the dashboard reflects the most recent transactions.
<br>👨‍💻 AuthorVenkatesh P MCA Student & Data Enthusiast <br>
### Next Steps
Once you've run the command above, you can verify it by typing `cat README.md` or simply push it to your repository:

``` bash
git add README.md
git commit -m "docs: add professional README"
git push

```
