# Báo cáo Day 14 — Đặng Hoàng Gia — 2A202603065

- Mã học viên dùng với `--student`: `065`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ mức mặc định `0.1` lên ngưỡng vừa phải khoảng `0.3–0.4`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV trong `d14_065/png_A/` (`s01f55`, `s02f54`, `s05f25`) và kết quả đo cấu hình gốc trên tập A (`Xóa = 55`, `Thêm = 14`, `Sửa = 17`, chi phí `39.0`), **box thừa nhiều gấp gần 4 lần box sót** (`55` so với `14`, riêng `s02f54` có tới `30/38` box thừa nằm dọc hàng cây/bụi rậm hai bên đường; `s01f55` có `15` và `s05f25` có `10` box thừa trên lùm cây, rào chắn, nhà chờ xe buýt và xe ego, chiếm `55 × 0.3 = 16.5` điểm chi phí). Vì các cụm cây/rào chắn này vẫn có mật độ điểm LiDAR dày nên `min_points` lọc kém hiệu quả hơn, trong khi phần lớn box thừa có `score` thấp (trung vị `~0.40` so với `~0.78` của các box khớp đúng); dù vậy, do trọng số **thêm (`1.0`) cao hơn gấp hơn 3 lần xóa (`0.3`)** (bỏ sót thêm 1 vật thật bị phạt `+1.0`, lớn hơn mức tiết kiệm `3 × 0.3 = 0.9` khi bớt được 3 box thừa), `score_thr` chỉ nên tăng vừa phải (`~0.3–0.4`) để cắt mạnh số box thừa mà không làm rơi các `Pedestrian`, `Cyclist` hay xe ở xa có `score` thấp.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 55 | 14 | 17 | 39.0 |
| `best_config.json` | 11 | 28 | 8 | 35.3 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5`; `min_points: 0 -> 10`
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f55: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 11.9 (tốt nhất có thể 11.9)
    s02f54: cấu hình chọn {'score_thr': '0.1', 'min_points': '10'} → 10.9 (tốt nhất có thể 6.4)
    s05f25: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 17.0 (tốt nhất có thể 14.7)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình **chưa ổn định đồng đều trên mọi loại cảnh**: trên `s01f55` đạt đúng mức tối ưu (`11.9`, bằng oracle `11.9`) và trên cảnh đường nhiều cây ven đường `s02f54` giảm mạnh chi phí (`11.5 → 6.4`), nhưng khi kiểm tra leave-one-out lại lệch xa oracle ở `s02f54` (`10.9` so với `6.4` do hai frame còn lại kéo cấu hình chọn về `score_thr=0.1, min_points=10`) và ở cảnh ngã tư đông đúc `s05f25` chi phí còn tăng từ `15.0 → 17.0` (cao hơn oracle `14.7`) vì ngưỡng `score_thr=0.5` làm lọc mất thêm các đối tượng nhỏ/xa. Tôi **vẫn chọn** `best_config.json` (`score_thr=0.5, min_points=10`) vì cấu hình này đạt tổng chi phí thấp nhất trên toàn tập A (`35.3` so với `39.0`), thắng ở 2/3 lượt leave-one-out và cắt giảm mạnh các hộp nhiễu trên cây/rào (`Xóa` giảm `55 → 11`, `Sửa` giảm `17 → 8`), giúp mặt bằng 3D trên tập B gọn hơn trước khi chủ động rà bổ sung các vật bị sót.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_065/compare/s02f54.jpg)

- `scripts/pp_compare.py` báo giảm **9%** công sửa trên tập A (`39.0 → 35.3`: `s01f55` từ `12.5 → 11.9`, `s02f54` từ `11.5 → 6.4`, `s05f25` từ `15.0 → 17.0`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng về tham số quan trọng nhất và quy luật đánh đổi, nhưng ước lượng ngưỡng tối ưu (`0.3–0.4`) thấp hơn thực tế (`0.5`)**. Cụ thể, trong `sweep.csv`, riêng việc nâng `score_thr` từ `0.1 → 0.5` (giữ `min_points=0`) đã hạ chi phí từ `39.0 → 35.6` (`-3.4`), mạnh hơn nhiều so với chỉ tăng `min_points` từ `0 → 10` ở `score_thr=0.1` (`39.0 → 38.1`, chỉ bớt được `3` box xóa `55 → 52`). Khi áp `best_config.json` (`score_thr=0.5, min_points=10`), số box **xóa** giảm mạnh từ `55 → 11` (`-44` box, giảm `13.2` điểm chi phí; trên ảnh `compare/s02f54.jpg`, hàng loạt box đỏ trên cây hai bên đường giảm từ `30 → 8`) và số box **sửa** giảm từ `17 → 8` (`-9` box, giảm `4.5` điểm); đổi lại, đúng như lo ngại về trọng số `1.0`, số box **thêm** tăng gấp đôi từ `14 → 28` (`+14` vật bị sót thêm, cộng `+14.0` điểm chi phí; trên `s02f54.jpg` tăng `1 → 3` box xanh dương bị sót), nên mức giảm ròng toàn tập A dừng ở `3.7` điểm (`39.0 → 35.3`, giảm `9%`).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_065/frames_B.txt --config d14_065/best_config.json --gt d14_065/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 14 | 4 | 6 | 11.2 |

- Loại box tốn công sửa nhất ở tập B: Tính theo từng lớp trên tập B (chủ yếu ghi nhận ở 3 frame đã chỉnh tay `s02f02`, `s02f18`, `s02f33`), **`Car`** chiếm phần lớn chi phí (`10` box thừa cần xóa = `3.0`, `5` box lệch cần sửa = `2.5`, `2` box bị sót cần thêm = `2.0`, tổng `7.5/11.2` điểm), tiếp theo là các vật bị sót hoàn toàn thuộc lớp **`Bus`** (`+1` thêm = `1.0`) và **`Pedestrian`** (`+1` thêm = `1.0`, `1` xóa = `0.3`) do model KITTI không có lớp `Bus` và ngưỡng `score_thr=0.5` cắt chặt người đi bộ, cùng `Cyclist` (`3` xóa + `1` sửa = `1.4` điểm). *(Ghi chú trung thực: 9 frame còn lại từ `s03f08` đến `s05f48` trong bản nộp này chưa được chỉnh sửa thêm so với `pred_B.json` nên chưa phản ánh hết công sửa thực tế trên toàn bộ 12 frame.)*

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Tập tune quá nhỏ (`3` frame)**: Chọn siêu tham số chỉ trên 3 frame tập A khiến cấu hình tối ưu chịu ảnh hưởng lớn bởi cá biệt một frame nhiều cây ven đường (`s02f54`), dẫn đến kém ổn định khi gặp cảnh giao lộ đông `Pedestrian`/`Cyclist` như `s05f25` (`15.0 → 17.0`).
  2. **Lệch miền cảm biến và thiếu lớp từ model KITTI**: Trọng số PointPillars huấn luyện trên KITTI (chỉ quét góc hẹp phía trước với 3 lớp `Car`, `Cyclist`, `Pedestrian`) không có lớp `Truck` và `Bus` (phải gán gián tiếp qua ngưỡng kích thước hậu xử lý `truck_l_min`, `bus_l_min`), nên dễ bỏ sót hoặc gán nhầm xe tải/xe buýt thành `Car`, đồng thời sinh nhiều nhiễu trên cây cối khi ghép 4 lượt xoay 360°.
  3. **Dùng chung một ngưỡng `score_thr` cho mọi lớp**: Mức `score_thr = 0.5` phù hợp để cắt nhiễu `Car` nhưng quá cao đối với `Pedestrian` và `Cyclist` ở xa vốn ít điểm phản xạ LiDAR và có `score` thấp (lưới sweep chưa tách riêng `thr_car`, `thr_cyc`, `thr_ped`).
  4. **Công thức `correction_cost` chỉ là thước đo xấp xỉ, không phải thời gian sửa thật**: Trọng số cố định `0.3·xóa + 1.0·thêm + 0.5·sửa` và hàm `needs_edit` tính góc `yaw` theo chu kỳ `π` (không phạt lỗi ngược đầu `180°` nếu khớp tâm và kích thước) chưa phản ánh chính xác số thao tác hay thời gian thực tế người gán nhãn phải bỏ ra trên giao diện CVAT 3D.
