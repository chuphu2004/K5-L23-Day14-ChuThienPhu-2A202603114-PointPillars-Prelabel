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
| Gốc | 52 | 9 | 1 | 25.1 |
| `best_config.json` | 8 | 10 | 1 | 12.9 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.4 và `min_points` 0 → 10. Các tham số khác giữ mặc định.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f16: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 3.2 (tốt nhất có thể 3.2)
  s02f00: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 2.2 (tốt nhất có thể 2.2)
  s04f22: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 7.5 (tốt nhất có thể 7.5)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Trong leave-one-out, cả 3 lần đều chọn cùng một cấu hình, và cấu hình đó cũng tốt nhất trên frame bị bỏ ra. Vì vậy tôi chọn nó. Tuy nhiên lợi ích không đều giữa các frame: `s01f16` giảm 7.3 → 3.2, `s02f00` giảm 10.3 → 2.2, còn `s04f22` giữ nguyên 7.5. Frame `s04f22` gần như không có box thừa; chi phí của nó đến từ 7 vật model không phát hiện ở bất kỳ ngưỡng nào (xe van, xe máy, người đi bộ, 2 xe con). Phần lớn lợi ích đến từ `score_thr`: từ `score_thr` 0.3 trở lên, đổi `min_points` từ 0 lên 10 chỉ giảm thêm 0.3 (ở ngưỡng 0.1–0.2 thì giảm 1.8–2.1). Đổi lại, ngưỡng 0.4 làm mất 1 box đúng (số box phải thêm tăng từ 9 lên 10). Ngưỡng 0.5 mất thêm 3 box đúng nữa nên tệ hơn (14.1).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603114/compare/s02f00.jpg)

- `scripts/pp_compare.py` báo giảm 49% công sửa trên tập A (25.1 → 12.9).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng một phần. Tôi đúng ở tham số và hướng thay đổi: `score_thr` là tham số quyết định, còn `min_points` chỉ giúp thêm một chút. Tôi sai ở giá trị: tôi đoán khoảng 0.3, nhưng tốt nhất là 0.4. Ở 0.3 (với `min_points=10`) vẫn phải xóa 19 box, chi phí 15.2. Lên 0.4 bỏ thêm 11 box thừa (xóa còn 8, bớt 3.3) và chỉ mất 1 box đúng (thêm 9 → 10, tốn 1.0), nên tổng giảm còn 12.9. Tôi đã đánh giá thấp số box thừa có score trong khoảng 0.3–0.4. Ảnh `s02f00` cho thấy rõ điều này: cấu hình gốc phải xóa 31 box, chủ yếu là Cyclist trong bụi cây hai bên đường. Cấu hình đã tune chỉ còn 4 box thừa, gồm box trùng chính xe mình (score 0.40) và vài box trên dải phân cách. Xe buýt sát bên trái (màu xanh dương trong ảnh) bị sót ở cả hai cấu hình, vì model KITTI không có lớp Bus và không phát hiện được nó.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603114/frames_B.txt --config d14_2A202603114/best_config.json --gt d14_2A202603114/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 88 | 19 | 2 | 46.4 |

- Đối chiếu: cũng 12 frame này với cấu hình gốc thì phải xóa 245, thêm 16, sửa 5 (chi phí 92.0). Cấu hình đã tune giảm khoảng 50% chi phí theo công thức, nhưng làm mất thêm 3 box đúng (thêm 16 → 19).
- Loại box tốn công sửa nhất ở tập B: Tính theo tổng chi phí, phần xóa vẫn lớn nhất (88 × 0.3 = 26.4). Trong đó có 46 box Car (7 box là chính xe mình ở gốc tọa độ, còn lại nằm trên dải phân cách, hàng rào hoặc là xe đạp/xe máy đỗ), 37 box Cyclist (chủ yếu trong bụi cây, bãi cỏ) và 5 Pedestrian. Tính theo từng box thì box bị sót tốn công nhất (1.0 mỗi box, 19 box): 7 Cyclist (người đi xe máy, xe đạp, xe ba bánh), 6 Car (xe ở xa bị che, xe van chở người), 2 Pedestrian, 2 Bus và 2 Truck. Xe tải và xe buýt là loại khó nhất vì model không có hai lớp này và thường không phát hiện được xe lớn. Ví dụ ở `s05f00`, model đặt một box Car cao 1.6 m cho chiếc xe tải ben ngay sau xe mình, nên phải sửa thành Truck dài khoảng 8 m.

## 5. Giới hạn

- Chỉ có 3 frame để tune. Leave-one-out ổn định nhưng mẫu quá nhỏ, và 1 trong 3 frame (`s04f22`) hoàn toàn không đổi theo cấu hình. Mức giảm khoảng 50% trên tập A và tập B chỉ là chi phí theo công thức trên 15 frame này, không nên coi là con số chung cho toàn bộ dữ liệu.
- Model học trên KITTI (LiDAR 64 tia, chỉ phía trước, 3 lớp) nên không có Truck/Bus. Trên VF, nó bỏ sót xe buýt, xe tải, xe van và nhiều người đi xe máy hoặc đi bộ. Nó còn tạo nhiều Cyclist giả trong cây bụi, và hay tạo một box Car trùng chính xe mình. Tune ngưỡng chỉ giảm được phần box thừa, không giảm được phần box bị sót.
- Chi phí là công thức `0.3·xóa + 1.0·thêm + 0.5·sửa`, chưa phải thời gian sửa thật. Công thức không tính việc chỉnh độ cao đáy hộp (z), và bỏ qua việc đầu/đuôi xe bị ngược.
- Nhãn tham chiếu là nhãn tôi tự sửa, vẫn còn một số trường hợp không chắc chắn:
  - UNCERTAIN_CLASS: xe van trắng có quảng cáo ở `s03f02` và xe van chở người ở `s04f13`, tôi để Car.
  - LOW_VISIBILITY / UNCERTAIN_SCOPE:
    - Xe sau hàng rào cây ở 30–50 m (`s01f16`, `s02f00`).
    - Hai công nhân gần 48 m ở `s04f56`, không vẽ.
    - Xe buýt vàng ở khoảng 50 m trong `s05f25`, không vẽ.
  - Không vẽ xe đạp, xe máy đỗ không có người theo guideline.

## Sử dụng AI

- Hỗ trợ đọc - giải thích quy trình làm việc và những việc phải làm của bài lab.
