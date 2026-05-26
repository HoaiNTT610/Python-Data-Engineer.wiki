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

# logging
<pre>
Một dòng log chuẩn (Structured Log) thường phải chứa các thông tin sau:
- Timestamp (Thời gian):
+ Lỗi xảy ra vào ngày nào, mấy giờ, chính xác đến từng mili giây
- Log Level (Cấp độ):
+ Để biết đây là thông tin thường hay lỗi khẩn cấp.
- Module/File Name:
+ Lỗi xảy ra ở file code nào, hàm nào, dòng số mấy.
- Message (Thông điệp):
+ Mô tả ngắn gọn nhưng chi tiết về sự kiện.

Ví dụ một dòng log chuẩn:
2026-05-26 14:30:15,124 - ERROR - [db_connector.py:42] - Failed to connect to MySQL database at 192.168.1.5
</pre>