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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_065/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_065/frames_B.txt --config d14_065/best_config.json --gt d14_065/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
