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

<pre>
Ghi log ra màn hình console:

import logging
# Cấu hình mức log thấp nhất muốn hiển thị (Mặc định của Python là WARNING)
logging.basicConfig(level=logging.DEBUG)

# Các câu lệnh bắn log tương ứng với 5 cấp độ
logging.debug("Đây là log DEBUG - Thường dùng để fix bug")
logging.info("Đây là log INFO - Thông báo tiến độ hệ thống")
logging.warning("Đây là log WARNING - Cảnh báo có gì đó bất thường")
logging.error("Đây là log ERROR - Lỗi rồi, một tính năng đã thất bại")
logging.critical("Đây là log CRITICAL - Lỗi nghiêm trọng, sập hệ thống!")
</pre>

<pre>
ghi Log ra FILE:

import logging
logging.basicConfig(
    filename="system_activity.log",  # Tên file log sẽ tạo ra
    filemode="a",  # 'a' là ghi tiếp vào cuối file, 'w' là xóa file cũ ghi lại từ đầu
    level=logging.INFO,  # Chỉ ghi log từ mức INFO trở lên vào file
    format="%(asctime)s - %(levelname)s - %(message)s",  # Định dạng dòng log
    datefmt="%Y-%m-%d %H:%M:%S",  # Định dạng ngày giờ
)
logging.info("Hệ thống bắt đầu chạy pipeline tải dữ liệu.")
logging.warning("Phát hiện ổ cứng sắp đầy!")
</pre>

<pre>
Log kèm theo chi tiết lỗi (Exception/Traceback):

import logging
logging.basicConfig(level=logging.ERROR)
try:
    ket_qua = 10 / 0  # Lỗi chia cho 0
except Exception as e:
    # Câu lệnh này sẽ tự động đính kèm toàn bộ đoạn Traceback (nhật ký lỗi) vào log
    logging.exception("Đã xảy ra lỗi toán học nghiêm trọng:")
</pre>

<pre>
Cách viết cho dự án:

import logging

# 1. Khởi tạo đối tượng Logger
logger = logging.getLogger("DataPipelineModule")
logger.setLevel(logging.DEBUG)  # Nhận tất cả log từ mức DEBUG trở lên

# 2. Tạo Formatter (Định dạng cho dòng log)
formatter = logging.Formatter(
    "%(asctime)s - %(name)s - [%(levelname)s] - %(message)s"
)

# 3. Tạo Handler 1: Ghi ra FILE (Chỉ lưu từ mức WARNING trở lên)
file_handler = logging.FileHandler("errors.log")
file_handler.setLevel(logging.WARNING)
file_handler.setFormatter(formatter)

# 4. Tạo Handler 2: In ra CONSOLE màn hình (Hiện đầy đủ từ mức DEBUG)
console_handler = logging.StreamHandler()
console_handler.setLevel(logging.DEBUG)
console_handler.setFormatter(formatter)

# 5. Add các Handler này vào Logger chính
logger.addHandler(file_handler)
logger.addHandler(console_handler)

# --- SỬ DỤNG TRONG CODE ---
logger.debug("Khởi tạo kết nối đến Database...")
logger.info("Tải thành công 500 dòng dữ liệu.")
logger.warning("Cột 'Email' có 3 dòng bị trống dữ liệu.")
</pre>