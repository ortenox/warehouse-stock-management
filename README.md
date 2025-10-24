# Warehouse Stock Management System
End-to-end data warehouse & analytics system for warehouse stock management.

## Modules
- **/database** → ERD & schema
- **/database_functions** → Stored procedures & triggers
- **/data_generator** → Fake data generation (1M+ records)
- **/etl_pipeline** → ETL pipeline for analytics
- **/analytics** → Reports
- **/docs** → Documentation

## How to Run
```bash
pip install -r requirements.txt
python data_generator/generate_data.py
python etl_pipeline/main.py
```
