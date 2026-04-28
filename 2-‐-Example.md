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