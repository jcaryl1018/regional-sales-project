# regional-sales-project


```markdown
# Regional Sales Performance Analysis

## Overview

This Tableau project analyzes regional sales performance to answer one central business question:

**Why is the Northeast region lagging behind the other U.S. regions?**

The analysis moves beyond total sales by comparing performance across stores, population, income, profitability, product pricing, and discount activity. The goal is to identify possible drivers of weaker Northeast sales and develop practical recommendations based on the data.

## Business Question

Initial analysis showed that the Northeast generated lower total sales than the other regions.

I investigated whether the difference could be explained by:

- Number of stores
- Regional population
- Median income
- Profitability
- Product pricing
- Discount activity

The analysis was designed to determine whether the Northeast's lower sales were simply a result of market size or whether the region was also underperforming after accounting for those factors.

## Tools & Skills

- Tableau
- Data Visualization
- Business Intelligence
- Exploratory Data Analysis
- Calculated Fields
- Level of Detail (LOD) Calculations
- Parameters and Filters
- Geographic Analysis
- Dashboard Development
- KPI Development
- Trend Analysis

## Data

The analysis combines information from four related data tables:

- Sales Orders
- Store Locations
- Regions
- Product Categories

The dataset contains information including:

- Sales
- Order quantity
- Unit price
- Unit cost
- Discounts
- Store locations
- Population
- Median income
- Product categories
- Geographic regions

## Analysis

### Regional Sales

The first step compared total sales across the Midwest, Northeast, South, and West.

The Northeast generated lower total sales, but total revenue alone does not account for differences in market size or store presence.

### Sales Per Store

To control for differences in the number of stores, I calculated sales per store for each region.

The Northeast continued to lag behind the other regions even after adjusting for store count.

### Sales Per Capita

Regional population was incorporated using Level of Detail calculations to evaluate sales relative to population.

The Northeast remained behind the other regions on a per-capita basis.

### Sales Relative to Median Income

I compared sales with regional median income to determine whether differences in purchasing power could help explain the performance gap.

The Northeast continued to underperform after incorporating income into the analysis.

### Profitability

The analysis then examined total profit and profit margin.

Although the Northeast lagged in total profit, it produced the **highest profit margin among the regions**.

This raised an important business question: could higher margins be coming at the expense of sales volume?

### Discount Analysis

Discount activity provided another possible explanation.

The Northeast applied substantially fewer discounts than the other regions while also experiencing lower sales and higher profit margins.

This pattern suggests that regional pricing and promotional strategy may be worth further investigation.

## Key Findings

- The Northeast trails other regions in total sales.
- Lower sales cannot be explained solely by having fewer stores.
- The Northeast also underperforms in sales per store.
- Sales remain weaker when evaluated relative to regional population.
- Adjusting for median income does not eliminate the performance gap.
- The Northeast generates lower total profit but has the highest regional profit margin.
- The Northeast applies fewer discounts than the other regions.
- The combination of high margins, low discount activity, and weaker sales suggests an opportunity to evaluate regional pricing and promotional strategy.

## Recommendation

The analysis supports testing a more intentional discount strategy in the Northeast.

Rather than broadly reducing prices, sales leaders could establish measurable promotional or discount targets and evaluate whether increased discount activity improves:

- Sales volume
- Sales per store
- Customer response
- Total profit
- Profit margin

Results should be monitored to determine whether additional promotional activity increases sales enough to offset any reduction in margin.

The analysis identifies discount strategy as an area for further testing rather than claiming that discount activity alone caused the Northeast's weaker performance.

## Additional Analysis

The Tableau workbook also includes analysis of:

- Sales and profit by state
- Sales and profit per store
- High- and low-performing stores by product price tier
- Distribution of store sales by product tier
- Distribution of store profit by product tier
- Sales and profit per store over time
- Orders relative to state median income

Product prices were grouped into three tiers:

- **Low End:** $500 or less
- **Mid-Range:** Greater than $500 and up to $2,000
- **High End:** Greater than $2,000

## Tableau Features Used

The project includes:

- Interactive geographic visualizations
- Calculated sales and profit measures
- Profit margin calculations
- Sales-per-store calculations
- Profit-per-store calculations
- Sales-per-capita calculations
- Fixed LOD expressions
- Regional population and median-income calculations
- Product price segmentation
- Parameters and filters
- Box-and-whisker plots
- Scatterplots
- Quadrant analysis
- Dual-axis line charts
- Tableau dashboards and story points

## Project Files

**Regional_Sales_Performance_Analysis.twbx**

Packaged Tableau workbook containing the complete interactive analysis.

## Project Background

This project originated as part of graduate-level data science coursework and was developed to demonstrate the use of Tableau for business analysis, data visualization, and data-driven decision-making.
```
