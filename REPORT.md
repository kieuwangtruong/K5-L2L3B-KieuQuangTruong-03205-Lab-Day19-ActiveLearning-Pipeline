# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** yolo26n.pt. Các phase dùng cùng cấu hình: 50 epoch, ảnh 640 px, batch 8, freeze 23.
- **Bộ test:** 30 ảnh, gồm 73 car, 4 truck và 7 pedestrian (84 box).
- **Cách chọn 20 ảnh vòng 0:** bộ ảnh được giữ theo nhãn đã gán và trải trên 7 đoạn ghi. Cách chọn này tăng độ phủ bối cảnh và tránh lấy nhiều ảnh gần nhau; các ảnh cùng đoạn ghi phải cách nhau ít nhất 3 giây.
- **Quy ước tự thêm:** không ghi nhận quy ước riêng; áp dụng hướng dẫn trong docs/GUIDELINE.md.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.700 | 0.735 | 0.857 | 0.791 | 0.856 | 0.308 | 0.937 |
| round0 | 20 | 0.692 | 0.782 | 0.810 | 0.795 | 0.902 | 0.625 | 0.549 |
| round1 | 35 | 0.728 | 0.734 | 0.821 | 0.775 | 0.851 | 0.365 | 0.968 |
| round2 | 50 | 0.706 | 0.752 | 0.905 | 0.822 | 0.886 | 0.333 | 0.898 |

Round1 đạt mAP50 cao nhất (0.728). Ở round2, mAP50 giảm còn 0.706, nhưng recall tăng lên 0.905 và F1 lên 0.822. Kết quả không tăng đều theo số ảnh train.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 63 / 1 / 1 / 7 / 2 | d19_053.jpg (0.9222), d19_191.jpg (0.9109): điểm bất định cao, dự đoán có confidence gần vùng khó phân loại. |
| round2 | 15 / 15 | 46 / 0 / 0 / 5 / 2 | d19_188.jpg (0.7667), d19_101.jpg (0.7651): đây là các ảnh có điểm cao nhất trong danh sách được chọn của round2. |

## 4. Phân tích

- **So sánh với baseline COCO:** mAP50 tăng từ 0.700 lên 0.706 sau round2; precision tăng từ 0.735 lên 0.752, recall từ 0.857 lên 0.905 và F1 từ 0.791 lên 0.822.
- Car cải thiện AP50 nhiều nhất so với baseline, từ 0.856 lên 0.886. Truck tăng nhẹ từ 0.308 lên 0.333 nhưng precision thấp (0.286) do 10 false positive. Pedestrian giảm từ 0.937 xuống 0.898; bộ test chỉ có 7 box pedestrian và round2 còn bỏ sót 2 box, nên kết quả lớp này nhạy với một số ít ảnh.
- **Ví dụ bỏ sót:** d19_266.jpg có hai pedestrian bị bỏ sót; nhóm người nhỏ và nằm sát xe nên khó tách box.
- **Ví dụ nhận nhầm lớp:** d19_037.jpg có xe bán tải được nhãn test xếp là car, còn model dự đoán truck với confidence 0.8847. Lỗi này đồng thời tạo một car bị bỏ sót và một truck false positive.
- Ảnh round0 được chọn ban đầu trải trên 7 đoạn ghi. Active learning chọn ảnh từ pool còn lại theo điểm bất định; ví dụ các ảnh đầu của round1 và round2 không trùng bộ round0 và được chọn vì điểm bất định cao.

## 5. Giới hạn

- Bộ test chỉ gồm 30 ảnh từ ba đoạn ghi nên chưa đại diện hết điều kiện giao thông, kích thước vật thể và ánh sáng; kết quả không đảm bảo tổng quát sang nguồn video khác.
- Tôi dừng ở round2 sau hai vòng active learning, với 50 ảnh train. Nếu có thêm hai giờ, tôi sẽ chạy round3, ưu tiên rà lại lỗi phân biệt car/truck và các pedestrian nhỏ hoặc bị che khuất, đồng thời giữ nguyên bộ test để so sánh.
