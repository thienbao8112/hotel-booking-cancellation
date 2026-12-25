# Dự đoán khả năng hủy đặt phòng khách sạn

Đồ án cuối kì môn Thống kê máy tính và ứng dụng.

Bài toán: dự đoán một đặt phòng có bị hủy hay không, chỉ dùng thông tin đã biết tại thời điểm đặt phòng.

## Nội dung

| Tập tin | Mô tả |
|---|---|
| `25880202_DoAn.ipynb` | Notebook chính: làm sạch dữ liệu, biểu đồ, mô hình, đánh giá, kết luận và nhật ký AI |
| `25880202_DoAn.html` | Bản xem nhanh của notebook, mở bằng trình duyệt |
| `data/` | `H1.csv` (khách sạn nghỉ dưỡng) và `H2.csv` (khách sạn thành phố) |
| `bang_chung_AI/` | Ảnh chụp kết quả của tác tử AI được đánh giá ở Phần 5 |
| `requirements.txt` | Phiên bản các thư viện |

## Cách làm

- Tách tập theo thời gian: huấn luyện trên các lượt đến trước 01/01/2017, kiểm tra trên năm 2017.
- Loại các cột gây rò rỉ dữ liệu, ví dụ `ReservationStatus`.
- So sánh các mô hình bằng kiểm tra chéo theo thời gian, rồi chọn ngưỡng theo chi phí.

## Kết quả trên tập kiểm tra (năm 2017)

Mô hình được chọn: rừng ngẫu nhiên, ngưỡng 0.22.

| Độ đo | Giá trị |
|---|---|
| ROC-AUC | 0.805 |
| Độ nhạy (recall) | 0.880 |
| Precision | 0.537 |

Kết quả có thể lệch nhẹ khi chạy trên máy có loại chip khác.

## Cách chạy

Cần Python 3.11.

```bash
python3.11 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Mở `25880202_DoAn.ipynb` bằng VS Code hoặc Jupyter, chọn kernel `.venv`, rồi chọn Restart & Run All. Thời gian chạy khoảng 11-12 phút, tùy máy.

## Nguồn dữ liệu

Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief*, 22, 41-49. https://doi.org/10.1016/j.dib.2018.11.126
