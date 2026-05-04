# BTC Time Series Forecasting with Deep Learning

Đây là dự án phân tích và dự báo chuỗi thời gian giá Bitcoin (BTC/USDT) bằng các mô hình deep learning hiện đại, triển khai trên framework `NeuralForecast`. Mục tiêu chính của dự án là so sánh hiệu quả dự báo giữa nhiều kiến trúc khác nhau, đồng thời đánh giá cả khía cạnh hồi quy lẫn hiệu quả giao dịch thực tế.

## Mục tiêu

- Dự báo giá đóng cửa BTC/USDT theo từng ngày.
- So sánh các mô hình `iTransformer`, `PatchTST`, `Temporal Fusion Transformer (TFT)`, `LSTM`, và `GRU`.
- Đối chiếu với baseline `Naive persistence` để kiểm tra mức độ hữu ích thực sự của mô hình.
- Kết hợp đánh giá dự báo với backtest chiến lược giao dịch long/short.

## Dữ liệu và đặc trưng

- Dữ liệu chính: BTC/USDT theo ngày từ khoảng 2018 đến 2024.
- Dự án sử dụng các chỉ báo kỹ thuật như `RSI`, `MACD`, `Bollinger Bands`, `ATR`, `OBV`, và các đường trung bình động.
- Pipeline được xây dựng theo nguyên tắc chia tách theo thời gian để tránh rò rỉ dữ liệu.

## Các mô hình chính

- `iTransformer`
- `PatchTST`
- `Temporal Fusion Transformer`
- `LSTM`
- `GRU`
- `Naive baseline`

## Cấu trúc thư mục

- `forecasting_report.ipynb`: notebook chính dùng để phân tích, huấn luyện và tạo kết quả.
- `paper.tex`: bản thảo bài báo / báo cáo khoa học của dự án.
- `csv/`: chứa các tệp kết quả như dự báo, metrics và backtest.
- `plots/`: chứa biểu đồ EDA, kết quả mô hình và equity curve.
- `nf_models/`: checkpoint của các mô hình đã huấn luyện.
- `logs/`: nhật ký huấn luyện.
- `requirements.txt`: danh sách thư viện cần cài đặt.

## Cài đặt thư viên

```bash
pip install -r requirements.txt
```

## Cách chạy

1. Mở `forecasting_report.ipynb` trong Jupyter Notebook hoặc VS Code.
2. Chạy lần lượt các cell để tải dữ liệu, tạo đặc trưng, huấn luyện mô hình và xuất kết quả.
3. Kết quả đầu ra sẽ được lưu trong các thư mục `csv/`, `plots/`, `logs/`, và `nf_models/`.

## Kết quả đầu ra

- `csv/results_metrics.csv`: so sánh các chỉ số dự báo.
- `csv/results_backtest.csv`: kết quả kiểm thử chiến lược giao dịch.
- `csv/cv_predictions.csv`: giá trị dự báo theo cross-validation.
- `plots/backtest/`: biểu đồ hiệu quả giao dịch.
- `plots/eda/`: biểu đồ khám phá dữ liệu.
- `plots/results/`: biểu đồ tổng hợp kết quả mô hình.

## Ghi chú

Dự án này tập trung vào bài toán dự báo chuỗi thời gian tài chính với Bitcoin, nên kết quả phụ thuộc mạnh vào tính biến động của thị trường và giai đoạn đánh giá. Khi dùng lại cho tài sản khác, nên hiệu chỉnh lại đặc trưng, cửa sổ lookback và cách chia dữ liệu theo thời gian.
## Link github: 
https://github.com/mtriet100505/ex2_Time_series_DL/tree/main/ex2_btc_forecasting_final
