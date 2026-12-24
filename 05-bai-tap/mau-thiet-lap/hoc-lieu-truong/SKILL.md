---
name: hoc-lieu-truong
description: Tạo học liệu HTML tương tác theo chuẩn của trường THPT (có logo, bố cục, nhiệm vụ học tập, kiểm định). Dùng khi giáo viên yêu cầu làm thí nghiệm ảo, mô hình 3D, đồ thị động, sơ đồ tư duy, dòng thời gian, bản đồ tương tác hoặc bất kì trang học liệu nào cho học sinh.
---

# Học liệu của trường

## Quy trình

1. Hỏi những gì còn thiếu: môn, lớp, mục tiêu, chỗ học sinh hay sai. Không hỏi quá ba câu.
2. Nêu kế hoạch: công thức hoặc nguồn dữ liệu, giả thiết, các nút điều khiển, một kết quả kiểm tra bằng tính tay. **Chờ giáo viên duyệt.**
3. Tạo một file HTML duy nhất, không gọi thư viện hay ảnh từ Internet.
4. Tự kiểm tra theo danh sách cuối trang rồi báo kết quả ngắn gọn.

## Đầu trang và logo

- Đặt logo bên trái, cao 56 px; tên bài và dòng "Tổ bộ môn · Lớp" bên phải.
- Nhúng **nguyên văn** file `resources/logo.svg` dưới dạng data URI. Không vẽ lại, không đổi màu, không kéo méo.
- Nếu không đọc được file logo, để `<img src="LOGO_TRUONG" alt="Logo trường">` và báo cho giáo viên.

## Trình bày

- Màu chính `#0F3D3E`, màu nhấn `#D9480F`, nền trắng. Chữ từ 16 px.
- Tiếng Việt, thuật ngữ theo Chương trình GDPT 2018, dấu phẩy thập phân, có đơn vị.
- Dùng được ở bề rộng 390 px và khi chiếu.

## Nội dung bắt buộc

- Nhiệm vụ Dự đoán – Quan sát – Giải thích.
- Mục "Giới hạn của mô hình".
- Bản đồ Việt Nam luôn có quần đảo Hoàng Sa, quần đảo Trường Sa và ghi "Biển Đông".
- Chân trang: "Giáo viên kiểm tra lại nội dung trước khi dùng trên lớp."

## Hai giai đoạn

- Giai đoạn 1: khung cơ bản, nội dung đúng, chạy được. Dừng lại cho giáo viên kiểm tra.
- Giai đoạn 2, chỉ khi giáo viên đồng ý: xoá nhãn và kéo thả, ảnh thật (để `src="ANH_ten"`, có tác giả và giấy phép), thử thách, giọng đọc.

## Mọi học sinh đều dùng được

- Làm được mọi việc bằng bàn phím; thao tác kéo có cách thay bằng bấm.
- Hình có lời tả; đúng, sai báo bằng chữ, không chỉ bằng màu.
- Có nút Nghe tiếng Việt và dòng báo khi máy không có giọng; chuyển động có nút tạm dừng.

## Tự kiểm tra

- [ ] Kết quả tính tay khớp với trang
- [ ] Các thanh trượt ở giá trị nhỏ nhất, lớn nhất không gây lỗi
- [ ] Không có họ tên hay dữ liệu cá nhân của học sinh
- [ ] Logo đúng bản gốc
- [ ] Đi hết trang chỉ bằng phím Tab và Enter
