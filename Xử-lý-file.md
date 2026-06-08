<pre>
# QUY TẮC VÀNG:
# - Dữ liệu < 100MB, cần đọc bằng mắt: CSV hoặc JSON
# - Dữ liệu 100MB - 10GB, không cần đọc bằng mắt: Parquet
# - Dữ liệu > 10GB, big data: Parquet + Partition + PySpark
# - API data: JSON
# - Legacy system: XML

# TEMPLATE CHO DATA PIPELINE
class DataProcessor:
    def __init__(self, input_format='csv', output_format='parquet'):
        self.input_format = input_format
        self.output_format = output_format
    
    def read(self, file_path):
        if self.input_format == 'csv':
            return pd.read_csv(file_path)
        elif self.input_format == 'json':
            return pd.read_json(file_path)
        elif self.input_format == 'parquet':
            return pd.read_parquet(file_path)
        elif self.input_format == 'xml':
            # Custom XML reader
            pass
    
    def write(self, df, file_path):
        if self.output_format == 'parquet':
            df.to_parquet(file_path, index=False, compression='snappy')
        elif self.output_format == 'csv':
            df.to_csv(file_path, index=False)
        elif self.output_format == 'json':
            df.to_json(file_path, orient='records', lines=True)
</pre>
<pre>
# NGUYÊN TẮC 1: KHÔNG BAO GIỜ ĐỌC TOÀN BỘ FILE LỚN VÀO RAM
# SAI ❌
df = pd.read_csv('10gb_file.csv')  # Chết RAM
# ĐÚNG ✅
for chunk in pd.read_csv('10gb_file.csv', chunksize=100000):
    process(chunk)

# NGUYÊN TẮC 2: LUÔN DÙNG PARQUET CHO PRODUCTION
# SAI ❌
df.to_csv('output.csv')  # Tốn dung lượng, chậm đọc
# ĐÚNG ✅
df.to_parquet('output.parquet', compression='snappy')

# NGUYÊN TẮC 3: BIẾT CÁCH FLATTEN NESTED JSON
# SAI ❌
# Cố gắng xử lý JSON nested bằng tay, vòng lặp rối rắm
# ĐÚNG ✅
df = pd.json_normalize(nested_json, sep='_')
</pre>

# Xử lý file CSV (đọc cột cụ thể)
with open('data.csv', 'r') as f:
    lines = f.readlines()
    # Lấy cột đầu tiên của mỗi dòng
    first_column = [line.split(',')[0] for line in lines if line.strip()]
</pre>