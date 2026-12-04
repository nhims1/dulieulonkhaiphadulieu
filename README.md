# Dữ liệu lớn và khai phá dữ liệu

Repository chứa bài thực hành **Khai phá dữ liệu (Data Mining)** bằng Jupyter Notebook. Nội dung hiện tại tập trung vào tiền xử lý dữ liệu giao dịch, chuẩn bị dữ liệu giỏ hàng và khai phá **luật kết hợp** bằng thuật toán Apriori.

## LAB01 – Luật kết hợp từ dữ liệu giỏ hàng

Bài thực hành gồm các bước:

1. Đọc và làm sạch dữ liệu giao dịch.
2. Loại bỏ hóa đơn hủy, số lượng và đơn giá không hợp lệ.
3. Chuyển dữ liệu thành ma trận hóa đơn × sản phẩm dạng 0/1.
4. Tìm tập mục phổ biến và luật kết hợp bằng Apriori.
5. Phân tích `support`, `confidence` và `lift`.

- [Hướng dẫn bài lab](-lab01-/README.md)
- [Báo cáo kết quả](-lab01-/LAB01_REPORT.md)
- [Danh sách thư viện](-lab01-/requirements.txt)

## Cấu trúc repository

```text
.
├── README.md
└── -lab01-/
    ├── README.md
    ├── LAB01_REPORT.md
    ├── requirements.txt
    ├── data/
    │   ├── raw/
    │   │   └── transactions_demo.csv
    │   └── processed/
    │       ├── cleaned_transactions.csv
    │       ├── basket_bool.csv
    │       └── association_rules.csv
    └── notebooks/
        ├── 01_preprocessing_and_eda.ipynb
        ├── 02_basket_preparation.ipynb
        └── 03_apriori_rules.ipynb
```

## Yêu cầu môi trường

- Python **3.11 hoặc 3.12**
- JupyterLab hoặc VS Code có Jupyter extension
- NumPy, pandas, matplotlib và mlxtend

## Cài đặt

```bash
cd -lab01-
python -m venv .venv
```

Kích hoạt môi trường ảo:

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

Cài thư viện và khởi động JupyterLab:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

## Chạy bài thực hành

Chạy lần lượt các notebook sau:

1. [`01_preprocessing_and_eda.ipynb`](-lab01-/notebooks/01_preprocessing_and_eda.ipynb) – làm sạch và khám phá dữ liệu.
2. [`02_basket_preparation.ipynb`](-lab01-/notebooks/02_basket_preparation.ipynb) – tạo ma trận giỏ hàng 0/1.
3. [`03_apriori_rules.ipynb`](-lab01-/notebooks/03_apriori_rules.ipynb) – chạy Apriori và tạo luật kết hợp.

Có thể sử dụng **Run All** để chạy toàn bộ một notebook. Các file kết quả sẽ được lưu trong thư mục `-lab01-/data/processed/`.

## Dữ liệu

Dữ liệu mặc định là [`transactions_demo.csv`](-lab01-/data/raw/transactions_demo.csv), một bộ dữ liệu nhỏ được giả lập cho mục đích học tập.

Sau tiền xử lý:

- Còn lại **149 dòng giao dịch**.
- Còn lại **40 hóa đơn**.
- Ma trận giỏ hàng có kích thước **40 hóa đơn × 9 sản phẩm**.

## Các file kết quả

| File | Mô tả |
|---|---|
| `cleaned_transactions.csv` | Dữ liệu giao dịch sau làm sạch |
| `basket_bool.csv` | Ma trận hóa đơn × sản phẩm, giá trị `0/1` |
| `association_rules.csv` | Các luật kết hợp sau khi chạy Apriori |

## Giải thích ngắn về các chỉ số

- **Support:** mức độ phổ biến của một tập mục trong dữ liệu.
- **Confidence:** xác suất mua sản phẩm bên vế phải khi đã mua sản phẩm bên vế trái.
- **Lift:** mức độ liên quan giữa hai vế so với trường hợp độc lập.

`Lift > 1` cho thấy hai vế xuất hiện cùng nhau thường xuyên hơn dự kiến; `lift = 1` cho thấy gần như không có mối liên hệ; `lift < 1` cho thấy xuất hiện cùng nhau ít hơn dự kiến.

## Giới hạn

Dữ liệu demo nhỏ và không chứa thông tin khách hàng, thời gian giao dịch, khuyến mãi hoặc giá trị mua hàng. Do đó, luật kết hợp chỉ là cơ sở để phân tích thử nghiệm và không nên được xem là kết quả nhân quả hay đề xuất kinh doanh chắc chắn.
