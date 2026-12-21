# LAB3 – Phân lớp bằng mạng nơ-ron và gom cụm bằng K-Means

**Nguyễn Subin · 6451071065**  
Học phần Khai phá dữ liệu · Trường Đại học Giao thông Vận tải, Phân hiệu tại TP. Hồ Chí Minh

Bài thực hành so sánh bốn mô hình phân lớp trên Iris, đánh giá mạng nơ-ron bằng hai cách chia dữ liệu và khảo sát cách K-Means nhóm các quan sát khi chưa biết nhãn. Phần xử lý ảnh dùng cùng thuật toán để chọn bảng màu 32 màu.

## Chạy trên Windows

Giải nén toàn bộ dự án, mở PowerShell trong thư mục có `requirements.txt` và dùng Python 3.12 64-bit.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

Mở notebook theo bảng bên dưới, chọn **Run → Run All Cells**. Mỗi notebook có đủ phần chuẩn bị để chạy độc lập. Có thể xem kết quả đã lưu mà không cần huấn luyện lại. Khi chạy lại, các số liệu có thể chênh lệch nhẹ tùy phần cứng và phiên bản thư viện.

## Danh mục bài làm

Mỗi tên tệp bắt đầu bằng `6451071065_LAB3_`. Số trang giúp phân biệt các bài trùng số trong tài liệu.

| Trang | Nhóm tệp | Nội dung |
| --- | --- | --- |
| 1 | Bai1_Trang01 | Iris, câu a–j. Cây quyết định, Gaussian Naïve Bayes, KNN và mạng 4–10–20–3 |
| 5 | Bai2_Trang05 | MNIST, câu a–n. Huấn luyện trên 48.000 ảnh, xác thực trên 12.000 ảnh, kiểm thử trên 10.000 ảnh |
| 7 | Bai3_Trang07 | MNIST, câu d–l. Kiểm định chéo 10 fold và chọn mạng có accuracy xác thực cao nhất |
| 9 | Bai4_Trang09 | Iris, câu c–g. Kiểm định phân tầng 10 fold và chọn theo F1 macro |
| 18–19 | Bai2_Trang18 | Khách hàng, câu 1–9. Phân phối, biểu đồ phân tán, WSS, Silhouette và cụm 3D |
| 26 | Bai5_Trang26 | So sánh 10 cụm với nhãn chữ số bằng phép gán tối ưu và ARI |
| 26 | Bai6_Trang26 | Giảm số màu và so sánh dung lượng hai ảnh PNG |
| 29 | Bai5_Trang29 | Gom cụm 569 mẫu WDBC theo 30 đặc trưng |

Để chạy trọn một bài, chỉ cần mở **câu cuối** của bài đó. Các câu trước đã được tích hợp theo thứ tự trong cùng notebook. Với Bài 3 và Bài 4, danh sách `models` giữ các mạng trong bộ nhớ cho tới khi khởi động lại kernel.

## Dữ liệu và đầu ra

- [Dataset buổi 3](https://drive.google.com/drive/folders/11cbz4e_1jq89C6tpzwVZsHPYIrackRXB?usp=sharing) cung cấp `dataset/Mall_Customers.csv`, `dataset/wdbc.data` và `dataset/wdbc.names`. Hai tệp WDBC đã được giải nén từ bộ [Wisconsin Diagnostic Breast Cancer](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic).
- `dataset/mnist.npz` là [bản MNIST của Keras](https://storage.googleapis.com/tensorflow/tf-keras-datasets/mnist.npz) gồm ảnh 28×28, do Y. LeCun, C. Cortes và C. Burges cung cấp theo [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Nếu thiếu tệp, Keras sẽ tải dữ liệu ở lần chạy đầu.
- Iris, Digits 8×8 theo tài liệu tham khảo số 5 và ảnh mẫu `china.jpg` đi kèm scikit-learn.
- Bài 6 ghi ảnh gốc và ảnh giảm màu vào `results/original.png` và `results/32_colors.png`.

## Đọc kết quả

Accuracy và F1 của các bài phân lớp được tính trên dữ liệu tách riêng. Với K-Means, nhãn thật chỉ tham gia bước đối chiếu sau khi gom cụm. Độ khớp sau khi ghép cụm với nhãn mô tả chính bộ dữ liệu đã gom. ARI cho phép so sánh trực tiếp hai cách phân nhóm mà không phụ thuộc thứ tự đánh số cụm.
