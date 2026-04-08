🗓️ TUẦN 1: Python + Data Structures (Foundation)

Day 1–2: Python cơ bản
<pre>
B1:
- in ra số chẵn từ 1–100
B2: Viết một hàm nhận vào một con số (điểm)
- Dùng if/elif/else để trả về xếp loại (Giỏi, Khá, Trung bình, Yếu)
- diem < 0 or diem > 10: "Điểm không hợp lệ!"
- diem >= 8.0: "Giỏi"
- diem >= 6.5: "Khá"
- diem >= 5.0: "Trung bình"
- diem < 5.0: "Yếu"
B3: in ra bảng cửu chương từ 2 đến 9
for i in range(2, 10): # In từ bảng 2 đến 9
    print(f"--- Bảng cửu chương {i} ---")
    for j in range(1, 11): # Nhân từ 1 đến 10
        print(f"{i} x {j:2} = {i*j:2}") # :2 giúp căn lề thẳng hàng các con số
    print() # Thêm dòng trống cho dễ nhìn
B4: Viết một hàm kiem_tra_so_nguyen_to(n)
- trả về True nếu là số nguyên tố
- False nếu không phải là số nguyên tố
Sau đó dùng vòng lặp in ra các số nguyên tố từ 1 đến 50.
Kiến thức mới: Lệnh break (thoát vòng lặp sớm khi đã tìm thấy ước số)
def kiem_tra_so_nguyen_to(n):
    if n < 2: return False
    for j in range(2, n):
        if n % j == 0:
            return False
    else: 
        # Khối else này chỉ chạy khi vòng lặp for hoàn thành mà không bị ngắt bởi break/return
        return True
B5: Bài tập này rất vui và giúp bạn hiểu cách kết hợp while loop và if/else.
Yêu cầu: Máy tính tự chọn một số ngẫu nhiên từ 1-100.
Người dùng nhập số đoán.
- Nếu số đoán thấp hơn -> In "Quá thấp".
- Nếu số đoán cao hơn -> In "Quá cao".
- Nếu đúng -> In "Chúc mừng!" và kết thúc.
Kiến thức mới: Thư viện import random, vòng lặp while.
</pre>
Day 3–4: List & Dict (quan trọng nhất)
<pre>
list: append, pop, slicing
dict: key-value, get()

B1: data = [{"id": 1}, {"id": 2}]
=> lấy list id -> [1,2]
B2: Tạo một danh sách trống.
Viết một chương trình cho phép người dùng:
- Thêm món đồ mới vào danh sách.
- Xóa một món đồ.
- In toàn bộ danh sách ra màn hình.
B3: Viết một hàm nhận vào một danh sách các số thực (ví dụ: [4.5, 8, 2.3, 10, 7])
- trả về số lớn nhất trong danh sách đó (không dùng hàm max() có sẵn của Python để luyện tư duy
B4: Yêu cầu: Nhập vào một câu bất kỳ (ví dụ: "Hello Python").
- In ngược lại câu đó ("nohtyP olleH").
- Đếm xem trong câu có bao nhiêu chữ cái 'a'.
</pre>

Day 5: Set + Tuple
set: remove duplicate
tuple: immutable

data = [1,1,2,3]
👉 Bài tập: [1,2,3]

Day 6–7: collections
defaultdict
Counter

logs = ["error", "info", "error"]
👉 Bài tập: đếm số lần xuất hiện

🗓️ TUẦN 2: Xử lý dữ liệu thực tế
Day 8–9: File handling
đọc/ghi file:
.txt
.csv
.json

👉 Bài tập: đọc file log và filter "ERROR"

Day 10–11: Pandas cơ bản
DataFrame
filter
groupby
df[df["age"] > 20]
Day 12–13: Data transformation
map
apply
clean data

👉 Bài tập: chuẩn hóa dữ liệu (lowercase, remove null)

Day 14: Mini Project 1 🚀

👉 Làm:
đọc file CSV
lọc dữ liệu
group by
xuất file mới

🗓️ TUẦN 3: Performance + ETL
Day 15–16: Big-O + tối ưu
list vs set vs dict
tránh loop lồng nhau

👉 Bài tập:
tối ưu code search từ O(n²) → O(n)

Day 17–18: Generator (xử lý file lớn)
def read_file():
    for line in file:
        yield line

👉 Hiểu:
không load full RAM

Day 19–20: ETL basics
Extract → Transform → Load
try/except
logging

Day 21: Mini Project 2 🚀
👉 Pipeline:
đọc JSON
transform
lưu CSV

🗓️ TUẦN 4: Gần với thực tế công việc
Day 22–23: SQL + Python
connect DB
insert/select
Day 24–25: API
import requests

👉 Bài tập:
call API weather
lưu data

Day 26–27: Batch processing
xử lý nhiều file
loop + pipeline

Day 28–29: Mini Project 3 🚀

👉 Full pipeline:
Call API
Transform data
Lưu DB hoặc CSV

Day 30: Tổng kết + tối ưu
refactor code
chia function
logging