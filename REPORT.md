# Báo cáo Day 18

- Mã số: 2A202604051
- Link fork GitHub: https://github.com/xuanlam13072004/K5-L2B-Lab-Day18-NguyenXuanLam-2A202604051-DomainGap-Augmentation
- Nơi train và thiết bị (CPU/GPU): Google Colab, GPU (thiết bị 0).

## 1. Dữ liệu và rà nhãn

Tập `test_real` gồm 24 ảnh chỉ dùng để so cấu hình; tập `real_train` gồm 30 ảnh dùng để huấn luyện. Đối chiếu nhãn trước và sau khi rà theo cách tính của lệnh `labels` cho kết quả:

| Tập ảnh | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|
| test_real | 124 | 1 | 1 | 18 |
| real_train | 143 | 2 | 5 | 32 |

Ở `r027.jpg`, khung xe sát mép trái được chỉnh để bao sát hơn phần nhìn thấy. Ở `r045.jpg`, một khung `car` phủ dải sát đáy ảnh đã bị xóa. Một trường hợp khó là người nhỏ gần vạch qua đường trong `r011.jpg`: ảnh xa khiến việc phân biệt người với nền và xác định ranh giới khung khó hơn.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 62.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 43.5 | 62.0 | 25.1 | 82.9 |
| synth_only | 33.0 | 40.2 | 25.9 | 95.5 |

Với `synth_only`, AP50 giảm từ 95.5 trên ảnh mô phỏng xuống 33.0 trên ảnh thật, chênh 62.5 điểm. Trong `synth_only_misses.jpg`, mô hình phát hiện ô tô trắng phía trước ở `r011.jpg` nhưng bỏ sót xe tải thùng bên trái (khung đỏ). Cảnh thật này có nhiều xe ở các khoảng cách khác nhau và vùng bóng cây trên nền phức tạp; một số ảnh mô phỏng trong batch có đường thoáng hơn và ít vật thể chồng lên nhau. Đây là khác biệt quan sát được, chưa đủ để quy lỗi bỏ sót cho một nguyên nhân cụ thể.

## 3. Quá trình thử nghiệm

`thu1` kiểm tra giả thuyết thêm dữ liệu mô phỏng giúp phát hiện trên ảnh thật. So với `real_only`, lượt này giữ 30 ảnh thật và thêm 200 ảnh mô phỏng, lấy với seed 0, không lọc theo thời tiết hay số vật thể và không dùng danh sách loại ảnh. Cả hai giữ 400 bước, kích thước 480 và freeze 10; `thu1` không bật augmentation. AP50 thật tăng từ 43.5 lên 55.5. Trong `thu1_batch.jpg`, ảnh `train-s-04-0058.jpg` có khung bao quanh người đứng cạnh xe buýt, còn xe buýt không được gán lớp `car`, đúng với phạm vi nhãn của bài.

`thu2` giảm từ 200 xuống 100 ảnh mô phỏng, giữ 30 ảnh thật và không bật augmentation. AP50 thật đạt 50.3, thấp hơn `thu1` 5.2 điểm nhưng vẫn cao hơn `real_only` 6.8 điểm. Lượt này làm mốc để thử riêng hai cách augmentation trên cùng nhóm 100 ảnh mô phỏng, với cùng seed và không thêm bộ lọc.

`thu3_flip` giữ dữ liệu của `thu2` và bật lật ngang khi train với xác suất 0.5 để thử xem đổi hướng xuất hiện của vật thể có ích không. AP50 thật tăng 3.1 điểm lên 53.4; AP50 của `person` tăng từ 34.9 lên 38.2. Lật ngang có ích so với `thu2` trong lần chạy này, nhưng chưa vượt `thu1`.

`thu4_style` quay lại cấu hình `thu2`, không bật lật ngang và tạo 100 bản sao ảnh mô phỏng bằng cân chỉnh histogram theo ảnh train thật. AP50 thật đạt 52.2, tăng 1.9 điểm so với `thu2` nhưng thấp hơn `thu3_flip` 1.2 điểm. Trong cặp ảnh hàng cuối của `thu4_style_augmented.jpg`, mặt đường ướt chuyển sang tông xanh sáng và mất một phần chi tiết vùng sáng. Người đi bộ vẫn nhận ra được và đứng cùng vị trí; phép đổi màu không dịch chuyển khung bao. Vì màu thay đổi khá mạnh ở ví dụ này, chưa có cơ sở để nói ảnh biến đổi luôn giống ảnh thật hơn.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| thu1 | 30+200+0 | 400 | 480 | 10 | 55.5 | 67.3 | 43.7 | 54.0 | 81.0 | 99.8 |
| thu3_flip | 30+100+0 | 400 | 480 | 10 | 53.4 | 68.5 | 38.2 | 57.9 | 74.5 | 99.7 |
| thu4_style | 30+100+100 | 400 | 480 | 10 | 52.2 | 67.7 | 36.8 | 57.9 | 74.5 | 97.6 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 50.3 | 65.8 | 34.9 | 55.6 | 70.7 | 100.0 |
| real_only | 30+0+0 | 400 | 480 | 10 | 43.5 | 62.0 | 25.1 | 53.2 | 73.6 | 82.9 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 33.0 | 40.2 | 25.9 | 27.0 | 81.0 | 95.5 |

Chọn `thu1` vì đạt AP50 thật cao nhất trong sáu lượt (55.5), hơn `real_only` 12.0 điểm. AP50 của cả hai lớp đều tăng, nhưng recall của `person` ở ngưỡng tin cậy 0.25 giảm từ 29.2 xuống 25.0, nên không thể nói mô hình tìm được nhiều người hơn ở ngưỡng đó. Hai cách augmentation cải thiện kết quả so với mốc 100 ảnh mô phỏng, nhưng chưa vượt cấu hình 200 ảnh không augmentation. Vì chỉ chạy với seed 0 và dùng cùng 24 ảnh thật để so và chọn cấu hình, chưa biết thứ hạng này có giữ nguyên với lần chạy khác hoặc trên một tập đánh giá độc lập hay không.
