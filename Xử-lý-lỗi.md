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
Cấp độ log
logger.debug(...)   [10]
      -> logger.info(...)    [20]
            -> logger.warning(...) [30]
                  -> logger.error(...)   [40]
                        -> logger.critical(...)[50]

Ví dụ cấu hình cho hệ thống với mức logger.setLevel(logging.WARNING)
- logger.debug(...) và logger.info(...) sẽ bị bỏ qua (ẩn đi)
- logger.warning(...), logger.error(...) và logger.critical(...) sẽ hiển thị
</pre>
<pre>
Cấu hình Logging cơ bản (Basic Configuration):

import logging
# Cấu hình logging
logging.basicConfig(
    level=logging.INFO, # Chỉ in ra các log từ INFO trở lên
    format='%(asctime)s - %(levelname)s - [%(filename)s:%(lineno)d] - %(message)s',
    handlers=[
        logging.FileHandler("pipeline.log"), # Ghi vào file
        logging.StreamHandler()              # Đồng thời in ra màn hình console
    ]
)

def extract_data():
    logging.info("Bắt đầu quá trình Extract...")
    try:
        # Giả lập đọc file
        with open("data.csv", "r") as f:
            logging.debug("Đã mở file data.csv thành công")
            return f.read()
    except FileNotFoundError as e:
        logging.error(f"Không tìm thấy file dữ liệu: {e}")
        raise

extract_data()
</pre>

<pre>
Code mẫu cho một Project:

import logging
from logging.handlers import RotatingFileHandler # Tối ưu quản lý dung lượng file log
import pandas as pd # Giả định bạn đang dùng pandas cho dataframe
import sys

def get_logger(module_name: str) -> logging.Logger:
    logger = logging.getLogger(module_name)
    logger.setLevel(logging.DEBUG)

    # Kiểm tra tránh add trùng handler khi module được import nhiều lần
    if not logger.handlers:
        formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')

        # 1. Cấu hình CONSOLE HANDLER
        console_handler = logging.StreamHandler()
        console_handler.setLevel(logging.INFO)  # Chỉ hiện các log từ INFO trở lên cho sạch màn hình
        console_handler.setFormatter(formatter)

        # 2. Cấu hình FILE HANDLER
        # Tự động cắt file khi đạt 5MB, tối đa lưu 3 file cũ, hỗ trợ tiếng Việt (utf-8)
        file_handler = RotatingFileHandler(
            filename="etl_pipeline_debug.log", 
            maxBytes=5 * 1024 * 1024, 
            backupCount=3,
            encoding="utf-8"
        )
        file_handler.setLevel(logging.DEBUG)
        file_handler.setFormatter(formatter)

        # Add các bộ xử lý vào hệ thống
        logger.addHandler(console_handler)
        logger.addHandler(file_handler)
        
    return logger

# Khởi tạo logger cho module hiện tại
logger = get_logger(__name__)


def transform_salary(df: pd.DataFrame) -> pd.DataFrame:
    logger.info("Bắt đầu tiến trình biến đổi dữ liệu (Transform)...")
    logger.debug(f"Kích thước dataframe đầu vào: {df.shape}")

    # Kiểm tra chất lượng dữ liệu (Data Quality Check)
    if 'salary' not in df.columns:
        # Log mức ERROR: báo lỗi cả màn hình Console và ghi lỗi vào file
        logger.error(f"Dữ liệu thiếu cột bắt buộc 'salary'. Các cột hiện tại: {list(df.columns)}")
        # Dừng pipeline
        raise KeyError("Pipeline Halt: Thiếu cột 'salary' trong dataframe dữ liệu thô.")
        
    try:
        logger.info("Đang tính toán lương net thực tế...")
        df['salary_net'] = df['salary'].astype(float) * 0.9 
        logger.info("Biến đổi dữ liệu thành công.")
        return df
        
    except Exception as e:
        logger.exception("Lỗi không xác định xảy ra trong quá trình tính toán lương:")
        sys.exit(1)
</pre>