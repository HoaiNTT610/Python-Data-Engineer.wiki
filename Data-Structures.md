<pre>
List []
- Có thứ tự, có thể thay đổi, cho phép trùng lặp.
Tuple ()
- Có thứ tự, không thể thay đổi.
Dictionary {k:v}
- Cặp Khóa-Giá trị, truy cập cực nhanh.
Set {}
- Không thứ tự, không trùng lặp.
</pre>

# Kỹ thuật List Comprehension
<pre>
file_names = ['data_2023.csv', 'report.pdf', 'users_backup.csv', 'readme.txt']

# Cách làm truyền thống (Slow & Verbose)
csv_files = []
for f in file_names:
    if f.endswith('.csv'):
        csv_files.append(f)

# Cách dùng List Comprehension (Fast & Clean)
csv_files = [f for f in file_names if f.endswith('.csv')]
</pre>

# Generator Expression