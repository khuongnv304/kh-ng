# Đề xuất phần mềm điều phối mua hàng tập trung cho chuỗi 3 cửa hàng tiện lợi

## 1) Mục tiêu vận hành
- Tạo **phòng kế toán mua hàng tập trung** cho 3 cửa hàng.
- Tự động đề xuất đơn hàng theo dữ liệu lịch sử + tồn kho + lịch giao NCC.
- Có cơ chế phối hợp giữa kế toán và cửa hàng trưởng cho các nhu cầu phát sinh (khách đặt cọc/mua thêm).
- Kiểm soát giá nhập, gợi ý giá bán, điều chuyển nội bộ và cảnh báo bán chậm.

---

## 2) Vai trò người dùng & phân quyền

### Vai trò đề xuất
1. **Admin hệ thống**
   - Tạo/sửa user, vai trò, phân quyền chi tiết.
   - Cấu hình tham số toàn hệ thống (hệ số tồn kho, ngưỡng cảnh báo).
2. **Kế toán mua hàng trung tâm**
   - Upload dữ liệu nhập/bán/tồn.
   - Chạy đề xuất đặt hàng tự động.
   - Chốt đơn theo NCC và xuất Excel.
3. **Cửa hàng trưởng**
   - Xem đề xuất đặt hàng của kho mình.
   - Nhập “đặt phát sinh thêm”, ghi chú lý do.
   - Tạo yêu cầu điều chuyển.
4. **Ban giám đốc**
   - Xem dashboard KPI, cảnh báo, hiệu quả giá mua/bán.
   - Phê duyệt thay đổi quan trọng (biến động giá nhập lớn, đơn mua bất thường).
5. **Kiểm soát nội bộ (tuỳ chọn)**
   - Xem log thay đổi giá, log chỉnh đơn, lịch sử phê duyệt.

### Cơ chế phân quyền
- Mô hình **RBAC + Data Scope**:
  - RBAC: quyền theo chức năng (xem/sửa/xuất/phê duyệt).
  - Data Scope: giới hạn dữ liệu theo kho phụ trách.
- Bắt buộc lưu **audit log** cho hành động nhạy cảm:
  - Sửa giá nhập, sửa số lượng đề xuất, đổi trạng thái kinh doanh mặt hàng.

---

## 3) Thiết kế dữ liệu (database)

## 3.1 Master data
1. **suppliers (NCC)**
   - supplier_code (PK), supplier_name, status
2. **warehouses (Kho)**
   - warehouse_code (PK), warehouse_name, status
3. **items (Mặt hàng)**
   - item_code (PK), item_name, uom, pack_size, supplier_code (FK), business_status, note_group_id, created_at, updated_at
   - business_status: `ACTIVE` / `STOPPED`
4. **item_notes (Bảng ghi chú)**
   - note_id (PK), note_date, item_code (FK), content, created_by
5. **inventory_factor (Hệ số tồn kho)**
   - item_code + warehouse_code (PK ghép), factor_value, effective_from, effective_to

## 3.2 Dữ liệu giao dịch
6. **purchase_history (Báo cáo nhập)**
   - purchase_date, lunar_date, txn_code, warehouse_code, item_code, item_name_snapshot, uom_snapshot, qty, unit_cost
7. **sales_history (Báo cáo bán)**
   - sales_date, lunar_date, item_code, item_name_snapshot, qty, gross_amount, discount_amount, net_amount
8. **daily_inventory_snapshot (Tồn kho cuối ngày)**
   - snapshot_date, warehouse_code, item_code, on_hand_qty, avg_cost

## 3.3 Dữ liệu nghiệp vụ đặt hàng
9. **supplier_delivery_calendar (Lịch đặt hàng/giao hàng)**
   - supplier_code, warehouse_code, delivery_weekday (2..CN), lead_time_days, cutoff_time
10. **order_suggestion_header**
   - suggestion_id, run_date, order_date, created_by, status
11. **order_suggestion_line**
   - suggestion_id, supplier_code, warehouse_code, item_code,
   - auto_qty, extra_qty_manual, total_qty, unit_cost, reason_tags
12. **price_monthly_baseline**
   - month_key (YYYY-MM), supplier_code, item_code, baseline_unit_cost, approved_by
13. **price_alert_log**
   - alert_id, item_code, supplier_code, old_cost, new_cost, diff_pct, alert_date, status
14. **stock_transfer_request**
   - request_id, from_warehouse, to_warehouse, item_code, qty, reason, status

> Gợi ý kỹ thuật: với dữ liệu từ 01/01/2021 đến nay, nên tách vùng dữ liệu: **OLTP** (giao dịch mới) + **Data Mart** (báo cáo/phân tích) để chạy nhanh.

---

## 4) Luồng nhập dữ liệu hằng ngày (sáng hôm sau)

1. Upload 3 file chuẩn hóa: **nhập**, **bán**, **tồn cuối ngày**.
2. Hệ thống kiểm tra dữ liệu:
   - Trùng mã giao dịch, thiếu mã hàng/kho/NCC.
   - Sai định dạng ngày âm/ngày dương.
   - Số lượng/giá âm bất thường.
3. Nếu lỗi: trả báo cáo lỗi theo dòng.
4. Nếu hợp lệ: ghi dữ liệu + cập nhật chỉ số phân tích.
5. Chạy job tự động cập nhật:
   - Tốc độ bán trung bình (7/14/30 ngày).
   - Độ biến động theo thứ trong tuần + lễ âm/dương.
   - Danh sách hàng chậm bán.

---

## 5) Thuật toán đề xuất đặt hàng tự động

## 5.1 Công thức lõi
Với mỗi `item x warehouse`:

- **Nhu cầu dự báo** = trung bình bán theo ngày × số ngày bán tối ưu
- **Ngày bán tối ưu**:
  - Tính theo lịch giao NCC + lead time + hệ số an toàn.
  - Ví dụ: NCC giao thứ 3 hằng tuần => chu kỳ 7 ngày; nếu đặt trước 1 ngày và cần đệm 0.5 ngày thì số ngày bán tối ưu ~ 6–7 ngày tùy cấu hình.
- **SL đề xuất tự động** = max(0, Nhu cầu dự báo × hệ số tồn kho - tồn hiện tại + tồn an toàn)

## 5.2 Điều kiện bổ sung bắt buộc
- Nếu hàng `ACTIVE` và tồn < 5 thì **đặt bù lên 5**,
  ngay cả khi sản lượng bán thấp/không đạt ngưỡng đặt tự động.

## 5.3 Yếu tố mùa vụ, lễ âm/dương
- Tạo bảng **event_calendar** gồm:
  - event_date (dương), lunar_date, event_name, impact_level, affected_item_group
- Mô hình tăng/giảm nhu cầu theo:
  - Lễ dương: Tết Dương, 30/4-1/5, Quốc khánh…
  - Lễ âm: Rằm, mùng 1, Tết âm, trung thu…
- Hệ số sự kiện áp vào dự báo (ví dụ +15%, +30% tùy ngành hàng).

## 5.4 Có sự tham gia cửa hàng trưởng
- Cột **đặt phát sinh thêm** cho nhập tay.
- Bắt buộc chọn lý do (combo):
  - Khách đặt cọc
  - Chương trình bán hàng cục bộ
  - Sắp sự kiện địa phương
  - Điều chỉnh trưng bày
- Lưu log ai nhập, lúc nào, tăng bao nhiêu.

## 5.5 Xuất Excel theo từng NCC
- Sau khi chốt, hệ thống sinh 1 file/NCC:
  - Tên file: `PO_<NCC>_<YYYYMMDD>.xlsx`
  - Sheet 1: danh sách theo kho/mặt hàng
  - Sheet 2 (tuỳ chọn): tổng hợp theo kho

---

## 6) Chức năng kiểm soát giá nhập (và gợi ý thêm)

## Yêu cầu chính
- Giá nhập chuẩn theo **đầu tháng** cho từng NCC–mặt hàng.
- Nếu phát sinh giá khác chuẩn => cảnh báo để khiếu nại NCC.

## Gợi ý mở rộng
1. **Ngưỡng cảnh báo 2 lớp**
   - Cảnh báo mềm: lệch ±2%
   - Cảnh báo cứng: lệch >±5% cần phê duyệt
2. **Báo cáo sai lệch giá theo NCC**
   - Top NCC có tần suất lệch cao
   - Giá trị thiệt hại ước tính/tháng
3. **Workflow khiếu nại tự động**
   - Sinh biên bản so sánh giá chuẩn vs hóa đơn
   - Đính kèm chứng từ giao dịch
4. **Theo dõi xu hướng giá vốn**
   - Giá mua bình quân 3 tháng
   - Cảnh báo tăng giá liên tục theo SKU

---

## 7) Gợi ý giá bán (và gợi ý thêm)

## Cốt lõi đề xuất
Giá bán đề xuất cho từng SKU theo công thức:

`Giá bán gợi ý = Giá vốn mới nhất / (1 - Biên lợi nhuận mục tiêu)`

sau đó hiệu chỉnh theo:
- Mặt bằng giá thị trường/đối thủ (nếu có dữ liệu)
- Độ co giãn nhu cầu từng nhóm hàng
- Vai trò sản phẩm (mồi traffic hay tối ưu lợi nhuận)

## Gợi ý mở rộng
1. **Khung margin theo ngành hàng**
   - FMCG nhanh quay vòng: margin thấp hơn
   - Hàng đặc thù/chậm quay: margin cao hơn
2. **Giá tâm lý**
   - Làm tròn mức 9.000/19.000/29.000
3. **A/B test giá giữa cửa hàng**
   - Thử giá trong biên độ an toàn, đo doanh số/lợi nhuận
4. **Cảnh báo giá bán dưới giá vốn**
   - Chặn hoặc yêu cầu phê duyệt khi vi phạm

---

## 8) Đơn điều chuyển giữa kho

## Logic điều chuyển
- Kho A tồn cao + bán chậm
- Kho B bán nhanh + tồn thấp
=> đề xuất điều chuyển nội bộ trước khi mua mới

## Chỉ số ra quyết định
- Days of Inventory (DOI)
- Sell-through rate
- Khoảng cách địa lý/chi phí vận chuyển nội bộ
- Hạn sử dụng (nếu có)

## Quy trình
1. Hệ thống đề xuất điều chuyển.
2. Cửa hàng trưởng 2 bên xác nhận.
3. Kế toán duyệt.
4. Tạo phiếu xuất/nhập nội bộ và cập nhật tồn kho.

---

## 9) Cảnh báo hàng bán chậm (và gợi ý thêm)

## Quy tắc cơ bản
- Nếu `30 ngày không bán` hoặc `DOI > ngưỡng` thì cảnh báo.
- Mức độ cảnh báo:
  - Vàng: chậm bán
  - Đỏ: tồn cao + chậm bán kéo dài

## Gợi ý xử lý tự động
1. Đề xuất điều chuyển sang kho bán tốt.
2. Đề xuất giảm giá theo bậc (5% → 10% → 15%).
3. Đề xuất gộp combo với SKU bán chạy.
4. Đánh dấu theo dõi đặc biệt để hạn chế đặt mới.

---

## 10) Màn hình/chức năng chính cần có

1. Quản trị user & phân quyền.
2. Danh mục NCC, kho, mặt hàng, ghi chú.
   - Khi click vào từng mặt hàng: hiển thị thông tin chi tiết mặt hàng + lịch sử ghi chú của chính mặt hàng đó (dạng timeline).
3. Upload dữ liệu ngày + báo lỗi nhập liệu.
4. Dashboard mua hàng trung tâm:
   - Hôm nay cần đặt NCC nào cho kho nào.
5. Màn hình đề xuất đặt hàng (auto + phát sinh tay).
6. Màn hình kiểm soát giá nhập.
7. Màn hình gợi ý giá bán.
8. Màn hình điều chuyển kho.
9. Màn hình cảnh báo bán chậm.
10. Báo cáo KPI chuỗi:
   - Tồn kho, vòng quay, thiếu hàng, sai lệch giá, hiệu quả điều chuyển.

---

## 11) KPI quản trị nên theo dõi hằng tháng
- Tỷ lệ hết hàng (OOS)
- Vòng quay tồn kho
- Tỷ lệ hàng chậm bán
- Giá trị tồn kho già (aging)
- Tỷ lệ đơn đề xuất được chấp nhận
- Sai lệch giá nhập so với giá chuẩn
- Biên lợi nhuận gộp theo kho/NCC/ngành hàng

---

## 12) Lộ trình triển khai gợi ý (12–16 tuần)

### Giai đoạn 1 (4–6 tuần): Nền tảng dữ liệu + user quyền
- Dựng DB, master data, phân quyền, upload dữ liệu hằng ngày.

### Giai đoạn 2 (4–5 tuần): Đặt hàng tự động + Excel NCC
- Thuật toán đặt hàng + lịch NCC + màn hình chỉnh phát sinh.

### Giai đoạn 3 (2–3 tuần): Giá nhập + giá bán + cảnh báo
- Baseline giá nhập, cảnh báo sai lệch, gợi ý giá bán.

### Giai đoạn 4 (2 tuần): Điều chuyển + tối ưu
- Cảnh báo bán chậm, đề xuất điều chuyển, tối ưu KPI.

---

## 13) Kiến trúc kỹ thuật khuyến nghị
- Backend: API service (Node.js/NestJS hoặc Python/FastAPI)
- Database: PostgreSQL
- ETL hằng ngày: job scheduler (Airflow/Cron + worker)
- Frontend: web app (React)
- BI: Metabase/Power BI cho dashboard giám đốc
- Bảo mật: JWT + RBAC + audit log + sao lưu dữ liệu hằng ngày

---

## 14) Mẫu output đơn hàng theo yêu cầu của anh/chị

Phần đầu:
- Ngày đặt hàng: `<ngày lọc dữ liệu>`

Bảng chi tiết:
- Mã NCC | Tên NCC | Mã kho | Tên kho | Mã hàng | Tên hàng | ĐVT | Số lượng đặt (tự động) | Đặt phát sinh thêm | Tổng SL đặt | Đơn giá nhập

Trong đó:
- `Tổng SL đặt = SL tự động + SL phát sinh`
- Cho phép nhập tay tại cột `Đặt phát sinh thêm`.

---

## 15) ERD chi tiết (quan hệ bảng - đặt tên trường tiếng Việt)

> Quy ước: Tên bảng dùng `snake_case` không dấu để tương thích DB, nhưng tên cột thể hiện ý nghĩa tiếng Việt rõ ràng.

### 15.1 Danh sách bảng và trường

### a) Bảng `nguoi_dung`
- `ma_nguoi_dung` (PK)
- `ten_dang_nhap`
- `mat_khau_hash`
- `ho_ten`
- `email`
- `so_dien_thoai`
- `trang_thai`
- `ngay_tao`
- `ngay_cap_nhat`

### b) Bảng `vai_tro`
- `ma_vai_tro` (PK)
- `ten_vai_tro`
- `mo_ta`
- `trang_thai`

### c) Bảng `nguoi_dung_vai_tro`
- `ma_nguoi_dung` (FK -> nguoi_dung.ma_nguoi_dung)
- `ma_vai_tro` (FK -> vai_tro.ma_vai_tro)
- PK ghép: (`ma_nguoi_dung`, `ma_vai_tro`)

### d) Bảng `quyen_chuc_nang`
- `ma_quyen` (PK)
- `ma_man_hinh`
- `hanh_dong` (xem/them/sua/xoa/xuat/phe_duyet)
- `mo_ta`

### e) Bảng `vai_tro_quyen`
- `ma_vai_tro` (FK)
- `ma_quyen` (FK)
- PK ghép: (`ma_vai_tro`, `ma_quyen`)

### f) Bảng `pham_vi_du_lieu_kho`
- `ma_nguoi_dung` (FK)
- `ma_kho` (FK)
- PK ghép: (`ma_nguoi_dung`, `ma_kho`)

### g) Bảng `nha_cung_cap`
- `ma_ncc` (PK)
- `ten_ncc`
- `trang_thai`
- `ghi_chu`

### h) Bảng `kho_hang`
- `ma_kho` (PK)
- `ten_kho`
- `dia_chi`
- `trang_thai`

### i) Bảng `mat_hang`
- `ma_hang` (PK)
- `ten_hang`
- `don_vi_tinh`
- `quy_cach`
- `ma_ncc` (FK -> nha_cung_cap.ma_ncc)
- `trang_thai_kinh_doanh` (CO_KINH_DOANH/NGUNG_KINH_DOANH)
- `nhom_hang`
- `ngay_tao`
- `ngay_cap_nhat`

### j) Bảng `ghi_chu_mat_hang`
- `ma_ghi_chu` (PK)
- `ngay_ghi_chu`
- `ma_hang` (FK -> mat_hang.ma_hang)
- `noi_dung_ghi_chu`
- `nguoi_ghi_chu` (FK -> nguoi_dung.ma_nguoi_dung)

### k) Bảng `lich_giao_ncc_kho`
- `ma_lich` (PK)
- `ma_ncc` (FK)
- `ma_kho` (FK)
- `thu_giao_hang` (2..8)
- `gio_chot_don`
- `so_ngay_giao_hang` (lead time)
- `hieu_luc_tu_ngay`
- `hieu_luc_den_ngay`

### l) Bảng `he_so_ton_kho`
- `ma_he_so` (PK)
- `ma_kho` (FK)
- `ma_hang` (FK)
- `he_so_ton`
- `ton_an_toan_toi_thieu`
- `hieu_luc_tu_ngay`
- `hieu_luc_den_ngay`

### m) Bảng `bao_cao_nhap`
- `id_nhap` (PK)
- `ngay_nhap`
- `ngay_am_lich`
- `ma_giao_dich`
- `ma_kho` (FK)
- `ma_hang` (FK)
- `ten_hang_snapshot`
- `don_vi_tinh_snapshot`
- `so_luong_nhap`
- `gia_nhap`
- `thanh_tien_nhap`

### n) Bảng `bao_cao_ban`
- `id_ban` (PK)
- `ngay_ban`
- `ngay_am_lich`
- `ma_kho` (FK)
- `ma_hang` (FK)
- `ten_hang_snapshot`
- `so_luong_ban`
- `tien_hang`
- `tien_chiet_khau`
- `thanh_tien`

### o) Bảng `ton_kho_ngay`
- `id_ton` (PK)
- `ngay_ton`
- `ma_kho` (FK)
- `ma_hang` (FK)
- `so_luong_ton_cuoi_ngay`
- `gia_von_binh_quan`

### p) Bảng `su_kien_mua_vu`
- `ma_su_kien` (PK)
- `ten_su_kien`
- `ngay_duong_lich`
- `ngay_am_lich`
- `muc_tac_dong` (THAP/TRUNG_BINH/CAO)
- `he_so_tac_dong` (vd 1.15, 1.30)
- `pham_vi_ap_dung` (toàn chuỗi/nhóm hàng/SKU)

### q) Bảng `gia_nhap_chuan_thang`
- `id_gia_chuan` (PK)
- `thang_ap_dung` (YYYY-MM)
- `ma_ncc` (FK)
- `ma_hang` (FK)
- `gia_nhap_chuan`
- `nguoi_duyet`
- `ngay_duyet`

### r) Bảng `canh_bao_lech_gia_nhap`
- `id_canh_bao` (PK)
- `thoi_diem_canh_bao`
- `ma_ncc` (FK)
- `ma_hang` (FK)
- `gia_nhap_chuan`
- `gia_nhap_thuc_te`
- `ty_le_lech`
- `muc_canh_bao` (MEM/CUNG)
- `trang_thai_xu_ly`

### s) Bảng `de_xuat_dat_hang`
- `ma_de_xuat` (PK)
- `ngay_chay_de_xuat`
- `ngay_dat_hang`
- `nguoi_tao` (FK -> nguoi_dung)
- `trang_thai_de_xuat`

### t) Bảng `de_xuat_dat_hang_chi_tiet`
- `ma_de_xuat` (FK)
- `ma_ncc` (FK)
- `ma_kho` (FK)
- `ma_hang` (FK)
- `so_luong_tu_dong`
- `so_luong_phat_sinh_them`
- `tong_so_luong_dat`
- `don_gia_nhap`
- `ly_do_phat_sinh`
- PK ghép: (`ma_de_xuat`, `ma_ncc`, `ma_kho`, `ma_hang`)

### u) Bảng `dieu_chuyen_kho`
- `ma_dieu_chuyen` (PK)
- `kho_xuat` (FK -> kho_hang.ma_kho)
- `kho_nhan` (FK -> kho_hang.ma_kho)
- `ma_hang` (FK)
- `so_luong_dieu_chuyen`
- `ly_do_dieu_chuyen`
- `trang_thai_phe_duyet`
- `nguoi_tao`
- `ngay_tao`

### v) Bảng `nhat_ky_he_thong`
- `id_nhat_ky` (PK)
- `thoi_diem`
- `ma_nguoi_dung`
- `hanh_dong`
- `doi_tuong`
- `du_lieu_cu`
- `du_lieu_moi`

### 15.2 Quan hệ chính (cardinality)
- `nha_cung_cap (1) - (n) mat_hang`
- `mat_hang (1) - (n) ghi_chu_mat_hang`
- `kho_hang (1) - (n) bao_cao_nhap`
- `kho_hang (1) - (n) bao_cao_ban`
- `kho_hang (1) - (n) ton_kho_ngay`
- `mat_hang (1) - (n) bao_cao_nhap / bao_cao_ban / ton_kho_ngay`
- `ma_de_xuat (1) - (n) de_xuat_dat_hang_chi_tiet`
- `nguoi_dung (n) - (n) vai_tro` qua bảng `nguoi_dung_vai_tro`
- `vai_tro (n) - (n) quyen_chuc_nang` qua bảng `vai_tro_quyen`

---

## 16) Pseudo code thuật toán đặt hàng tự động

```pseudo
INPUT:
  ngay_chay
  danh_sach_kho
  lich_giao_ncc_kho
  ton_kho_ngay(T-1)
  bao_cao_ban_lich_su
  he_so_ton_kho
  su_kien_mua_vu
  mat_hang (trang_thai_kinh_doanh)

OUTPUT:
  de_xuat_dat_hang + de_xuat_dat_hang_chi_tiet

FUNCTION tinh_so_ngay_ban_toi_uu(ma_ncc, ma_kho, ngay_chay):
  lay_lich = lich_giao_ncc_kho_hieu_luc(ma_ncc, ma_kho, ngay_chay)
  chu_ky_giao = 7  // theo tuần
  so_ngay_den_dot_giao_tiep_theo = tinh_khoang_cach_thu(ngay_chay, lay_lich.thu_giao_hang)
  so_ngay_ban_toi_uu = min(chu_ky_giao - 1, so_ngay_den_dot_giao_tiep_theo + lay_lich.so_ngay_giao_hang)
  RETURN max(1, so_ngay_ban_toi_uu)

FUNCTION tinh_trung_binh_ban(ma_kho, ma_hang, ngay_chay):
  sl_7 = tong_so_luong_ban(7 ngày gần nhất) / 7
  sl_30 = tong_so_luong_ban(30 ngày gần nhất) / 30
  he_so_xu_huong = if sl_7 > 0 then sl_7/sl_30 else 1
  trung_binh_co_so = 0.6*sl_7 + 0.4*sl_30
  RETURN max(0, trung_binh_co_so * gioi_han(he_so_xu_huong, 0.7, 1.3))

FUNCTION tinh_he_so_su_kien(ma_hang, ngay_chay, so_ngay_ban_toi_uu):
  danh_sach_su_kien = tim_su_kien_trong_khoang(ngay_chay, ngay_chay + so_ngay_ban_toi_uu)
  he_so = 1
  FOR su_kien IN danh_sach_su_kien:
    IF su_kien_ap_dung_cho_ma_hang(su_kien, ma_hang):
      he_so = max(he_so, su_kien.he_so_tac_dong)
  RETURN he_so

PROCEDURE chay_de_xuat_dat_hang(ngay_chay):
  tao ma_de_xuat

  FOR moi (ma_kho, ma_hang) dang kinh doanh:
    ma_ncc = lay_ncc_chinh_cua_mat_hang(ma_hang)

    IF hom_nay_khong_phai_ngay_dat_hang(ma_ncc, ma_kho, ngay_chay):
      CONTINUE

    so_ngay_ban_toi_uu = tinh_so_ngay_ban_toi_uu(ma_ncc, ma_kho, ngay_chay)
    tb_ban_ngay = tinh_trung_binh_ban(ma_kho, ma_hang, ngay_chay)

    he_so_ton = lay_he_so_ton_hieu_luc(ma_kho, ma_hang, ngay_chay, mac_dinh=1.0)
    ton_an_toan = lay_ton_an_toan_hieu_luc(ma_kho, ma_hang, ngay_chay, mac_dinh=0)
    ton_hien_tai = lay_ton_cuoi_ngay(ma_kho, ma_hang, ngay_chay - 1, mac_dinh=0)

    he_so_su_kien = tinh_he_so_su_kien(ma_hang, ngay_chay, so_ngay_ban_toi_uu)
    nhu_cau_du_bao = tb_ban_ngay * so_ngay_ban_toi_uu * he_so_su_kien

    sl_tu_dong = MAX(0, ROUND(nhu_cau_du_bao * he_so_ton - ton_hien_tai + ton_an_toan))

    // Điều kiện cứng theo yêu cầu nghiệp vụ
    IF ton_hien_tai < 5 AND mat_hang.trang_thai_kinh_doanh == CO_KINH_DOANH:
      sl_tu_dong = MAX(sl_tu_dong, 5 - ton_hien_tai)

    don_gia_nhap = lay_gia_nhap_gan_nhat_hoac_gia_chuan(ma_ncc, ma_hang, thang_hien_tai)

    ghi_de_xuat_chi_tiet(
      ma_de_xuat, ma_ncc, ma_kho, ma_hang,
      so_luong_tu_dong = sl_tu_dong,
      so_luong_phat_sinh_them = 0,
      tong_so_luong_dat = sl_tu_dong,
      don_gia_nhap = don_gia_nhap,
      ly_do_phat_sinh = NULL
    )

  cap_nhat_trang_thai_de_xuat(ma_de_xuat, "CHO_CUA_HANG_TRUONG_BO_SUNG")

PROCEDURE bo_sung_phat_sinh(ma_de_xuat, ma_kho, ma_hang, sl_them, ly_do, nguoi_nhap):
  REQUIRE sl_them >= 0
  REQUIRE ly_do IN {KHACH_DAT_COC, BAN_HANG_CUC_BO, SU_KIEN_DIA_PHUONG, DIEU_CHINH_TRUNG_BAY, KHAC}

  dong = lay_dong_de_xuat(ma_de_xuat, ma_kho, ma_hang)
  dong.so_luong_phat_sinh_them += sl_them
  dong.tong_so_luong_dat = dong.so_luong_tu_dong + dong.so_luong_phat_sinh_them

  luu_log_nhap_tay(ma_de_xuat, ma_kho, ma_hang, sl_them, ly_do, nguoi_nhap, NOW)

PROCEDURE xuat_excel_theo_ncc(ma_de_xuat):
  danh_sach_ncc = lay_ncc_trong_de_xuat(ma_de_xuat)
  FOR ncc IN danh_sach_ncc:
    tao_file("PO_" + ncc.ma_ncc + "_" + YYYYMMDD(ngay_hien_tai) + ".xlsx")
    do_du_lieu_chi_tiet_theo_ncc(ma_de_xuat, ncc.ma_ncc)
```

---

## 17) Bộ chỉ tiêu dashboard cho giám đốc (mẫu giao thẳng IT)

## 17.1 Bố cục dashboard

### A. Tổng quan điều hành (trang 1)
- Doanh thu thuần toàn chuỗi (tháng này, lũy kế YTD)
- Giá vốn, lãi gộp, biên lãi gộp
- Giá trị tồn kho hiện tại
- Vòng quay tồn kho
- Tỷ lệ hết hàng (OOS)
- Giá trị hàng chậm bán

### B. Mua hàng & NCC (trang 2)
- Tỷ lệ đơn đặt đúng lịch NCC
- Tỷ lệ giao đủ / giao thiếu theo NCC
- Sai lệch giá nhập so với giá chuẩn (theo NCC/SKU)
- Top 10 NCC có số lần vi phạm giá cao nhất

### C. Bán hàng & tồn kho theo kho (trang 3)
- Doanh thu theo từng kho
- Sell-through rate theo kho
- DOI theo kho và theo nhóm hàng
- Top SKU bán nhanh / bán chậm

### D. Điều chuyển & tối ưu (trang 4)
- Số phiếu điều chuyển tháng
- Tỷ lệ điều chuyển thành công (hàng đến kho nhận và bán được trong 7 ngày)
- Giá trị tồn kho giảm nhờ điều chuyển

## 17.2 Danh mục KPI chi tiết

| Mã KPI | Tên KPI | Công thức | Đơn vị | Tần suất | Cảnh báo |
|---|---|---|---|---|---|
| KPI01 | Doanh thu thuần | SUM(thành tiền bán) | VNĐ | Ngày/Tháng | Giảm >10% so với cùng kỳ |
| KPI02 | Biên lãi gộp | (Doanh thu thuần - Giá vốn)/Doanh thu thuần | % | Ngày/Tháng | < mục tiêu ngành hàng |
| KPI03 | Vòng quay tồn kho | Giá vốn 30 ngày / Tồn kho bình quân 30 ngày | vòng/tháng | Tuần/Tháng | < ngưỡng tối thiểu |
| KPI04 | DOI | Tồn kho hiện tại / Bán trung bình ngày | ngày | Ngày | > ngưỡng cấu hình |
| KPI05 | Tỷ lệ OOS | SKU hết hàng / Tổng SKU kinh doanh | % | Ngày | >3% |
| KPI06 | Tỷ lệ chậm bán | SKU DOI cao / Tổng SKU | % | Tuần | >20% |
| KPI07 | Sai lệch giá nhập | (Giá nhập thực tế - Giá chuẩn)/Giá chuẩn | % | Ngày/Tháng | >±5% |
| KPI08 | Tỷ lệ đặt hàng đúng lịch | Số đơn đặt đúng lịch / Tổng số đơn cần đặt | % | Tuần | <95% |
| KPI09 | Tỷ lệ giao đủ NCC | SL giao đủ / Tổng SL đặt | % | Tuần/Tháng | <98% |
| KPI10 | Hiệu quả điều chuyển | Giá trị hàng điều chuyển bán được / Giá trị điều chuyển | % | Tháng | <70% |

## 17.3 Mapping dữ liệu cho IT (nguồn dữ liệu KPI)
- KPI01, KPI02: từ `bao_cao_ban`, `ton_kho_ngay`
- KPI03, KPI04, KPI06: từ `bao_cao_ban`, `ton_kho_ngay`, `mat_hang`
- KPI05: từ `ton_kho_ngay`, `mat_hang`
- KPI07: từ `gia_nhap_chuan_thang`, `bao_cao_nhap`, `canh_bao_lech_gia_nhap`
- KPI08: từ `lich_giao_ncc_kho`, `de_xuat_dat_hang`
- KPI09: từ `de_xuat_dat_hang_chi_tiet`, `bao_cao_nhap`
- KPI10: từ `dieu_chuyen_kho`, `bao_cao_ban`

## 17.4 Bộ lọc chuẩn trên dashboard
- Thời gian: ngày/tuần/tháng/quý/năm
- Phạm vi: toàn chuỗi / từng kho
- NCC
- Ngành hàng / nhóm hàng / SKU
- Trạng thái kinh doanh mặt hàng

## 17.5 Danh sách cảnh báo realtime
1. Mặt hàng tồn < 5 nhưng chưa được đưa vào đề xuất đặt hàng.
2. NCC giao hàng sai giá chuẩn > ngưỡng cứng.
3. SKU DOI vượt ngưỡng đỏ và 7 ngày liên tiếp không bán.
4. Kho có OOS tăng đột biến > 50% so với trung bình 4 tuần.

## 17.6 Chuẩn bàn giao IT
- File tài liệu nghiệp vụ: tài liệu này (`.md`).
- File từ điển dữ liệu (data dictionary): Excel định nghĩa cột, kiểu dữ liệu, mô tả.
- File mẫu import hằng ngày: `nhap.csv`, `ban.csv`, `ton.csv`.
- File mẫu output đặt hàng theo NCC: `PO_<NCC>_<YYYYMMDD>.xlsx`.

Với bộ này, đội IT có thể bắt đầu ngay phần: thiết kế CSDL, API, ETL, dashboard BI và kiểm thử nghiệp vụ.
