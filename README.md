# 📊 Super Sales Dashboard — Power BI

> **"From Data to Decisions: A Sales Optimization Framework"**

An interactive **Power BI business intelligence dashboard** built on the SuperStore Sales dataset. It delivers a complete picture of sales performance, profit trends, regional breakdowns, payment modes, shipping analysis, and year-over-year comparisons — all in one filterable, visually rich report.

---

## 🖼️ Dashboard Preview

![Dashboard Preview](DashBoard.png)

---

## 📁 Project Structure

```
Super-Sales-Dashboard/
│
├── SuperSalesDashboard.pbix        # Power BI report file
├── SuperStore Sales DataSet.xlsx   # Source dataset (Excel)
├── DashBoard.png                   # Dashboard screenshot
└── README.md                       # Project documentation
```

---

## 🎯 Objective

To design a visually rich, interactive sales dashboard that enables business stakeholders to:

- Track total sales, profit, orders, and average delivery days at a glance
- Compare monthly sales and profit year-over-year (2019 vs 2020)
- Analyze performance across regions, segments, categories, and sub-categories
- Understand payment mode preferences and shipping class usage
- Filter the entire report by region with a single click

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Dashboard design & data visualization |
| **Microsoft Excel** | Source data (.xlsx) |
| **DAX** | Calculated measures & KPIs |
| **Power Query** | Data transformation & cleaning |

---

## 📊 Dashboard Visuals — Detailed Breakdown

### 🔢 KPI Cards (Top Center)

| Metric | Value |
|---|---|
| 💰 Total Sales | **1.6M** |
| 📈 Total Profit | **175.3K** |
| 🛒 Total Orders | **22K** |
| 🚚 Avg Ship Day | **4 days** |

---

### 📉 Trend Charts (Center)

- **Monthly Sales by YoY** — Area chart comparing sales month-by-month for 2019 vs 2020, showing consistent growth peaking in **November–December**
- **Monthly Profit by YoY** — Area chart tracking profit trends across both years, revealing seasonal profit spikes

---

### 🍩 Donut Charts (Left Panel)

- **Sales by Region**
  - West: **33%**
  - East: **29%**
  - Central: **22%**
  - South: **16%**

- **Sales by Payment Mode**
  - COD: **43%**
  - Online: **35%**
  - Cards: **22%**

- **Sales by Segment**
  - Consumer: **48%**
  - Corporate: **33%**
  - Home Office: **19%**

---

### 📦 Shipping Analysis (Left Top)

**Avg Delivery Days by Ship Mode:**

| Ship Mode | Avg Days |
|---|---|
| Standard Class | 5 days |
| Second Class | 3 days |
| First Class | 2 days |
| Same Day | 0 days |

---

### 📊 Bar Charts (Right Panel)

**Sales by Sub-Category (Top 3):**
- Phones: **0.20M**
- Chairs: **0.18M**
- Binders: **0.17M**

**Sales by Ship Mode:**
- Standard Class: **0.33M**
- Second Class: **0.11M**
- First Class: **0.08M**
- Same Day: **0.03M**

**Sales by Category:**
- Office Supplies: **0.64M**
- Technology: **0.47M**
- Furniture: **0.45M**

---

### 🎛️ Region Filter (Top Right)

Interactive buttons to filter the entire dashboard by region:
`Select All` | `Central` | `East` | `South` | `West`

---

## 💡 Key Insights

- **Office Supplies** leads in sales volume (0.64M), making it the top-performing category
- **West region** contributes the highest share of sales at 33%
- **COD (Cash on Delivery)** is the most preferred payment method at 43%
- **Consumer segment** dominates with nearly half (48%) of all orders
- **Standard Class** shipping is most used but takes the longest (5 days avg)
- Sales show a strong **year-end surge** (Nov–Dec) in both 2019 and 2020
- **Phones** are the best-selling sub-category at 0.20M

---

## 🚀 How to Open

### Requirements
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) *(free download — Windows only)*

### Steps

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/2004tushar/Super-Sales-Dashboard.git
   ```

2. **Open Power BI Desktop**

3. Go to `File → Open → SuperSalesDashboard.pbix`

4. If prompted about data source, point it to `SuperStore Sales DataSet.xlsx` in the same folder

5. Click **Refresh** to reload the data

---

## 📦 Dataset Overview

The SuperStore Sales dataset contains retail transaction records with these key fields:

| Column | Description |
|---|---|
| `Order ID` | Unique order identifier |
| `Order Date` | Date order was placed |
| `Ship Date` | Date order was shipped |
| `Ship Mode` | Shipping class |
| `Segment` | Customer segment |
| `Region` | Geographic region |
| `Category` | Product category |
| `Sub-Category` | Product sub-category |
| `Sales` | Revenue from order |
| `Quantity` | Items ordered |
| `Discount` | Discount applied |
| `Profit` | Profit earned |
| `Payment Mode` | COD / Online / Cards |

---

## 🙌 Author

**Tushar** — [@2004tushar](https://github.com/2004tushar)

---

## 📄 License

This project is open source and available for educational and portfolio use.
