# Báo cáo Day 14 — Hoàng Bá Đạt — 2A202603100

- Mã học viên dùng với `--student`: `2A202603100`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Trên 3 frame tập A ở cấu hình gốc, số box thừa phải xóa rất nhiều (38 box thừa trên tổng 80 box dự đoán, riêng s01f46 dư 25 box), trong khi số box sót chỉ có 8. Do đó tăng ngưỡng tin cậy `score_thr` lên mức vừa phải sẽ loại được nhiều box nhiễu điểm thấp mà ít làm sót vật thể thật.
## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 38 | 8 | 10 | 24.4 |
| `best_config.json` | 25 | 8 | 10 | 20.5 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.3` (giữ `min_points = 0`, vì ở `score_thr = 0.3` cả 3 mức `min_points = 0, 5, 10` đều cho cùng chi phí `20.5`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  - `s01f46: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 12.3 (tốt nhất có thể 10.3)`
  - `s04f44: cấu hình chọn {'score_thr': '0.3', 'min_points': '0'} → 2.6 (tốt nhất có thể 2.3)`
  - `s05f14: cấu hình chọn {'score_thr': '0.3', 'min_points': '0'} → 7.6 (tốt nhất có thể 7.0)`
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình `score_thr = 0.3` khá ổn định vì được chọn ở 2/3 lượt leave-one-out (`s04f44` và `s05f14`) với chi phí sát mức tốt nhất có thể; chỉ riêng lượt bỏ `s01f46` ra thì 2 frame kia chọn `0.5` khiến chi phí trên `s01f46` tăng từ `10.3` lên `12.3`. Tôi vẫn chọn `score_thr = 0.3` vì nó lọc được 13 hộp thừa mà không làm mất thêm vật thể thật nào (`thêm` giữ nguyên `8`), trong khi tăng lên `0.4` hoặc `0.5` làm tăng hộp bị sót (`11` và `14`) khiến tổng chi phí tăng ngược lên `21.7`.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603100/compare/s01f46.jpg)

- `scripts/pp_compare.py` báo giảm 16% công sửa trên tập A (từ `24.4` xuống `20.5`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: *(Ghi rõ "Đúng" hay "Sai" so với những gì bạn đã viết ở Mục 1, rồi giải thích: tăng `score_thr` từ `0.1` lên `0.3` giúp giảm số hộp cần xóa từ `38` xuống `25`, trong khi số hộp cần thêm giữ nguyên `8` và số hộp cần sửa giữ nguyên `10`, nhờ đó giảm được `13 × 0.3 = 3.9` điểm chi phí).*
## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603100/frames_B.txt --config d14_2A202603100/best_config.json --gt d14_2A202603100/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 149 | 26 | 11 | 76.2 |

- Loại box tốn công sửa nhất ở tập B: Hộp thừa cần **xóa** chiếm tỷ trọng chi phí cao nhất (`149 × 0.3 = 44.7` điểm, nhiều nhất ở các frame `s03f51`, `s05f21`, `s03f31` do model nhận nhầm nhiễu/Cyclist ảo), đứng thứ hai là hộp bị sót cần **thêm** mới (`26 × 1.0 = 26.0` điểm, tập trung ở `s04f22` và `s05f43`), còn hộp cần **sửa** chỉ chiếm `11 × 0.5 = 5.5` điểm.
## 5. Giới hạn

- Chỉ tune trên 3 frame tập A nên dễ bị overfit, chưa đại diện đủ cho toàn bộ dữ liệu VF.
- Model PointPillars được huấn luyện trên KITTI (chỉ có 3 lớp Car/Cyclist/Pedestrian, LiDAR khác) nên không nhận diện trực tiếp Truck/Bus và hay bỏ sót người đi bộ/xe máy.
- Công thức chi phí (`0.3·xóa + 1.0·thêm + 0.5·sửa`) là trọng số ước lượng, chưa phải thời gian sửa thật của người gán nhãn.