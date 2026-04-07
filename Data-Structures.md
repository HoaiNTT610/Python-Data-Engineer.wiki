<pre>
List []
- Có thứ tự, có thể thay đổi, cho phép trùng lặp.
- thường dùng để chứa một tập hợp các đối tượng tương tự nhau để duyệt qua (loop)
Ví dụ:
tables_to_extract = ["users", "orders", "products", "users"]
# Thêm một bảng vào danh sách
tables_to_extract.append("promotions")
</pre>
<pre>
Tuple ()
- Có thứ tự, không thể thay đổi.
- Một khi đã tạo ra, không được phép thay đổi giá trị bên trong
Ví dụ:
db_connection = ("127.0.0.1", 5432, "production_db")
</pre>
<pre>
Dictionary {k:v}
- Cặp Khóa-Giá trị, truy cập cực nhanh.
- Đây là cấu trúc "quyền lực" nhất khi xử lý dữ liệu JSON hoặc mapping dữ liệu.
- Thay vì tìm kiếm bằng số thứ tự, bạn tìm bằng Key.
Ví dụ:
country_mapping = {
    "VN": "Vietnam",
    "US": "United States",
    "JP": "Japan"
}

# Tra cứu tên quốc gia từ mã
print(country_mapping["VN"]) # Kết quả: "Vietnam"
</pre>
<pre>
Set {}
- Không thứ tự, không trùng lặp.
- là công cụ hoàn hảo để:
+ xử lý dữ liệu trùng lặp (de-duplication)
+ hoặc thực hiện các phép toán tập hợp (giao, hợp).
Ví dụ: Thu thập 1 triệu log truy cập web
nhưng chỉ muốn biết có bao nhiêu User ID duy nhất đã truy cập hôm nay.
raw_user_ids = [101, 102, 101, 105, 102, 108] # List có trùng lặp

unique_users = set(raw_user_ids) 
print(unique_users) # Kết quả: {101, 102, 105, 108} (Chỉ còn các ID duy nhất)

# Kiểm tra nhanh một ID có tồn tại không
if 105 in unique_users:
    print("User đã tồn tại")
</pre>

# List Comprehension
<pre>
file_names = ['data_2023.csv', 'report.pdf', 'users_backup.csv', 'readme.txt']

# Cách làm truyền thống (Slow & Verbose)
csv_files = []
for f in file_names:
    if f.endswith('.csv'):
        csv_files.append(f)

# Cách dùng List Comprehension (Fast & Clean)
csv_files = [f for f in file_names if f.endswith('.csv')]
</pre>

# Generator Expression