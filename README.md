# Teddy Warm Co. | Retail Business Intelligence Dashboard

**A Power BI project focused on retail performance, product and store segmentation, inventory monitoring, forecasting, and scenario-based decision-making.**

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Analytics](https://img.shields.io/badge/Analytics-Retail%20BI-66869A)](#)
[![Status](https://img.shields.io/badge/Project-Portfolio%20Project-829EAE)](#)

---

## 1. Project Overview

Teddy Warm Co. is a fictional retail business used to demonstrate how business intelligence can transform transactional data into structured, decision-oriented insights.

This project presents a multi-page Power BI dashboard designed to evaluate business performance from different perspectives, including revenue trends, product contribution, store performance, inventory conditions, and potential business scenarios.

Rather than focusing only on descriptive reporting, the dashboard combines performance monitoring with analytical methods to support better commercial and operational decisions.

The dataset is hypothetical and non-confidential, created for analytical and portfolio demonstration purposes.

## 2. Business Problem

Retail businesses need more than sales reports to understand their performance.

Revenue growth does not necessarily indicate better profitability. High-performing products may face inventory constraints, while some stores may contribute disproportionately to total revenue. Promotional decisions can also affect demand and margins in different ways.

This project addresses these challenges by bringing several analytical perspectives together in one reporting environment.

### Key Business Questions

- How is the business performing over time?
- Which products contribute most to total revenue?
- Which product segments demonstrate stable or volatile demand?
- Which stores are the strongest contributors to business performance?
- How healthy is the current inventory position?
- What does the revenue forecast suggest about future performance?
- How could changes in demand or discount strategies affect sales?

## 3. Dashboard Structure

The report consists of four main analytical pages.

### 01. Overview

Provides a high-level view of business performance through key performance indicators, revenue trends, sales comparisons, and year-over-year analysis.

This page is designed to help users quickly understand the overall business situation and identify areas that require further investigation.

![Overview](Screenshots/Overview.png)

### 02. Product Analysis

Focuses on product-level performance and demand behavior.

The page combines ABC analysis, XYZ demand classification, revenue contribution, and inventory-related indicators to distinguish high-value products from products with different levels of demand variability.

It helps identify products that may require different inventory, replenishment, and commercial strategies.

![Product Analysis](Screenshots/Product%20Analysis.png)

### 03. Store Analysis

Evaluates store performance through revenue contribution and ABC-XYZ segmentation.

The analysis helps compare stores based on their business contribution and performance patterns, making it easier to identify strategically important locations and stores that may require additional attention.

![Store Analysis](Screenshots/Store%20Analysis.png)

### 04. What-If Analysis

Explores how changes in business assumptions may influence sales performance.

Users can examine alternative demand and discount scenarios and evaluate their potential effects on revenue across the product portfolio.

The purpose is to support scenario-based planning rather than relying exclusively on historical performance.

![What-If Analysis](Screenshots/What%20If%20Analysis.png)

## 4. Data Model

The Power BI data model connects the main analytical entities and supports consistent calculations across the report.

The model is designed to provide a structured foundation for time-based analysis, product segmentation, store segmentation, and business performance measures.

![Data Model](Screenshots/Data%20Model.png)

## 5. Key Performance Indicators

The dashboard incorporates several performance indicators, including:

| Area | Analytical Indicators |
|---|---|
| Revenue | Total Revenue, Revenue Growth, YoY Revenue |
| Profitability | Total Cost, Gross Profit, Gross Profit Margin |
| Sales | Total Quantity, Sales Trends, Weekly Sales Variability |
| Product Performance | Revenue Contribution, ABC Classification |
| Demand Analysis | XYZ Classification, Demand Variability |
| Inventory | Inventory Value, Inventory Coverage |
| Forecasting | Revenue Forecast, Expected Sales Trends |
| Scenario Analysis | Demand Adjustment, Discount Impact |

These indicators are used together to provide a broader view of business performance rather than evaluating individual metrics in isolation.

## 6. Analytical Methods

### ABC Analysis

Products and stores are classified according to their cumulative contribution to total revenue.

- **A:** High-contribution segments
- **B:** Medium-contribution segments
- **C:** Lower-contribution segments

The classification supports prioritization based on business contribution.

### XYZ Analysis

Demand behavior is evaluated using the coefficient of variation (CV).

- **X:** Relatively stable demand
- **Y:** Moderate demand variability
- **Z:** High demand variability

Combining ABC and XYZ creates a nine-segment analytical matrix that supports more differentiated inventory and business strategies.

### Revenue Forecasting

Historical revenue patterns are used to explore expected future performance.

The forecasting component provides an additional perspective for planning and monitoring, while recognizing that forecasts are estimates rather than guaranteed outcomes.

### Inventory Coverage

Inventory value is evaluated in relation to sales performance to provide an indication of inventory coverage and potential replenishment needs.

### What-If Scenario Analysis

Adjustable assumptions allow users to explore alternative demand and discount conditions and evaluate their potential impact on revenue.

## 7. Business Applications

The dashboard is designed to support several practical management activities:

- **Commercial planning:** Understanding revenue contribution and growth patterns.
- **Product prioritization:** Identifying high-contribution products.
- **Inventory management:** Recognizing differences in demand stability and inventory coverage.
- **Store performance management:** Comparing stores and identifying important segments.
- **Sales planning:** Exploring possible future revenue trends.
- **Promotional decisions:** Evaluating alternative discount and demand scenarios.

## 8. Tools & Technologies

- **Microsoft Power BI Desktop:** Dashboard development and data visualization.
- **DAX:** Measures, business calculations, segmentation, and scenario analysis.
- **Power BI Data Modeling:** Relationships and analytical structure.
- **GitHub:** Project documentation and version-controlled presentation.
- **GitHub Pages:** Static project showcase and dashboard previews.

## 9. Dashboard Preview

The screenshots below provide a visual overview of the four report pages and the underlying data model.

For the full interactive experience, the Power BI report must be opened in Power BI Desktop when the `.pbix` file is available.

## 10. Project Limitations

- The dataset is hypothetical and intended for demonstration.
- Forecast results depend on historical patterns and modeling assumptions.
- What-if scenarios represent analytical simulations, not guaranteed business outcomes.
- GitHub Pages provides static previews and does not reproduce Power BI's interactive filtering and cross-highlighting functionality.

## 11. Project Evaluation

**Portfolio Presentation & Analytical Scope: 98/100**

The project brings together several dimensions of retail analytics in a single reporting solution:

- Four connected analytical pages.
- Product and store ABC-XYZ segmentation.
- Revenue forecasting.
- Inventory-related analysis.
- Interactive what-if scenario design within Power BI.
- A documented data model.
- A consistent visual identity and structured project presentation.

The evaluation reflects the analytical scope, dashboard organization, and documentation quality. It is a qualitative self-assessment, not an independently verified industry certification or GitHub ranking.

## 12. About This Project

**Teddy Warm Co.** is a fictional retail analytics case study developed to demonstrate the application of business intelligence, data modeling, DAX, and decision-oriented dashboard design.

The main objective is to connect data analysis with practical business questions and turn reporting into a more useful decision-support process.

---

**Designed and developed as a Power BI portfolio project.**

## About the Author

**Alireza Rezaei**

Biomedical Engineering | Data Analytics

Interested in applying data analytics and business intelligence to improve business performance and support data-driven decision-making.

This project reflects my interest in combining technical knowledge, analytical thinking, and business management.
