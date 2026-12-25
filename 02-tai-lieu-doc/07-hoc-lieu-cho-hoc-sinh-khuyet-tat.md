# Học liệu cho học sinh khuyết tật

Đọc trong 6 phút.

> **Lưu ý:** Nội dung chỉ mang tính minh hoạ (demo) và có thể chưa hoàn toàn chính xác. Bài này không thay ý kiến của giáo viên chuyên biệt.

Một mô phỏng chỉ dùng được bằng cách nhìn và kéo chuột sẽ để vài học sinh ngồi ngoài. Phần lớn chỗ vướng sửa được bằng một, hai câu trong prompt giai đoạn 2.

## Học sinh vướng ở đâu, nhờ Claude sửa thế nào

| Học sinh | Hay vướng | Câu thêm vào prompt |
|---|---|---|
| Khiếm thị, dùng trình đọc màn hình | Hình vẽ không có lời; kéo thả không báo gì | "Tả bằng chữ trạng thái của hình và cập nhật khi thay đổi. Mọi nút có tên." |
| Nhìn kém | Chữ nhỏ, chữ xám nhạt | "Chữ từ 16 px, tương phản ít nhất 4,5:1, phóng 200% không vỡ. Có nút Chữ to." |
| Khó phân biệt màu | Đỏ là sai, xanh là đúng | "Không dùng màu làm dấu hiệu duy nhất: thêm chữ hoặc hình dạng." |
| Khiếm thính | Lời giảng chỉ có trong âm thanh hoặc video | "Mọi âm thanh đều có chữ tương ứng trên trang." |
| Khó vận động tay | Phải kéo chính xác, nút nhỏ | "Mỗi thao tác kéo có cách làm bằng bấm và bằng bàn phím. Nút cao ít nhất 44 px." |
| Dễ mất tập trung, nhạy cảm với chuyển động | Hình tự chạy, nhấp nháy | "Có nút tạm dừng, không nhấp nháy, tôn trọng cài đặt giảm chuyển động của máy." |
| Đọc khó | Đoạn chữ dài | "Câu ngắn, mỗi thẻ một ý, có nút Nghe." |

Hai học sinh cùng một dạng khuyết tật có thể cần hai cách khác nhau. Hỏi em ấy trước khi sửa.

## Giọng đọc: điều cần biết trước

Các bản mẫu giai đoạn 2 và dòng thời gian có ảnh đã có giọng tiếng Việt thu sẵn trong trang, nghe được trên mọi máy có loa. Trang thầy cô tự làm với Claude thì dùng giọng của trình duyệt. Có giọng tiếng Việt hay không tuỳ hệ điều hành và trình duyệt, nên:

- Thử trên đúng máy học sinh dùng, không chỉ máy giáo viên.
- Máy chưa có giọng: thử cài thêm giọng tiếng Việt trong phần ngôn ngữ của hệ điều hành, hoặc đổi trình duyệt.
- Nghe hết một lượt trước khi dạy. Công thức, kí hiệu hoá học và ngày tháng hay bị đọc sai.
- Nút Nghe **không thay** trình đọc màn hình. Học sinh khiếm thị thường đã quen phần mềm riêng, nên trang phải chạy được với phần mềm đó.

## Xem thử trong các sản phẩm giai đoạn 2

| Trang | Đáng thử |
|---|---|
| [Từ lò xo đến đồ thị](../06-loi-giai/bai-3-nang-cap-con-lac-lo-xo.html) | Nghe đồ thị: âm cao thấp theo li độ |
| [Bản đồ Điện Biên Phủ](../06-loi-giai/bai-5-nang-cap-ban-do-dien-bien-phu.html) | Gắn tên cứ điểm chỉ bằng Tab và Enter |
| [Di sản qua ảnh](../06-loi-giai/bai-6-nang-cap-di-san-co-anh.html) | Lời tả ảnh không làm lộ đáp án |

Các trang này mới được thử bằng bàn phím và trên Chromium, **chưa** thử với trình đọc màn hình thật hay với học sinh khuyết tật.

## Khi học liệu vẫn không dùng được

Chuẩn bị một đường khác tới cùng mục tiêu: bảng số liệu thay cho đồ thị, mô hình cầm tay thay cho hình 3D, một bạn đọc và thao tác theo lời em ấy. Điều cần giữ là việc suy nghĩ, không phải thao tác trên màn hình.

## Chuẩn tham chiếu

[WCAG 2.2](https://www.w3.org/TR/WCAG22/) là chuẩn quốc tế về nội dung web dễ tiếp cận. Các mục liên quan nhiều tới học liệu tương tác: 1.1.1 lời thay thế cho hình; 1.4.1 không chỉ dùng màu; 1.4.3 tương phản; 1.4.4 phóng chữ; 2.1.1 bàn phím; 2.2.2 tạm dừng chuyển động; 2.3.1 không nhấp nháy quá ba lần mỗi giây; 2.4.7 thấy rõ tiêu điểm.

Dùng [phần C của phiếu kiểm định](../01-tai-lieu-dao-tao/04-phieu-kiem-dinh.md) để thử nhanh. Phiếu này không chứng nhận trang đạt WCAG.
