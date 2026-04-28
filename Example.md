# Bước 1: Thiết lập môi trường
<pre>
1.1 Tạo thư mục project
mkdir data_engineering_project
cd data_engineering_project
</pre>

<pre>
1.2 Tạo virtual environment
python -m venv venv
hoặc
"C:\Program Files\Python314\python.exe" -m venv venv
# Kích hoạt
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate         # Windows
</pre>

<pre>
1.3 Tạo cấu trúc thư mục chuẩn
data_engineering_project/
├── data/
│   ├── raw/               # dữ liệu thô
│   └── processed/         # dữ liệu đã xử lý
├── src/                   # mã nguồn chính
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│   ├── utils.py
├── tests/                 # unit test
├── config.py              # cấu hình
├── requirements.txt
├── dags/                  # Airflow DAGs (nếu dùng)
└── main.py                # pipeline chính
</pre>

<pre>
Tạo file cho src:
type nul > src\__init__.py
Tạo file cho tests:
type nul > tests\__init__.py

ý nghĩa: 
- Có __init__.py: Thư mục = Package
- Không có __init__.py: Thư mục = Folder thường
</pre>

<pre>
1.4 Cài thư viện
pip install pandas sqlalchemy psycopg2-binary python-dotenv pytest
pip freeze > requirements.txt
=> ghi danh sách tất cả các thư viện Python đã cài đặt trong môi trường hiện tại vào file
</pre>

# Bước 2: Tạo các file python

## Tạo file config.py
<pre>
import os
from dotenv import load_dotenv

load_dotenv()
# Giải thích:
# Hàm load_dotenv() đến từ thư viện python-dotenv.
# Nó có nhiệm vụ tìm file có tên là .env trong thư mục dự án
# - đọc các cặp "khóa-giá trị" bên trong đó
# - và nạp chúng vào biến môi trường của hệ thống (OS environment variables).

# Đường dẫn thư mục
RAW_DATA_PATH = "data/raw/"
PROCESSED_DATA_PATH = "data/processed/"

# Cấu hình Database
# Nếu không tìm thấy DATABASE_URL trong .env, nó sẽ dùng giá trị mặc định phía sau
DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://user:pass@localhost:5432/sales_db")

# API keys
API_KEY = os.getenv("API_KEY")
</pre>

Tạo file .env:
<pre>
DATABASE_URL=postgresql://admin:secret@localhost:5432/mydb
API_KEY=abcd-1234-efgh
DEBUG=True
# Giải thích:
# - Việc sử dụng file .env giúp tách biệt dữ liệu nhạy cảm (như mật khẩu Database, API Key) ra khỏi mã nguồn
# - File .env (Lưu cục bộ, không đưa lên GitHub)
</pre>

## Tạo file Extract/Transform/load

src/extract.py
<pre>
import pandas as pd
import os
from config import RAW_DATA_PATH

def extract_csv(file_path: str) -> pd.DataFrame:
    """Đọc dữ liệu từ CSV"""
    df = pd.read_csv(file_path)
    print(f"✅ Extracted {len(df)} rows from {file_path}")
    return df

def extract_multiple(file_list: list) -> dict:
    """Đọc nhiều file"""
    data_dict = {}
    for f in file_list:
        name = os.path.basename(f).split('.')[0]
        data_dict[name] = pd.read_csv(f)
    return data_dict

# Giả lập từ API
def extract_from_api(url: str) -> pd.DataFrame:
    import requests
    response = requests.get(url)
    return pd.DataFrame(response.json())
</pre>

src/transform.py
<pre>
import pandas as pd

def clean_sales_data(df: pd.DataFrame) -> pd.DataFrame:
    """Làm sạch dữ liệu bán hàng"""
    # Xóa trùng lặp
    df = df.drop_duplicates()
    
    # Xử lý missing values
    df['revenue'] = df['revenue'].fillna(0)
    df['date'] = pd.to_datetime(df['date'], errors='coerce')
    
    # Tạo cột mới
    df['year_month'] = df['date'].dt.to_period('M')
    
    # Lọc outlier (revenue > 0)
    df = df[df['revenue'] >= 0]
    
    print(f"✅ Transformed: {len(df)} rows remaining")
    return df

def aggregate_sales(df: pd.DataFrame) -> pd.DataFrame:
    """Tổng hợp theo tháng"""
    agg_df = df.groupby(['product_id', 'year_month']).agg({
        'revenue': 'sum',
        'quantity': 'sum'
    }).reset_index()
    return agg_df
</pre>

src/load.py
<pre>
from sqlalchemy import create_engine
import pandas as pd
from config import DATABASE_URL

def load_to_postgres(df: pd.DataFrame, table_name: str, if_exists='replace'):
    """Lưu DataFrame vào PostgreSQL"""
    engine = create_engine(DATABASE_URL)
    with engine.connect() as conn:
        df.to_sql(table_name, conn, if_exists=if_exists, index=False)
        print(f"✅ Loaded {len(df)} rows into {table_name}")

def save_to_parquet(df: pd.DataFrame, path: str):
    """Lưu dạng Parquet (hiệu suất cao)"""
    df.to_parquet(path, index=False)
    print(f"✅ Saved parquet to {path}")
</pre>

# Bước 3: Unit test

<pre>
Unit Test là việc kiểm tra các "đơn vị" logic nhỏ nhất của code một cách độc lập
- một hàm xử lý dữ liệu
- một câu lệnh SQL
- hay một component trong pipeline ETL
mục tiêu là đảm bảo từng mảnh ghép nhỏ nhất hoạt động đúng trước khi ghép chúng lại với nhau
</pre>

tests/test_transform.py
<pre>
import pytest
import pandas as pd
from src.transform import clean_sales_data

def test_clean_sales_data():
    data = {
        'date': ['2025-01-01', 'invalid', '2025-01-03'],
        'revenue': [100, None, -50],
        'product_id': [1,1,2]
    }
    df = pd.DataFrame(data)
    cleaned = clean_sales_data(df)
    
    assert 'date' in cleaned.columns
    assert cleaned['revenue'].min() >= 0
    assert len(cleaned) == 1  # chỉ giữ dòng hợp lệ
</pre>
Chạy test: pytest tests/

# Bước 4: File main Python

main.py
<pre>
from src.extract import extract_csv
from src.transform import clean_sales_data, aggregate_sales
from src.load import load_to_postgres, save_to_parquet
from config import RAW_DATA_PATH, PROCESSED_DATA_PATH
import os

def run_etl():
    # Extract
    raw_df = extract_csv(os.path.join(RAW_DATA_PATH, "sales.csv"))
    
    # Transform
    clean_df = clean_sales_data(raw_df)
    agg_df = aggregate_sales(clean_df)
    
    # Load
    load_to_postgres(clean_df, "sales_cleaned", if_exists='replace')
    load_to_postgres(agg_df, "sales_monthly", if_exists='replace')
    save_to_parquet(agg_df, os.path.join(PROCESSED_DATA_PATH, "monthly_sales.parquet"))
    
    print("🎉 ETL pipeline completed successfully!")

if __name__ == "__main__":
    run_etl()
</pre>

Chạy thử: python main.py

# Bước 5: Tự động hóa

## Tự động hóa với cron

<pre>
crontab -e
# Thêm dòng: chạy mỗi ngày lúc 6h sáng
0 6 * * * cd /path/to/project && /path/to/venv/bin/python main.py >> logs/etl.log 2>&1
</pre>

## Tự động hóa với Apache Airflow

Tạo dags/sales_etl_dag.py:
<pre>
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime, timedelta
import sys
sys.path.append('/path/to/project')
from main import run_etl

default_args = {
    'owner': 'data_engineer',
    'depends_on_past': False,
    'start_date': datetime(2025, 1, 1),
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

dag = DAG(
    'sales_etl_daily',
    default_args=default_args,
    description='ETL pipeline for sales data',
    schedule_interval='0 6 * * *',  # 6 AM daily
    catchup=False,
)

etl_task = PythonOperator(
    task_id='run_etl_pipeline',
    python_callable=run_etl,
    dag=dag,
)
</pre>

Chạy Airflow:
<pre>
airflow db init
airflow webserver -p 8080
airflow scheduler
</pre>

# Bước 6: Logging & Monitoring

Tạo file ghi log: src/utils.py
<pre>
import logging

def setup_logger(name: str, log_file: str = "etl.log"):
    logger = logging.getLogger(name)
    logger.setLevel(logging.INFO)
    
    fh = logging.FileHandler(log_file)
    fh.setFormatter(logging.Formatter('%(asctime)s - %(levelname)s - %(message)s'))
    logger.addHandler(fh)
    
    return logger
</pre>

Sử dụng trong main.py:
<pre>
from src.utils import setup_logger
logger = setup_logger("etl")
logger.info("Starting ETL process")
</pre>

# Bước 7: Đóng gói với Docker

dockerfile:
<pre>
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "main.py"]
</pre>

Build & chạy:
<pre>
docker build -t data_engineer_etl .
docker run --network host data_engineer_etl
</pre>

# Project chuẩn DE:

<pre>
# 🔴 Project HIỆN TẠI (đơn giản)
data_engineering_project/
├── data/
│   ├── raw/               # dữ liệu thô
│   └── processed/         # dữ liệu đã xử lý
├── src/                   # mã nguồn chính
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│   ├── utils.py
├── tests/                 # unit test
├── config.py              # cấu hình
├── requirements.txt
├── dags/                  # Airflow DAGs (nếu dùng)
└── main.py                # pipeline chính

# ✅ Project CHUẨN của Data Engineer
data_engineering_project/
├── orquestration/
│   ├── dags/                  # Airflow DAGs
│   ├── operators/             # Custom operators
│   └── sensors/               # Kiểm tra data availability
├── dbt/                       # DBT cho transformation
│   ├── models/
│   │   ├── staging/          # Clean data
│   │   ├── marts/            # Kimball dimensional models
│   │   └── metrics/          # Business metrics
│   └── tests/                # Data tests
├── quality/
│   ├── great_expectations/   # Data validation
│   ├── soda/                 # Data quality monitoring
│   └── validation_rules.yml
├── monitoring/
│   ├── prometheus.yml        # Metrics collection
│   ├── grafana/              # Dashboards
│   └── alerts/               # Slack/Email alerts
├── infrastructure/
│   ├── terraform/            # IaC for cloud
│   ├── kubernetes/           # K8s manifests
│   └── docker-compose.yml
├── streaming/                # Nếu có real-time
│   ├── kafka_producer.py
│   ├── spark_streaming.py
│   └── kafka_consumer.py
├── tests/
│   ├── unit/                 # Unit tests
│   ├── integration/          # Integration tests
│   └── performance/          # Load tests
├── docs/
│   ├── data_dictionary.md    # Metadata
│   ├── erd.png               # Entity relationship
│   └── runbook.md           # Troubleshooting
└── scripts/
    ├── backfill.py           # Xử lý dữ liệu quá khứ
    ├── migrate_schema.py     # Schema evolution
    └── seed_data.py          # Sample data
</pre>