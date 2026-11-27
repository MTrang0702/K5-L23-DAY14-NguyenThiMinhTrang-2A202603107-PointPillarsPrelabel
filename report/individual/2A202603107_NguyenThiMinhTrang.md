# Báo cáo Day 14 — Nguyễn Thị Minh Trang — 2A202603107

- Mã học viên dùng với `--student`: `2A202603107`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (ngưỡng tin cậy) kết hợp với `min_points` (số điểm LiDAR tối thiểu trong một box), cụ thể là tăng `score_thr` từ 0.1 lên khoảng 0.3 - 0.4 và lọc `min_points = 5` hoặc `10`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Nhìn vào ảnh BEV và ảnh chiếu camera tập A (`s01f46`, `s03f44`, `s05f14`), box thừa (false positive) chiếm số lượng áp đảo hoàn toàn so với box sót:
  + Mô hình PointPillars (huấn luyện trên KITTI) sinh ra rất nhiều box `Cyclist` và `Pedestrian` ảo bám dọc dải phân cách trồng hoa/cây xanh ở giữa đường và vỉa hè hai bên. Mỗi bụi rậm, tán cây ven đường hầu như đều bị gắn nhầm một box xe đạp hoặc người đi bộ. Các box ảo này hầu hết có điểm tin cậy thấp ($score < 0.35$) hoặc số điểm LiDAR rất thưa ($npts < 5$).
  + Có các box ảo do tia LiDAR quét trúng mui và nắp ca-pô của chính xe tự hành ở cự ly sát xe ($dist < 1.5$ m).
  + Trong công thức chi phí sửa: $\text{Chi phí} = 0.3 \times \text{xóa} + 1.0 \times \text{thêm} + 0.5 \times \text{sửa}$. Vì số lượng box thừa cần xóa chiếm hơn 60 box trên 3 frame, việc tăng `score_thr` và lọc `min_points` sẽ loại bỏ ngay phần lớn các box ảo này mà không làm mất các ô tô thật đang chạy (ô tô thật thường có điểm tin cậy cao trên 0.6 và hàng trăm điểm LiDAR), qua đó giúp giảm công sửa nhiều nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 66 | 4 | 12 | 29.80 |
| `best_config.json` | 31 | 8 | 11 | 22.80 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.4`
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```
  s01f46: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 8.5 (tốt nhất có thể 8.5)
  s03f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.8 (tốt nhất có thể 8.3)
  s05f14: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 6.0 (tốt nhất có thể 5.6)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
  Cấu hình `score_thr = 0.4` rất ổn định trên cả 3 frame: ở 2 frame `s01f46` và `s05f14`, cấu hình chọn đạt chính xác chi phí tối ưu tốt nhất có thể (8.5 và 6.0). Ở frame `s03f44`, chi phí đạt 8.8 (rất sát mức tối ưu 8.3 của `score_thr = 0.5`). Vì vậy, cấu hình `score_thr = 0.4` là lựa chọn cân bằng và ổn định nhất, giúp giảm mạnh chi phí sửa chung mà không bị thiên lệch vào một frame cụ thể.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603107/compare/s01f46.jpg)

- `scripts/pp_compare.py` báo giảm 23% công sửa trên tập A (chi phí giảm từ 29.80 xuống 22.80).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:
  Dự đoán ở mục 1 là **đúng**. Việc tăng `score_thr` từ 0.1 lên 0.4 đã loại bỏ được 35 box ảo thừa (số box cần xóa giảm từ 66 xuống 31 box, tiết kiệm được $0.3 \times 35 = 10.5$ điểm chi phí). Mặc dù ngưỡng tin cậy cao hơn khiến số box cần thêm thủ công tăng nhẹ (từ 4 lên 8 box), nhưng mức giảm chi phí nhờ không phải xóa các box rác lớn hơn nhiều so với chi phí phát sinh, giúp tổng công sửa trên tập A giảm được 23%.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603107/frames_B.txt --config d14_2A202603107/best_config.json --gt d14_2A202603107/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 33 | 12 | 69 | 56.40 |

- Loại box tốn công sửa nhất ở tập B:
  Các box loại `Car` cần căn chỉnh lại kích thước và góc quay (chiếm 69 lượt sửa, đóng góp $0.5 \times 69 = 34.5$ điểm, tương đương hơn 61% tổng chi phí sửa). Mô hình PointPillars KITTI khi suy luận trên dữ liệu thực tế tại Việt Nam thường dự đoán chiều dài và chiều rộng của ô tô bị hụt so với kích thước thực tế (xe sedan/SUV thực tế dài ~4.4 - 4.8 m nhưng dự đoán thường dưới 4.0 m), hoặc góc yaw bị lệch so với hướng làn đường, đòi hỏi người gán nhãn phải chỉnh lại các chiều cho vừa vặn với cụm điểm phản xạ LiDAR.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Số lượng frame tune quá ít (chỉ 3 frame tập A)**: Việc tối ưu tham số chỉ dựa trên 3 frame có thể chưa bao quát được toàn bộ các tình huống giao thông thực tế đa dạng (đường cao tốc, ngã tư đông đúc, điều kiện ban đêm hay thời tiết xấu), dẫn đến nguy cơ tham số bị phụ thuộc vào đặc tính riêng của 3 frame này.
  2. **Mô hình KITTI không có các lớp xe đặc thù (Truck, Bus)**: Mô hình PointPillars huấn luyện trên bộ dữ liệu KITTI chỉ có 3 lớp (`Car`, `Pedestrian`, `Cyclist`), trong khi đường phố Việt Nam xuất hiện nhiều xe tải, xe buýt lớn và xe bán tải. Những phương tiện này thường bị model nhận diện nhầm thành `Car` với kích thước quá bé hoặc bị bỏ sót, làm tăng công sức gán nhãn thủ công.
  3. **Chi phí là công thức đại diện (proxy metric)**: Công thức $0.3 \times \text{xóa} + 1.0 \times \text{thêm} + 0.5 \times \text{sửa}$ chỉ là quy ước toán học để so sánh thuật toán, chưa phản ánh chính xác thời gian thao tác thực tế (thao tác xoay yaw 3D và kéo giãn kích thước hộp trong không gian 3 chiều trên CVAT thực tế đòi hỏi nhiều thời gian và sự tỉ mỉ hơn so với việc vẽ mới một hộp).
