# Dựng nhân vật 3D từ tranh 2D

[**Mở prompt 3DTemplate.txt**](./3DTemplate.txt) · [Gửi phản hồi sau khi dùng thử](https://github.com/SlaMakeGameNoCode/Prompt2Dto3DVRM/issues/new)

Hãy dùng thử prompt này để dựng model 3D từ tranh nhân vật của bạn. Prompt gồm 14 phase, từ đo tỷ lệ trên tranh đến kiểm tra mô hình khi xoay đầu, chớp mắt và nói. Đầu ra chính là **GLB**. Bộ bàn giao có thông tin để chuyển sang **VRM** về sau.

## Cách dùng thử

1. Chuẩn bị một ảnh cận mặt rõ nét và một bản vẽ toàn thân nhìn từ trước, trái, phải và sau. Chỉ dùng hình ảnh bạn có quyền sử dụng.
2. Sao chép toàn bộ [prompt](./3DTemplate.txt). Thay `[THƯ MỤC MỚI]` bằng nơi lưu kết quả, `[ẢNH CẬN MẶT]` và `[BẢN VẼ BỐN HƯỚNG]` bằng đường dẫn hoặc tên tệp đính kèm tương ứng.
3. Gửi prompt cùng hai ảnh cho công cụ AI có thể đọc ảnh, chạy C++ và xuất tệp 3D. Quá trình dựng và kiểm tra có thể kéo dài nhiều giờ. Hãy kiểm tra hạn mức sử dụng trước khi chạy.
4. Mở tệp GLB trong trình xem 3D. So sánh mô hình với tranh gốc ở cùng góc nhìn và cùng kích thước đầu. Xoay sang hai bên, nhìn từ trên xuống, rồi thử chớp mắt, cười và nói.

## Phản hồi để sửa model

Để đạt kết quả tốt hơn, hãy chỉ rõ **góc nhìn, chi tiết chưa đúng, hình dáng mong muốn và phần cần giữ nguyên**. Gửi kèm ảnh chụp từ GLB cho AI và yêu cầu chụp lại sau khi sửa để đối chiếu.

> Khi xoay đầu sang trái 45° và nhìn từ trên xuống 35°, má bên xa bị hóp so với tranh. Hãy làm tròn vùng má đó, giữ nguyên dáng mắt và khuôn mặt chính diện. Xuất lại GLB và gửi ảnh so sánh bản cũ với bản mới ở cả góc này lẫn góc chính diện.

## Góp ý để cải thiện prompt

Sau khi thử, hãy [gửi phản hồi trên GitHub](https://github.com/SlaMakeGameNoCode/Prompt2Dto3DVRM/issues/new). Cho biết bạn dùng công cụ nào, lỗi xuất hiện ở phase nào, bạn đã yêu cầu sửa ra sao và kết quả thay đổi thế nào. Nếu có thể, hãy kèm ảnh trước và sau mà bạn được phép chia sẻ công khai.
