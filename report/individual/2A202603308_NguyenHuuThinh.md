# Báo cáo Day 14 — Nguyễn Hữu Thịnh - 2A202603308

- Mã học viên dùng với `--student`: `2A202603308`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tôi dự đoán tăng `score_thr` từ `0.1` lên `0.3` sẽ giảm công xóa hộp thừa. Tôi chọn giữ `min_points=0` để tránh loại thêm các vật thể ở xa có ít điểm LiDAR.
- Trên ảnh BEV của `s03f09` và `s04f33`, một số hộp nằm dọc mép đường hoặc dải phân cách. Đối chiếu ảnh camera, có hộp rơi vào bụi cây hoặc hàng rào. Ở `s05f15` cũng có hộp nằm trên dải cây. File dự đoán gốc có 9 hộp với điểm tin cậy dưới `0.3`, gồm 3 ở `s03f09` và 6 ở `s04f33`. Tôi kỳ vọng việc tăng ngưỡng sẽ giảm số hộp phải xóa ở hai frame này. Khi chạy sweep, tôi sẽ kiểm tra xem số hộp phải thêm có tăng do mất dự đoán đúng hay không.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 43 | 8 | 2 | 21,9 |
| `best_config.json` | 14 | 9 | 2 | 14,2 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ `0.1` lên `0.5`, `min_points` tăng từ `0` lên `10`.
- Kết quả leave-one-out từ `scripts/pp_sweep.py`:

  ```text
  s03f09: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 6.9 (tốt nhất có thể 6.5)
  s04f33: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 2.8 (tốt nhất có thể 2.8)
  s05f15: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 4.5 (tốt nhất có thể 4.5)
  ```

- Cả ba lượt leave-one-out đều chọn cùng cấu hình. Chi phí đạt mức thấp nhất ở hai frame và cao hơn mức thấp nhất 0,4 ở `s03f09`. Tôi chọn cấu hình này vì tổng chi phí thấp nhất trong 15 tổ hợp trên tập A.

## 3. Trước/sau (bước 8)

![So sánh pre-label trước và sau tune trên frame s04f33](../../d14_2A202603308/compare/s04f33.jpg)

- `scripts/pp_compare.py` báo giảm 35% chi phí sửa trên tập A, từ 21,9 xuống 14,2. Ở frame `s04f33` trong ảnh, chi phí giảm từ 7,0 xuống 2,8.
- Dự đoán đúng về tác dụng của việc tăng `score_thr`. Tổ hợp dự đoán `0.3/0` giảm số hộp cần xóa từ 43 xuống 34, còn số hộp cần thêm và sửa lần lượt vẫn là 8 và 2. Tổ hợp tốt nhất `0.5/10` giảm số hộp cần xóa xuống 14, với 9 hộp cần thêm và 2 hộp cần sửa. Riêng việc tăng `min_points` từ 0 lên 10 tại `score_thr=0.5` giảm thêm một hộp cần xóa, giữ nguyên số hộp cần thêm và sửa.

## 4. Tập B

Số đo sau khi sửa đủ 12 frame trên CVAT và xuất `d14_2A202603308/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 29 | 15 | 3 | 25,2 |

- `Car` có chi phí cao nhất trong các lớp, với 15 hộp cần xóa và 3 hộp cần thêm, tương ứng 7,5 điểm. `Truck` là lớp phải thêm hộp nhiều nhất, với 6 hộp.

## 5. Giới hạn

- Tập A chỉ có ba frame. Kết quả leave-one-out trên tập này cho biết độ ổn định giữa ba frame, còn khả năng áp dụng cho các cảnh khác cần được kiểm tra trên tập B.
- Chi phí sửa là tổng có trọng số của số hộp cần xóa, thêm và sửa. Các thao tác chỉnh tâm, kích thước hoặc góc quay của từng hộp có thể mất lượng thời gian khác nhau trong CVAT.
