# 🥛 AMUL Milk Production & Sales Analyst System

**Developed by:** Krupa Brahmbhatt | 12202040701083  
**College:** MBIT — Computer Engineering  
**Internship:** The Kaira Co-operative Milk Producers' Union (AMUL), Anand, Gujarat  
**Duration:** 26 December 2025 – 14 April 2026  

---

## 📋 Project Overview

A complete **Data Analytics Web Application** for AMUL's milk production and sales operations.  
Includes **58,400+ production records**, **58,400+ sales records**, **200 farmer profiles**, and **10 interactive charts**.

---

## 🗂️ Project Structure

```
milk_project/
├── app.py                 ← Flask web application (16 API endpoints)
├── generate_data.py       ← Dataset generator (run once)
├── generate_charts.py     ← Chart generator (run once)
├── README.md
├── data/
│   ├── milk_production.csv   ← 58,400 production records (2 years)
│   ├── milk_sales.csv        ← 58,400 sales records (2 years)
│   └── farmers.csv           ← 200 farmer profiles
├── templates/
│   ├── base.html          ← Base layout (dark AMUL theme)
│   ├── index.html         ← Executive Dashboard
│   ├── production.html    ← Production Analysis
│   ├── sales.html         ← Sales & Revenue
│   ├── farmers.html       ← Farmer Procurement Data
│   └── reports.html       ← Annual Reports
└── static/
    └── charts/            ← 10 pre-generated PNG charts
```

---

## 🚀 Setup & Run

### 1. Install Dependencies
```bash
pip install flask pandas numpy matplotlib seaborn scikit-learn openpyxl
```

### 2. Generate Data & Charts (already done — skip if files exist)
```bash
python3 generate_data.py
python3 generate_charts.py
```

### 3. Run the Application
```bash
python3 app.py
```

### 4. Open in Browser
```
http://localhost:5050
```

---

## 📊 Features

### Dashboard
- 8 KPI cards (Total Revenue, Profit, Production, YoY Growth, etc.)
- Monthly revenue trend chart (2023 vs 2024)
- Category revenue donut chart
- Region-wise revenue bar chart
- Year-on-year comparison table

### Production Analysis
- Seasonal heatmap across all 8 product categories
- Monthly production summary with filters
- Region-wise production bars
- Quality grade distribution (Grade A/B/C)

### Sales & Revenue
- Product performance leaderboard (all 10 products)
- Cumulative revenue growth chart
- Profit margin by category
- Monthly and category breakdowns

### Farmer Data
- 200 farmer profiles with pagination
- Region-wise procurement bars
- Quality metrics (fat%, protein%)
- Filter by region

### Annual Reports
- Year selector (2023 / 2024)
- Best month, product, and region highlights
- Full monthly breakdown table
- Category performance with share %

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.x, Flask |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Frontend | HTML5, CSS3, Vanilla JS |
| Database | CSV (SQLite-ready) |

---

## 📈 Dataset Summary

| Dataset | Records | Period |
|---------|---------|--------|
| Milk Production | 58,400 | Jan 2023 – Dec 2024 |
| Sales Records | 58,400 | Jan 2023 – Dec 2024 |
| Farmer Profiles | 200 | Static reference data |

**Products:** Amul Gold Milk, Amul Taaza, Amul Shakti, Amul Butter, Amul Cheese,  
Amul Ice Cream, Amul Ghee, Amul Paneer, Amul Curd, Amul Lassi  

**Regions:** Gujarat, Maharashtra, Rajasthan, Delhi, Uttar Pradesh, Karnataka, Tamil Nadu, West Bengal  

---

## 📡 API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/kpis` | All KPI summary metrics |
| `GET /api/production/monthly` | Monthly production data |
| `GET /api/production/by-category` | Production by category |
| `GET /api/production/by-region` | Production by region |
| `GET /api/production/quality` | Quality grade distribution |
| `GET /api/production/seasonal` | Seasonal breakdown |
| `GET /api/sales/monthly` | Monthly sales & revenue |
| `GET /api/sales/by-product` | Per-product performance |
| `GET /api/sales/by-region` | Region-wise sales |
| `GET /api/sales/yearly-comparison` | YoY comparison |
| `GET /api/sales/top-products` | Top N products |
| `GET /api/sales/category-breakdown` | Category analysis |
| `GET /api/farmers/summary` | Farmer KPIs |
| `GET /api/farmers/by-region` | Region-wise farmers |
| `GET /api/farmers/list` | Paginated farmer directory |
| `GET /api/reports/annual` | Full annual report |
