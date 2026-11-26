# Báo cáo Day 14 — Hoàng Hải Đăng — 2A202603189

- Mã học viên dùng với `--student`: `2A202603189`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: ...
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): ...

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

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
