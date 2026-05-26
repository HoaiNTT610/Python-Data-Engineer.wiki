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
def get_logger(module_name):
    # 1. Tạo hoặc lấy ra logger
    logger = logging.getLogger(module_name)
    logger.setLevel(logging.DEBUG) # Bắt tất cả các log từ mức DEBUG

    # Tránh log bị lặp lại nếu hàm này bị gọi nhiều lần
    if not logger.handlers:
        # 2. Tạo Formatter
        formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')

        # 3. Tạo Console Handler (để nhìn thấy trên Airflow logs / Terminal)
        console_handler = logging.StreamHandler()
        console_handler.setLevel(logging.INFO) # Console chỉ hiện từ mức INFO
        console_handler.setFormatter(formatter)

        # 4. Tạo File Handler (để lưu lại vết lỗi chi tiết)
        file_handler = logging.FileHandler("etl_errors.log")
        file_handler.setLevel(logging.ERROR) # File này chỉ lưu các lỗi từ ERROR trở lên
        file_handler.setFormatter(formatter)

        # 5. Add các handler vào logger
        logger.addHandler(console_handler)
        logger.addHandler(file_handler)
        
    return logger

logger = get_logger(__name__)

def transform_salary(df):
    logger.info("Đang tính toán lương net...")
    if 'salary' not in df.columns:
        logger.error("Dữ liệu đầu vào thiếu cột 'salary'!")
        return None
    # Xử lý logic...
</pre>