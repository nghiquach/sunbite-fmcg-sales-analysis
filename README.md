# 📊 Phân tích Tình hình Kinh doanh & Sức khỏe Tệp Khách hàng B2B FMCG tại TP.HCM (2024–2025)
---
Note: Full analysis report and documentation are written in Vietnamese to align with local market context
---
Dự án xây dựng quy trình xử lý dữ liệu tự động (**Python ETL**), hệ thống **Dashboard tương tác 4 trang trên Excel** và **Báo cáo chiến lược** nhằm đánh giá sức khỏe kinh doanh, hiệu quả danh mục sản phẩm, chất lượng đơn hàng và mức độ giữ chân khách hàng (**RFM**) cho doanh nghiệp bánh kẹo B2B **SunBite Foods** tại TP.HCM giai đoạn 2024–2025.

---

## 📄 Báo cáo Phân tích Chi tiết (PDF) & Dashboard

Xem toàn bộ báo cáo trình bày trực quan (đọc trực tiếp trên GitHub không cần tải về) và file Dashboard tương tác tại đây:

* **[Mở Báo cáo Phân tích Kinh doanh & Giữ chân Khách hàng SunBite (PDF)](<./report/SunBite_Report_Quách Quỳnh Thục Nghi.pdf>)**
* **[Mở / Tải File Dashboard Tương tác 4 Trang (Excel)](<./dashboard/SunBite_Sales_Report.xlsx>)**

---

## 1. Bối cảnh & Câu hỏi Kinh doanh

Dữ liệu bán hàng thực tế bị phân mảnh qua nhiều file Excel theo năm, tách thành **24 sheet tháng** với bố cục khối tuần xen kẽ dòng cộng dồn và dòng trống. Việc chỉ nhìn vào tổng doanh thu khiến ban lãnh đạo khó phát hiện các điểm nghẽn vận hành và rủi ro mất khách hàng.

> **Câu hỏi trọng tâm:** Đằng sau bức tranh doanh thu tổng (~10,8 tỷ VNĐ), sức khỏe thực sự của hoạt động kinh doanh theo kênh bán, danh mục sản phẩm, chất lượng đơn hàng và tệp 90 khách hàng sỉ đang ở trạng thái nào — và đâu là những rủi ro cần ưu tiên xử lý ngay?

---

## 2. Cấu trúc Dự án

```text
sunbite-fmcg-sales-analysis/
├── data/
│   ├── raw/
│   │   ├── Master_Product.xlsx                 # Danh mục 12 SKU & giá bán sỉ
│   │   ├── Sales_HCMC_2024.xlsx                # Dữ liệu giao dịch 12 tháng năm 2024
│   │   └── Sales_HCMC_2025.xlsx                # Dữ liệu giao dịch 12 tháng năm 2025
│   └── processed/
│       ├── Sales_HCMC_Master_Clean.xlsx        # Dữ liệu sạch & các bảng tổng hợp phân tích
│       └── data_quality_log.csv                # Nhật ký kiểm soát lỗi dữ liệu
├── notebooks/
│   ├── 01_eda.ipynb                            # Khám phá, gom 24 sheet & kiểm tra chất lượng dữ liệu
│   └── 02_etl.ipynb                            # Quy trình làm sạch, tính KPI & xuất bảng phân tích
├── dashboard/
│   └── SunBite_Sales_Report.xlsx               # Hệ thống Dashboard tương tác 4 trang trên Excel
├── report/
│   ├── SunBite_Report_Quách Quỳnh Thục Nghi.pdf # Báo cáo chiến lược hoàn chỉnh (PDF)
│   └── eda_notes.md                            # Ghi chú kết quả kiểm tra dữ liệu thô
├── .gitignore
└── README.md
```

---

## 3. Quy trình Xử lý Dữ liệu (Python ETL)

Toàn bộ dữ liệu thô được tự động hóa xử lý bằng **Python (`pandas`, `openpyxl`)** trước khi đưa vào Excel dựng Dashboard:

| Bước | Công việc thực hiện | Kết quả xử lý |
| :--- | :--- | :--- |
| **1. Extract** | Gom 24 sheet tháng từ 2 file năm về 1 bảng phẳng duy nhất, giữ lại nhãn tuần (`W1`–`W4`). | Thu được **2.963** dòng giao dịch; tách bỏ **432** dòng bố cục thừa. |
| **2. Clean** | Chuẩn hóa ngày tháng lẫn định dạng, cắt khoảng trắng thừa ở `SKU_ID`, lọc bỏ đơn hủy (`Cancelled`). | Chuẩn hóa **225** dòng ngày `yyyy-mm-dd`, sửa **117** dòng `SKU_ID`, loại **155** đơn hủy. |
| **3. Enrich & Load** | Ghép bảng `Master_Product`, tách doanh thu `Completed` vs `Returned`, tính bảng `Product_Reorder` & `Customer_Retention`. | Xuất **2.808** dòng sạch (**2.732** đơn hoàn tất, **76** đơn trả lại) cho **90** khách hàng sỉ. |

---

## 4. Các Phát hiện Chính (Key Insights)

### 🔹 1. Tổng quan Kinh doanh & Kênh bán
* **Lệch pha nguồn lực GT – MT:** Hai kênh vận động ngược chiều ở **3/4 quý**; riêng Q4/2025 khi MT bật tăng **+18%** thì GT lao dốc **-27%**.
* **Cú rơi Tháng 11:** Doanh thu chạm đáy năm vào Tháng 11/2025 do lượng mua tổng trong tháng 11 giảm và sự giảm sâu ở nhóm hàng giá cao nhất (`Pie` giảm gần một nửa so với Tháng 9).
* **Phụ thuộc nhân sự đơn điểm:** Riêng `Nguyen Minh Tuan` đóng góp **4,11 tỷ VNĐ (~38% tổng doanh thu)**, lớn hơn tổng 3 nhân sự cuối bảng cộng lại.

### 🔹 2. Danh mục Sản phẩm & Khu vực
* **Nghịch lý AOV:** AOV toàn công ty tăng nhẹ (**+0,5% YoY**), nhưng khi bóc tách theo ngành hàng thì **3/4 ngành đều giảm** (`Pie`, `Cake`, `Snack`), chỉ duy nhất `Biscuit` tăng (**+1,9%**).
* **Thị hiếu đảo ngược theo địa bàn:** Trung tâm (**~83% MT**) và Phía Đông (**~73% MT**) chuộng hàng hộp giá cao (`Pie`, `Cake`), trong khi Tây Nam (**~61% GT**) tiêu thụ mạnh hàng xoay vòng nhanh (`Biscuit`, `Snack`).
* **Cấu trúc đuôi dài:** Ở cả 4 ngành hàng, 2 SKU chủ lực luôn gánh phần lớn doanh số cho 1 SKU kém hiệu quả.

### 🔹 3. Chất lượng Đơn hàng & Hàng trả lại
* **Chu kỳ trả hàng:** Tỷ lệ mua lại (`Reorder Rate`) tăng bền vững, nhưng hàng trả lại lặp lại rõ rệt vào **Tháng 2–4** và tạo đỉnh vào **Tháng 8**.
* **Thất thoát tiền lớn nhất ở dòng giá cao:** `Pie` không có tỷ lệ trả hàng cao nhất (**2,5%**), nhưng do đơn giá lớn nên gây thất thoát doanh thu nặng nề nhất (**~116 triệu VNĐ**), nổi bật là `Pie Matcha` và 2 mã `Snack` phát sinh trả liên tục.

### 🔹 4. Sức khỏe Tệp Khách hàng (RFM)
* **Rủi ro tách 2 mặt trận:** Nhóm ngủ đông `Hibernating` (**29%**) tập trung chủ yếu ở kênh **GT khu vực Tây Nam**, trong khi nhóm nguy cơ rời bỏ giá trị cao `At Risk` (**9 khách hàng – 1,48 tỷ VNĐ, chiếm 14% doanh thu**) lại tập trung ở kênh **MT** (`Nguyen Minh Tuan` và `Tran Thi Mai`).

---

## 5. Kế hoạch Hành động Đề xuất

1. **Phân bổ Vị trí, Kênh bán & Danh mục:** Tách lịch đẩy kênh GT/MT theo giai đoạn; đẩy `Pie`/`Cake` tại Trung tâm – Phía Đông (MT) và phủ `Biscuit`/`Snack` tại Tây Nam (GT); kiểm tra trực tiếp nguyên nhân trả hàng ở `Pie Matcha` & 2 mã `Snack`.
2. **Phân bổ cho Nhân sự:** Đưa toàn bộ dữ liệu khách hàng của `Nguyen Minh Tuan` lên hệ thống chung để giảm rủi ro phụ thuộc; giữ `Nguyen Minh Tuan` tập trung vào thế mạnh chốt đơn/tăng giá trị đơn ở nhóm khách lớn (Champions), đồng thời chuyển bớt một phần danh mục khách MT và nhóm At Risk sang `Le Hoang Nam` và `Vo Quoc Bao` (2 nhân sự giữ tỷ lệ khách chất lượng cân bằng nhất)..
3. **Sức khỏe Tệp khách hàng:** Xử lý trực tiếp 1–1 5 khách MT của Tuấn và 2 khách đã không mua hàng trong 3–4 tháng của Mai); triển khai gói kích hoạt lại tệp `Hibernating` kênh GT Tây Nam bằng sản phẩm mồi `Snack`.

---

## 6. Công cụ & Hướng dẫn Chạy Dự án

* **Công cụ sử dụng:** Python (`pandas`, `openpyxl`), Microsoft Excel (Pivot Tables, Slicers, Dashboards), Canva (Báo cáo chiến lược).
* **Cách chạy lại pipeline:**
  ```bash
  pip install pandas openpyxl jupyter
  jupyter notebook
  ```
  Mở và chạy lần lượt `notebooks/01_eda.ipynb` → `notebooks/02_etl.ipynb`.

---

## 📬 Liên hệ

* **Thực hiện bởi:** Quách Quỳnh Thục Nghi
* **Email:** quynhnhunghi@gmail.com
* **GitHub:** [github.com/nghiquach](https://github.com/nghiquach)
