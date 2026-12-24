# Claude Artifacts: những điều cần biết tới tháng 12/2026

*Kiểm tra lần cuối ngày 24/12/2026. Các tính năng thay đổi nhanh, hãy đối chiếu trang trợ giúp chính thức trước buổi dạy.*

## Artifact là gì

Artifact là nội dung độc lập do Claude tạo và mở bên cạnh khung chat: trang web nhỏ, mô phỏng, sơ đồ, tài liệu, trình chiếu. Thầy cô có thể sửa bằng lời, mở lại và chia sẻ [1].

Trên giao diện hiện có ba dạng dễ nhầm:

| | Trả lời bằng chữ | Hình minh hoạ trong chat | Artifact |
|---|---|---|---|
| Dùng khi | Hỏi đáp, soạn nhanh | Muốn hiểu nhanh một ý | Cần học liệu dùng lại nhiều lần |
| Lưu lại | Trong lịch sử chat | Không tự lưu; có thể sao chép ảnh, tải .svg/.html hoặc lưu thành artifact | Có |
| Trên ứng dụng điện thoại | Có | Không hiển thị | Có |

Hình minh hoạ trong chat (custom visuals) mở cho mọi gói, đang ở bản thử nghiệm [2].

## Thay đổi lớn từ ngày 16/9/2026

Tài liệu hướng dẫn viết trước mốc này phần lớn đã cũ.

- Artifact mới có thể bắt đầu từ **mẫu**: Docs, Slides, Design, Data, Sheets, Whiteboards, Motion, 3D Builds. Ngoài ra vẫn tạo được artifact ngay trong chat, và đó là cách buổi tập huấn này sử dụng.
- Artifact tạo trong chat trước ngày 16/9/2026 được gọi là artifact cũ (legacy). Chúng vẫn chạy và vẫn dùng nút Publish.
- Muốn tạo artifact trong chat cần bật **Create and edit files** tại Settings > Capabilities [1].

## Gói nào làm được gì

| | Miễn phí | Pro, Max, Ultra | Team, Enterprise |
|---|---|---|---|
| Tạo artifact trong chat | Có | Có | Có |
| Docs, Slides, Design, Sheets, Whiteboards | Có | Có | Có (quản trị viên có thể tắt) |
| 3D Builds (thử nghiệm, từ 21/12/2026) | Không | Có | Chưa |
| Motion (hoạt hình, xuất MP4/GIF) | Không | Không | Có |
| Lưu dữ liệu giữa các lần mở | Không | Có | Có |
| Liên kết cho người ngoài xem | Chỉ docs, slides, sheets; tài khoản từ 30 ngày | Có | Tuỳ quản trị viên |

Tổng hợp từ [1], [3], [4]. Với gói miễn phí, cách chắc chắn nhất để đưa mô phỏng tới học sinh là **tải file HTML**. Đó cũng là lí do mọi demo trong repo là file HTML chạy ngoại tuyến.

## Giới hạn kĩ thuật ảnh hưởng tới việc dạy

Artifact chạy trong khung bảo mật, nên một số thứ quen thuộc trên web sẽ không hoạt động:

| Không chạy | Thay bằng |
|---|---|
| Ảnh từ địa chỉ web khác, bản đồ nền Google Maps/OpenStreetMap | SVG vẽ trong trang, ảnh nhúng dạng data URI |
| Gọi dữ liệu trực tiếp từ trang khác | Dán bảng số liệu vào prompt để đưa vào trang |
| Hộp thoại alert, in, tải file từ trong trang | Thông báo trong trang; tải file từ giao diện Claude |
| Camera, micro, vị trí | Nhập tay hoặc chọn file |

Thư viện phổ biến như three.js tải được từ một số kho mã công cộng như cdnjs và jsDelivr. Khi mở file ngoài Claude mà không có mạng, thư viện đó cũng không tải được. Vì vậy hãy ưu tiên "HTML, SVG và JavaScript thuần".

## Tính năng nên biết thêm

- **Sửa tại chỗ (thử nghiệm):** trên web và ứng dụng máy tính, bấm biểu tượng Claude trong artifact, chỉ vào phần cần sửa và mô tả. Có nút Undo [1].
- **Try fixing with Claude:** nút xuất hiện cạnh thông báo lỗi [1].
- **Artifact có gọi Claude:** trang có thể tự hỏi đáp với người dùng. Lượt dùng tính vào tài khoản của *người xem*, nên không hợp để giao cho học sinh.
- **3D Builds:** mô tả, ảnh chụp hoặc bản phác thành mô hình 3D, xuất STL, 3MF, STEP để in. Hợp với câu lạc bộ STEM. Kết quả mô phỏng độ bền chỉ là ước lượng [4].
- **Claude for Teachers:** chương trình miễn phí cho giáo viên phổ thông đã xác minh tại **Hoa Kỳ** [5]. Giáo viên Việt Nam hiện chưa thuộc diện này.

## Mô hình

Ngày 21/12/2026 Claude có thêm hai mô hình mới, thuộc dòng Opus và dòng Sonnet [6]. Danh sách mô hình dùng được tuỳ theo gói. Với phần lớn bài tập trong buổi học, hãy dùng mô hình mặc định, và đổi sang mô hình mạnh hơn khi mô phỏng có nhiều công thức hoặc sửa mãi không xong.

## Nguồn

1. [What are artifacts and how do I use them](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)
2. [Custom visuals in chat and Cowork](https://support.claude.com/en/articles/13979539-custom-visuals-in-chat-and-cowork)
3. [Share artifacts](https://support.claude.com/en/articles/9547008-share-artifacts)
4. [Introducing Claude 3D Builds, now in beta](https://claude.com/changelog/design-3d-parts-in-claude)
5. [Claude for Teachers](https://anthropic.com/news/claude-for-teachers)
6. [Changelog](https://claude.com/changelog)
