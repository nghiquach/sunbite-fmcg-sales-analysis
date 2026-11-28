Phân tích Tình hình Kinh doanh & Sức khỏe Tệp Khách hàng B2B FMCG tại TP.HCM (2024–2025)

Dự án xây dựng quy trình xử lý dữ liệu tự động (Python ETL), hệ thống Dashboard tương tác 4 trang trên Excel và báo cáo chiến lược nhằm đánh giá sức khỏe kinh doanh, hiệu quả danh mục sản phẩm, chất lượng đơn hàng và mức độ giữ chân khách hàng (RFM) cho doanh nghiệp bánh kẹo B2B SunBite Foods tại TP.HCM giai đoạn 2024–2025.

1. Bối cảnh & Câu hỏi Kinh doanh

Dữ liệu bán hàng thực tế của doanh nghiệp bị phân mảnh qua nhiều file Excel theo năm, tách thành 24 sheet tháng với bố cục khối tuần xen kẽ dòng cộng dồn và dòng trống. Việc chỉ nhìn vào tổng doanh thu khiến ban lãnh đạo khó phát hiện các điểm nghẽn vận hành và rủi ro mất khách hàng.

Câu hỏi trọng tâm:

Đằng sau bức tranh doanh thu tổng (~10,8 tỷ VNĐ), sức khỏe thực sự của hoạt động kinh doanh theo kênh bán, danh mục sản phẩm, chất lượng đơn hàng và tệp 90 khách hàng sỉ đang ở trạng thái nào — và đâu là những rủi ro cần ưu tiên xử lý ngay?

2. Quy mô Dữ liệu & Quy trình Xử lý (ETL Pipeline)

Nguồn dữ liệu thô (data/raw/)

Sales_HCMC_2024.xlsx & Sales_HCMC_2025.xlsx: 2 file bán hàng (24 sheet từ Thang_01 đến Thang_12), mỗi sheet chia thành 4 khối tuần (Tuần 1–Tuần 4).

Master_Product.xlsx: Danh mục 12 mã sản phẩm (SKU01–SKU12) thuộc 4 dòng hàng (Pie, Cake, Biscuit, Snack) kèm đơn giá sỉ.

Các bước làm sạch & chuẩn hóa (notebooks/01_eda.ipynb → notebooks/02_etl.ipynb)

Extract & Hợp nhất: Gom toàn bộ 24 sheet tháng thành 1 bảng phẳng duy nhất gồm 2.963 dòng giao dịch, tách bỏ 432 dòng bố cục (dòng trống, tiêu đề tuần, tiêu đề cột lặp lại, dòng Tổng Tuần).

Clean (Làm sạch):

Chuẩn hóa 225 dòng bị lệch định dạng ngày (yyyy-mm-dd lẫn với dd/mm/yyyy) về cùng kiểu datetime.

Cắt khoảng trắng thừa ở 117 dòng SKU_ID để khớp 100% với bảng danh mục sản phẩm.

Loại bỏ 155 đơn hủy (Cancelled), giữ lại 2.808 dòng (2.732 Completed và 76 Returned).

Enrich & Tính chỉ số: Ghép đơn giá tính doanh thu thuần (Completed_Revenue) tách biệt với giá trị hàng trả (Returned_Revenue), gắn cờ mua lặp lại và tổng hợp bảng hiệu suất sản phẩm (Product_Reorder) cùng hồ sơ theo dõi 90 khách hàng (Customer_Retention & phân khúc RFM).

Load (Xuất nguồn): Xuất bảng sạch data/processed/Sales_HCMC_Master_Clean.xlsx và nhật ký kiểm soát lỗi data/processed/data_quality_log.csv.

3. Các Phát hiện Chính (Key Insights)

1) Tổng quan Kinh doanh & Độ tập trung Doanh số

Kênh GT và MT vận động lệch pha: Hai kênh đi ngược chiều nhau trong 3/4 quý; riêng Q4/2025 khi MT tăng mạnh +18% thì GT giảm sâu -27%, cho thấy nguồn lực đang bị đánh đổi giữa hai kênh thay vì tăng trưởng đồng đều.

Cú rơi doanh thu Tháng 11: Doanh thu giảm mạnh từ Tháng 10 và chạm đáy năm vào Tháng 11 khi nhóm hàng đơn giá cao (Pie) sụt gần một nửa lượng bán so với Tháng 9.

Rủi ro phụ thuộc nhân sự: Một cá nhân (Nguyen Minh Tuan) đóng góp 38% tổng doanh thu (~4,11 tỷ VNĐ), vượt tổng doanh số của cả 3 nhân sự cuối bảng cộng lại.

2) Danh mục Sản phẩm & Thị hiếu Khu vực

Nghịch lý AOV: AOV toàn công ty tăng nhẹ (+0,5% YoY), nhưng khi bóc tách theo ngành hàng thì 3/4 dòng hàng đều giảm AOV (Pie, Cake, Snack) — duy nhất Biscuit tăng (+1,9%).

Cấu trúc 2–1 lặp lại ở mọi ngành: Mỗi dòng hàng đều có 2 SKU chủ lực (Core) gánh phần lớn doanh thu, còn 1 SKU đuôi dài (Focus) luôn có sức mua thấp nhất.

Thị hiếu đảo ngược theo đặc thù kênh từng địa bàn:

HCMC_Central (~83% MT) và HCMC_East (~73% MT) tiêu thụ mạnh dòng hộp giá trị cao (Pie, Cake).

HCMC_West_South (~61% GT) ưu tiên các dòng đơn giá nhỏ, xoay vòng nhanh (Biscuit, Snack).

3) Chất lượng Đơn hàng & Hàng trả lại

Sức mua lặp lại bền vững: Tỷ lệ mua lại (Reorder Rate) duy trì đà tăng đều qua các tháng ở cả hai năm, trong đó Snack có nhịp tái đặt hàng ổn định nhất.

Thất thoát tiền lớn nhất nằm ở dòng giá cao: Hàng trả lại tăng theo chu kỳ vào Tháng 2–4 và tạo đỉnh vào Tháng 8. Dù Pie không có tỷ lệ trả hàng cao nhất (2,5%), nhưng do đơn giá lớn nên gây thất thoát doanh thu nặng nề nhất (~116 triệu VNĐ), nổi bật là Pie Matcha (tạo đỉnh Tháng 6, 8, 10) và 2 mã Snack phát sinh trả gần như mọi tháng.

4) Sức khỏe Tệp Khách hàng (RFM)

Rủi ro tách làm hai mặt trận:

Nhóm ngủ đông Hibernating (29% tổng số khách) tập trung chủ yếu ở kênh GT khu vực Tây Nam.

Nhóm có nguy cơ rời đi At Risk (9 khách hàng, tổng doanh thu 1,48 tỷ VNĐ, chiếm 14% doanh thu) lại dồn vào nhóm khách giá trị cao — trọng tâm tại Nguyen Minh Tuan (5 khách), Tran Thi Mai (2 khách ngưng 105–120 ngày) và Pham Ngoc Anh (2 khách).

4. Kế hoạch Hành động Đề xuất

Phân bổ Vị trí, Kênh bán & Danh mục:

Quy hoạch lịch đẩy chiến dịch riêng cho GT và MT theo từng giai đoạn; tung gói đặt hàng sớm (Pre-order) dòng Pie/Cake từ cuối Tháng 9 để lấp vùng trũng doanh thu Tháng 11.

Phân bổ đúng thị hiếu địa bàn: đẩy Pie/Cake tại Trung tâm – Phía Đông (MT); phủ điểm bán và chiết khấu sản lượng cho Biscuit/Snack tại Tây Nam (GT).

Rà soát cắt giảm 4 SKU đuôi dài; kiểm tra trực tiếp nguyên nhân trả hàng tại Pie Matcha và 2 mã Snack, kiểm soát chặt lượng đẩy hàng trước các mốc cao điểm trả hàng (Tháng 2–4, Tháng 8).

Phân bổ cho Nhân sự:

Lưu trữ tập trung toàn bộ hồ sơ và lịch chăm sóc tệp khách lớn của Nguyen Minh Tuan để giảm rủi ro phụ thuộc cá nhân.

San sẻ một phần danh mục khách MT và nhóm At Risk sang Le Hoang Nam và Vo Quoc Bao (2 nhân sự có cơ cấu tệp Champions/Potential cân bằng nhất); bổ sung KPI kiểm soát số lượng khách At Risk.

Sức khỏe Tệp Khách hàng:

Ưu tiên xử lý trực tiếp 1–1 nhóm 9 khách At Risk (đặc biệt 5 khách giá trị lớn của Nguyen Minh Tuan và 2 khách ngưng 3–4 tháng của Tran Thi Mai) bằng rà soát lỗi hàng hóa và chính sách đơn quay lại (giảm MOQ / chiết khấu trực tiếp).

Triển khai gói tái kích hoạt tệp Hibernating tại kênh GT Tây Nam với dòng Snack làm sản phẩm mồi.

5. Cấu trúc Thư mục Dự án

sunbite-fmcg-sales-analysis/
├── data/
│   ├── raw/
│   │   ├── Master_Product.xlsx
│   │   ├── Sales_HCMC_2024.xlsx
│   │   └── Sales_HCMC_2025.xlsx
│   └── processed/
│       ├── Sales_HCMC_Master_Clean.xlsx
│       └── data_quality_log.csv
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_etl.ipynb
├── dashboard/
│   └── SunBite_Sales_Report.xlsx
├── report/
│   ├── SunBite_Report_Quách Quỳnh Thục Nghi.pdf
│   └── eda_notes.md
├── .gitignore
└── README.md


6. Công cụ Sử dụng

Xử lý & Phân tích Dữ liệu: Python (pandas, openpyxl, pathlib)

Trực quan hóa & Dashboard: Microsoft Excel (Pivot Tables, Slicers, Heatmap, 4-page Interactive Dashboard)

Báo cáo Trình bày: Canva Executive Report (Xem báo cáo PDF đầy đủ)

7. Hướng dẫn Chạy lại Pipeline

# 1. Clone repository
git clone https://github.com/nghiquach/sunbite-fmcg-sales-analysis.git
cd sunbite-fmcg-sales-analysis

# 2. Cài đặt thư viện cần thiết
pip install pandas openpyxl jupyter

# 3. Mở Jupyter Notebook và chạy lần lượt 2 file trong thư mục notebooks/
#    - notebooks/01_eda.ipynb (kiểm tra dữ liệu thô & xuất report/eda_notes.md)
#    - notebooks/02_etl.ipynb (làm sạch, tạo bảng phân tích & xuất data/processed/)
jupyter notebook


8. Thông tin Liên hệ

Thực hiện: Quách Quỳnh Thục Nghi

Email: quynhnhunghi@gmail.com

GitHub: github.com/nghiquach
