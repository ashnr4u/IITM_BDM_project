# Pizza Cafe Sales Analysis: Evaluating Sales Decline and Management Enhancements

## 📋 Project Overview

This project presents a comprehensive business analytics study conducted for **Pizz The Cafe**, a B2C pizza establishment offering a diverse range of products. The primary objective was to analyze sales data to identify root causes of revenue decline and formulate data-driven strategies for operational improvements, inventory optimization, and enhanced customer satisfaction.

---

## 🎯 Business Problem

The cafe faced significant challenges in managing its diverse product portfolio, leading to:
- Revenue decline across specific months
- Inefficient inventory management
- Suboptimal staffing during peak/off-peak hours
- Lack of data-driven insights for decision-making

This project aimed to address these issues by analyzing historical sales data, identifying patterns, and providing actionable recommendations.

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| **Python** | Advanced data manipulation and visualization (Plotly library) |
| **Microsoft Excel** | Data merging, organization, and preliminary analysis |
| **GitHub** | Data source repository |

**Libraries Used:**
- Plotly (for interactive visualizations)
- Pandas (for data processing)
- Matplotlib/Seaborn (for static visualizations)

---

## 📊 Dataset Description

The analysis utilized secondary data sourced from GitHub, comprising four interconnected tables:

### 1. Orders Data
- `order_id`: Unique order identifier
- `date`: Order placement date
- `time`: Order placement time

### 2. Pizzas Data
- `pizza_id`: Unique pizza identifier (type + size)
- `pizza_type_id`: Foreign key to Pizza Types
- `size`: S, M, L, XL, XXL
- `price`: Price in USD (converted to INR)

### 3. Pizza Types Data
- `pizza_type_id`: Unique identifier
- `name`: Pizza name
- `category`: Classic, Chicken, Supreme, or Veggie
- `ingredients`: Comma-separated ingredient list

### 4. Order Details Data
- `order_details_id`: Unique identifier per pizza in order
- `order_id`: Foreign key to Orders
- `pizza_id`: Foreign key to Pizzas
- `quantity`: Quantity ordered

---

## 🔍 Key Analysis Methods

| Method | Application |
|--------|-------------|
| **Percentages** | Comparative analysis across categories/time periods |
| **Averages** | Monthly/daily revenue normalization |
| **Peak Analysis** | Identifying high-sales days, weeks, and hours |
| **Interquartile Range (IQR)** | Assessing daily sales variability across months |
| **Correlation Coefficients** | Understanding relationships (quantity vs. revenue) |
| **Outlier Detection** | Identifying exceptional/underperforming days |

### Visualization Techniques
- **Bubble Charts:** Monthly revenue vs. quantity sold comparison
- **Heatmaps:** Daily sales distribution and pizza performance
- **Box Plots:** Revenue variability and outlier identification
- **Tables:** Organized data presentation for trend identification

---

## 📈 Key Findings

### Revenue & Sales Trends
- **Total Annual Revenue:** ₹6,87,00,244
- **Total Pizzas Sold:** 49,574
- **Average Monthly Revenue:** ₹57,25,020.35
- **Top Performing Month:** July (₹60,94,863.60)
- **Lowest Performing Month:** October (₹53,78,318.40)

### Daily Operations
- **Operational Days:** 358 out of 365 days
- **Average Daily Revenue:** ₹1,91,900
- **Peak Days:** Friday (highest), Sunday (lowest)
- **Peak Hours:** 12:00-13:00, 17:00-19:00

### Product Performance
- **Top Pizzas:** Barbecue Chicken and Thai Chicken (consistently top-selling)
- **Size Preferences:** 
  - Chicken/Supreme/Veggie: L size preferred
  - Classic: S size preferred
- **Category Ingredients:** 54 unique ingredients, 38 exclusive to categories

### Correlation Insights
- **0.997** correlation between quantity sold and revenue (strong positive)
- **-0.68** correlation between unique order ID count and average quantity per order (moderate negative)

---

## 💡 Recommendations

### 1. Operational Improvements
- **Maintain full operations** during high-demand months (October)
- **Optimize staffing** during peak hours (12-14:00, 17-19:00) and reduce during quiet periods
- **Cross-train staff** to handle multiple roles for better flexibility

### 2. Marketing & Promotions
- **Targeted campaigns** for low-performing months (February, June)
- **"Friday Feast"** promotions to boost peak day revenue
- **Upselling/Cross-selling** strategies for months with low average quantity per order
- **Bundle deals** and "Buy one, get one half-off" offers

### 3. Inventory Management
- **Focus on L size** inventory for Chicken, Supreme, Veggie categories
- **Boost S size promotions** for Classic category
- **Bulk purchasing** for common ingredients (Tomatoes, Red Onions, Garlic, Mushrooms)
- **Reassess underperforming pizzas** (dark blue/violet heatmap regions)

### 4. Product Strategy
- **Highlight popular pizzas** (Barbecue Chicken, Thai Chicken) in promotions
- **Consider menu revisions** for consistently underperforming items

---

## 📊 Sample Visualizations

The project includes the following visualizations:
1. Monthly Revenue Bubble Chart
2. Daily Revenue Heatmap
3. Box Plot of Month-wise Daily Revenue
4. Peak Hours Line Chart
5. Size Distribution by Category Charts
6. Pizza Performance Heatmap (by month)
7. Outlier Analysis Charts

---

## 🎓 Lessons Learned

- **Data Integration:** Merging multiple tables (Orders, Pizzas, Types, Details) requires careful handling of foreign keys
- **Visualization Selection:** Different chart types (bubble, heatmap, box plot) provide unique perspectives on the same data
- **Seasonal Patterns:** End-of-year months show higher variability and potential revenue drops
- **Actionable Insights:** Correlations and outliers can directly inform operational decisions

---

## 🚀 Future Scope

- **Predictive Analytics:** Implement sales forecasting models for better inventory planning
- **Customer Segmentation:** Analyze customer behavior patterns for targeted marketing
- **Real-time Dashboard:** Build a Power BI/Tableau dashboard for ongoing monitoring
- **A/B Testing:** Test promotional strategies to measure effectiveness
- **Expansion Analysis:** Use insights for menu expansion or new location planning

---

## 📁 Repository Structure

```
├── data/
│   ├── orders.csv
│   ├── pizzas.csv
│   ├── pizza_types.csv
│   └── order_details.csv
├── notebooks/
│   └── analysis.ipynb
├── visualizations/
│   ├── monthly_revenue_bubble.png
│   ├── daily_revenue_heatmap.png
│   ├── box_plots.png
│   └── pizza_performance_heatmap.png
├── reports/
│   └── final_submission.pdf
└── README.md
```

---

## 👤 Author

**Ashutosh Narayan**  

---

## 🔗 Dataset Source

[GitHub Repository - Pizza Sales Data](https://github.com/PatelYash07/Pizza-sales)

---

## 📝 License

This project is for academic purposes as part of the BDM Capstone Project at IIT Madras.

---

*Last Updated: June 2026*
