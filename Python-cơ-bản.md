# Kiểu dữ liệu
<pre>
int: 10, -5
float: 10.5, 3.14
str: "Hello", 'DE'
bool: True, False
</pre>

<pre>
Ép kiểu:
int(x): Chuyển sang số nguyên.
float(x): Chuyển sang số thực.
str(x): Chuyển mọi thứ thành chuỗi để nối chuỗi hoặc lưu trữ văn bản.
</pre>

<pre>
Trong các hệ thống dữ liệu lớn (Big Data), việc chọn đúng kiểu giữ liệu int32 hay int64...
sẽ giúp tối ưu bộ nhớ:
- quyết định hệ thống của bạn chạy nhanh hay chậm
- tốn ít hay nhiều tiền server.
</pre>


# Module và package

# Datetime, timezone (xử lý log, event time)

## Datetime - không timezone
<pre>
from datetime import datetime, date, time, timedelta
import time as time_module

# === TẠO DATETIME OBJECT ===
# Current time
now = datetime.now()
print(now)  # 2024-01-15 14:30:25.123456

# Specific datetime
dt = datetime(2024, 1, 15, 14, 30, 0)
print(dt)  # 2024-01-15 14:30:00

# From string
dt_str = "2024-01-15 14:30:00"
dt = datetime.strptime(dt_str, "%Y-%m-%d %H:%M:%S")
print(dt)  # 2024-01-15 14:30:00

# === FORMAT DATETIME ===
dt = datetime(2024, 1, 15, 14, 30, 0)
print(dt.strftime("%Y-%m-%d"))        # 2024-01-15
print(dt.strftime("%d/%m/%Y %H:%M"))  # 15/01/2024 14:30
print(dt.strftime("%A, %B %d"))       # Monday, January 15

# === EXTRACT COMPONENTS ===
print(dt.year)    # 2024
print(dt.month)   # 1
print(dt.day)     # 15
print(dt.hour)    # 14
print(dt.minute)  # 30
print(dt.weekday())  # 0 = Monday, 6 = Sunday

# === DATE ARITHMETIC ===
dt = datetime(2024, 1, 15, 14, 30, 0)

# Add/subtract time
tomorrow = dt + timedelta(days=1)
next_week = dt + timedelta(weeks=1)
one_hour_later = dt + timedelta(hours=1)
yesterday = dt - timedelta(days=1)

print(tomorrow)      # 2024-01-16 14:30:00
print(one_hour_later) # 2024-01-15 15:30:00

# Difference between dates
dt1 = datetime(2024, 1, 15, 14, 30)
dt2 = datetime(2024, 1, 20, 10, 0)
diff = dt2 - dt1
print(diff.days)    # 4
print(diff.seconds) # 70200 (19.5 hours)
print(diff.total_seconds())  # 419400.0

# === COMPARE DATES ===
if dt1 < dt2:
    print("dt1 is earlier")
</pre>

## Timezone
<pre>

</pre>