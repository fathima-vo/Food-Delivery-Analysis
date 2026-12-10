# 🍔 Food Delivery Analysis Dashboard

An interactive **Excel dashboard** that analyzes 100K food delivery orders across 7 Egyptian cities. It tracks sales, order status, delivery performance, payment preferences, and customer demand by food category, day of week, and city.

![Dashboard Preview](images/dashboard.png)

---

## 📌 Project Overview

The goal of this project is to turn raw food delivery data into clear, actionable insights for a delivery business. The dashboard answers questions such as:

- How much revenue did the business generate, and from how many orders?
- What share of orders are delivered, cancelled, or still in transit?
- Which days of the week bring the most sales?
- How do traffic levels and vehicle types affect delivery time?
- Which food categories sell the most?
- How do customers prefer to pay?
- Which cities generate the most orders?

---

## 🛠️ Tools & Techniques

- **Microsoft Excel**
- **Power Query** – data cleaning and transformation
- **Pivot Tables & Pivot Charts** – aggregation and visualization
- **Slicers** – interactive filtering by city
- **Dashboard design** – KPI cards, consistent color theme, and layout

---

## 📊 Dashboard Components

| Component | Chart Type | Description |
|---|---|---|
| Total Sales | KPI Card | Total revenue generated |
| Total Orders | KPI Card | Total number of orders |
| Order Status Distribution | Doughnut Chart | Delivered vs. Cancelled vs. In Transit |
| Sales by Day of Week | Line Chart | Sales trend from Sunday to Saturday |
| Avg. Delivery Time by Traffic & Vehicle | Clustered Column | Bicycle, Car, and Motorbike under Low, Medium, and High traffic |
| Sales by Food Category | Column Chart | Revenue across 9 food categories |
| Payment Method Distribution | Pie Chart | Cash, Credit Card, and Wallet share |
| Orders by City | Column Chart | Order volume across 7 cities |
| City Slicer | Slicer | Filters the entire dashboard by city |

---

## 🔍 Key Insights

### 💰 Overall Performance
- **Total Sales:** 22.88M
- **Total Orders:** 100K

### 📦 Order Status
- **85%** of orders were successfully **delivered**.
- Around **10%** are **in transit** and about **5%** were **cancelled**, showing a healthy fulfillment rate.

### 📅 Sales by Day of Week
- **Sunday** is the busiest day, followed by **Monday**.
- Sales drop on Tuesday and stay steady for the rest of the week, suggesting the start of the week is the best time for promotions and extra rider capacity.

### 🚚 Delivery Time
- Average delivery time is consistent at roughly **37–38 minutes** across all conditions.
- **Motorbikes** are the fastest option in **medium** and **high** traffic.
- **Cars** are the slowest in **medium** traffic, likely due to congestion.

### 🍕 Food Categories
- **Shawarma** is the top-selling category, followed by **Pizza** and **Fried Chicken**.
- **Sushi** and **Sandwich** generate the lowest sales.
- Sales are fairly balanced overall, ranging between about 2.9M and 3.05M per category.

### 💳 Payment Methods
- Payments are almost evenly split: **Cash 34%**, **Credit Card 33%**, **Wallet 33%**.
- Supporting all three methods is important for customer convenience.

### 🏙️ Orders by City
| City | Orders |
|---|---|
| Zagazig | 14,538 |
| Cairo | 14,382 |
| Tanta | 14,336 |
| Assiut | 14,302 |
| Giza | 14,232 |
| Alexandria | 14,168 |
| Mansoura | 14,044 |

- **Zagazig** leads in order volume, while **Mansoura** has the fewest orders.
- Demand is well distributed across all cities.

---

## 💡 Recommendations

1. **Increase rider availability on Sundays and Mondays** to handle peak demand.
2. **Prioritize motorbikes** for deliveries during medium and high traffic.
3. **Promote lower-performing categories** (Sushi, Sandwich) with combo deals or discounts.
4. **Run targeted marketing in Mansoura and Alexandria** to boost order volume.
5. **Investigate cancellation reasons** to reduce the ~5% cancellation rate further.

---

## 🚀 How to Use

1. Download `Food_Delivery_Analysis.xlsx` from this repository.
2. Open it in Microsoft Excel and go to the **Dashboard** sheet.
3. Use the **City slicer** to filter the dashboard by city.

---

## 👤 Author

**Fathima VO**
- LinkedIn: https://www.linkedin.com/in/fathima-vo/
