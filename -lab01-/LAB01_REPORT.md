# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** Nguyễn Mạnh Lâm
**Lớp:** CNTT18-04 
**Mã sinh viên:** 1871020353  
**Dữ liệu:** `transactions_demo.csv`

## 1. Làm sạch và tạo giỏ hàng

- Dữ liệu ban đầu có **152 dòng**, **43 hóa đơn**.
- Sau làm sạch còn **149 dòng**, **40 hóa đơn**; loại **3 dòng** gồm hóa đơn hủy và các dòng có `Quantity <= 0` hoặc `UnitPrice <= 0`. Việc lọc giúp chỉ giữ giao dịch bán hợp lệ.
- Ma trận basket có kích thước **40 hóa đơn × 9 sản phẩm**.
- Mỗi hàng là một hóa đơn, mỗi cột là một sản phẩm. Giá trị `1` nghĩa là sản phẩm xuất hiện trong hóa đơn; `0` nghĩa là không xuất hiện. Số lượng được đổi thành 0/1 vì Apriori quan tâm đồng xuất hiện, không phải số đơn vị mua.

## 2. Năm luật kết hợp đáng chú ý

Kết quả dưới đây dùng `min_support=0.10`, `min_confidence=0.30`, `max_len=3`.

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---:|---|---|---:|---:|---:|
| 1 | Rice, Tea | Eggs | 0.200 | 1.000 | 5.000 |
| 2 | Cookies, Rice | Eggs | 0.175 | 1.000 | 5.000 |
| 3 | Eggs | Rice, Tea | 0.200 | 1.000 | 5.000 |
| 4 | Eggs | Rice | 0.200 | 1.000 | 4.000 |
| 5 | Rice | Bread, Eggs | 0.200 | 0.800 | 4.000 |

Confidence cao không đồng nghĩa quan hệ mạnh. Ví dụ `Bread → Tea` có confidence 0.80 nhưng lift 1.00; Tea vốn đã phổ biến nên việc mua Bread không làm xác suất mua Tea cao hơn mức nền.

## 3. Thử thay đổi `min_support`

| min_support | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

Khi tăng support tối thiểu, điều kiện để một tập mục được giữ lại nghiêm ngặt hơn. Vì vậy số tập mục giảm một nửa và số luật giảm từ 211 xuống 84. Các mẫu hiếm bị loại, nên kết quả gọn hơn nhưng có thể bỏ sót những kết hợp hữu ích với tần suất thấp.

## 4. Diễn giải hai luật

- **Luật 1: `Rice, Tea → Eggs`**: trong các hóa đơn có cả Rice và Tea, 100% cũng có Eggs; support 0.20 nghĩa là mẫu này xuất hiện trong 20% hóa đơn. Lift 5 cho thấy xác suất mua Eggs trong nhóm này gấp 5 lần xác suất mua Eggs chung. Đây là quan hệ đồng xuất hiện, không chứng minh Rice hoặc Tea gây ra việc mua Eggs.
- **Luật 2: `Eggs → Rice`**: 80% hóa đơn có Eggs cũng có Rice; support 0.20 và lift 4 cho thấy cặp này liên quan mạnh hơn mức ngẫu nhiên. Tuy nhiên đây vẫn chỉ là tương quan trên dữ liệu giao dịch.

## 5. Đề xuất và giới hạn

- **Đề xuất:** đặt Rice, Tea và Eggs gần nhau hoặc tạo combo/khuyến mãi chéo Rice–Tea–Eggs. Áp dụng thử cho các hóa đơn đã có Rice và Tea; theo dõi tỷ lệ mua Eggs và doanh thu trước/sau.
- **Căn cứ:** hai luật đầu có lift 5.0 và confidence 1.0, cao hơn rõ rệt so với các luật có lift gần 1.
- **Giới hạn:** dữ liệu demo nhỏ và giả lập, chỉ có 40 hóa đơn sau lọc; không có thông tin khách hàng, thời gian, giá/khuyến mãi. Apriori chỉ cho biết đồng xuất hiện, không chứng minh quan hệ nhân quả; do đó cần kiểm tra trên dữ liệu thực và thử nghiệm A/B trước khi triển khai.
