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

# List, dict, set, tuple
<pre>
my_list = [1, 2, 3, "apple", "banana"]
my_tuple = (1, 2, 3, "apple")

my_set = {1, 2, 3, 3, 4}
my_dict = {
    "name": "An",
    "age": 25,
    "city": "HCM"
}
</pre>

## Độ phức tạp (Big O)

<pre>
Độ phức tạp thuật toán (Big O) là gì?
Big O mô tả số bước xử lý tăng thế nào khi dữ liệu đầu vào (n) lớn dần.
- O(1) = Thời gian cố định, không phụ thuộc vào kích thước dữ liệu
- O(n) = Thời gian tăng tuyến tính, tỷ lệ thuận với kích thước dữ liệu
</pre>

**List**
<pre>
Hình dung: List như một dãy ô nhớ liên tiếp, mỗi ô có số thứ tự (index)
[10] [20] [30] [40] [50] ...
 0    1    2    3    4
</pre>

<pre>
Thao tác: 
lst[5]: đi thẳng đến ô số 5 → Không phụ thuộc độ dài list -> O(1)
lst.append(99): chỉ cần ghi vào ô trống kế cuối -> O(1)
lst.pop(): Xóa cuối, chỉ xóa 1 ô -> O(1)
</pre>

<pre>
Thao tác:
lst.insert(0, x)
- Chèn đầu, phải dồn tất cả các ô sang phải"
→ Càng dài càng mất công → O(n)

# BAN ĐẦU: List có 5 phần tử
# [10, 20, 30, 40, 50]
#  ↑   ↑   ↑   ↑   ↑
# Ô0  Ô1  Ô2  Ô3  Ô4

# BẠN MUỐN: Chèn số 99 vào đầu (vị trí 0)
# lst.insert(0, 99)

# CÁC BƯỚC PYTHON THỰC HIỆN:
# Bước 1: Tạo thêm 1 ô nhớ ở cuối (dãy phải dài hơn)
# [10, 20, 30, 40, 50, _ ]
#  ↑   ↑   ↑   ↑   ↑   ↑
# Ô0  Ô1  Ô2  Ô3  Ô4  Ô5 (mới)

# Bước 2: DỒN CÁC PHẦN TỬ SANG PHẢI
# Lấy 50 ở ô4 → chuyển sang ô5
# [10, 20, 30, 40, _, 50]
# Lấy 40 ở ô3 → chuyển sang ô4  
# [10, 20, 30, _, 40, 50]
# Lấy 30 ở ô2 → chuyển sang ô3
# [10, 20, _, 30, 40, 50]
# Lấy 20 ở ô1 → chuyển sang ô2
# [10, _, 20, 30, 40, 50]

# Bước 3: Chèn 99 vào ô0
# [99, 10, 20, 30, 40, 50]

# KẾT QUẢ: Mỗi phần tử cũ đều phải "dịch chuyển sang phải" 1 vị trí
# Càng nhiều phần tử → càng nhiều thao tác dịch chuyển → O(n)
</pre>

<pre>
Thao tác:
lst.pop(0): 
- Xóa đầu, phải dồn tất cả sang trái
→ Càng dài càng mất công → O(n)

# BAN ĐẦU: List có 5 phần tử
# [10, 20, 30, 40, 50]
#  ↑   ↑   ↑   ↑   ↑
# Ô0  Ô1  Ô2  Ô3  Ô4

# BẠN MUỐN: Xóa phần tử đầu tiên (vị trí 0)
# lst.pop(0)

# CÁC BƯỚC THỰC HIỆN:

# Bước 1: Xóa phần tử ở ô0
# [_, 20, 30, 40, 50]
#  ↑   ↑   ↑   ↑   ↑
# Ô0  Ô1  Ô2  Ô3  Ô4

# Bước 2: DỒN CÁC PHẦN TỬ SANG TRÁI (để lấp đầy chỗ trống)
# Lấy 20 ở ô1 → chuyển sang ô0
# [20, _, 30, 40, 50]
# Lấy 30 ở ô2 → chuyển sang ô1
# [20, 30, _, 40, 50]
# Lấy 40 ở ô3 → chuyển sang ô2
# [20, 30, 40, _, 50]
# Lấy 50 ở ô4 → chuyển sang ô3
# [20, 30, 40, 50, _]

# Bước 3: Thu nhỏ list (bỏ ô cuối cùng)
# [20, 30, 40, 50]

# KẾT QUẢ: Các phần tử phía sau đều phải "dịch chuyển sang trái" 1 vị trí
# Càng nhiều phần tử → càng nhiều thao tác dịch chuyển → O(n)
</pre>

<pre>
Thao tác:
x in lst
- Không biết x ở đâu, phải dò từ đầu đến cuối
→ Tệ nhất phải duyệt hết → O(n)
</pre>

**Tuple**
<pre>
Tuple giống hệt list về truy cập, chỉ khác là không thể sửa.
</pre>

**Set**
<pre>
Hình dung: Set như một tủ đồ thông minh, mỗi vật có mã hash, cất vào ngăn theo mã đó.
Cách hoạt động:
# Khi bạn thêm "apple" vào set
my_set = {"apple"}  
# Python tính hash("apple") = 123456 (giả sử)
# Cất "apple" vào ngăn số 123456

# Khi kiểm tra "apple" in set
# Python tính hash("apple") = 123456
# Chạy thẳng đến ngăn 123456 xem có không
# KHÔNG CẦN DÒ CÁC NGĂN KHÁC!

Thao tác:
x in set:
- Tính mã hash của x, đến đúng ngăn đó xem
→ 1 bước, không phụ thuộc số lượng → O(1)
set.add(x):
- Tính hash, bỏ vào ngăn đó
→ 1 bước → O(1)
set.remove(x)
- Tính hash, đến ngăn đó lấy ra
→ 1 bước → O(1)
</pre>

**Dict**
<pre>
Hình dung: Dict như set nhưng mỗi ngăn chứa cặp (key, value)
</pre>

## Thực hành
<pre>
# Tự hỏi: "Có cần dò từ đầu đến cuối không?"

# 1.
my_list = [1, 2, 3, 4, 5]
x = my_list[3]  
# Hỏi: Có cần dò không? → KHÔNG, biết số 3 → O(1)

# 2.
if 99 in my_list:
# Hỏi: Có cần dò không? → CÓ, không biết 99 ở đâu → O(n)

# 3.
my_dict = {"a": 1, "b": 2}
value = my_dict["c"]
# Hỏi: Có cần dò không? → KHÔNG, tính hash "c" đến đúng ngăn → O(1)

# 4.
my_list.insert(0, 99)
# Hỏi: Phải làm gì? → Chèn đầu, phải dời hết sang phải → O(n)

# 5.
my_set = {1, 2, 3}
if 2 in my_set:
# Hỏi: Có cần dò không? → KHÔNG, hash 2 đến đúng ngăn → O(1)
</pre>

# Xử lý file
<pre>
# QUY TẮC VÀNG:
# - Dữ liệu < 100MB, cần đọc bằng mắt: CSV hoặc JSON
# - Dữ liệu 100MB - 10GB, không cần đọc bằng mắt: Parquet
# - Dữ liệu > 10GB, big data: Parquet + Partition + PySpark
# - API data: JSON
# - Legacy system: XML

# TEMPLATE CHO DATA PIPELINE
class DataProcessor:
    def __init__(self, input_format='csv', output_format='parquet'):
        self.input_format = input_format
        self.output_format = output_format
    
    def read(self, file_path):
        if self.input_format == 'csv':
            return pd.read_csv(file_path)
        elif self.input_format == 'json':
            return pd.read_json(file_path)
        elif self.input_format == 'parquet':
            return pd.read_parquet(file_path)
        elif self.input_format == 'xml':
            # Custom XML reader
            pass
    
    def write(self, df, file_path):
        if self.output_format == 'parquet':
            df.to_parquet(file_path, index=False, compression='snappy')
        elif self.output_format == 'csv':
            df.to_csv(file_path, index=False)
        elif self.output_format == 'json':
            df.to_json(file_path, orient='records', lines=True)
</pre>
<pre>
# NGUYÊN TẮC 1: KHÔNG BAO GIỜ ĐỌC TOÀN BỘ FILE LỚN VÀO RAM
# SAI ❌
df = pd.read_csv('10gb_file.csv')  # Chết RAM
# ĐÚNG ✅
for chunk in pd.read_csv('10gb_file.csv', chunksize=100000):
    process(chunk)

# NGUYÊN TẮC 2: LUÔN DÙNG PARQUET CHO PRODUCTION
# SAI ❌
df.to_csv('output.csv')  # Tốn dung lượng, chậm đọc
# ĐÚNG ✅
df.to_parquet('output.parquet', compression='snappy')

# NGUYÊN TẮC 3: BIẾT CÁCH FLATTEN NESTED JSON
# SAI ❌
# Cố gắng xử lý JSON nested bằng tay, vòng lặp rối rắm
# ĐÚNG ✅
df = pd.json_normalize(nested_json, sep='_')
</pre>

# List/dict comprehension, generator

**List comprehension**
<pre>
Cú pháp: [x*2 for x in data]
-> Tạo list mới từ list cũ
Lợi ích chính: Ngắn gọn, nhanh hơn vòng lặp
</pre>

<pre>
Ví dụ thực tế List comprehension
# 1. Chuyển đổi kiểu dữ liệu hàng loạt
# Input: list string số tiền
amounts_str = ['100', '250', '300', '450']
# Cách cũ
amounts_int = []
for amt in amounts_str:
    amounts_int.append(int(amt))
# Cách mới - List comprehension
amounts_int = [int(amt) for amt in amounts_str]
print(amounts_int)  # [100, 250, 300, 450]

# 2. Lọc dữ liệu (có điều kiện)
transactions = [100, -50, 200, -30, 150, 0, 300]
# Chỉ lấy giao dịch dương (>0)
positive_only = [amt for amt in transactions if amt > 0]
print(positive_only)  # [100, 200, 150, 300]

# 3. Kết hợp transform + filter
# Tính thuế 10% cho các giao dịch > 100
tax = [amt * 0.1 for amt in transactions if amt > 100]
print(tax)  # [20.0, 15.0, 30.0]

# 4. Xử lý nested list (flatten)
nested = [[1, 2], [3, 4], [5, 6]]
flattened = [num for sublist in nested for num in sublist]
print(flattened)  # [1, 2, 3, 4, 5, 6]

# 5. Xử lý file CSV (đọc cột cụ thể)
with open('data.csv', 'r') as f:
    lines = f.readlines()
    # Lấy cột đầu tiên của mỗi dòng
    first_column = [line.split(',')[0] for line in lines if line.strip()]
</pre>
<pre>
List comprehension với điều kiện if-else
# Thay đổi giá trị dựa trên điều kiện
scores = [45, 85, 92, 38, 76, 55]
# Nếu > 60 là "Pass", ngược lại "Fail"
results = ['Pass' if s >= 60 else 'Fail' for s in scores]
print(results)  # ['Fail', 'Pass', 'Pass', 'Fail', 'Pass', 'Fail']

# Ví dụ thực tế: Chuẩn hóa dữ liệu
prices = [100, -50, 200, -30, 0, None, 150]
# Xử lý giá trị lỗi
cleaned = [
    price if price and price > 0 else 0 
    for price in prices
]
print(cleaned)  # [100, 0, 200, 0, 0, 0, 150]
</pre>

**Dict comprehension**
<pre>
Cú pháp: {x: x*2 for x in data}
-> Tạo dict từ list
Lợi ích chính: Code dễ đọc, 1 dòng thay 5 dòng
</pre>

<pre>
Ví dụ thực tế Dict comprehension
# 1. Chuyển list thành dict (lookup table)
users = ['Alice', 'Bob', 'Charlie']
user_ids = {name: idx+1 for idx, name in enumerate(users)}
print(user_ids)  # {'Alice': 1, 'Bob': 2, 'Charlie': 3}

# 2. Lọc dict (bỏ item theo điều kiện)
prices = {'apple': 10, 'banana': 5, 'orange': 8, 'grape': 15}

# Chỉ lấy sản phẩm giá > 7
expensive = {k: v for k, v in prices.items() if v > 7}
print(expensive)  # {'apple': 10, 'orange': 8, 'grape': 15}

# 3. Transform values
# Tăng giá 20%
increased = {k: v * 1.2 for k, v in prices.items()}
print(increased)  # {'apple': 12.0, 'banana': 6.0, 'orange': 9.6, 'grape': 18.0}

# 4. Đảo key-value
original = {'a': 1, 'b': 2, 'c': 3}
inverted = {v: k for k, v in original.items()}
print(inverted)  # {1: 'a', 2: 'b', 3: 'c'}

# 5. Group by (ứng dụng trong ETL)
sales = [
    ('product_A', 100),
    ('product_B', 150),
    ('product_A', 200),
    ('product_C', 50),
]

# Tạo dict tổng doanh thu theo sản phẩm
revenue = {}
for product, amount in sales:
    revenue[product] = revenue.get(product, 0) + amount

# Cách dùng dict comprehension (với defaultdict)
from collections import defaultdict
revenue = defaultdict(int)
{revenue.update({product: revenue[product] + amount}) for product, amount in sales}
# Nhưng cách này không đẹp, nên dùng vòng lặp cho aggregation
</pre>

<pre>
Dict comprehension với 2 list
# Gộp 2 list thành dict
products = ['laptop', 'mouse', 'keyboard']
prices = [1000, 25, 75]

inventory = {prod: price for prod, price in zip(products, prices)}
print(inventory)  # {'laptop': 1000, 'mouse': 25, 'keyboard': 75}

# Xử lý dữ liệu từ API response
api_response = {
    'users': [
        {'id': 1, 'name': 'Alice', 'age': 30},
        {'id': 2, 'name': 'Bob', 'age': 25},
        {'id': 3, 'name': 'Charlie', 'age': 35}
    ]
}

# Tạo dict mapping id -> name
user_map = {user['id']: user['name'] for user in api_response['users']}
print(user_map)  # {1: 'Alice', 2: 'Bob', 3: 'Charlie'}
</pre>

**Generator**
<pre>
Cú pháp: (x*2 for x in data)
-> Xử lý dữ liệu lớn không vừa RAM
Lợi ích chính: Tiết kiệm bộ nhớ cực kỳ
</pre>

<pre>
Vấn đề với List comprehension
# Với dữ liệu lớn, list comprehension sẽ CHẾT RAM
numbers = range(100000000)  # 100 triệu số

# CÁCH SAI ❌ - Tạo list 100 triệu phần tử (tốn ~800MB RAM)
squares = [x**2 for x in numbers]  # MemoryError hoặc chậm chết

# CÁCH ĐÚNG ✅ - Dùng generator (gần như không tốn RAM)
squares = (x**2 for x in numbers)  # Chỉ tốn vài bytes!
</pre>

<pre>
Ví dụ thực tế Generator
# 1. Đọc file log khổng lồ (10GB) - Dùng generator
def read_large_log(file_path):
    """Generator đọc từng dòng, không load cả file"""
    with open(file_path, 'r') as f:
        for line in f:
            yield line.strip()  # yield = tạm dừng, chưa trả về hết

# Dùng generator
for log_line in read_large_log('huge_log_10gb.log'):
    if 'ERROR' in log_line:
        print(log_line)  # Chỉ xử lý từng dòng, không tốn RAM
        # break nếu chỉ cần tìm lỗi đầu tiên

# 2. Xử lý data stream từ API
import requests

def fetch_api_data_stream(api_url, pages=100):
    """Generator lấy data theo từng page"""
    for page in range(1, pages+1):
        response = requests.get(f"{api_url}?page={page}")
        data = response.json()
        for item in data['results']:
            yield item  # Trả về từng item, không phải cả page

# Dùng generator - chỉ giữ 1 item trong RAM
for user in fetch_api_data_stream('https://api.example.com/users'):
    process_user(user)  # Xử lý từng user, không lo RAM

# 3. Filter dữ liệu lớn với generator chain
# Lọc các giao dịch > 1000 từ file CSV lớn
def read_csv_generator(file_path):
    with open(file_path, 'r') as f:
        headers = f.readline().strip().split(',')
        for line in f:
            values = line.strip().split(',')
            yield dict(zip(headers, values))

def filter_high_value(records, min_amount=1000):
    for record in records:
        if float(record['amount']) > min_amount:
            yield record

# Chain các generator (tiết kiệm RAM tối đa)
raw_data = read_csv_generator('sales_10gb.csv')
high_value = filter_high_value(raw_data, min_amount=5000)

# Duyệt kết quả
for transaction in high_value:
    print(f"High value: {transaction['amount']}")
    # Mỗi lần chỉ có 1 transaction trong RAM
</pre>

<pre>
Generator function vs Generator expression
# Cách 1: Generator expression (ngắn gọn)
squares = (x**2 for x in range(1000000))
# Dùng khi logic đơn giản

# Cách 2: Generator function (linh hoạt hơn)
def fibonacci(limit):
    """Generator tạo số fibonacci"""
    a, b = 0, 1
    count = 0
    while count < limit:
        yield a
        a, b = b, a + b
        count += 1

# Dùng
for num in fibonacci(10):
    print(num)  # 0, 1, 1, 2, 3, 5, 8, 13, 21, 34

# Ví dụ thực tế: Batch processor
def batch_processor(data_source, batch_size=1000):
    """Generator trả về từng batch dữ liệu"""
    batch = []
    for item in data_source:
        batch.append(item)
        if len(batch) >= batch_size:
            yield batch
            batch = []
    if batch:
        yield batch

# Dùng để insert vào database theo batch
all_data = range(1000000)  # 1 triệu records
for batch in batch_processor(all_data, batch_size=10000):
    # Mỗi lần chỉ có 10k records trong RAM
    insert_to_database(batch)
</pre>

# Hàm lambda, map, filter, reduce

## Lambda
<pre>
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

# try/except
<pre>
Ví dụ cơ bản:
# Ví dụ 1: Xử lý lỗi chia cho 0
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("Error: Cannot divide by zero!")
        return None
    except TypeError:
        print("Error: Please provide numbers only!")
        return None
    else:
        print(f"Result: {result}")
        return result
    finally:
        print("Division operation completed")

# Test
safe_divide(10, 2)    # Result: 5.0, Division operation completed
safe_divide(10, 0)    # Error: Cannot divide by zero!
safe_divide(10, 'a')  # Error: Please provide numbers only!
</pre>

<pre>
Cách "bắt" tên lỗi khi chưa biết nó là gì
try:
    age = int(input("Nhập tuổi: "))
    result = 100 / age
except Exception as e:
    # 'e' sẽ chứa thông tin về lỗi vừa xảy ra
    print(f"Loại lỗi vừa xảy ra là: {type(e).__name__}")
    print(f"Thông báo lỗi chi tiết: {e}")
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