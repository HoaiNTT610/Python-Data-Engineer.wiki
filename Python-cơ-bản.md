# Kiểu dữ liệu
<pre>
int: 10, -5
float: 10.5, 3.14
str: "Hello", 'DE'
bool: True, False
</pre>

<pre>
Ép kiểu:
int(x): Chuyển sang số nguyên.
float(x): Chuyển sang số thực.
str(x): Chuyển mọi thứ thành chuỗi để nối chuỗi hoặc lưu trữ văn bản.
</pre>

<pre>
Trong các hệ thống dữ liệu lớn (Big Data), việc chọn đúng kiểu giữ liệu int32 hay int64...
sẽ giúp tối ưu bộ nhớ:
- quyết định hệ thống của bạn chạy nhanh hay chậm
- tốn ít hay nhiều tiền server.
</pre>

# Hàm lambda, map, filter, reduce

## Lambda
<pre>so_input = input("Nhập tuổi:")

try:
  tuoi = int(so_input)

  if tuoi <= 0:
    print(f"Tuổi {tuoi} không hợp lệ")
  else:
    tuoi = tuoi + 30
    print(f"Tuổi sau 30 năm là : {tuoi} ")
except Exception as e:
  print(f"Lỗi {e} - Loại {type(e).__name__}")
Hàm "dùng một lần" không cần đặt tên

# CÁCH CŨ: Phải định nghĩa hàm riêng (rườm rà)
def double(x):
    return x * 2

result = list(map(double, [1, 2, 3, 4]))

# CÁCH MỚI: Lambda ngay tại chỗ (gọn)
result = list(map(lambda x: x * 2, [1, 2, 3, 4]))
print(result)  # [2, 4, 6, 8]
</pre>

<pre>
Cú pháp cơ bản: lambda arguments: expression
</pre>

<pre>
Làm sạch dữ liệu (Data Cleaning)
# Chuyển đổi giá trị null thành 0
fill_na = lambda x: x if x is not None else 0

# Chuẩn hóa chữ thường
normalize_str = lambda x: x.lower().strip() if isinstance(x, str) else x

# Xử lý outlier
cap_outlier = lambda x: min(max(x, 0), 100)  # Giới hạn trong [0,100]

# Áp dụng cho list/column
raw_data = [None, 25, 500, "  HELLO  ", 75]
cleaned = [fill_na(x) for x in raw_data]
normalized = [normalize_str(x) for x in cleaned]
</pre>

<pre>
Biến đổi kiểu dữ liệu (Type Casting)
# Chuyển string thành int (xử lý lỗi)
to_int = lambda x: int(x) if str(x).isdigit() else None

# Chuyển thành datetime
to_date = lambda x: pd.to_datetime(x, errors='coerce') if x else None

# Format số thập phân
format_decimal = lambda x: f"{x:.2f}" if isinstance(x, (int, float)) else x

# Ví dụ
values = ["123", "abc", "45.67", None]
integers = [to_int(v) for v in values]  # [123, None, None, None]
</pre>

<pre>
Trong Pandas (EDA & Transformations)
import pandas as pd

df = pd.DataFrame({
    'temperature': [25, -999, 30, -999, 28],
    'status': ['active', 'INACTIVE', 'Active', 'pending', 'active']
})

# Replace missing indicator
df['temp_clean'] = df['temperature'].apply(lambda x: None if x == -999 else x)

# Standardize status
df['status_std'] = df['status'].apply(lambda x: x.lower().strip())

# Tính toán cột mới
df['temp_c_to_f'] = df['temp_clean'].apply(lambda x: x * 9/5 + 32 if x else None)

# Filter và transform cùng lúc
high_temp = df[df['temperature'].apply(lambda x: x > 20)]
</pre>

<pre>
Trong PySpark (Big Data)
from pyspark.sql import SparkSession
from pyspark.sql.functions import udf, col
from pyspark.sql.types import StringType, IntegerType

spark = SparkSession.builder.appName("DataEngineer").getOrCreate()

# UDF với lambda
clean_name_udf = udf(lambda name: name.upper() if name else "UNKNOWN", StringType())

df = spark.createDataFrame([("john", 25), (None, 30), ("jane", 28)], ["name", "age"])

# Áp dụng
df_clean = df.withColumn("name_clean", clean_name_udf(col("name")))

# Lambda trong filter
df_filtered = df.filter(lambda row: row.age > 25)

# Aggregate với lambda
from pyspark.sql.functions import expr
df_grouped = df.groupBy("age").agg(expr("sum(age)").alias("total"))
</pre>

## Map
<pre>
Biến đổi toàn bộ dữ liệu

# map(function, iterable) -> trả về iterator

# VÍ DỤ 1: Chuyển đổi kiểu dữ liệu
str_numbers = ['1', '2', '3', '4', '5']
int_numbers = list(map(int, str_numbers))
print(int_numbers)  # [1, 2, 3, 4, 5]

# VÍ DỤ 2: Áp dụng phép tính
numbers = [1, 2, 3, 4, 5]
doubled = list(map(lambda x: x * 2, numbers))
print(doubled)  # [2, 4, 6, 8, 10]

# VÍ DỤ 3: Map với nhiều iterable
a = [1, 2, 3]
b = [10, 20, 30]
sums = list(map(lambda x, y: x + y, a, b))
print(sums)  # [11, 22, 33]

# VÍ DỤ 4: Map với hàm có sẵn
names = ['  alice  ', '  bob  ', '  charlie  ']
cleaned = list(map(str.strip, names))
print(cleaned)  # ['alice', 'bob', 'charlie']
</pre>

<pre>
Ví dụ thực tế
# 1. Xử lý cột trong CSV (đọc file)
import csv

with open('sales.csv', 'r') as f:
    reader = csv.DictReader(f)
    # Chuyển amount từ string sang float
    sales = list(map(lambda row: {**row, 'amount': float(row['amount'])}, reader))

# 2. Chuẩn hóa dữ liệu từ database
db_records = [
    (1, 'Alice', '2024-01-15', '100.5'),
    (2, 'Bob', '2024-01-16', '200.75'),
    (3, 'Charlie', '2024-01-17', '150.25')
]

# Transform thành list of dicts
transformed = list(map(
    lambda r: {'id': r[0], 'name': r[1], 'date': r[2], 'amount': float(r[3])},
    db_records
))
print(transformed)

# 3. Xử lý batch data (kết hợp với chunk)
def process_batch(batch):
    # Giả sử batch là list các dict
    return list(map(lambda x: {**x, 'processed': True, 'timestamp': datetime.now()}, batch))

# 4. Tính toán trên nhiều cột cùng lúc
prices = [100, 200, 300]
quantities = [2, 3, 1]
tax_rate = 0.1

# Tính tổng tiền sau thuế cho từng sản phẩm
totals = list(map(lambda p, q: p * q * (1 + tax_rate), prices, quantities))
print(totals)  # [220.0, 660.0, 330.0]

# 5. Map với dictionary (cập nhật giá trị)
users = [
    {'id': 1, 'name': 'Alice', 'age': 30},
    {'id': 2, 'name': 'Bob', 'age': 25},
    {'id': 3, 'name': 'Charlie', 'age': 35}
]

# Tăng tuổi lên 1 cho tất cả
updated_users = list(map(lambda u: {**u, 'age': u['age'] + 1}, users))
print(updated_users)
</pre>

## Filter
<pre>
Cú pháp:
# filter(function, iterable) -> trả về iterator với phần tử function trả về True

# VÍ DỤ 1: Lọc số chẵn
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4, 6, 8, 10]

# VÍ DỤ 2: Lọc bỏ giá trị falsy (None, 0, '', False)
data = [0, 1, '', 'hello', None, True, False, 100]
clean_data = list(filter(None, data))  # None là hàm loại bỏ falsy
print(clean_data)  # [1, 'hello', True, 100]

# VÍ DỤ 3: Lọc chuỗi có độ dài > 3
words = ['cat', 'dog', 'elephant', 'bird', 'fox']
long_words = list(filter(lambda w: len(w) > 3, words))
print(long_words)  # ['elephant', 'bird']
</pre>

<pre>
Ví dụ thực tế
# 1. Lọc giao dịch bất thường
transactions = [
    {'id': 1, 'amount': 100, 'status': 'completed'},
    {'id': 2, 'amount': 5000, 'status': 'completed'},
    {'id': 3, 'amount': 50, 'status': 'pending'},
    {'id': 4, 'amount': 10000, 'status': 'completed'},
    {'id': 5, 'amount': 200, 'status': 'failed'}
]

# Lọc giao dịch thành công và > 1000
large_completed = list(filter(
    lambda t: t['status'] == 'completed' and t['amount'] > 1000,
    transactions
))
print(large_completed)  # id 2 và 4

# 2. Lọc dữ liệu theo nhiều điều kiện
logs = [
    {'level': 'ERROR', 'message': 'Database connection failed', 'timestamp': '2024-01-15 10:00:00'},
    {'level': 'INFO', 'message': 'User logged in', 'timestamp': '2024-01-15 10:05:00'},
    {'level': 'ERROR', 'message': 'API timeout', 'timestamp': '2024-01-15 10:10:00'},
    {'level': 'WARNING', 'message': 'High memory usage', 'timestamp': '2024-01-15 10:15:00'},
]

# Lọc các log ERROR có chứa 'timeout'
critical_errors = list(filter(
    lambda log: log['level'] == 'ERROR' and 'timeout' in log['message'].lower(),
    logs
))
print(critical_errors)

# 3. Lọc dữ liệu từ file CSV lớn (dùng generator)
import csv

def filter_csv(file_path, condition_func):
    """Đọc CSV và lọc theo điều kiện (dùng generator)"""
    with open(file_path, 'r') as f:
        reader = csv.DictReader(f)
        for row in reader:
            if condition_func(row):
                yield row

# Chỉ lấy giao dịch > 1000
high_value_transactions = filter_csv('sales.csv', lambda r: float(r['amount']) > 1000)

# Duyệt kết quả (không load hết vào RAM)
for trans in high_value_transactions:
    print(trans)

# 4. Lọc và transform cùng lúc (kết hợp map + filter)
users = [
    {'name': 'Alice', 'age': 17},
    {'name': 'Bob', 'age': 25},
    {'name': 'Charlie', 'age': 16},
    {'name': 'David', 'age': 30}
]

# Lấy tên của user >= 18 tuổi
adult_names = list(map(
    lambda u: u['name'],
    filter(lambda u: u['age'] >= 18, users)
))
print(adult_names)  # ['Bob', 'David']

# 5. Xóa duplicate bằng filter (cách thông minh)
def unique_preserve_order(items):
    seen = set()
    return list(filter(lambda x: x not in seen and not seen.add(x), items))

# Giữ thứ tự, xóa duplicate
data = [1, 2, 2, 3, 1, 4, 5, 3]
unique = unique_preserve_order(data)
print(unique)  # [1, 2, 3, 4, 5]
</pre>

## Reduce - Gộp dữ liệu
<pre>
Cú pháp và cách dùng
from functools import reduce

# reduce(function, iterable[, initializer])
# function nhận 2 tham số, trả về 1 giá trị

# VÍ DỤ 1: Tính tổng
numbers = [1, 2, 3, 4, 5]
total = reduce(lambda a, b: a + b, numbers)
print(total)  # 15
# Giải thích: ((1+2)=3, 3+3=6, 6+4=10, 10+5=15)

# VÍ DỤ 2: Tính tích
product = reduce(lambda a, b: a * b, numbers)
print(product)  # 120

# VÍ DỤ 3: Với initial value
total = reduce(lambda a, b: a + b, numbers, 10)  # Bắt đầu từ 10
print(total)  # 25 (10 + 15)

# VÍ DỤ 4: Tìm số lớn nhất
max_num = reduce(lambda a, b: a if a > b else b, numbers)
print(max_num)  # 5
</pre>

<pre>
Ví dụ thực tế
from functools import reduce

# 1. Tính tổng doanh thu từ list giao dịch
transactions = [100, 250, 75, 300, 150]
total_revenue = reduce(lambda total, amt: total + amt, transactions)
print(f"Total: ${total_revenue}")  # Total: $875

# 2. Gộp các dictionary (merge)
dicts = [
    {'a': 1, 'b': 2},
    {'b': 3, 'c': 4},
    {'d': 5}
]

merged = reduce(lambda acc, d: {**acc, **d}, dicts)
print(merged)  # {'a': 1, 'b': 3, 'c': 4, 'd': 5}

# 3. Group by và aggregate (quan trọng!)
sales = [
    {'product': 'A', 'amount': 100},
    {'product': 'B', 'amount': 150},
    {'product': 'A', 'amount': 200},
    {'product': 'C', 'amount': 50},
    {'product': 'B', 'amount': 75}
]

# Tính tổng doanh thu theo sản phẩm
def aggregate_by_product(acc, sale):
    product = sale['product']
    acc[product] = acc.get(product, 0) + sale['amount']
    return acc

revenue_by_product = reduce(aggregate_by_product, sales, {})
print(revenue_by_product)  # {'A': 300, 'B': 225, 'C': 50}

# 4. Tính các thống kê cùng lúc (min, max, sum, count)
numbers = [10, 20, 30, 40, 50]

stats = reduce(
    lambda acc, x: {
        'sum': acc['sum'] + x,
        'count': acc['count'] + 1,
        'min': min(acc['min'], x),
        'max': max(acc['max'], x)
    },
    numbers,
    {'sum': 0, 'count': 0, 'min': float('inf'), 'max': float('-inf')}
)
print(stats)  # {'sum': 150, 'count': 5, 'min': 10, 'max': 50}

# 5. Xây dựng lookup table từ list
users = [
    {'id': 1, 'name': 'Alice', 'age': 30},
    {'id': 2, 'name': 'Bob', 'age': 25},
    {'id': 3, 'name': 'Charlie', 'age': 35}
]

user_map = reduce(lambda acc, u: {**acc, u['id']: u}, users, {})
print(user_map[2])  # {'id': 2, 'name': 'Bob', 'age': 25}

# 6. Tính tổng có điều kiện (chỉ tính số dương)
numbers = [10, -5, 20, -15, 30, -25]
sum_positive = reduce(lambda acc, x: acc + (x if x > 0 else 0), numbers, 0)
print(sum_positive)  # 60
</pre>

# Module và package

# Datetime, timezone (xử lý log, event time)

## Datetime - không timezone
<pre>
from datetime import datetime, date, time, timedelta
import time as time_module

# === TẠO DATETIME OBJECT ===
# Current time
now = datetime.now()
print(now)  # 2024-01-15 14:30:25.123456

# Specific datetime
dt = datetime(2024, 1, 15, 14, 30, 0)
print(dt)  # 2024-01-15 14:30:00

# From string
dt_str = "2024-01-15 14:30:00"
dt = datetime.strptime(dt_str, "%Y-%m-%d %H:%M:%S")
print(dt)  # 2024-01-15 14:30:00

# === FORMAT DATETIME ===
dt = datetime(2024, 1, 15, 14, 30, 0)
print(dt.strftime("%Y-%m-%d"))        # 2024-01-15
print(dt.strftime("%d/%m/%Y %H:%M"))  # 15/01/2024 14:30
print(dt.strftime("%A, %B %d"))       # Monday, January 15

# === EXTRACT COMPONENTS ===
print(dt.year)    # 2024
print(dt.month)   # 1
print(dt.day)     # 15
print(dt.hour)    # 14
print(dt.minute)  # 30
print(dt.weekday())  # 0 = Monday, 6 = Sunday

# === DATE ARITHMETIC ===
dt = datetime(2024, 1, 15, 14, 30, 0)

# Add/subtract time
tomorrow = dt + timedelta(days=1)
next_week = dt + timedelta(weeks=1)
one_hour_later = dt + timedelta(hours=1)
yesterday = dt - timedelta(days=1)

print(tomorrow)      # 2024-01-16 14:30:00
print(one_hour_later) # 2024-01-15 15:30:00

# Difference between dates
dt1 = datetime(2024, 1, 15, 14, 30)
dt2 = datetime(2024, 1, 20, 10, 0)
diff = dt2 - dt1
print(diff.days)    # 4
print(diff.seconds) # 70200 (19.5 hours)
print(diff.total_seconds())  # 419400.0

# === COMPARE DATES ===
if dt1 < dt2:
    print("dt1 is earlier")
</pre>

## Timezone
<pre>

</pre>