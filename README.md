![cover page](https://github.com/Nnaji-David/Coffee_Sale_Dataset_Analysis/blob/main/Coffee_Sale_Dataset_Transaction/Images/Coffee%20cover%20image.png)

# 🍵 Coffee_Sale_Dataset_Analysis 

An end-to-end Coffee Shop Sales Analysis project using Power Query for data cleaning and transformation, and Power BI for data analysis and interactive dashboard development. Exploring sales trends across products, store locations, and time.


**Tool: Power BI and Power Query**


---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Project Objectives](#-project-objectives)
4. [Project Scope](#-project-scope)
5. [Dataset Overview](#-dataset-overview)
6. [Data Source](#-data-source)
7. [Data Preparation, Cleaning and Validation](#-data-preparation-cleaning-and-validation)
   - [7.1 Data Profiling](#-71-data-profiling)
   - [7.2 Cleaning Steps](#-cleaning-steps)
   - [7.3 Calculated Columns and Measures](#-calculated-columns-and-measures)
   - [7.4 Validation](#-validation)
8. [Analytical Methodology](#-analytical-methodology)
9. [Key Performance Indicators](#-key-performance-indicators)
10. [Analysis Performed](#-analysis-performed)
    - [10.1 Store Locations Sales Analysis](#101-store-locations-sales-analysis)
    - [10.2 Weekday and Hourly Performance Analysis](#102-weekday-and-hourly-performance-analysis)
    - [10.3 Product-Type Analysis](#product-type-analysis)
    - [10.4 Yearly Sales Analysis](#104-yearly-sales-analysis)
    - [10.5 Monthly Sales Analysis](#105-monthly-sales-analysis)
11. [Dashboard Development](#-dashboard-development)
12. [Key Findings and Insights](#-key-findings-and-insights)
13. [Recommendations](#-recommendations)
14. [Project Limitations](#-project-limitations)
15. [Tools](#-tools)
16. [Project Workflow](#-project-workflow)
17. [Workbook Structure](#-workbook-structure)
18. [Conclusion](#-conclusion)
19. [Appendix A: Data Dictionary](#-appendix-a-data-dictionary)

---

## 📝 Project Overview

This project focuses on analysing point-of-sale (POS) transaction data from a coffee shop business operating across three store locations: Astoria, Hell's Kitchen, and Lower Manhattan. The dataset comprises 149,116 transactions recorded over a six-month period, from January to June 2023, generating a total revenue of $698,812 from 214,470 units sold.

The raw transaction data was cleaned, transformed, and validated using Power Query in Power BI to ensure data accuracy and consistency. Additional calculated columns, including DayName, Month, MonthName, Hour, and Revenue, were created to support the analysis. The prepared data was then used to develop interactive visualisations, charts, and KPI cards within a Power BI dashboard.

The analysis explores revenue performance across different dimensions, including store locations, product categories, months, days of the week, and hours of the day. The resulting interactive dashboard provides a consolidated view of sales performance, enabling users to identify trends, compare performance across business dimensions, and gain insights into the coffee shop's overall revenue performance.

---

## ❓ Business Problem

The coffee shop business maintains records of its daily sales transactions across three store locations. However, it lacks a consolidated view of how individual stores, product categories, and trading periods contribute to overall revenue performance.

The absence of a centralized and interactive reporting system makes it difficult for management to evaluate sales performance, identify revenue trends, recognize underperforming areas, and make informed operational decisions.

As a result, management faces challenges in answering critical business questions, including:

1. **Store and Product Performance:** Which store locations and product categories generate the highest revenue, and which contribute the least?

2. **Sales Trends and Customer Behaviour:** During which months, days of the week, and hours of the day are sales activities highest and lowest?

3. **Revenue Performance:** How does revenue change over time, and are sales trends consistent across all store locations?

4. **Resource Allocation:** How can staffing, inventory management, and promotional activities be strategically allocated based on sales patterns and business performance?

This project addresses these challenges by transforming raw point-of-sale transaction data into structured, reliable, and actionable business insights through Power BI. The resulting interactive dashboard provides management with a consolidated view of sales performance to support data-driven decision-making and improve operational planning.

---

## 🎯 Project Objectives

This project aims to transform raw coffee shop transaction data into meaningful business insights using Microsoft Power BI. The specific objectives are to:

a. **Data Preparation:** Clean, transform, and validate raw transaction records using Power Query to ensure data accuracy and consistency.

b. **KPI Development:** Define and calculate relevant Key Performance Indicators (KPIs) to evaluate overall sales performance.

c. **Revenue Analysis:** Compare revenue performance across store locations and product categories to identify top-performing and underperforming areas.

d. **Time-Based Analysis:** Identify sales patterns across months, days of the week, and hours of the day to determine peak and low sales periods.

e. **Dashboard Development:** Build an interactive Power BI dashboard that allows stakeholders to filter, explore, and analyse sales performance.

f. **Business Recommendations:** Translate analytical findings into practical, evidence-based recommendations to support decision-making, resource allocation, and operational improvements.

---

## 🔍 Project Scope

This section defines the boundaries of the project by outlining the areas covered by the analysis and the limitations of the available dataset. It establishes what the Power BI dashboard is designed to analyse, the business questions it can address, and the areas that cannot be explored due to data limitations.

**In Scope**

The project covers the following areas:

- Analysis of all 149,116 point-of-sale transactions recorded between 1 January and 30 June 2023.
- Coverage of all three store locations, nine product categories, and 29 product types.
- Revenue-focused descriptive analysis across store locations, product categories, months, days of the week, and hours of the day.
- Data cleaning, validation, KPI calculation, visual analysis, and interactive dashboard development using Microsoft Power BI.

**Out of Scope**

The following areas are excluded from the project due to data limitations or the defined analytical boundaries:

- **Profitability Analysis:** Profit margins and profitability are not examined because the dataset does not contain cost or margin information.
- **Customer-Level Analysis:** Customer segmentation, purchasing behaviour, and retention analysis are excluded because no customer identification field is available.
- **Staff Performance Analysis:** Individual salesperson or employee performance is not assessed because the dataset contains no employee-related information.
- **Sales Forecasting and Extended Period Analysis:** Predictive forecasting, year-on-year comparisons, and analysis of periods outside January–June 2023 are not included.
---

## 👁 Dataset Overview

  
 | Attribute   |                        Detail |
 | ------------ | ------------------------------- | 
 | Records |149,116 transactions (one productline per transaction ID)|
 |  Raw columns|11 |
 | Columns after cleaning|15 (11 original, with 4 calculated columns added)|
|  Period covered|1 January 2023 -- 30 June 2023 (181 trading days)|
|  Store locations |3 -- Astoria, Hell's Kitchen, Lower Manhattan|
|  Product categories|9 |
|  Product types|29|
|  Unit price range| \$0.80 -- \$45.00|
|  **Quantity per transaction**  |       1 -- 8 units (98% of transactions contain 1 or 2 units)|
  
The nine product categories are Bakery, Branded, Coffee, Coffee beans,
Drinking Chocolate, Flavours, Loose Tea, Packaged Chocolate and Tea.

---

## 📂 Data Source

## 4. Data Source and Understanding

The dataset used for this project is a transactional sales extract obtained from the source link provided by the organization. Each row represents an individual sales transaction, identified by a unique transaction ID and containing relevant information such as transaction date, transaction time, quantity sold, store location, product details, and unit price.

The original Excel workbook contains a worksheet named **Transactions**, which holds the raw, unprocessed transaction records. This data was imported into Microsoft Power BI, where the data preparation and transformation processes were carried out.

Data cleaning, validation, and some calculated columns were performed using the **Power Query Editor**, while additional calculations, calculated columns, and analytical measures were developed using **Data Analysis Expressions (DAX)** within the Power BI interface.

Following the preparation process, the cleaned and transformed dataset was renamed **sales_dataset** in Power BI, while the original Excel worksheet, **Transactions**, was retained as the source of the raw data.

This section establishes the dataset's origin, structure, and preparation environment, providing transparency into the data workflow and making the analytical process easier for readers, stakeholders, and potential recruiters to understand and evaluate.

## 🧹 Data Preparation, Cleaning and Validation

### 🧐 7.1 Data Profiling

## 5. Data Profiling and Quality Assessment

To ensure the accuracy, completeness, and reliability of the dataset before analysis, I performed data profiling on the **sales_dataset** table using the data profiling tools available in the Power Query Editor. The assessment involved three key components:

- **Column Quality:** This tool was used to assess the validity and completeness of each column by identifying valid values, errors, and empty cells. The profiling results confirmed that all columns contained valid data, with no errors, invalid entries, or empty cells detected.

- **Column Profile:** This provided detailed statistical information about each column, including summary statistics and value distributions. It helped in understanding the characteristics and overall composition of the data.

- **Column Distribution:** This was used to examine the distribution of values across each column by identifying the number of unique and distinct values. This provided insights into the variety and frequency of values within the dataset.

The profiling results indicated that the dataset was complete and contained no detected errors or empty cells. This assessment provided confidence in the quality of the data and established a reliable foundation for subsequent data transformation, KPI development, and analysis in Power BI.

### 🧹 Cleaning steps

  
|  Step  |  Action    |   Result|
|-------|--------|--------|
| 1    | Checked the Transaction ID column for duplicates (Home tab > Remove Duplicates). I used this only on the primary field which is unique|0 duplicates found |
|  2 | Used the filter arrow on every column to, check for null cells, blanks and error values |None found|

|  3  | Formatted Unit Price as currency | Correct monetary display|
 
### 🧮 Calculated columns and Measures
| Column	|Formula	|Purpose  |
|------|------|-------|
| Day | Power Query: Click on Add column, highlight date column, on the date group command, select day, and then select day name.|	Day of the week as text (for example, Sunday)|
| Month |	Power Query: Click on Add column, select the date column, on the date group command in the add column ribbon, select month, and then select month name.|	Month name as text (for example, January)|
| Hour|	DAX: Hour = (TransactionTime,"h AM/PM")	| Hour of the transaction (for example, 7 AM)|
| Revenue |	DAX: Revenue = [transaction_qty]*[unit_price] |	Revenue per transaction (unit price × quantity) |
| MEASURES |	-	|   -   |
| Total revenue	| DAX: Total revenue=sum(`sales_data` Revenue)	| Shows the total revenue generated over the period covered in the dataset. |
|  Total units sold	|DAX: Total units sold= sum(`sales_data` Transaction_Qty)	| Shows the total number of products sold during the period covered in the dataset.| 
| Number of product	| DAX: Number of products=distinctcount(`sales_data` product type)	| Number of products sold by the company.|
| Number of product category |	DAX: Number of product category= distinctcount(`sales_data` product category)	| Number of product category in the data set e.g. coffee, tea etc.|
|Number of locations | DAX: Number of location = distinctcount(`sales_data` store_Id)	| Number of store locations contained in the data set|

###  📌 Data Validation and Reconciliation

Following the data cleaning and transformation process, a series of validation and reconciliation checks were performed on the final dataset to ensure its accuracy, consistency, and reliability before proceeding with the analysis.

The following checks were carried out:

- **Row Count Verification:** Confirmed that the total number of records remained unchanged between the raw and cleaned datasets, with both containing 149,116 transactions. This ensured that no records were unintentionally added or removed during data preparation.

- **Transaction ID Uniqueness:** Verified that all transaction IDs were unique, ensuring that each transaction could be individually identified without duplication.

- **Missing Value Check:** Confirmed that all fields were populated, with no empty or null values across the dataset.

- **Revenue Calculation Validation:** Verified that the calculated Revenue for each transaction equalled Unit_Price multiplied by Transaction_Qty. The validation returned a maximum difference of $0.00, confirming that the revenue calculations were accurate at the row level.

- **Dashboard Reconciliation:** Confirmed that all revenue visualisations, including those analysing month, weekday, hour, product category, store location, and product type, reconciled to the same grand total of **$698,812**.

These validation checks confirmed that the cleaned dataset retained the integrity of the original transaction records, contained no detected missing values or duplicate transaction IDs, and produced consistent revenue calculations across all analytical dimensions.

This established a reliable foundation for KPI development, exploratory analysis, and interactive dashboard development in Power BI.

---

## 📐 Analytical Methodology

This project uses descriptive analysis to understand the coffee shop's sales performance across different business areas. The same approach was followed throughout the analysis to make the results accurate, consistent, and easy to compare.

The following methods were used:

1. **Revenue and Quantity Analysis:** Total revenue and quantity sold were calculated by grouping the data into different categories, such as store locations, product categories, product types, months, days of the week, and hours of the day. This helped to understand how each area contributed to overall sales performance.

2. **Distinct Count Analysis:** Distinct count was used to identify the number of unique values in selected columns. This helped determine the total number of store locations, products, and product categories covered in the dataset.

3. **Percentage Contribution:** The revenue generated by each store, product, or category was calculated as a percentage of total revenue. This made it easier to understand how much each segment contributed to the business's overall earnings.

4. **Performance Ranking:** Stores, products, and categories were ranked based on the revenue they generated. This helped identify the highest- and lowest-performing segments.

5. **Sales Trend Analysis:** Monthly revenue and quarterly sales totals were examined to understand how sales changed over the six-month period and identify possible patterns in business performance.

6. **Data Cross-Checking:** Revenue totals from the different charts and visuals were compared with the overall revenue of **$698,812** to ensure consistency. Important results were also recalculated using the cleaned dataset to confirm their accuracy.

7. **Data Visualization and Dashboard Development:** The results of the analysis were presented using charts, KPI cards, and other visual elements. These visuals were brought together into a single interactive Power BI dashboard, allowing users to filter the data and explore sales performance from different perspectives.

Overall, these methods helped turn the raw transaction records into meaningful information, making it easier to understand sales performance, identify important trends, compare different business areas, and provide insights that can support better business decisions.

---

## 📊 Key Performance Indicators

 | KPI | Value | Definition | On Dashboard |
|---|---:|---|:---:|
| Total Revenue | $698,812.33 | Sum of Revenue | Yes |
| Total Units Sold | 214,470 | Sum of Transaction_Qty | Yes |
| Store Locations | 3 | Distinct count of Store_Id | Yes |
| Product Categories | 9 | Distinct count of Product Category | Yes |
| Products | 29 | Distinct count of product type | Yes |
| Average Transaction Value | $4.69 | Total revenue ÷ transactions | No |
| Average Units per Transaction | 1.44 | Total units ÷ transactions | No |
| Average Daily Revenue | $3,860.84 | Total revenue ÷ 181 trading days | No |
| Product Types / Products | 29 / 80 | Distinct product types and product IDs | No |

## 🧠 Analysis Performed

### 10.1 Store Locations Sales Analysis

Revenue is spread almost evenly across the three stores. Hell's Kitchen
leads, followed by Astoria and Lower Manhattan, but the gap between
first and last is only \$6,453.92 (2.8%).

 | Store Location | Revenue | Share | Transactions | Units | Avg. Transaction Value |
|---|---:|---:|---:|---:|---:|
| Hell's Kitchen | $236,511.17 | 33.84% | 50,735 | 71,737 | $4.66 |
| Astoria | $232,243.91 | 33.23% | 50,599 | 70,991 | $4.59 |
| Lower Manhattan | $230,057.25 | 32.92% | 47,782 | 71,742 | $4.81 |

- Hell's Kitchen recorded the highest revenue in each of the six months.

- Lower Manhattan has the fewest transactions but sells the most units and
has the highest average transaction value, so its customers buy more per
visit.

- Product mix differs by store. Hell's Kitchen sells far more coffee beans
(\$18,635 versus about \$10,200--\$11,200 elsewhere) but far fewer
branded items (\$1,942 versus \$5,457--\$6,208). Astoria leads in tea
and drinking chocolate, and Lower Manhattan leads in bakery and flavors.

![image 1](https://github.com/Nnaji-David/Coffee_Sale_Dataset_Analysis/blob/main/Coffee_Sale_Dataset_Transaction/Images/Revenue%20by%20StoreLocation.png)

**IMAGE 1: Analysis of coffee shop store locations performance.**

### 10.2 Weekday and Hourly Performance Analysis

The dataset has no salesperson or employee field, so individual
performance cannot be measured. This section instead covers the closest
available view of operational performance: when revenue is earned by day
of the week and hour of the day.

**Revenue by day of the week**

  | Day | Revenue | Share |
|---|---:|---:|
| Monday | $101,677.28 | 14.55% |
| Friday | $101,373.00 | 14.51% |
| Thursday | $100,767.78 | 14.42% |
| Wednesday | $100,313.54 | 14.36% |
| Tuesday | $99,455.94 | 14.23% |
| Sunday | $98,330.31 | 14.07% |
| Saturday | $96,894.48 | 13.87% |

Sales are very evenly distributed across the week. Monday is the
strongest day and Saturday the weakest, a difference of only about 4.9%.

![image 2](https://github.com/Nnaji-David/Coffee_Sale_Dataset_Analysis/blob/main/Coffee_Sale_Dataset_Transaction/Images/Revenue%20by%20WeekDayName.png)

**IMAGE 2: Analysis of weekday performance**

**Revenue by hour of the day**

 | Hour | Revenue | Share | Hour | Revenue | Share |
|:---:|---:|---:|:---:|---:|---:|
| 6 AM | $21,900.27 | 3.13% | 2 PM | $41,304.74 | 5.91% |
| 7 AM | $63,526.47 | 9.09% | 3 PM | $41,733.10 | 5.97% |
| 8 AM | $82,699.87 | 11.83% | 4 PM | $41,122.75 | 5.88% |
| 9 AM | $85,169.53 | 12.19% | 5 PM | $40,134.31 | 5.74% |
| 10 AM | $88,673.39 | 12.69% | 6 PM | $34,286.20 | 4.91% |
| 11 AM | $46,319.14 | 6.63% | 7 PM | $28,446.68 | 4.07% |
| 12 PM | $40,192.79 | 5.75% | 8 PM | $2,935.64 | 0.42% |
| 1 PM | $40,367.45 | 5.78% | — | — | — |                    

The business has a strong morning peak. The three hours from 8 AM to 10
AM bring in 36.7% of all revenue, and 7 AM to 10 AM brings in 45.8%.
Revenue then halves at 11 AM and stays flat at about \$40,000--\$42,000
per hour through to 5 PM, before tapering off in the evening. The 8 PM
hour contributes just 0.42% of revenue.

![image 3](https://github.com/Nnaji-David/Coffee_Sale_Dataset_Analysis/blob/main/Coffee_Sale_Dataset_Transaction/Images/Total%20Unit%20Sold%20by%20Hour.png) 

**IMAGE 3: Analysis of performance of hours of the day**

### Product-Type Analysis

**By product category**

 | Category | Revenue | Share | Units Sold |
|---|---:|---:|---:|
| Coffee | $269,952.45 | 38.63% | 89,250 |
| Tea | $196,405.95 | 28.11% | 69,737 |
| Bakery | $82,315.64 | 11.78% | 23,214 |
| Drinking Chocolate | $72,416.00 | 10.36% | 17,457 |
| Coffee beans | $40,085.25 | 5.74% | 1,828 |
| Branded | $13,607.00 | 1.95% | 776 |
| Loose Tea | $11,213.60 | 1.60% | 1,210 |
| Flavours | $8,408.80 | 1.20% | 10,511 |
| Packaged Chocolate | $4,407.64 | 0.63% | 487 |

Coffee and tea together generate 66.7% of revenue. Adding bakery and
drinking chocolate brings the four core categories to 88.9%. The
remaining five categories contribute 11.1% combined.

![image 4](https://github.com/Nnaji-David/Coffee_Sale_Dataset_Analysis/blob/main/Coffee_Sale_Dataset_Transaction/Images/Revenue%20by%20Product%20Category.png) 

**IMAGE 4: Analysis of product category performance.**

### 10.4 Yearly Sales Analysis

The dataset covers only 2023, and only its first six months, so a true
year-on-year comparison is not possible. The analysis therefore
summarizes the half-year and compares its two quarters.

 | Period | Revenue | Share of Period Total | Units Sold |
|---|---:|---:|---:|
| Q1 (Jan–Mar 2023) | $256,657.61 | 36.7% | 78,826 |
| Q2 (Apr–Jun 2023) | $442,154.72 | 63.3% | 135,644 |
| H1 2023 Total | $698,812.33 | 100% | 214,470 |

Second-quarter revenue is 72.3% higher than the first quarter. Average
daily revenue for the half-year is \$3,860.84. Because the data stops at
June, the figures should not be annualised: doing so would assume the Q2
level continues all year, which the data cannot confirm.

### 10.5 Monthly Sales Analysis

  | Month | Revenue | Month-on-Month Change | Units Sold |
|---|---:|---:|---:|
| January | $81,677.74 | -- | 24,870 |
| February | $76,145.19 | -6.8% | 23,550 |
| March | $98,834.68 | +29.8% | 30,406 |
| April | $118,941.08 | +20.3% | 36,469 |
| May | $156,727.76 | +31.8% | 48,233 |
| June | $166,485.88 | +6.2% | 50,942 |

Revenue rose in every month except February, and June revenue is 103.8%
higher than January's. February's apparent dip is largely explained by
its length: it has 28 days against January's 31. On a per-day basis
February (\$2,719) was slightly above January (\$2,635). The growth is
broad-based: all three stores grew in each month from March to June, and
Hell's Kitchen led in every month.

![image 5](https://github.com/Nnaji-David/Coffee_Sale_Dataset_Analysis/blob/main/Coffee_Sale_Dataset_Transaction/Images/Revenue%20by%20MonthName.png)

**IMAGE 5: Analysis of monthly performance.**

---

## 📈 Dashboard Development

The Dashboard worksheet brings the analysis together in a single
interactive view.

**Components**

- KPI cards: Total Revenue, Total Units Sold, Product Categories and Store
Locations.

- Charts (six): monthly revenue (line), weekday revenue (Area and Bar),
hourly revenue (column), revenue by product category (column), revenue
by store location (column) and revenue by product category (Clustered
column).

- Branding: a header banner, with a consistent color scheme.

![image 6](https://github.com/Nnaji-David/Coffee_Sale_Dataset_Analysis/blob/main/Coffee_Sale_Dataset_Transaction/Images/Coffee_Sales_Data_Dashboard.png)

**IMAGE 6: Coffee shop sales performance dashboard.**

## 🔦 Key Findings and Insights

The analysis revealed several important insights into the coffee shop's sales performance across its three store locations, product categories, and trading periods.

The major findings are highlighted below:

1. **Overall Sales Performance:** The business generated total revenue of **$698,812.33** from 214,470 units sold across 149,116 transactions during the six-month period. This represents an average daily revenue of approximately **$3,860.84**.

2. **Strong Revenue Growth:** Revenue increased consistently throughout the reporting period, with June recording a 103.8% increase compared to January. Second-quarter revenue was 72.3% higher than first-quarter revenue. June emerged as the best-performing month, contributing 23.8% of total revenue.

3. **Store Location Performance:** Sales performance was relatively balanced across the three locations. Hell's Kitchen recorded the highest revenue contribution at 33.8%, but the difference between the highest- and lowest-performing stores was only 2.8%. This suggests that no store was significantly behind the others in terms of total revenue.

4. **Differences in Product Sales Across Stores:** Product sales varied across store locations. Hell's Kitchen recorded the strongest coffee bean sales, showing that certain products contribute differently to sales performance depending on the store location.

5. **Coffee and Tea Drive Revenue:** Coffee and tea products together accounted for 66.7% of total revenue, making them the business's major revenue contributors. Additionally, just four product types generated 44.5% of total revenue, highlighting the importance of these products to overall sales.

6. **Morning Hours Record the Highest Sales:** The analysis showed a clear morning sales peak, with the hours between 7 AM and 10 AM contributing 45.8% of total revenue. Sales dropped by approximately half at 11 AM and remained relatively steady throughout the afternoon.

7. **Low Late-Evening Sales:** Sales activity was particularly low during the late evening. The 8 PM period contributed just 0.42% of total revenue, while 6 AM accounted for only 3.1%. This indicates that the business generates most of its revenue during daytime trading hours.

8. **Balanced Sales Across Weekdays:** Revenue performance remained fairly consistent throughout the week, with less than a 5% difference between the highest- and lowest-performing weekdays. Monday recorded the highest revenue, while Saturday recorded the lowest.

Overall, the findings show that the coffee shop experienced strong revenue growth during the six-month period, with coffee and tea products contributing the largest share of sales. Morning hours were the busiest trading periods, while revenue performance across the three store locations and weekdays remained relatively balanced.

---

## 🚀 Business Recommendations

Based on the findings from the six-month analysis, I identified several areas where the business could improve its sales and day-to-day operations. The recommendations below are suggestions based on the available data. They should be tested and reviewed alongside staffing, operating costs, and other business information before any decisions are made.

### 1. Match Staff and Stock to Morning Demand

The analysis shows that the period between 7 AM and 10 AM accounts for 45.8% of total revenue. This makes the morning the busiest time of the day. The business should ensure that enough staff and stock are available during these hours to serve customers efficiently. Staffing levels during the quieter afternoon hours could also be reviewed to avoid unnecessary labour costs.

### 2. Find Ways to Increase Afternoon Sales

Sales are strongest in the morning but become relatively steady between 11 AM and 5 PM. The business could use this quieter period as an opportunity to attract more customers. For example, it could test special offers such as a drink-and-bakery bundle to encourage more purchases in the afternoon.

### 3. Review Early Opening and Late Closing Hours

The analysis shows that the 8 PM hour contributes only 0.42% of total revenue, while 6 AM contributes 3.1%. The business should look at whether the sales made during these hours are enough to cover the cost of keeping the stores open. Reviewing staffing and operating expenses for these periods could help management decide whether the current opening and closing times should remain the same.

### 4. Learn from Hell's Kitchen's Coffee Bean Sales

Hell's Kitchen sells approximately 1.7 to 1.8 times more coffee beans than the other two store locations. It would be useful to understand what is helping this store perform better in this product category. For example, management could review how coffee beans are displayed, how staff recommend them to customers, and whether promotions are being used. If these approaches are working, they could be tested in the other stores.

### 5. Review Products with Low Revenue

Packaged Chocolate, Loose Tea, and Branded items contribute relatively little to total revenue. The business should review how much shelf space and stock are being given to these products and decide whether the investment is worthwhile. Flavours sell frequently but generate relatively little revenue, so the business could consider promoting them as add-ons to drink purchases.

### 6. Plan Ahead for Continued Sales Growth

Revenue increased significantly between January and June. The business should consider whether it has enough staff, stock, and resources to handle continued growth. However, because the analysis covers only six months, it is too early to conclude that this growth will continue at the same rate. A full year of data would provide a clearer picture of seasonal changes in sales.

### 7. Collect More Data for Better Business Decisions

The current analysis focuses mainly on revenue and sales performance. To understand the business more fully, future analysis should include a complete year of sales data, as well as product costs, discounts, and staffing expenses. This would make it possible to go beyond measuring revenue and start evaluating how profitable the products and store locations actually are.

---

## 📌 Project Limitations

### 1. Limited Time Period

The dataset covers only six months, from January to June 2023. This makes it difficult to identify seasonal sales patterns, compare performance across years, or determine whether the increase in revenue was part of a longer-term trend.

### 2. Revenue Does Not Show Profitability

The available data contains sales information but does not include product costs, profit margins, discounts, or refunds. As a result, the analysis measures revenue rather than actual profit. A product or store generating more revenue is not necessarily more profitable.

### 3. No Customer or Staff Information

The dataset does not contain customer IDs or employee details. This means the analysis cannot identify repeat customers, group customers by their purchasing behaviour, or compare the sales performance of individual employees.

### 4. Currency Assumption

The original workbook formats the sales amounts as currency but does not provide a separate confirmation of the currency used. For consistency, all monetary values in this project are presented in US dollars ($).

### 5. Descriptive Analysis Only

The project focuses on identifying and explaining sales patterns in the available data. It does not include statistical significance testing or future sales forecasting. Therefore, the findings describe what happened during the period rather than predict what will happen next. Small differences between store locations should also be interpreted with care.

### 6. Manual Data Refresh

Data cleaning and calculated columns are handled in Power Query. When new transactions are added, the queries need to be refreshed to update the analysis. The current workflow does not include a fully automated data update process.

---

##  🔧 Tools

  | Tools | Features/Functions |
|---|---|
| Power Query | Data cleaning and transformation |
| Power BI | Data analysis, visualization and dashboard creation |
| Power BI – Data Profiling | Data quality assessment |
| Power Query – Remove Duplicates | Duplicate identification and removal |
| DAX | SUM, DISTINCTCOUNT, DAYNAME, HOUR and MONTH NAME |
| Charts/Visuals | Data aggregation and visual summaries |
| Microsoft Word | Project documentation |

---

##  💫 Project Workflow

The project followed a step-by-step process, starting with understanding the raw dataset and ending with the development of the interactive Power BI dashboard and project documentation.

### 1. Understand the Data
I opened the original Excel workbook to review its structure, identify the number of rows and columns, check the date range, and understand the information available for analysis.

### 2. Prepare the Data
I imported the dataset into Power BI and renamed the table from `Transactions` to `sales_Dataset` to maintain a clear and consistent name throughout the project.

### 3. Profile and Clean the Data
I used Power Query Editor to examine the dataset for duplicate transaction IDs, missing values, and errors. This helped assess data quality and ensure the records were suitable for analysis.

### 4. Create Calculated Columns
I added calculated columns for Day, Month, Hour, and Revenue to support analysis across different trading periods. Revenue was calculated by multiplying the unit price by the transaction quantity. Applied currency formatting to monetary values for easier reading.

### 5. Analyze and Visualize the Data
I used Power BI to explore sales performance across different business areas, including month, weekday, hour, product category, and store location. Created visuals to highlight sales patterns and differences across these areas.

### 6. Develop the Dashboard
I arranged KPI cards and data visuals in the Power BI Report view to create a single-page interactive dashboard. The report layout brings the main sales performance indicators and trends together for easier exploration.

### 7. Identify Key Findings and Recommendations
I reviewed the dashboard results to identify important sales patterns, highlight areas of strong and low performance, and develop practical business recommendations based on the findings.

### 8. Document the Project
I documented the project background, objectives, data preparation process, analysis methods, key findings, recommendations, and limitations to provide a clear record of the work completed.

---

## 📂 Workbook Structure

The workbook (coffee__sales_Dataset_Analysis.xlsb) contains 11 worksheets:

  | # | Worksheet | Contents |
|---:|---|---|
| 1 | Raw_Sales_Dataset | Original, unmodified transaction data (11 columns) |
| 2 | Sales_Dataset | Cleaned table with calculated columns (15 columns) |
| 3 | Store_Location_Distinct_Count | DAX: distinct count of store locations (3) |
| 4 | Product_Category_Distinct_Count | DAX: distinct count of product categories (9) |
| 5 | Revenue by month | Line chart of monthly revenue |
| 6 | Revenue by weekday | Column chart of weekday revenue |
| 7 | Revenue by hour | Column chart of hourly revenue |
| 8 | Revenue by product category | Clustered column chart of category revenue |
| 9 | Revenue by store location | Column chart of store revenue |
| 10 | Unit sold on weekday | Clustered bar chart of product type revenue |
| 11 | Dashboard | Five cards and six charts |

---

##  📍 Conclusion

This project transformed 149,116 raw sales transactions into a clean and validated dataset, a set of reliable sales KPIs, and an interactive Power BI dashboard. The analysis revealed that the business experienced strong revenue growth between January and June 2023, with revenue more than doubling over the period. It also showed that the three store locations contributed almost equally to total revenue, while coffee and tea accounted for the largest share of sales. Customer activity was strongest in the morning and much lower during the late evening hours.

Based on these findings, the business could improve its operations by matching staffing and stock levels to morning demand, exploring promotions to increase afternoon sales, and reviewing whether early opening and late closing hours are worth their operating costs. It could also investigate what makes certain products perform better at particular store locations and apply successful practices elsewhere.

One important limitation is that the analysis covers only six months of data. This makes it difficult to determine whether the revenue growth reflects a lasting trend or seasonal changes. Extending the dataset to a full year and including additional information such as product costs, discounts, and customer details would allow for a deeper analysis of business performance and profitability.

Overall, this project demonstrates how raw transaction data can be transformed into meaningful insights that help a business understand its sales performance and identify opportunities for improvement.

## 📓 Appendix A: Data Dictionary

Cleaned_Sales_Dataset (15 columns)

  | Column | Data Type | Description | Origin |
|---|---|---|---|
| TransactionId | Integer | Unique identifier for each transaction (sale line) | Original (`transaction_id`) |
| TransactionDate | Date | Date of the sale, 1 Jan – 30 Jun 2023 | Original (`transaction_date`) |
| Day | Text | Day of the week, for example Sunday | Calculated |
| Month | Text | Month name, for example January | Calculated |
| TransactionTime | Time | Time the sale was recorded | Original (`transaction_time`) |
| Hour | Text | Hour of the sale, for example 7 AM | Calculated |
| TransactionQty | Integer | Number of units sold in the transaction (1–8) | Original (`transaction_qty`) |
| StoreId | Integer | Numeric identifier of the store | Original (`store_id`) |
| StoreLocation | Text | Store name: Astoria, Hell's Kitchen or Lower Manhattan | Original (`store_location`) |
| ProductId | Integer | Numeric identifier of the product (80 distinct) | Original (`product_id`) |
| UnitPrice | Currency | Price per unit ($0.80–$45.00) | Original (`unit_price`) |
| Revenue | Currency | UnitPrice × TransactionQty | Calculated |
| ProductCategory | Text | Top-level product group (9 categories) | Original (`product_category`) |
| ProductType | Text | Sub-group within a category (29 types) | Original (`product_type`) |
| ProductDetail | Text | Product name including size, for example Latte Rg | Original (`product_detail`) |


