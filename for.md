# for
<pre>
Duyệt qua List:

tables = ["users", "orders", "products"]
for table in tables:
    print(f"Bắt đầu backfill dữ liệu cho bảng: {table}")
</pre>

<pre>
Duyệt qua Dictionary:

db_config = {"host": "localhost", "port": 5432, "user": "postgres"}
for key, value in db_config.items():
    print(f"Cấu hình {key} có giá trị là: {value}")
</pre>

<pre>
Duyệt song song nhiều danh sách
Khi có 2 danh sách có độ dài bằng nhau và muốn ghép cặp chúng lại để xử lý.

columns = ["user_id", "user_name", "email"]
data_types = ["INT", "VARCHAR(255)", "VARCHAR(100)"]
for col, dtype in zip(columns, data_types):
    print(f"Tạo cột: {col} với kiểu dữ liệu: {dtype}")
</pre>

## break, continue và else
<pre>
Kiểm soát vòng lặp: break, continue và else

break:
- Dừng vòng lặp ngay lập tức
- Ví dụ: Thử kết nối lại Database tối đa 3 lần, nếu được thì break.
continue:
- Bỏ qua các dòng code phía dưới của lượt này và nhảy sang lượt lặp tiếp theo
- Ví dụ: Gặp dòng dữ liệu lỗi/Null thì continue để bỏ qua
for ... else: Khối else sẽ chạy nếu và chỉ nếu :
- vòng lặp for chạy hết danh sách một cách trọn vẹn (không bị ngắt bởi break)
</pre>

# Kỹ thuật thay thế

## List Comprehension
<pre>
Cách viết for truyền thống:

raw_columns = [" First Name ", "Last_Name", "AGE ", " email_Address"]
clean_columns = []
for col in raw_columns:
    clean_columns.append(col.strip().lower())
</pre>

<pre>
clean_columns = [col.strip().lower() for col in raw_columns]
# Output: ['first name', 'last_name', 'age', 'email_address']
</pre>

<pre>
Filtering với if

user_ids = [101, None, 103, "", 105, "None"]
# Lọc bỏ None và chuỗi rỗng
valid_ids = [uid for uid in user_ids if uid is not None and uid != ""]
# Output: [101, 103, 105, 'None']
</pre>

## Generator Expression
<pre>
Nếu List Comprehension tạo ra toàn bộ danh sách và nạp ngay vào RAM
Generator áp dụng cơ chế Lazy Evaluation (chỉ tính toán giá trị khi thực sự cần đến)
</pre>

## Vectorization
<pre>
Kỹ thuật Vectorization cho phép thực hiện phép toán trên toàn bộ cột cùng một lúc thay vì lặp qua từng dòng.
import pandas as pd
df = pd.DataFrame({'price': [100, 200, 300], 'tax_rate': [0.1, 0.1, 0.1]})

# ANTI-PATTERN (Xấu, Chậm): Dùng for
# for index, row in df.iterrows(): ...

# VECTORIZATION (Chuẩn DE, Nhanh gấp trăm lần):
df['total_tax'] = df['price'] * df['tax_rate']
</pre>

## .apply() với Lambda
<pre>
Khi logic biến đổi dữ liệu quá phức tạp (không thể viết bằng phép toán vector đơn giản)
-> hãy dùng .apply()

# Chuẩn hóa chuỗi văn bản phức tạp trong một cột
df['clean_product_name'] = df['product_name'].apply(lambda x: x.strip().upper())
</pre>