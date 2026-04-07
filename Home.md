🗓️ TUẦN 1: Python + Data Structures (Foundation)
Day 1–2: Python cơ bản
biến, kiểu dữ liệu
if/else, loop
function

👉 Bài tập:

# in ra số chẵn từ 1–100
Day 3–4: List & Dict (quan trọng nhất)
list: append, pop, slicing
dict: key-value, get()

👉 Bài tập:

data = [{"id": 1}, {"id": 2}]
# lấy list id -> [1,2]
Day 5: Set + Tuple
set: remove duplicate
tuple: immutable

👉 Bài tập:

data = [1,1,2,3]
# -> [1,2,3]
Day 6–7: collections
defaultdict
Counter

👉 Bài tập:

logs = ["error", "info", "error"]
# đếm số lần xuất hiện
🗓️ TUẦN 2: Xử lý dữ liệu thực tế
Day 8–9: File handling
đọc/ghi file:
.txt
.csv
.json

👉 Bài tập:

đọc file log và filter "ERROR"
Day 10–11: Pandas cơ bản
DataFrame
filter
groupby
df[df["age"] > 20]
Day 12–13: Data transformation
map
apply
clean data

👉 Bài tập:

chuẩn hóa dữ liệu (lowercase, remove null)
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