# Olist E-Commerce & Supply Chain Optimization Dashboard

End-to-end operational analytics project built in **MySQL** and **Microsoft Excel** analyzing **96,282 delivered orders**, **110,197 sold units**, and **$15.26M in combined product & freight volume** across Brazil.

![Executive Supply Chain Dashboard](images/dashboard_preview.png)

---

## Executive KPI Summary (Top Banner Cards)

| KPI Card | Headline Metric | Operational Finding |
| :--- | :--- | :--- |
| **Logistics Bottleneck** | **23.9%** | Highest state late-delivery rate (**Alagoas - AL** vs. **5.9%** in **São Paulo - SP**) |
| **Top Revenue Driver** | **$1.23M** | #1 revenue-generating category (**Health & Beauty**, 9,465 units) |
| **Retention Gap** | **97.0%** | One-time buyer share (**3.0%** repeat buyers across 93,358 unique customers) |
| **Quality / Review Alert** | **25.4%** | Negative review rate (1–2 stars) in **Office Furniture** (3.52 avg score) |

---

## Dashboard Walkthrough (Chart-by-Chart Insights)

### 1. Middle-Left: Top 10 States by Shipping Delay Rate (%)
* **Source:** [`01_shipping_delays.csv`](03_Excel_Dashboards/01_shipping_delays.csv) | [`02_shipping_delays.sql`](02_SQL_Scripts/02_shipping_delays.sql)
* **Key Insight:** Across **96,282 delivered orders** in 24 Brazilian states, **8.12%** arrived past their promised delivery date (`12.5` avg actual days vs. `24.4` estimated days). Delays cluster heavily in Northeast states—**Alagoas (23.9%)**, **Maranhão (19.7%)**, **Piauí (16.0%)**, and **Ceará (15.3%)**—versus **5.9%** in **São Paulo** (40,494 orders).
* **Recommendation:** Renegotiate regional carrier SLAs and shift fulfillment buffer estimates for Northeast corridors (`AL`, `MA`, `PI`) to prevent expectation mismatches.

### 2. Middle-Center: Top 8 Categories by Revenue
* **Source:** [`02_inventory_velocity.csv`](03_Excel_Dashboards/02_inventory_velocity.csv) | [`03_inventory_velocity.sql`](02_SQL_Scripts/03_inventory_velocity.sql)
* **Key Insight:** Evaluated **$13.22M in item revenue** across **74 product categories** using SQL `RANK()` window functions. Just **13 Fast-Mover categories (17.6% of categories)** generate **71.3% of total revenue ($9.42M)**, led by **Health & Beauty ($1.23M)**, **Watches & Gifts ($1.17M)**, and **Bed Bath Table ($1.02M)**.
* **Recommendation:** Automate safety-stock reorder triggers for the top 13 fast-moving categories while applying targeted bundles or promotional markdowns to long-tail SKUs.

### 3. Middle-Right: Customer Retention Split (%)
* **Source:** [`03_customer_retention.csv`](03_Excel_Dashboards/03_customer_retention.csv) | [`04_customer_retention.sql`](02_SQL_Scripts/04_customer_retention.sql)
* **Key Insight:** Resolved **93,358 unique human buyers** using `customer_unique_id` (separating repeat buyers from transaction-level `customer_id`). Only **3.0% (2,801 customers)** placed repeat orders (averaging **2.11 orders/buyer**), yet repeat buyers deliver **2.05× higher lifetime value** than one-time buyers.
* **Recommendation:** Launch automated 30-day post-delivery win-back campaigns for first-time buyers in high-repeat categories (`Health & Beauty`, `Bed Bath Table`).

### 4. Bottom-Left: Top 10 Categories by Freight Cost Drag (%)
* **Source:** [`04_freight_economics.csv`](03_Excel_Dashboards/04_freight_economics.csv) | [`05_freight_economics.sql`](02_SQL_Scripts/05_freight_economics.sql)
* **Key Insight:** Analyzed **$13.08M item revenue + $2.18M freight spend** (**14.27% overall freight share**). Low-ticket or bulky items face steep shipping drag—peaking at **26.75% in Christmas Supplies** (`$21.27` freight on `$58.25` avg price), **23.31% in Signaling & Security**, and **22.76% in Electronics**.
* **Recommendation:** Introduce minimum order thresholds for free shipping or multi-unit cart bundling on sub-$60 items to absorb fixed shipping costs.

### 5. Bottom-Right: Top 10 Categories by Product Defect Rate (%)
* **Source:** [`05_quality_anomalies.csv`](03_Excel_Dashboards/05_quality_anomalies.csv) | [`06_quality_anomalies.sql`](02_SQL_Scripts/06_quality_anomalies.sql)
* **Key Insight:** Tracked 1–2 star review shares across categories as a proxy for fulfillment friction and product dissatisfaction. **Office Furniture** shows a **25.42% negative review rate** (`3.52` avg rating), followed by **Fashion Male Clothing (25.0%)**, **Fixed Telephony (22.92%)**, and **Audio (21.73%)**; high-volume **Bed Bath Table** sits at **18.31%**.
* **Recommendation:** Audit packaging durability and listing accuracy for top dissatisfaction drivers (`Office Furniture`) and cross-check seller transit times on damaged-in-transit orders.

---

## Tech Stack & Repository Structure
* **Database & Querying:** MySQL 8.0 (`CTEs`, `RANK()` Window Functions, `COALESCE`, Multi-table Joins, `HAVING` volume thresholds)
* **Visualization & Reporting:** Microsoft Excel (Power Query CSV integration, Z-pattern `Executive_Summary` dashboard)
* **Workbook:** [`ECommerce_SupplyChain_Dashboard.xlsx`](03_Excel_Dashboards/ECommerce_SupplyChain_Dashboard.xlsx)
