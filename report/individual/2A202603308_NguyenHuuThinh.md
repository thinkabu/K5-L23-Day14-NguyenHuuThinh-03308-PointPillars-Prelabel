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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
