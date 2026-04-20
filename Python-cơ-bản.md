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

**Thực hành**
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
