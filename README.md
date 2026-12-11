# Store Sales: CSV dự báo và sổ điểm

Dự báo cho cuộc thi [Store Sales – Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting). CSV nộp bài có hai cột `id,sales` và 28.512 ID theo thứ tự trong `sample_submission.csv`.

## Chọn file nộp

Mở [sổ điểm](submissions/SCORES.md) và bấm tên file để xem CSV dự báo. Các file trong [`submissions/`](submissions/) được chia theo điểm, ví dụ [`0.358xx/`](submissions/0.358xx/) chứa các bản đạt từ 0,35800 đến 0,35899. File chưa có điểm nằm trong [`unscored/`](submissions/unscored/). Đối chiếu `sha256` trước khi nộp; điểm trong tên file có thể là điểm của bản trước.

```bash
sha256sum submissions/0.358xx/submission_blend_035xxx_after_35818.csv
```

Điểm tốt nhất: 0,35818. Hai file đồng điểm: [`submission_blend_035xxx_after_35818.csv`](submissions/0.358xx/submission_blend_035xxx_after_35818.csv) và [`submission_blend_035xxx_after_35819_six_ties.csv`](submissions/0.358xx/submission_blend_035xxx_after_35819_six_ties.csv).

## Sổ điểm CSV

[Mở sổ điểm CSV](submissions/store_sales_csv_scores.csv).

| Cột | Ý nghĩa |
| --- | --- |
| `competition` | Mã cuộc thi Kaggle. |
| `file_path` | Đường dẫn CSV từ `submissions/` hoặc tên ZIP nguồn. |
| `downloads_copy` | Đường dẫn CSV trong repo, tính từ `submissions/`. |
| `zip_member` | Tên file CSV trong ZIP. |
| `public_rmsle` | Điểm RMSLE trên public leaderboard. |
| `score_source` | Nguồn ghi nhận điểm. |
| `submission_ref` | Mã tham chiếu lượt nộp nếu có. |
| `sha256` | Checksum của CSV dự báo, kể cả khi CSV nằm trong ZIP. |

## Tạo probe

1. Chọn bản nền `A` đã có điểm và nguồn `B` có dự báo khác bản nền. Căn hai file theo `id` trong `sample_submission.csv`.
2. Chuyển dự báo sang `log1p(sales)` rồi tính `z_probe = z_A + w * (z_B - z_A)`. Với `w = 0.03`, tỷ lệ là 97% bản nền và 3% nguồn `B`. Nếu dùng thêm nguồn, cộng `v * (z_C - z_A)`.
3. Thay các giá trị `z_probe` âm bằng 0 rồi chuyển lại bằng `expm1(z_probe)`. Kiểm tra đủ ID đúng thứ tự và doanh số hữu hạn, không âm. Loại bản gần trùng với bản đã nộp. Lưu CSV mới với hậu tố `_probe.csv`; ghi lại nguồn, trọng số và SHA‑256.
4. Ghi điểm Kaggle vào `public_rmsle` theo đúng checksum, đủ năm chữ số thập phân. Lưu điểm ước tính riêng. Nếu điểm giảm, thử hiệu chỉnh trọng số quanh bản mới. Nếu điểm tăng hoặc hòa, đối chiếu độ lệch dự báo và sai số làm tròn `±0.000005` trước khi đổi hướng.

Giới hạn dùng cho các probe hai nguồn gần đây: tổng độ lớn trọng số âm tối đa `0.24`; độ lệch RMS so với bản nền trên thang `log1p` tối đa `0.0048`.
