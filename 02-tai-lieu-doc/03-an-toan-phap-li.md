# An toàn, pháp lí và đạo đức khi dùng AI trong nhà trường

*Tài liệu tóm lược để định hướng, không thay thế tư vấn pháp lí. Hãy đọc văn bản gốc và quy định của Sở, của trường trước khi áp dụng.*

## Các văn bản liên quan

| Văn bản | Điểm liên quan tới giáo viên |
|---|---|
| **Quyết định 2422/QĐ-BGDĐT** (18/8/2026), Khung nội dung giáo dục AI cho học sinh phổ thông | Bốn mạch nội dung; phần cốt lõi 12 tiết/lớp/năm học từ năm học 2026 – 2027; không gắn với một sản phẩm cụ thể; giáo viên giữ vai trò quyết định và giám sát |
| **Công văn 5588/BGDĐT-GDPT** (19/8/2026) | Không yêu cầu học sinh, cha mẹ mua tài khoản, thiết bị, dịch vụ cho hoạt động AI bắt buộc; không bắt buộc dùng tài khoản cá nhân hay công cụ chưa rà soát; công cụ phải hợp độ tuổi và điều khoản sử dụng; cần có phương án thay thế cho học sinh thiếu thiết bị |
| **Luật Trí tuệ nhân tạo** 134/2025/QH15 (hiệu lực 1/3/2026) | Điều 11 về minh bạch: thông báo rõ khi nội dung do AI tạo có thể gây nhầm lẫn về tính xác thực; gắn nhãn hình ảnh, âm thanh, video giả lập người thật hoặc tái hiện sự kiện thật |
| **Luật Bảo vệ dữ liệu cá nhân** 91/2025/QH15 (hiệu lực 1/1/2026) | Có quy định riêng về dữ liệu của trẻ em, gồm vai trò đồng ý của người đại diện theo pháp luật |
| **Nghị quyết 202/2025/QH15** | 34 đơn vị hành chính cấp tỉnh, chính quyền mới hoạt động từ 1/7/2025. Bản đồ và số liệu cũ cần cập nhật |

## Học sinh và tài khoản Claude

Điều khoản người dùng của Anthropic yêu cầu **từ 18 tuổi**. Vì vậy:

- Giáo viên tạo học liệu, học sinh dùng sản phẩm đã hoàn thiện dưới dạng file HTML hoặc trang web của trường.
- Không yêu cầu học sinh lập tài khoản, không cho học sinh mượn tài khoản của giáo viên.
- Không giao cho học sinh artifact có gọi Claude bên trong, vì người xem cần có tài khoản.

Cách làm này cũng hợp tinh thần Công văn 5588: học sinh không cần mua gì, và học liệu dùng được khi không có Internet.

## Dữ liệu cá nhân: ba mức

| Mức | Ví dụ | Xử lí |
|---|---|---|
| Đỏ: không nhập | Họ tên, ảnh, điểm, địa chỉ, sức khoẻ, hoàn cảnh gia đình học sinh | Không đưa vào Claude dưới mọi hình thức |
| Vàng: khử định danh trước | Bài viết của học sinh, thống kê lớp | Bỏ tên và chi tiết nhận ra được, chỉ dùng số tổng hợp |
| Xanh: dùng được | Dàn ý bài dạy, công thức, số liệu công khai có nguồn | Dùng bình thường |

Trong phần cài đặt quyền riêng tư của tài khoản, hãy xem lại lựa chọn cho phép dùng cuộc trò chuyện để cải thiện mô hình.

## Minh bạch và bản quyền

- Ghi một dòng cuối học liệu, ví dụ: "Học liệu được xây dựng với sự hỗ trợ của công cụ AI, giáo viên [bộ môn] đã kiểm định ngày …". Quy định cụ thể theo hướng dẫn của trường.
- Ghi nguồn số liệu ngay trên trang.
- Không chép nguyên trang sách giáo khoa hay tác phẩm còn bản quyền vào prompt. Dùng dàn ý do mình viết.
- Hình ảnh, giọng nói mô phỏng nhân vật lịch sử có thật cần gắn nhãn rõ. Sáu chủ đề của buổi học không cần tới loại nội dung này.

## Bản đồ Việt Nam

Mọi bản đồ thể hiện lãnh thổ Việt Nam phải có quần đảo Hoàng Sa và quần đảo Trường Sa. Dữ liệu bản đồ quốc tế thường thiếu hoặc ghi sai hai quần đảo, và công cụ AI học từ những dữ liệu đó. Vì vậy:

1. Ghi yêu cầu này trong mọi prompt bản đồ.
2. Tự mắt kiểm tra ở mọi mức phóng và mọi chế độ hiển thị.
3. Không dùng bản đồ có đường yêu sách phi pháp trên Biển Đông, kể cả ở nền mờ.
4. Khi cần ranh giới chính xác, dùng bản đồ của cơ quan có thẩm quyền. Bản đồ trong repo đã giản lược, chỉ để minh hoạ.
