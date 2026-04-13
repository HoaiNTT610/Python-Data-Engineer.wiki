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

B4: Viết một hàm kiem_tra_so_nguyen_to(n)
- trả về True nếu là số nguyên tố
- False nếu không phải là số nguyên tố
Sau đó dùng vòng lặp in ra các số nguyên tố từ 1 đến 50.

B5: 
Yêu cầu: Máy tính tự chọn một số ngẫu nhiên từ 1-100.
Người dùng nhập số đoán.
- Nếu số đoán thấp hơn -> In "Quá thấp".
- Nếu số đoán cao hơn -> In "Quá cao".
- Nếu đúng -> In "Chúc mừng!" và kết thúc.
</pre>

<pre>
list: append, pop, slicing
- append() — Thêm vào cuối
- pop() — Lấy ra và xóa
- slicing — Cắt lát danh sách
dict: key-value, get()
- Dùng dict["key"] >  gây lỗi KeyError nếu key không tồn tại
=> get() sẽ trả về None hoặc một giá trị mặc định.

B1: data = [{"id": 1}, {"id": 2}]
=> lấy list id -> [1,2]
data = [
    {"id": 1, "name": "An", "role": "DE"},
    {"id": 2, "name": "Bình", "role": "DA"}
]
Lấy được tên "Bình" từ biến data trên
thêm một người mới là {"id": 3, "name": "Chi", "role": "DS"} vào danh sách này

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

B5: Thống kê tần suất (Sử dụng Dictionary)
Yêu cầu:
Cho một danh sách tên: names = ["An", "Bình", "An", "Dương", "Bình", "An"].
Tạo một dictionary để đếm số lần xuất hiện của mỗi tên.
=> Kết quả mong muốn: {"An": 3, "Bình": 2, "Dương": 1}.

B6: Lọc dữ liệu (Data Cleaning cơ bản)
Yêu cầu:
Cho danh sách điểm số: scores = [85, 42, 78, 30, 95, 50, 60].
1. Lọc ra những điểm >= 50 và lưu vào danh sách pass_scores.
2. Tính điểm trung bình của danh sách pass_scores đó.
3. Tạo một danh sách mới chứa các Dictionary có dạng:
{"score": 85, "status": "Pass"} nếu điểm >= 50,
và {"score": 42, "status": "Fail"} nếu điểm < 50.
</pre>

<pre>
Set + Tuple
Set: Không thứ tự, không chứa phần tử trùng lặp (duy nhất).
Tuple: Có thứ tự, immutable (không thể thay đổi sau khi tạo).

B1: Cho một danh sách ID khách hàng bị trùng lặp. Hãy viết code để:
Loại bỏ các ID trùng lặp.
In ra danh sách các ID duy nhất đã được sắp xếp tăng dần.

B2: Bản ghi chứa thông tin tọa độ của một trạm cảm biến: location = (10.7626, 106.6602).
Yêu cầu:
Thử thay đổi giá trị đầu tiên của location thành 11.0.
=> Quan sát lỗi Python trả về.
Nếu muốn cập nhật tọa độ mới, hãy tạo một Tuple mới từ Tuple cũ nhưng với giá trị đã thay đổi.
Câu hỏi:
- Tại sao trong kỹ thuật dữ liệu, các bản ghi gốc thường được lưu dưới dạng Tuple thay vì List?

B3: Dữ liệu log từ hai máy chủ (Server A và Server B) chứa ID của các User đã truy cập trong ngày.
server_a = {1, 2, 3, 4, 5}
server_b = {4, 5, 6, 7, 8}
Yêu cầu: Sử dụng các phương thức của Set để tìm:
- Danh sách các User truy cập vào cả hai server.
- Danh sách các User chỉ truy cập vào Server A mà không vào Server B.
- Tổng hợp tất cả User duy nhất từ cả hai server.
</pre>

<pre>
Tải một tập dữ liệu bất kỳ (ví dụ: danh sách bán hàng hoặc thông tin khách hàng).
Xóa các hàng có tên khách hàng bị trống, đổi cột ngày tháng về đúng định dạng.
Tạo một cột mới đặt tên là segment (phân khúc):
- Nếu spending > 1000 thì là "VIP", ngược lại là "Normal".
Dùng groupby để tính tổng doanh thu (spending) theo từng segment.
</pre>

👉 Bài tập: chuẩn hóa dữ liệu (lowercase, remove null)

Day 14: Mini Project 1 🚀

👉 Làm:
đọc file CSV
lọc dữ liệu
group by
xuất file mới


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