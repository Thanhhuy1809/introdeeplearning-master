# Slide Deck: Music Generation with RNN (No Code)

## Slide 1 - Tiêu đề

- Chủ đề: Music Generation with RNN using PyTorch
- Bối cảnh: Lab 1 Part 2 - MIT Intro to Deep Learning
- Người trình bày: [Tên của bạn]
- Mục tiêu: Giải thích pipeline huấn luyện mô hình sinh nhạc từ dữ liệu ký hiệu ABC

Gợi ý hình:

- Ảnh sóng âm hoặc nốt nhạc nền nhẹ

---

## Slide 2 - Bài toán

- Đầu vào: Các bài nhạc dân gian Ireland ở định dạng ký hiệu ABC
- Bài toán học máy: Dự đoán ký tự tiếp theo trong chuỗi
- Đầu ra mong muốn: Một chuỗi ABC mới có cấu trúc giống nhạc thật
- Ý nghĩa: Cho thấy mô hình chuỗi có thể học quy luật ngữ cảnh dài hạn

Thông điệp chính:

- Đây là bài toán language modeling ở cấp ký tự, áp dụng cho âm nhạc

---

## Slide 3 - Dữ liệu và biểu diễn

- Nguồn dữ liệu: Tập hợp nhiều bài nhạc ABC
- Ghép toàn bộ dữ liệu thành một chuỗi lớn để học phân phối ký tự
- Xây dựng từ vựng ký tự và ánh xạ:
  - Ký tự -> chỉ số
  - Chỉ số -> ký tự
- Kết quả thống kê trong notebook: 83 ký tự duy nhất

Kết quả cần nhấn mạnh:

- Vocab size = 83

---

## Slide 4 - Tạo dữ liệu huấn luyện

- Cắt chuỗi dài thành các đoạn ngắn có độ dài cố định
- Mỗi mẫu gồm:
  - Input sequence: chuỗi ký tự hiện tại
  - Target sequence: cùng chuỗi nhưng dịch phải 1 ký tự
- Mục đích: Dạy mô hình học "ký tự kế tiếp"
- Batch được tạo ngẫu nhiên để tăng đa dạng ngữ cảnh

Kết quả xác nhận:

- Batch function works correctly

---

## Slide 5 - Kiến trúc mô hình

- Embedding layer:
  - Biến chỉ số ký tự thành vector đặc trưng
- LSTM layer:
  - Học phụ thuộc tuần tự theo thời gian
- Fully connected layer:
  - Chiếu về không gian 83 lớp ký tự

Thông điệp chính:

- Kiến trúc gọn nhưng đủ mạnh cho sinh chuỗi ký tự âm nhạc

---

## Slide 6 - Kích thước tensor và kiểm tra mô hình

- Input shape theo notebook: batch 32, sequence length 100
- Prediction shape theo notebook: [32, 100, 83]
- Ý nghĩa chiều cuối:
  - Phân phối xác suất trên 83 ký tự tại mỗi bước thời gian

Kết quả cần đưa vào slide:

- Prediction shape: torch.Size([32, 100, 83])

---

## Slide 7 - Hàm mất mát và mục tiêu tối ưu

- Loss dùng: Cross Entropy
- Logic:
  - So sánh phân phối dự đoán với nhãn thật ở từng vị trí
  - Trung bình trên toàn batch và toàn chuỗi
- Mục tiêu huấn luyện: Giảm loss theo số iteration

Thông điệp chính:

- Loss càng giảm -> mô hình càng hiểu cấu trúc nhạc ABC

---

## Slide 8 - Kết quả trước huấn luyện

- Khi mô hình chưa học:
  - Dự đoán còn gần như ngẫu nhiên
  - Chuỗi sinh ra thiếu cấu trúc âm nhạc rõ ràng
- Scalar loss ban đầu trong notebook:
  - 4.4202 (xấp xỉ)

Kết quả cần nhấn mạnh:

- scalar_loss: 4.420215606689453

---

## Slide 9 - Chiến lược huấn luyện

- Optimizer: Adam
- Số vòng lặp huấn luyện: 3000
- Sequence length: 100
- Batch size: 8
- Learning rate: 5e-3
- Có lưu checkpoint định kỳ để tránh mất tiến trình

Thông điệp chính:

- Đây là cấu hình cân bằng giữa thời gian train và chất lượng đầu ra

---

## Slide 10 - Theo dõi thực nghiệm

- Theo dõi loss theo iteration bằng biểu đồ trong notebook
- Log metric lên Comet để lưu lịch sử chạy
- Mục đích:
  - So sánh các lần train
  - Phát hiện overfitting hoặc train chưa đủ

Gợi ý hình:

- Ảnh chụp loss curve từ notebook

---

## Slide 11 - Quy trình sinh nhạc (inference)

- Bắt đầu bằng seed ký tự, thường dùng "X"
- Lặp nhiều bước:
  - Mô hình dự đoán phân phối ký tự tiếp theo
  - Lấy mẫu xác suất (sampling), không chọn cứng max
- Thu được chuỗi ABC dài (ví dụ 1000 ký tự)

Thông điệp chính:

- Sampling giúp bản nhạc đa dạng hơn, tránh lặp máy móc

---

## Slide 12 - Hậu xử lý và phát âm thanh

- Tách chuỗi ABC thành các đoạn bài hợp lệ
- Chuyển từng đoạn sang waveform để nghe
- Xuất file âm thanh để lưu và chia sẻ kết quả

Kết quả quan sát trong notebook:

- Sinh được ít nhất 3 bài:
  - Generated song 0
  - Generated song 1
  - Generated song 2

---

## Slide 13 - Đánh giá chất lượng kết quả

Tiêu chí đánh giá định tính:

- Đúng cú pháp ABC
- Có tính nhạc (nhịp, motif, chuyển câu)
- Mức độ đa dạng giữa các bài sinh

Tiêu chí đánh giá định lượng gợi ý:

- Tỷ lệ đoạn hợp lệ sau parse
- Độ dài trung bình bài hợp lệ
- Xu hướng loss theo thời gian

---

## Slide 14 - Điểm mạnh và hạn chế

Điểm mạnh:

- Pipeline rõ ràng, dễ mở rộng
- Mô hình học được quy luật ký tự của dữ liệu nhạc
- Có thể nghe trực tiếp kết quả

Hạn chế:

- Dữ liệu và biểu diễn ở cấp ký tự nên còn nhiễu
- Chất lượng phụ thuộc mạnh vào thời gian train và sampling
- Có thể sinh chuỗi hợp lệ cú pháp nhưng chưa hay về nhạc tính

---

## Slide 15 - Hướng cải tiến

- Tăng thời gian huấn luyện hoặc tinh chỉnh learning rate
- Dùng temperature khi sampling để kiểm soát sáng tạo
- Mở rộng dữ liệu hoặc làm sạch dữ liệu đầu vào
- Thử kiến trúc mạnh hơn:
  - LSTM nhiều tầng
  - Transformer cho mô hình chuỗi
- Đánh giá bằng cả metric tự động và nghe chủ quan

---

## Slide 16 - Kết luận

- Bài toán sinh nhạc có thể giải bằng language modeling ở cấp ký tự
- Mô hình LSTM đã tạo được các bài ABC mới có thể phát lại
- Kết quả thực nghiệm cho thấy pipeline hoạt động đúng và có giá trị minh họa tốt
- Bước tiếp theo là tối ưu chất lượng nghệ thuật và độ ổn định đầu ra

---

## Phụ lục - Dữ kiện kết quả để chèn vào slide

- Vocabulary size: 83 ký tự
- Prediction shape: [32, 100, 83]
- Initial scalar loss: 4.4202
- Số bài sinh ra quan sát được: ít nhất 3 bài (song 0, 1, 2)

Nguồn nội dung:

- Notebook: lab1/PT_Part2_Music_Generation (1) (2).ipynb
