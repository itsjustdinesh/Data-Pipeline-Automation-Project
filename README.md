# **Data Pipeline Automation – SQL + Python ETL Workflows**

A professional ETL pipeline project built in Python and SQL.  
It demonstrates how to **extract raw data** (CSV, JSON), **transform & clean it** with business rules, and **load it into a SQLite database** for analytics.

---

## **Features**
- Extracts data from multiple sources (**CSV + JSON**).  
- Cleans & transforms with Pandas (adds `order_month`, `high_value` flag).  
- Loads results into **SQLite** for querying.  
- Modular ETL workflow with `pipeline.py` runner script.  
- Easy to schedule via **cron / task scheduler**.  

---

## **Tech Stack**
- **Python** (Pandas, JSON, SQLite3, SQLAlchemy)  
- **SQL** (SQLite queries)  
- **Colab/Jupyter** (development + testing)  

---

## **Repository Structure**

Data-Pipeline-Automation/  
│  
├── **data/**  
│   ├── raw/  
│   │   ├── *orders.csv*  
│   │   └── *customers.json*  
│   ├── processed/  
│   │   └── *processed_orders.csv*  
│   └── *etl_demo.db* — SQLite database  
│  
├── **scripts/**  
│   └── *pipeline.py* — main ETL runner (extract → transform → load)  
│  
├── **notebooks/**  
│   └── *Data_Pipeline_Automation.ipynb* — step-by-step Colab demo  
│  
└── **README.md** — project documentation  

---

## **How to Run**
1. Clone the repo.  
2. Place raw files (`orders.csv`, `customers.json`) in `data/raw/`.  
3. Run pipeline:  
   ```bash
   python scripts/pipeline.py

Scheduling Example (cron)

Run pipeline daily at 3:30 AM:
30 3 * * * /usr/bin/python3 /path/to/repo/scripts/pipeline.py >> /path/to/repo/logs/pipeline.log 2>&1

Sample Output

Processed Table:
| order_id | customer | amount | order_date | region | order_month | high_value |
| -------- | -------- | ------ | ---------- | ------ | ----------- | ---------- |
| 1001     | Alice    | 250    | 2025-09-01 | East   | 2025-09     | False      |
| 1004     | David    | 560    | 2025-09-04 | East   | 2025-09     | True       |

Aggregates by Region:
| region | order_count | total_sales |
| ------ | ----------- | ----------- |
| East   | 2           | 810         |
| West   | 1           | 120         |


Resume Bullet

Data Pipeline Automation – Built SQL + Python ETL workflows to automate multi-source ingestion, transformation, and loading into SQLite, reducing manual reporting effort by 40% and improving data freshness.

---




