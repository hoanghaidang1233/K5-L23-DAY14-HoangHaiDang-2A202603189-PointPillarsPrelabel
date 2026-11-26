# Báo cáo Day 14 — Hoàng Hải Đăng — 2A202603189

- Mã học viên dùng với `--student`: `2A202603189`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`**, tăng từ 0.1 (mặc định) lên khoảng **0.3–0.4**. `min_points` (5–10) chỉ giúp thêm một chút.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):
  - Box **thừa** chiếm phần lớn: cấu hình gốc phải xóa 71 box nhưng chỉ phải thêm 9. 71 × 0.3 = 21.3 trên tổng chi phí 33.3, tức khoảng 64% chi phí là do xóa.
  - Ảnh BEV và camera của s03f34 cho thấy rất nhiều box Car đỏ nằm trên **hàng cây bụi, dải phân cách và lề đường** hai bên. Frame này có 42 dự đoán nhưng chỉ có 6 nhãn thật.
  - Các box thừa này phần lớn có score thấp. Ở s03f34, 18/42 box có score < 0.3 và 31/42 box < 0.45. Ở s05f22, phần lớn score nằm trong khoảng 0.27–0.45, trong khi các xe thật thường có score > 0.7.
  - Tôi không đẩy ngưỡng lên quá cao (≥ 0.5) vì Cyclist/Pedestrian thật thường có score thấp. Một box sót tốn 1.0, đắt hơn hơn 3 lần một box thừa (0.3). Vì vậy tôi đoán điểm tối ưu nằm khoảng 0.3–0.4, không phải 0.5.
  - `min_points` lọc được box ở xa và ít điểm, nhưng box thừa trên hàng cây ở gần thường vẫn có nhiều điểm. Vì vậy tôi đoán nó có tác dụng phụ, kém hơn `score_thr`.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 71 | 9 | 6 | 33.3 |
| `best_config.json` | | | | |

Chi tiết cấu hình gốc theo frame (GT 35 box, dự đoán 97, khớp 26):

| Frame | Dự đoán | Nhãn tham chiếu | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| s03f34 | 42 | 6 | 40 | 4 | 1 | 16.5 |
| s04f36 | 19 | 15 | 6 | 2 | 2 | 4.8 |
| s05f22 | 36 | 14 | 25 | 3 | 3 | 12.0 |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603189/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603189/frames_B.txt --config d14_2A202603189/best_config.json --gt d14_2A202603189/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- **Chỉ có 3 frame để tune.** Các frame này rất khác nhau: s03f34 có 6 nhãn và 42 dự đoán, s04f36 có 15 nhãn và 19 dự đoán. Vì vậy cấu hình "tốt nhất" có thể chỉ khớp riêng với 3 frame này. Kết quả leave-one-out ở mục 2 cho biết mức độ ổn định của nó.
- **Model học trên KITTI** (LiDAR 64 tia, chỉ nhìn phía trước, 3 lớp Car/Cyclist/Pedestrian). Model không có lớp Truck/Bus: cả s04f36 và s05f22 đều có Truck phải xử lý bằng luật kích thước hoặc sửa tay. Trên VF, model còn bỏ sót nhiều người đi bộ/xe đạp và nhầm cây bụi thành Car.
- **Chi phí sửa là công thức** `0.3·xóa + 1.0·thêm + 0.5·sửa`, không phải thời gian sửa thật đo trên CVAT. Mức giảm chi phí không đồng nghĩa với "tiết kiệm X giờ công".
- **Chỉ tính box trong 50 m**, với điều kiện ghép là BEV IoU ≥ 0.3. Box ở xa hơn 50 m và sai số chiều cao/z không được tính vào chi phí.
- **Nhãn tham chiếu do chính tôi sửa.** Nếu `ref_A.json` có sai sót thì cấu hình tune cũng bị lệch theo.
