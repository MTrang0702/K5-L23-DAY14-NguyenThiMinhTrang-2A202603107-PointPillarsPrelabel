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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603107/compare/s01f46.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603107/frames_B.txt --config d14_2A202603107/best_config.json --gt d14_2A202603107/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
