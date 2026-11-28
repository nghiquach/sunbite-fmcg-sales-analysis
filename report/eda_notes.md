# EDA Notes - SunBite Foods Raw Sales Data (HCMC 2024–2025)

## 1. Cấu trúc file & Bố cục sheet (Kiểm tra thủ công)
- **Nguồn dữ liệu:** 3 file Excel gồm `Sales_HCMC_2024.xlsx`, `Sales_HCMC_2025.xlsx` và `Master_Product.xlsx`.
- **Phân tách thời gian:** Mỗi file bán hàng theo năm chia thành 12 sheet tháng, đặt tên theo định dạng `Thang_01` đến `Thang_12` (tổng cộng 24 sheet).
- **Bố cục trong từng sheet tháng:** Dữ liệu chia thành **4 khối tuần** (`Tuần 1` đến `Tuần 4`), xen kẽ dòng tiêu đề tuần, dòng tên cột lặp lại, dòng `Tổng Tuần` và dòng trống.
- **Thiếu thông tin doanh thu:** File bán hàng chỉ lưu `SKU_ID` và `Qty_Cases`, cần ghép với `Master_Product.xlsx` (12 mã SKU, 0 null, 0 trùng lặp) để lấy `Wholesale_Price`.

## 2. Giải thích các biến sử dụng (Data Dictionary)

### File bán hàng (`Sales_HCMC_2024.xlsx`, `Sales_HCMC_2025.xlsx`)
| Biến | Ý nghĩa |
| :--- | :--- |
| `Order_ID` | Mã định danh duy nhất của đơn hàng |
| `Order_Date` | Ngày phát sinh đơn hàng |
| `Area_Cluster` | Cụm địa bàn TP.HCM (`HCMC_Central`, `HCMC_East`, `HCMC_West_South`) |
| `Sales_Rep` | Nhân viên bán hàng phụ trách địa bàn và kênh |
| `Channel` | Kênh phân phối (`GT`: tiệm tạp hóa/đại lý, `MT`: siêu thị/cửa hàng tiện lợi) |
| `Customer_ID` | Mã đại lý / điểm bán nhập hàng |
| `SKU_ID` | Mã sản phẩm (khóa ghép với `Master_Product.xlsx`) |
| `Qty_Cases` | Số lượng thùng đặt hàng |
| `Order_Status` | Trạng thái đơn (`Completed`, `Cancelled`, `Returned`) |

### File danh mục sản phẩm (`Master_Product.xlsx`)
| Biến | Ý nghĩa |
| :--- | :--- |
| `SKU_ID` | Mã sản phẩm duy nhất |
| `Product_Name` | Tên sản phẩm và quy cách |
| `Brand` | Dòng hàng (`Pie`, `Cake`, `Biscuit`, `Snack`) |
| `SKU_Type` | Phân loại (`Core`: chủ lực, `Focus`: sản phẩm mới/cần đẩy) |
| `Wholesale_Price` | Giá bán sỉ theo thùng (VNĐ) |

## 3. Gom dữ liệu về chung 1 mối (Data Consolidation)
Toàn bộ 24 sheet tháng từ 2 file năm đã được gom về chung **1 bảng phẳng duy nhất (`df_raw`)** với tổng cộng **2,963 dòng giao dịch** và bổ sung các cột truy vết (`Source_File`, `Source_Sheet`, `Year`, `Week_Block`).
- Số dòng bố cục đã tách bỏ trong quá trình gom:
  - Dòng tiêu đề tuần (`Tuần X`): 96 dòng.
  - Dòng tên cột lặp lại (`Order_ID`): 96 dòng.
  - Dòng cộng dồn (`Tổng Tuần X`): 96 dòng.
  - Dòng trống ngăn cách: 144 dòng.

## 4. Kết quả kiểm tra chất lượng dữ liệu trên bảng tổng hợp
- **Trùng lặp `Order_ID`:** 0 dòng.
- **Giá trị thiếu (Null) ở các cột chính:** 0 ô.
- **Sản lượng `Qty_Cases` bất thường (<= 0):** 0 dòng.
- **Lệch định dạng ngày (`Order_Date`):**
  - `dd/mm/yyyy`: 2,738 dòng.
  - `yyyy-mm-dd`: 225 dòng.
  - Khác: 0 dòng.
- **Lỗi chuỗi ở `SKU_ID`:**
  - Số dòng có khoảng trắng thừa: 117 dòng.
  - Không khớp `Master_Product` trước khi chuẩn hóa: 117 dòng.
  - Không khớp sau khi loại bỏ khoảng trắng: 0 dòng.
- **Phân bố trạng thái đơn hàng (`Order_Status`):**
  - `Completed`: 2,732 dòng.
  - `Cancelled`: 155 dòng.
  - `Returned`: 76 dòng.

## 5. Kế hoạch xử lý ở bước ETL (`02_etl_pipeline.ipynb`)
1. Tái sử dụng logic gom 24 sheet thành 1 bảng chuẩn duy nhất, giữ lại nhãn tuần `W1`–`W4`.
2. Chuẩn hóa cột `Order_Date` về cùng định dạng `YYYY-MM-DD`.
3. Cắt khoảng trắng ở `SKU_ID` và ghép với `Master_Product.xlsx` để tính `Revenue = Qty_Cases * Wholesale_Price`.
4. Loại bỏ đơn `Cancelled`, tách riêng cờ theo dõi đơn `Returned` và xuất kết quả sạch vào thư mục `Result/`.
