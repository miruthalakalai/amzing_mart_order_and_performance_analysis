# Amazing Mart – Order & Delivery Performance Analysis

### 📌 Project Overview
Amazing Mart – Order & Delivery Performance Analysis is a Tableau-based data visualization project designed to explore retail order patterns and delivery performance.

This project analyzes order trends over time, quarterly order distribution, regional distribution, customer segments, shipping modes, and average delivery duration. The visualizations help understand business performance through interactive charts and data-driven insights.

### 🎯 Project Objectives
- Analyze monthly order trends from 2011 to 2013.
- Understand quarterly order distribution.
- Explore state-wise and region-wise distribution.
- Compare shipping modes across customer segments.
- Calculate and analyze average delivery time.
- Present retail data through meaningful visualizations.

### 📊 Visualizations Created
1. **Monthly Order Trend:** Line chart to analyze monthly order patterns from 2011 to 2013.
2. **Quarterly Order Distribution:** Pie chart to compare order distribution across quarters.
3. **Region-wise State Distribution:** Filled map to visualize geographic distribution.
4. **Average Delivery Time by Country:** Comparison of average delivery duration across countries.
5. **Ship Mode vs Customer Segment:** Analysis of shipping methods across customer categories.

### 🧮 Calculated Field
**Delivery Time**
```tableau
DATEDIFF('day', [Order Date], [Ship Date])
```
Calculates the number of days between the order date and shipping date.

### 🛠️ Tools & Technologies
- Tableau
- Data Visualization
- Data Analysis
- Calculated Fields
- Charts and Maps

### 🔍 Key Analysis Areas
- Monthly and quarterly order patterns.
- Geographic distribution of orders.
- Country-wise delivery performance.
- Customer segment and shipping mode comparison.

### 💡 Key Learning Outcomes
- Creating different chart types in Tableau.
- Working with geographic data.
- Creating calculated fields.
- Comparing business measures using visualizations.
- Understanding retail order and delivery performance.

### Tableau Workbook
Tableau Public Workbook: https://public.tableau.com/app/profile/miruthala.m.k/viz/AmazingMartOrderDeliveryPerformanceAnalysis/MonthlyOrderTrendfrom2011to2013

### 📁 Project Files
- Tableau packaged workbook (`.twbx`)
- Project documentation (`.docx`)

### 👩‍💻 Author
**Miruthala M K**

### 🏷️ Tags
`#Tableau` `#RetailAnalytics` `#DataVisualization` `#OrderAnalysis` `#BusinessIntelligence`
