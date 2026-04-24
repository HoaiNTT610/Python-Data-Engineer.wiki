# Bước 1: Thiết lập môi trường
<pre>
1.1 Tạo thư mục project
mkdir data_engineering_project
cd data_engineering_project
</pre>

<pre>
1.2 Tạo virtual environment
python -m venv venv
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
1.4 Cài thư viện
pip install pandas sqlalchemy psycopg2-binary python-dotenv pytest
pip freeze > requirements.txt
=> ghi danh sách tất cả các thư viện Python đã cài đặt trong môi trường hiện tại vào file
</pre>