# Báo cáo Day 14 — Chu Thien Phu — 2A202603114

- Mã học viên dùng với `--student`: `2A202603114`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên khoảng 0.3. `min_points` khoảng 5–10 giúp thêm một chút.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều hơn hẳn box sót. Với cấu hình gốc, tập A phải xóa 52 box, thêm 9, sửa 1 (chi phí 25.1), trong đó riêng phần xóa đã là 15.6. Trên ảnh BEV và camera của `s01f16` và `s02f00`, phần lớn box thừa là Cyclist/Pedestrian có score thấp (khoảng 0.2–0.4) nằm trong bụi cây dọc dải phân cách và lề đường. Ngoài ra có nhiều box Car ở xa gần như rỗng (dưới 20 điểm). Tăng `score_thr` sẽ bỏ được phần lớn số box này. Tôi không tăng quá cao (từ 0.5 trở lên) vì một số xe thật ở xa hoặc bị che chỉ có score 0.33–0.48. Mất một box đúng tốn 1.0, gấp hơn 3 lần lợi ích xóa một box thừa (0.3). Các vật bị sót (xe buýt, xe van, người đi bộ) model không phát hiện ở ngưỡng nào, nên tune ngưỡng không giảm được phần thêm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603114/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603114/frames_B.txt --config d14_2A202603114/best_config.json --gt d14_2A202603114/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...

## Sử dụng AI

- Hỗ trợ đọc - giải thích quy trình làm việc và những việc phải làm của bài lab.
