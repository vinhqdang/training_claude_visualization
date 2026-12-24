# Sổ tay học viên

**Mô phỏng và trực quan hoá kiến thức với Claude Artifacts**
Dành cho giáo viên THPT. Cập nhật tháng 12/2026.

> **Lưu ý:** Nội dung chỉ mang tính minh hoạ (demo) và có thể chưa hoàn toàn chính xác. Kiến thức Vật lí, Hoá học, Sinh học, Lịch sử, Địa lí… trong tài liệu có thể có sai sót. Thầy cô cần đối chiếu công thức, số liệu và sự kiện với sách giáo khoa hoặc nguồn chính thức trước khi dùng trên lớp.

## 1. Bắt đầu trong 5 phút

1. Vào [claude.ai](https://claude.ai) bằng máy tính và đăng nhập. Gói miễn phí tạo được artifact.
2. Vào **Settings > Capabilities**, kiểm tra mục **Create and edit files** đang bật.
3. Mở cuộc trò chuyện mới và dán:

```text
Hãy tạo một artifact HTML tương tác bằng tiếng Việt: đồ thị hàm số y = ax² + bx + c
với ba thanh trượt a, b, c. Hiện đỉnh parabol và trục đối xứng.
```

4. Trang sẽ mở bên cạnh khung chat. Kéo thử thanh trượt.
5. Muốn sửa, nói tiếp bằng lời: "Thêm bảng giá trị. Cho chữ to hơn để chiếu máy chiếu."

## 2. Khung prompt 6 phần

| Phần | Câu hỏi tự hỏi | Ví dụ |
|---|---|---|
| **1. Vai trò và người học** | Ai dùng, trình độ nào? | Học sinh lớp 11, đã học chu kì, chưa học sai số |
| **2. Mục tiêu** | Sau khi dùng, các em làm được gì? | Xác định được g từ đồ thị T² – l |
| **3. Nội dung chuẩn** | Công thức, số liệu, sự kiện nào phải đúng? | θ″ = −(g/l)·sinθ, g ở Hà Nội 9,79 m/s² |
| **4. Tương tác** | Học sinh thay đổi, đo, chọn được gì? | Kéo chiều dài, bấm giờ, ghi bảng |
| **5. Ràng buộc** | Điều kiện kĩ thuật, trình bày? | Một file HTML, chạy ngoại tuyến, chữ to, dùng được trên điện thoại |
| **6. Tự kiểm tra** | Kết quả nào chứng tỏ là đúng? | l = 1 m phải cho T ≈ 2,01 s |

Phần 3 và phần 6 chỉ giáo viên bộ môn mới viết tốt được, và cũng là hai phần hay bị bỏ quên nhất.

## 3. Quy trình 4 bước cho mọi học liệu

1. **Phác thảo.** Yêu cầu Claude nêu kế hoạch trước: "Trước khi viết, hãy liệt kê công thức, giả thiết và các nút điều khiển. Chờ tôi duyệt."
2. **Tạo bản đầu.** Duyệt kế hoạch rồi mới cho tạo.
3. **Kiểm định.** Dùng [phiếu kiểm định](04-phieu-kiem-dinh.md).
4. **Sửa từng việc một.** Mỗi lượt nêu một hoặc hai lỗi, nói rõ *đang thấy gì* và *cần thấy gì*.

## 4. Thiết lập một lần, dùng lâu dài

| Muốn | Đặt ở đâu |
|---|---|
| Claude luôn biết mình dạy gì, viết theo quy ước nào | **Settings > Your Claude > Instructions** ([mẫu](../05-bai-tap/mau-thiet-lap/chi-dan-chung.md)) |
| Claude nhớ một lớp cụ thể và tài liệu của lớp | **Project** ([chỉ dẫn](../05-bai-tap/mau-thiet-lap/chi-dan-project.md), [ngữ cảnh lớp](../05-bai-tap/mau-thiet-lap/ngu-canh-lop-hoc.md)) |
| Claude nhớ một điều vừa nói | Nhắn "Hãy nhớ rằng…"; xem lại ở mục bộ nhớ trong Settings > Your Claude |
| Mọi học liệu theo cùng một chuẩn | **Skill** ([mẫu](../05-bai-tap/mau-thiet-lap/hoc-lieu-truong.zip)) |
| Chuyển việc sang cuộc trò chuyện mới | "Tóm tắt thành phiếu bàn giao, không quá 200 từ" |
| Logo trường ở đầu trang | Dặn để `<img src="LOGO_TRUONG">`, rồi dùng [công cụ chèn logo](../05-bai-tap/mau-thiet-lap/chen-logo.html) |

System prompt là lời dặn nền do Anthropic viết sẵn cho claude.ai. Mình không sửa được, nhưng chỉ dẫn chung và chỉ dẫn project có vai trò tương tự. **Bài tập 0** thực hành phần này. Đọc thêm: [ngữ cảnh, bộ nhớ, skill, logo](../02-tai-lieu-doc/06-ngu-canh-bo-nho-skill-logo.md) và [gói, so sánh, API, tài khoản](../02-tai-lieu-doc/05-lam-quen-claude.md).

## 5. Sáu chủ đề

Bài tập của mỗi chủ đề có bốn bước: bài toán, hướng làm, thực hành, lời giải. Xem [đề bài](../05-bai-tap/README.md).

### Chủ đề 1. Thí nghiệm ảo

- **Hợp với:** hiện tượng nhanh quá, chậm quá, nguy hiểm, tốn hoá chất, hoặc cần lặp nhiều lần.
- **Cần có:** biến điều khiển, đại lượng đo, bảng số liệu, sai số, một điều chưa biết.
- **Câu lệnh hữu ích:** "Thêm sai số ngẫu nhiên cỡ 2% khi đo." "Ẩn giá trị thật cho tới khi học sinh nhập kết quả."
- **Demo:** [con lắc đơn](../04-demo/01-vat-li-con-lac-don.html). **Bài tập 1:** chuẩn độ acid – base.

### Chủ đề 2. Mô hình 3D

- **Hợp với:** cấu trúc phân tử, hình học không gian, tế bào, Trái Đất và Hệ Mặt Trời, địa hình.
- **Cần có:** số đo thật, nhãn, nút về góc nhìn chuẩn, ghi rõ nếu không đúng tỉ lệ.
- **Câu lệnh hữu ích:** "Tính toạ độ từ góc liên kết 104,5°, không ước lượng." "Cạnh khuất vẽ nét đứt và tự cập nhật khi xoay."
- **Demo:** [phân tử theo VSEPR](../04-demo/02-hoa-hoc-phan-tu-3d.html). **Bài tập 2:** hình chóp và thiết diện.

### Chủ đề 3. Đồ thị động

- **Hợp với:** khảo sát hàm số, dao động, tăng trưởng quần thể, cung – cầu, thống kê.
- **Cần có:** tên trục và đơn vị, thanh trượt có giới hạn hợp lí, xử lí trường hợp đặc biệt.
- **Câu lệnh hữu ích:** "Giữ cố định thang đo khi kéo thanh trượt." "Khi a = 0, thông báo hàm suy biến."
- **Demo:** [hàm số bậc ba](../04-demo/03-toan-khao-sat-ham-so.html). **Bài tập 3:** dao động điều hoà.

### Chủ đề 4. Sơ đồ tư duy

- **Hợp với:** ôn chương, phân tích tác phẩm, hệ thống khái niệm.
- **Cần có:** nội dung do giáo viên cung cấp, thu/mở nhánh, tối đa 5 – 7 nhánh chính, chế độ che chữ để tự kiểm tra.
- **Câu lệnh hữu ích:** "Chỉ dùng nội dung trong dàn ý dưới đây." "Tạo bản khuyết 40% số nhánh để học sinh điền."
- **Demo:** [truyện ngắn *Chí Phèo*](../04-demo/04-ngu-van-so-do-tu-duy.html). **Bài tập 4:** cơ chế di truyền phân tử.

### Chủ đề 5. Dòng thời gian

- **Hợp với:** lịch sử, tiểu sử tác giả, lịch sử khoa học, các pha của một quá trình.
- **Cần có:** bảng sự kiện đã đối chiếu sách giáo khoa, trục đúng tỉ lệ thời gian, bộ lọc.
- **Câu lệnh hữu ích:** "Khoảng cách trên trục phải tỉ lệ với số ngày." "Sự kiện nào không có trong bảng thì không được thêm."
- **Demo:** [Việt Nam 1945 – 1975](../04-demo/05-lich-su-dong-thoi-gian.html). **Bài tập 5:** chiến dịch Điện Biên Phủ.

### Chủ đề 6. Bản đồ tương tác

- **Hợp với:** dân cư, kinh tế vùng, di sản, khí hậu, diễn biến chiến dịch.
- **Cần có:** Hoàng Sa và Trường Sa, 34 tỉnh thành, chú giải, nguồn số liệu và năm.
- **Câu lệnh hữu ích:** "Vẽ bằng SVG, không tải bản đồ nền từ Internet." "Luôn hiển thị quần đảo Hoàng Sa và Trường Sa của Việt Nam ở mọi chế độ xem."
- **Demo:** [34 tỉnh, thành phố](../04-demo/06-dia-li-ban-do-34-tinh.html). **Bài tập 6:** di sản thế giới tại Việt Nam.

## 6. Khi kết quả chưa như ý

| Thấy gì | Nói với Claude |
|---|---|
| Số hiển thị khác hình vẽ | "Với v₀ = 20 m/s, góc 45°, tầm xa tính tay là 40,8 m nhưng trang ghi 28,9 m. Kiểm tra lại công thức." |
| Chữ nhỏ, khó chiếu | "Tăng cỡ chữ tối thiểu lên 18px, tăng tương phản." |
| Vỡ trên điện thoại | "Ở bề rộng 390px, bảng điều khiển che mất hình. Xếp hình ở trên, điều khiển ở dưới." |
| Nút không chạy | "Bấm Đặt lại thì không có gì xảy ra. Tìm nguyên nhân và sửa." |
| Trang trắng | "Trang không hiển thị gì. Hãy bỏ thư viện ngoài, viết lại bằng HTML, SVG và JavaScript thuần." |
| Càng sửa càng rối | Mở cuộc trò chuyện mới, dán bản tốt gần nhất cùng danh sách yêu cầu đã gọn lại |

Khi muốn thử hướng khác, hãy gửi tin nhắn mới và xin một artifact mới. Sửa lại tin nhắn cũ có thể làm mất mọi thứ phía sau nó.

## 7. Đưa tới học sinh

1. **Chiếu trên lớp:** mở thẳng trang trên máy giáo viên.
2. **Gửi file HTML:** tải file về, mở bằng trình duyệt, không cần mạng. Nếu không thấy nút tải, nói: "Xuất trang này thành một file HTML để tôi tải về." Cách này dùng được với mọi gói.
3. **Đăng lên trang của trường:** đưa file lên hệ thống quản lí học tập, Google Sites (Chèn > Nhúng > Mã nhúng) hoặc GitHub Pages, rồi phát mã QR.
4. **Chia sẻ bằng liên kết Claude:** các gói trả phí cho chọn "Anyone with the link", người xem thường không cần tài khoản. Gói miễn phí hiện chỉ chia sẻ được bằng liên kết đối với docs, slides và sheets.

Điều khoản của Claude yêu cầu người dùng **từ 18 tuổi**. Học sinh dùng *sản phẩm* thầy cô làm ra và không cần lập tài khoản.

### Để học sinh khuyết tật cùng học

Ba phép thử, mất chưa tới hai phút:

1. **Cất chuột.** Bấm Tab đi hết trang. Chỗ nào không tới được thì học sinh không dùng chuột cũng không tới được.
2. **Phóng 200%.** Chữ có chồng hay mất không?
3. **Nhắm mắt nghe.** Bấm nút Nghe. Chỉ nghe thôi có làm được nhiệm vụ không?

Chi tiết ở [bài đọc 07](../02-tai-lieu-doc/07-hoc-lieu-cho-hoc-sinh-khuyet-tat.md) và [phần C của phiếu kiểm định](04-phieu-kiem-dinh.md).

## 8. Năm điều cần nhớ

1. Học liệu phục vụ một mục tiêu dạy học cụ thể. Không có mục tiêu thì chưa cần mô phỏng.
2. Nội dung chuẩn do giáo viên đưa vào.
3. Luôn tính tay ít nhất một trường hợp.
4. Không nhập họ tên, điểm số, ảnh hay thông tin sức khoẻ của học sinh.
5. Luôn có bản ngoại tuyến hoặc bản giấy.
