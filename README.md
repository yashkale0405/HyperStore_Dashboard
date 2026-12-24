# HyperStore_Dashboard
End-to-end Power BI analytics project using the HyperStore dataset. Includes data cleaning and 3 interactive dashboards: Sales Overview, Category &amp; Sub-Category Analysis, and Regional &amp; Country Performance.
# 1. Project Objective
The objective of this project is to analyze product sales, costs, revenue, and profitability across different countries, regions, product categories, and customer segments. Using Power BI, the data will be visualized through interactive dashboards to identify top-performing products, compare regional performance, evaluate delivery timelines, and identify products generating low or negative profit. The analysis will help understand sales performance, cost distribution, and business profitability.

# 2. Data Description
The dataset contains product-level sales and delivery information, including product details, customer segments, categories, geographical regions, shipping and delivery dates, pricing, units sold, total costs, revenue, and net profit.

The dataset consists of the following 15 columns:

| Column Name | Description |
| :--- | :--- |
| **Product Id** | Unique identifier assigned to each product record. |
| **Product Name** | Name of the product being sold. |
| **Segment** | Customer segment, such as Consumer or Corporate. |
| **Category** | Main product category, such as Furniture, Office Supplies, or Technology. |
| **Sub-Category** | Specific product group within a category. |
| **Region** | Geographical region where the product is sold. |
| **Country** | Country associated with the product sale. |
| **Shipping Date** | Date when the product was shipped. |
| **Delivery Date** | Date when the product was delivered. |
| **Unit Price** | Selling price of one unit of a product. |
| **Unit Cost** | Cost of one unit of a product. |
| **Units Sold** | Total number of units sold. |
| **Net Cost** | Total cost associated with the units sold. |
| **Revenue** | Total revenue generated from product sales. |
| **Net Profit** | Profit earned after subtracting the net cost from revenue. |

# 3. Data Preprocessing
The following preprocessing steps were identified for preparing the dataset for analysis in Power BI:

Removed Unnecessary Rows: Removed the extra rows containing 0 values that appeared before the column headers.

Updated Column Headers: After removing the unnecessary rows containing 0 values, updated the column headers to ensure they correctly align with the corresponding data columns.

Separated Combined Columns: Split combined columns, such as SegmentCategory and Region Country, into separate columns to improve data organization and usability.

Verified Data Types: Checked the data types of all columns and ensured that date, numeric, and categorical columns were stored in appropriate formats.

After preprocessing, the dataset was prepared for further analysis and interactive dashboard creation in Power BI.

# Sales Overview
<img width="966" height="633" alt="PAGE1" src="https://github.com/user-attachments/assets/0b135e44-5f1c-49e8-b7be-5371a1a0399f" />

# Sub-Category & Category Analysis
<img width="1366" height="670" alt="PAGE2" src="https://github.com/user-attachments/assets/8581ee7f-0770-4bd7-9eb0-7326e6162cb7" />

# Regional & Country Analysis
<img width="967" height="674" alt="PAGE3" src="https://github.com/user-attachments/assets/010b8ca0-8905-4aa3-81ce-75e09f406d4c" />


