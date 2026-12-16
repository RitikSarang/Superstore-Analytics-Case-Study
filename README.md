# 📊 Superstore Sales & Profitability Analysis | SQL Case Study

![MySQL](https://img.shields.io/badge/SQL-MySQL-blue?logo=mysql)
![Data Analysis](https://img.shields.io/badge/Focus-Data%20Analytics-orange)
![Business Intelligence](https://img.shields.io/badge/Domain-Business%20Intelligence-purple)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 1. Project Background – Understanding the Business

A Superstore generates revenue through multiple product categories, customer segments, and geographical regions. However, increasing sales does not necessarily mean increasing profitability.

Management wants to understand which products are generating losses, which regions are performing well, and whether discounting strategies are affecting overall business performance.

To investigate these concerns, I conducted an end-to-end SQL analysis using MySQL, focusing on sales performance, profitability, product-level performance, regional trends, and customer purchasing patterns.

**The ultimate objective was to convert transactional data into actionable business recommendations.**

## 2. Exploring the Data – Understanding the Business Structure

Before beginning the analysis, I explored the database structure and identified the relationships between the available tables.

**Database:** `superstore_bronze`

| Table | Description |
|---|---|
| Sales | Sales, profit, quantity and discount information |
| Products | Product categories and sub-categories |
| Geography | Regional information |
| Orders | Order dates, shipping dates and shipping modes |
| Customers | Customer and segment information |

### Tools & Technologies

- MySQL
- MySQL Workbench
- SQL
- GitHub

The analysis involved joining multiple relational tables to investigate business performance from different perspectives.

## 3. First Discovery – Are All Products Actually Profitable?

My first investigation focused on product profitability.

I wanted to understand whether the business was generating healthy margins across all product sub-categories or whether certain products were generating losses despite consistent sales.

The analysis revealed several problematic sub-categories.

| Category | Sub-Category | Profit Margin | Quantity Sold | Avg. Discount |
|---|---|---:|---:|---:|
| Furniture | Tables | -8.56% | 1,241 | 26.13% |
| Furniture | Bookcases | -3.02% | 868 | 21.11% |
| Technology | Machines | 1.79% | 440 | 30.61% |
| Office Supplies | Supplies | -2.55% | 647 | 7.68% |

### What did I discover?

Some products were generating negative profit margins despite being sold in considerable quantities.

Furniture Tables and Bookcases were particularly concerning, while Technology Machines generated only a marginal profit despite relatively high discounting.

### Which Sub-Categories Were Performing Well?

I also identified sub-categories with profit margins above 2%.

The leading sub-categories included:

- Labels
- Paper
- Envelopes
- Copiers
- Fasteners

### Business Recommendations

1. Review pricing and discount strategies for loss-making products.
2. Reduce excessive discounting.
3. Negotiate better supplier costs.
4. Evaluate whether consistently unprofitable products should be discontinued.
5. Prioritize inventory and marketing efforts for profitable sub-categories.

This raised another important question: **Were these profitability problems affecting the entire business, or were certain geographical regions performing worse than others?**

## 4. Regional Investigation – Where Is the Business Losing Profitability?

To answer this question, I compared sales and profitability across all four geographical regions.

### Overall Regional Performance

| Region | Profit Margin | Total Sales | Quantity | Avg. Discount | Total Profit |
|---|---:|---:|---:|---:|---:|
| Central | 7.92% | 501,239.89 | 8,780 | 24.04% | 39,706.36 |
| South | 11.93% | 391,721.91 | 6,209 | 14.73% | 46,749.43 |
| East | 13.48% | 678,781.24 | 10,618 | 14.54% | 91,522.78 |
| West | 14.94% | 725,457.82 | 12,266 | 10.93% | 108,418.45 |

### Key Discoveries

- Central generated higher sales than South but achieved significantly lower total profit.
- Central had the highest average discount among all four regions.
- South generated higher profit than Central despite having lower sales.
- East and West demonstrated stronger profit margins and higher total profits.

The Central region immediately stood out because of its high discount levels and relatively weak profitability.

However, only regional comparison was not sufficient to understand the underlying business problem.

I therefore moved towards a year-over-year profitability investigation.

## 5. The Major Business Question – Why Did Profitability Change in 2017?

Management needs to understand why sales growth does not always translate into proportional profit growth.

My investigation initially focused on the 2016–2017 performance and the possibility that increasing discounts and low-margin product sales were affecting profitability.

I then separated the four regions into two groups:

- East and West
- Central and South

This helped identify whether the profitability issue was widespread or concentrated in particular regions.

### 5.1 East & West – A Strong Profitability Recovery

The combined East and West regional analysis showed the following performance:

| Year | Profit Margin (%) | Total Sales | Quantity Sold | Avg. Discount (%) | Total Profit |
|---|---:|---:|---:|---:|---:|
| 2014 | 13.42 | 276,563.49 | 4,519 | 12.73 | 37,125.30 |
| 2015 | 14.03 | 296,298.31 | 4,820 | 12.38 | 41,583.21 |
| 2016 | 12.00 | 368,166.00 | 5,864 | 12.97 | 44,193.20 |
| 2017 | 16.63 | 463,211.27 | 7,681 | 12.47 | 77,039.52 |

**What happened between 2016 and 2017?**

- Sales increased by approximately 25.8%.
- Quantity sold increased by approximately 31%.
- Total profit increased by approximately 74.3%.
- Profit margin improved from 12.00% to 16.63%.
- Average discount decreased from 12.97% to 12.47%.

**Discovery:**

East and West did not experience a profitability decline in 2017. Instead, both regions combined demonstrated a substantial improvement in profitability.

Higher sales volume, improved margins, and lower average discounts indicated healthier business performance.

### 5.2 Central & South – A Significant Profitability Decline

The investigation revealed a completely different picture for Central and South.

| Year | Profit Margin (%) | Total Sales | Quantity Sold | Avg. Discount (%) | Total Profit |
|---|---:|---:|---:|---:|---:|
| 2014 | 5.98 | 207,684.01 | 3,062 | 20.31 | 12,418.67 |
| 2015 | 11.50 | 174,234.20 | 3,159 | 20.57 | 20,035.40 |
| 2016 | 15.60 | 241,039.60 | 3,973 | 19.35 | 37,601.97 |
| 2017 | 6.07 | 270,003.99 | 4,795 | 20.60 | 16,399.75 |

**What happened between 2016 and 2017?**

- Sales increased by approximately 12%.
- Quantity sold increased by approximately 20.7%.
- Total profit declined by approximately 56.4%.
- Profit margin dropped from 15.60% to 6.07%.
- Average discount increased from 19.35% to 20.60%.

**Discovery:**

Central and South experienced a substantial profitability decline despite selling more products and generating higher revenue.

The increase in average discount suggested that discounting could be contributing to the decline.

However, the findings also indicated that discounting alone might not explain the entire problem.

### Regional Comparison – The Biggest Discovery

The comparison revealed that the profitability problem was not consistent across all geographical regions.

| Metric (2016–2017) | East & West | Central & South |
|---|---:|---:|
| Sales Growth | +25.8% | +12.0% |
| Quantity Growth | +31.0% | +20.7% |
| Profit Growth | +74.3% | -56.4% |
| Profit Margin | 12.00% → 16.63% | 15.60% → 6.07% |
| Avg. Discount | 12.97% → 12.47% | 19.35% → 20.60% |

**Business Interpretation:**

The business did not experience a uniform profitability problem.

East and West successfully improved profitability, whereas Central and South experienced a significant decline.

This indicated that the next investigation should focus on identifying which product sub-categories were responsible for the profitability deterioration in the weaker regional group.

## 6. Drilling Deeper – Which Products Were Responsible for the Losses?

After identifying Central and South as the regions requiring further investigation, I examined product-level profitability changes between 2016 and 2017.

Four sub-categories stood out.

### 6.1 Furniture – Furnishings

| Year | Sales | Avg. Discount | Profit Margin | Profit |
|---|---:|---:|---:|---:|
| 2016 | 10,498 | 26.55% | -2.89% | -304 |
| 2017 | 8,460 | 27.66% | -8.87% | -751 |

**Finding:**

Furnishings was already generating losses in 2016. Its profitability deteriorated further in 2017 as sales declined and average discount increased.

### 6.2 Furniture – Tables

| Year | Sales | Avg. Discount | Profit Margin | Profit |
|---|---:|---:|---:|---:|
| 2016 | 26,421 | 22.66% | 1.26% | 332 |
| 2017 | 24,696 | 28.37% | -23.33% | -5,762 |

**Finding:**

Tables experienced a major profitability deterioration.

Average discount increased from 22.66% to 28.37%, while profit shifted from 332 to a loss of 5,762.

This suggests that aggressive discounting may have been a major contributor to the decline.

### 6.3 Office Supplies – Binders

| Year | Sales | Quantity | Avg. Discount | Profit |
|---|---:|---:|---:|---:|
| 2016 | 18,169 | 581 | 45.10% | 3,537 |
| 2017 | 32,249 | 879 | 44.29% | -3,551 |

**Finding:**

Binders presented a particularly interesting situation.

Sales increased significantly, and quantity sold increased by 298 units. Average discount actually decreased slightly.

Despite this, the product shifted from generating a profit of 3,537 to generating a loss of 3,551.

This demonstrated that discounting alone could not explain every profitability issue.

Further investigation into product-level sales mix, pricing, and transaction-level profitability would be required.

### 6.4 Technology – Machines

| Year | Sales | Avg. Discount | Profit |
|---|---:|---:|---:|
| 2016 | 15,897 | 27.78% | 4,365 |
| 2017 | 15,939 | 33.64% | -3,236 |

**Finding:**

Sales remained almost unchanged, but average discount increased by 5.86 percentage points.

Profit shifted from positive to negative.

This indicates that excessive discounting may have played a significant role in the deterioration of Machines' profitability.

### Overall Product-Level Discovery

The analysis identified four sub-categories requiring management attention:

- Furnishings: Existing losses became worse.
- Tables: Profit turned into a substantial loss alongside higher discounts.
- Binders: Profit turned negative despite increased sales and slightly lower discounts.
- Machines: Profit turned negative as average discount increased significantly.

**Business Recommendations:**

1. Reduce excessive discounting on Tables and Machines.
2. Review the pricing and product mix strategy for Binders.
3. Reassess the profitability of Furnishings.
4. Investigate transaction-level losses rather than relying only on average discount.
5. Monitor sub-category profitability across regions.

## 7. Understanding Customer Purchasing Patterns – When Do Customers Buy More?

After investigating profitability, I explored the sales distribution across months and days of the week.

The objective was to identify seasonal demand patterns and determine whether specific periods required greater marketing attention.

### 7.1 Monthly Sales Analysis

| Month | Total Sales |
|---|---:|
| January | 94,924.84 |
| February | 59,751.25 |
| March | 205,005.49 |
| April | 137,762.13 |
| May | 155,028.81 |
| June | 152,718.68 |
| July | 147,238.10 |
| August | 159,044.06 |
| September | 307,649.95 |
| October | 200,322.98 |
| November | 352,461.07 |
| December | 325,293.50 |

**What did I discover?**

- November recorded the highest sales at 352,461.07.
- December followed with 325,293.50.
- September also demonstrated strong sales performance.
- February recorded the lowest sales at 59,751.25.
- January and February were comparatively weaker months.

**Business Interpretation:**

Sales activity increased significantly during September and remained strong towards the end of the year.

This suggests a seasonal sales pattern, with stronger purchasing activity during the final months.

**Recommendations:**

1. Increase marketing investments during September and October.
2. Ensure sufficient inventory availability before November and December.
3. Introduce targeted promotions during January and February.
4. Analyze which product categories contribute most to year-end sales.

### 7.2 Day-of-Week Sales Analysis

I also examined average sales across the seven days of the week to understand whether customer purchasing activity varied significantly.

| Day | Average Sales |
|---|---:|
| Sunday | 225.35 |
| Monday | 229.26 |
| Tuesday | 259.68 |
| Wednesday | 237.35 |
| Thursday | 220.07 |
| Friday | 235.25 |
| Saturday | 216.30 |

**What did I discover?**

- Tuesday recorded the highest average sales at 259.68.
- Saturday recorded the lowest average sales at 216.30.
- Weekday sales remained relatively consistent.
- There was no substantial difference between weekday and weekend performance.

**Business Interpretation:**

Customer purchasing activity remained relatively stable throughout the week.

Unlike the monthly analysis, weekday performance did not reveal a strong seasonal or demand-based pattern.

**Recommendations:**

1. Maintain consistent operational planning throughout the week.
2. Explore targeted Saturday promotions.
3. Investigate products contributing to Tuesday's higher average sales.
4. Avoid making significant staffing or marketing changes based solely on weekday averages.

## 8. Final Business Conclusions – What Did the Analysis Reveal?

After investigating product performance, geographical regions, year-over-year profitability, and customer purchasing patterns, several important business insights emerged.

### Major Discoveries

**1. Not All Products Generate Healthy Profits**

Certain Furniture and Office Supplies sub-categories were generating losses despite considerable sales volumes.

**2. Profitability Problems Were Concentrated in Specific Regions**

East and West demonstrated strong profitability improvements in 2017, while Central and South experienced significant declines.

**3. Discounting Was an Important Factor, But Not the Only One**

Tables and Machines showed a strong association between higher discounts and declining profitability.

However, Binders became loss-making despite a slight reduction in average discount, indicating that product mix and transaction-level economics also require investigation.

**4. Seasonal Sales Patterns Were Clearly Visible**

November, December, and September recorded strong sales, while January and February were comparatively weaker.

**5. Weekday Sales Were Relatively Consistent**

Tuesday performed best and Saturday performed lowest, but the overall variation was not substantial.

### Overall Business Recommendations

| Business Area | Recommendation |
|---|---|
| Product Profitability | Review consistently loss-making sub-categories |
| Discount Strategy | Reduce excessive discounting on Tables and Machines |
| Regional Strategy | Investigate profitability issues in Central and South |
| Product Mix | Review Binders pricing and sales composition |
| Marketing | Focus on September–December demand |
| Inventory Planning | Prepare for higher year-end sales |

## 9. SQL Skills Demonstrated

Throughout this project, I applied the following SQL concepts:

- SELECT, WHERE and ORDER BY
- GROUP BY and HAVING
- INNER JOIN and multi-table joins
- Aggregate functions (SUM, AVG, COUNT)
- Date functions (YEAR, MONTH, DAYOFWEEK, DAYNAME)
- Data formatting and rounding
- Profit margin calculations
- Year-over-year comparisons
- Regional and product-level analysis
- Business-oriented analytical queries

## 10. Project Structure

```text
Superstore-Sales-Analysis/
│
├── datasets/
│   ├── customers.csv
│   ├── geography.csv
│   ├── orders.csv
│   ├── products.csv
│   ├── sales.csv
│
├── model/
│
├── Script/
│   ├── sql_scripts.sql
│
└── README.md
```

## 11. How to Run This Project

1. Clone or download this repository.
2. Open MySQL Workbench.
3. Import the Superstore dataset into MySQL.
4. Select the `superstore_bronze` database.
5. Execute the SQL scripts.
6. Review the query results and business findings.

## 👨‍💻 Author

**Ritik Sarang**

- GitHub: [RitikSarang](https://github.com/RitikSarang)

---

**Project Focus:** SQL | Data Analytics | Business Intelligence | Profitability Analysis | Regional Analysis | Business Recommendations

⭐ If you find this project useful, consider giving the repository a star!
