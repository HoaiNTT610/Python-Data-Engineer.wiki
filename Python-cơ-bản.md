<pre>
Độ phức tạp thuật toán (Big O) là gì?
Big O mô tả số bước xử lý tăng thế nào khi dữ liệu đầu vào (n) lớn dần.
- O(1) = Thời gian cố định, không phụ thuộc vào kích thước dữ liệu
- O(n) = Thời gian tăng tuyến tính, tỷ lệ thuận với kích thước dữ liệu
</pre>

# List, dict, set, tuple
<pre>
my_list = [1, 2, 3, "apple", "banana"]
my_dict = {
    "name": "An",
    "age": 25,
    "city": "HCM"
}
my_set = {1, 2, 3, 3, 4}
my_tuple = (1, 2, 3, "apple")
</pre>

## Độ phức tạp (Big O)

**List**
<pre>
Hình dung: List như một dãy ô nhớ liên tiếp, mỗi ô có số thứ tự (index)
[10] [20] [30] [40] [50] ...
 0    1    2    3    4

Thao tác
lst[5]: đi thẳng đến ô số 5 → Không phụ thuộc độ dài list -> O(1)
lst.append(99): chỉ cần ghi vào ô trống kế cuối -> O(1)
lst.pop(): Xóa cuối, chỉ xóa 1 ô -> O(1)
lst.insert(0, x)
- Chèn đầu, phải dồn tất cả các ô sang phải"
→ Càng dài càng mất công → O(n)
lst.pop(0): 
- Xóa đầu, phải dồn tất cả sang trái
→ Càng dài càng mất công → O(n)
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

## List/dict comprehension, generator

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