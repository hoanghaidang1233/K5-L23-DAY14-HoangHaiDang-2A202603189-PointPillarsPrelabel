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
| `best_config.json` (`score_thr=0.5`) | 12 | 13 | 6 | 19.6 |

Chi tiết cấu hình gốc theo frame (GT 35 box, dự đoán 97, khớp 26):

| Frame | Dự đoán | Nhãn tham chiếu | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| s03f34 | 42 | 6 | 40 | 4 | 1 | 16.5 |
| s04f36 | 19 | 15 | 6 | 2 | 2 | 4.8 |
| s05f22 | 36 | 14 | 25 | 3 | 3 | 12.0 |

- Tham số đã đổi trong `best_config.json`: chỉ đổi **`score_thr`: 0.1 → 0.5**. `min_points` giữ nguyên 0, các tham số khác để mặc định. Lưới sweep gồm `score_thr` = 0.1/0.2/0.3/0.4/0.5 và `min_points` = 0/5/10, tổng cộng 15 cấu hình.
- Top cấu hình trong `sweep.csv`:

  | score_thr | min_points | Chi phí | Xóa | Thêm | Sửa | s03f34 | s04f36 | s05f22 |
  |---:|---:|---:|---:|---:|---:|---:|---:|---:|
  | 0.5 | 0 / 5 / 10 | 19.6 | 12 | 13 | 6 | 6.0 | 5.3 | 8.3 |
  | 0.4 | 0 / 5 / 10 | 23.1 | 27 | 12 | 6 | 8.1 | 6.2 | 8.8 |
  | 0.3 | 10 | 28.4 | 48 | 11 | 6 | 10.5 | 6.8 | 11.1 |
  | 0.1 | 0 (gốc) | 33.3 | 71 | 9 | 6 | 16.5 | 4.8 | 12.0 |

- Kết quả leave-one-out:

  ```
  s03f34: cấu hình chọn {'score_thr': 0.5, 'min_points': 0} → 6.0 (tốt nhất có thể 6.0)
  s04f36: cấu hình chọn {'score_thr': 0.5, 'min_points': 0} → 5.3 (tốt nhất có thể 4.8)
  s05f22: cấu hình chọn {'score_thr': 0.5, 'min_points': 0} → 8.3 (tốt nhất có thể 8.3)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
  - **Khá ổn định:** bỏ frame nào ra thì 2 frame còn lại vẫn chọn đúng `score_thr=0.5`. Ở s03f34 và s05f22, cấu hình này cũng là tốt nhất có thể trên chính frame bị bỏ ra.
  - **Ngoại lệ là s04f36:** chi phí tăng nhẹ từ 4.8 lên 5.3. Đây là frame đông xe thật (15 nhãn, chỉ 19 dự đoán) và ít box thừa, nên ngưỡng cao làm mất thêm vài box đúng có score thấp. Chi phí tăng 0.5 trên frame này nhỏ so với mức giảm 10.5 ở s03f34 và 3.7 ở s05f22.
  - **`min_points` không có tác dụng** khi `score_thr ≥ 0.4`: chi phí của 3 giá trị giống hệt nhau. Vì vậy tôi giữ 0 cho đơn giản.
  - **Lưu ý:** 0.5 là giá trị lớn nhất của lưới, nên ngưỡng tối ưu thật có thể còn cao hơn. Tôi chưa thử 0.6–0.7 vì sợ sót thêm Cyclist/Pedestrian. Kết luận cũng chỉ dựa trên 3 frame.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603189/compare/s03f34.jpg)

*s03f34 – trái: cấu hình gốc (xóa 40, thêm 4, sửa 1, chi phí 16.5); phải: `score_thr=0.5` (xóa 5, thêm 4, sửa 1, chi phí 6.0). Đỏ = box thừa, xanh dương = box sót, vàng = cần sửa, xanh lá = đúng.*

- `scripts/pp_compare.py` báo **giảm 41%** công sửa trên tập A (chi phí 33.3 → 19.6). Con số này chỉ đo trên 3 frame tune, và cấu hình cũng được chọn trên chính 3 frame này.

  | Frame | Gốc | `score_thr=0.5` |
  |---|---:|---:|
  | s03f34 | 16.5 | 6.0 |
  | s04f36 | 4.8 | 5.3 |
  | s05f22 | 12.0 | 8.3 |

- Dự đoán ở mục 1 **đúng một phần**:
  - **Đúng tham số:** `score_thr` là tham số giảm công sửa mạnh nhất.
    - Số box phải xóa giảm từ 71 xuống 12, tức giảm 59 × 0.3 = 17.7 điểm chi phí.
    - Đổi lại, số box phải thêm chỉ tăng từ 9 lên 13 (+4.0), còn số box phải sửa giữ nguyên 6.
    - Trên ảnh s03f34, gần hết box đỏ nằm trên hàng cây hai bên đường đã biến mất. Các box sót (xanh dương) gần như không đổi.
  - **Đúng về `min_points`:** tham số này chỉ có tác dụng nhỏ khi ngưỡng thấp (ví dụ 0.3: 29.3 → 28.4) và hoàn toàn không có tác dụng khi `score_thr ≥ 0.4`.
  - **Sai về mức ngưỡng:** tôi đoán điểm tối ưu nằm khoảng 0.3–0.4 và tránh ≥ 0.5 vì sợ sót nhiều. Thực tế 0.5 tốt nhất (19.6 so với 23.1 ở 0.4).
    - Lý do tôi đoán sai: phần lớn box thừa có score 0.3–0.5. Trong khi đó, các box đúng còn giữ được có score cao (> 0.5), nên tăng ngưỡng từ 0.4 lên 0.5 xóa được thêm 15 box thừa mà chỉ mất thêm 1 box đúng.
    - Tôi đã đánh giá quá cao rủi ro bỏ sót. Ngoại lệ là s04f36: frame này ít box thừa, nên ngưỡng cao làm chi phí tăng nhẹ (4.8 → 5.3), đúng như lo ngại ban đầu nhưng ảnh hưởng nhỏ.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603189/frames_B.txt --config d14_2A202603189/best_config.json --gt d14_2A202603189/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 55 | 21 | 11 | 43.0 |

Tổng 12 frame: GT 136 box, dự đoán 170, khớp 115. Chi phí trung bình 3.6 mỗi frame, thấp hơn tập A sau tune (19.6 / 3 = 6.5 mỗi frame).

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| s01f02 | 2 | 5 | 2 | 6.6 |
| s01f22 | 1 | 3 | 0 | 3.3 |
| s01f42 | 5 | 2 | 2 | 4.5 |
| s02f03 | 5 | 1 | 0 | 2.5 |
| s02f19 | 8 | 2 | 2 | 5.4 |
| s02f37 | 4 | 3 | 0 | 4.2 |
| s03f04 | 2 | 2 | 0 | 2.6 |
| s03f23 | 4 | 0 | 1 | 1.7 |
| s03f43 | 4 | 1 | 2 | 3.2 |
| s05f01 | 9 | 0 | 1 | 3.2 |
| s05f28 | 6 | 1 | 1 | 3.3 |
| s05f46 | 5 | 1 | 0 | 2.5 |

Phân theo lớp, tôi tính bằng cùng phép ghép BEV IoU ≥ 0.3 trong 50 m như script:

| Lớp | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Car | 33 | 3 | 9 | 17.4 |
| Cyclist | 22 | 9 | 2 | 16.6 |
| Pedestrian | 0 | 5 | 0 | 5.0 |
| Truck / Bus | 0 | 4 | 0 | 4.0 |

- Loại box tốn công sửa nhất ở tập B:
  - **Cyclist** là lớp tốn công nhất nếu tính trên mỗi box: chỉ có 21 box thật nhưng chiếm 16.6 / 43 chi phí.
    - Model vừa sinh nhiều Cyclist giả (22 box phải xóa, thường là cột, biển báo, bụi cây hẹp), vừa bỏ sót 9 Cyclist thật.
  - **Car** có tổng chi phí cao nhất (17.4), nhưng đó là vì Car rất nhiều (104 box thật, 92 box model dự đoán đúng ngay). Phần lớn chi phí của Car là xóa box thừa, mỗi box chỉ tốn 0.3.
  - Tính theo loại thao tác, **thêm box sót** tốn nhất: 21 × 1.0 = 21, khoảng 49% chi phí, dù số box phải thêm ít hơn số box phải xóa (55 × 0.3 = 16.5).
    - Box phải thêm chủ yếu là các lớp model yếu hoặc không có: Cyclist 9, Pedestrian 5 trên 7, và **toàn bộ 4 Truck/Bus**.
    - Model KITTI không có lớp Truck/Bus. Box Car của nó trên xe lớn quá ngắn nên không ghép được (IoU < 0.3), vì vậy phải vẽ tay lại.
  - Điều này khớp với đánh đổi của `score_thr=0.5`: ngưỡng cao cắt được nhiều box thừa, nhưng các lớp có score thấp như Cyclist/Pedestrian bị sót nhiều hơn.

## 5. Giới hạn

- **Chỉ có 3 frame để tune.** Các frame này rất khác nhau: s03f34 có 6 nhãn và 42 dự đoán, s04f36 có 15 nhãn và 19 dự đoán. Vì vậy cấu hình "tốt nhất" có thể chỉ khớp riêng với 3 frame này. Kết quả leave-one-out ở mục 2 cho biết mức độ ổn định của nó.
- **Model học trên KITTI** (LiDAR 64 tia, chỉ nhìn phía trước, 3 lớp Car/Cyclist/Pedestrian). Model không có lớp Truck/Bus: cả s04f36 và s05f22 đều có Truck phải xử lý bằng luật kích thước hoặc sửa tay. Trên VF, model còn bỏ sót nhiều người đi bộ/xe đạp và nhầm cây bụi thành Car.
- **Chi phí sửa là công thức** `0.3·xóa + 1.0·thêm + 0.5·sửa`, không phải thời gian sửa thật đo trên CVAT. Mức giảm chi phí không đồng nghĩa với "tiết kiệm X giờ công".
- **Chỉ tính box trong 50 m**, với điều kiện ghép là BEV IoU ≥ 0.3. Box ở xa hơn 50 m và sai số chiều cao/z không được tính vào chi phí.
- **Nhãn tham chiếu do chính tôi sửa.** Nếu `ref_A.json` có sai sót thì cấu hình tune cũng bị lệch theo.
