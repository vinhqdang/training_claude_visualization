# Thư viện prompt cho 6 chủ đề

Sao chép, thay phần trong ngoặc vuông bằng nội dung của thầy cô rồi gửi. Có thể nối thêm khối ràng buộc chung vào cuối mỗi prompt.

## Khối ràng buộc chung

```text
RÀNG BUỘC CHUNG
- Tạo một artifact là MỘT file HTML duy nhất, toàn bộ CSS và JavaScript nằm trong file.
- Tiếng Việt có dấu, thuật ngữ theo Chương trình GDPT 2018, dấu phẩy thập phân.
- Chạy được khi không có mạng: không tải ảnh, phông chữ hay dữ liệu từ bên ngoài.
- Dùng được bằng chuột, cảm ứng và bàn phím; hiển thị tốt ở bề rộng 390px và khi chiếu máy chiếu.
- Không dùng hộp thoại alert/confirm/prompt; mọi thông báo hiện trong trang.
- Có nút "Đặt lại" và mục "Giới hạn của mô hình".
- Trước khi viết mã, liệt kê công thức, giả thiết và dữ liệu sẽ dùng để tôi duyệt.
- Điều gì không chắc chắn thì hỏi lại hoặc ghi rõ, không tự bịa.
```

## Chủ đề 1. Thí nghiệm ảo

### 1.1. Con lắc đơn (Vật lí 11)

```text
Tôi dạy Vật lí 11. Hãy tạo thí nghiệm ảo "Đo gia tốc trọng trường bằng con lắc đơn".

MỤC TIÊU: học sinh thu thập số liệu, vẽ đồ thị T² theo l và suy ra g.
NỘI DUNG CHUẨN: dùng phương trình θ'' = -(g/l)·sinθ, giải số bằng RK4 để biên độ lớn vẫn đúng.
g: Hà Nội 9,79; Mặt Trăng 1,62; Sao Hoả 3,71 m/s²; "Hành tinh X" 6,20 (ẩn giá trị).
TƯƠNG TÁC: thanh trượt chiều dài 0,2–2,0 m, biên độ 2–60°, khối lượng 50–500 g;
đồng hồ học sinh tự bấm; nút đo tự động 10 dao động có sai số ngẫu nhiên ±0,1 s; nút ghi vào bảng.
Đồ thị T² – l kèm đường thẳng khớp và g tính được.
TỰ KIỂM TRA: l = 1 m, biên độ nhỏ, Hà Nội phải cho T ≈ 2,01 s.
Thêm ba câu hỏi Dự đoán – Quan sát – Giải thích.
```

### 1.2. Mẫu chung

```text
Tôi dạy [môn, lớp]. Hãy tạo thí nghiệm ảo "[tên]".
MỤC TIÊU: học sinh [động từ đo được] từ số liệu tự thu thập.
NỘI DUNG CHUẨN: [công thức, hằng số kèm đơn vị, điều kiện áp dụng].
TƯƠNG TÁC: thay đổi được [biến 1: khoảng giá trị], [biến 2]; đo được [đại lượng] với sai số cỡ [..]%;
ghi vào bảng tối thiểu [n] lần đo; vẽ đồ thị [y] theo [x].
ĐIỀU CẦN TÌM: [đại lượng ẩn]. Chỉ hiện đáp án sau khi học sinh nhập kết quả.
TỰ KIỂM TRA: khi [điều kiện] thì kết quả phải là [giá trị].
```

**Ý tưởng theo môn:** giao thoa khe Young (Vật lí 11); tốc độ phản ứng theo nhiệt độ (Hoá học 10); ảnh hưởng của ánh sáng tới quang hợp (Sinh học 11); gieo xúc xắc và luật số lớn (Toán 10); cân bằng cung – cầu (GD KT&PL 10).

## Chủ đề 2. Mô hình 3D

### 2.1. Hình dạng phân tử (Hoá học 10)

```text
Tôi dạy Hoá học 10. Hãy tạo mô hình 3D xoay được về hình dạng phân tử theo thuyết VSEPR
cho CO2, BF3, SO2, CH4, NH3, H2O, PCl5, SF6.
NỘI DUNG CHUẨN: góc liên kết CO2 180°, BF3 120°, SO2 khoảng 119,5°, CH4 109,5°, NH3 107°,
H2O 104,5°, PCl5 90° và 120°, SF6 90°. Tính toạ độ nguyên tử từ các góc này, không ước lượng.
TƯƠNG TÁC: kéo để xoay, nút phóng to/thu nhỏ, bật/tắt cặp electron riêng, bật/tắt cung đo góc.
Chế độ "Đố em": ẩn thông tin, học sinh chọn hình dạng trong 4 phương án.
KĨ THUẬT: dùng three.js; nếu thiết bị không hỗ trợ WebGL thì hiện thông báo tiếng Việt.
```

### 2.2. Mẫu chung

```text
Tạo mô hình 3D tương tác về [vật thể] cho [môn, lớp].
SỐ ĐO THẬT: [kích thước, góc, khoảng cách kèm đơn vị]. Nếu phải đổi tỉ lệ để dễ nhìn, ghi rõ trên hình.
CÁC PHẦN CẦN GẮN NHÃN: [danh sách]. Bấm vào mỗi phần hiện tên và chức năng dưới 30 từ.
GÓC NHÌN: nút [nhìn từ trên], [nhìn thẳng], [góc giống sách giáo khoa].
```

**Ý tưởng theo môn:** ba đường conic từ mặt nón (Toán 12 chuyên đề); tế bào động vật và thực vật (Sinh học 10); Trái Đất tự quay và các mùa (Địa lí 10); mạng tinh thể NaCl (Hoá học 12).

## Chủ đề 3. Đồ thị động

### 3.1. Khảo sát hàm số bậc ba (Toán 12)

```text
Tôi dạy Toán 12. Hãy tạo đồ thị động của y = ax³ + bx² + cx + d.
MỤC TIÊU: học sinh liên hệ dấu của y' với sự biến thiên và nhận ra điều kiện có cực trị.
TƯƠNG TÁC: thanh trượt a, b, c, d trong [-3; 3], bước 0,1; điểm M kéo được trên đồ thị
với tiếp tuyến và phương trình tiếp tuyến; bật/tắt đồ thị y'.
HIỂN THỊ: cực trị, tâm đối xứng, bảng biến thiên theo quy ước sách giáo khoa Việt Nam.
TRƯỜNG HỢP ĐẶC BIỆT: a = 0; y' có nghiệm kép; y' vô nghiệm.
TỰ KIỂM TRA: y = x³ - 3x + 1 có cực đại (-1; 3) và cực tiểu (1; -1).
```

### 3.2. Mẫu chung

```text
Tạo đồ thị động biểu diễn [đại lượng y] theo [đại lượng x] cho [môn, lớp].
QUY LUẬT: [công thức]. THAM SỐ THAY ĐỔI ĐƯỢC: [tên: khoảng, bước].
Trục có tên và đơn vị, thang đo giữ cố định khi kéo thanh trượt.
So sánh: cho phép ghim một đường làm mốc rồi vẽ đường mới lên trên.
TỰ KIỂM TRA: [một điểm biết trước giá trị].
```

**Ý tưởng theo môn:** tăng trưởng quần thể theo tiềm năng sinh học và theo môi trường có giới hạn (Sinh học 12); lãi kép (Toán, GD KT&PL); đường đẳng nhiệt (Vật lí 12); tháp dân số theo năm (Địa lí).

## Chủ đề 4. Sơ đồ tư duy

### 4.1. Ôn tập chương

```text
Hãy tạo sơ đồ tư duy tương tác về "[tên bài/chương]" cho học sinh lớp [..].
CHỈ dùng nội dung trong dàn ý dưới đây, không thêm ý mới. Nếu thấy thiếu hoặc mâu thuẫn, liệt kê riêng cho tôi.
TƯƠNG TÁC: bấm để thu/mở nhánh; bấm nút lá hiện giải thích ngắn; ô tìm kiếm;
chế độ tự kiểm tra che chữ các nút lá, bấm để lộ và đếm số ý đã nhớ.
DÀN Ý:
[dán dàn ý]
```

### 4.2. Bản khuyết để học sinh tự hoàn thiện

```text
Từ sơ đồ trên, tạo thêm chế độ "Điền khuyết": giữ các nhánh chính, để trống khoảng 40% nút lá
thành ô nhập. Không chấm đúng/sai tự động; có nút "So với bản của giáo viên" đặt hai bản cạnh nhau.
```

## Chủ đề 5. Dòng thời gian

```text
Hãy tạo dòng thời gian tương tác "[chủ đề]" cho Lịch sử lớp [..].
CHỈ dùng các sự kiện trong bảng, giữ nguyên ngày tháng và cách diễn đạt.
Khoảng cách trên trục tỉ lệ đúng với thời gian thực; nhãn không chồng nhau.
TƯƠNG TÁC: lọc theo loại sự kiện; bấm hiện thẻ chi tiết; nút Trước/Sau;
trò chơi sắp xếp 5 sự kiện ngẫu nhiên theo thứ tự.
Trên điện thoại chuyển sang dạng dọc.
BẢNG SỰ KIỆN (ngày | tên | loại | ý nghĩa):
[dán bảng]
```

**Ý tưởng theo môn:** cuộc đời và sáng tác của Nguyễn Du (Ngữ văn); lịch sử bảng tuần hoàn (Hoá học); các mô hình nguyên tử (Vật lí, Hoá học); lịch sử máy tính (Tin học).

## Chủ đề 6. Bản đồ tương tác

```text
Hãy tạo bản đồ tương tác "[chủ đề]" cho Địa lí lớp [..], vẽ bằng SVG từ dữ liệu trong trang,
không tải bản đồ nền từ Internet.
BẮT BUỘC:
- Luôn hiển thị quần đảo Hoàng Sa (Đà Nẵng) và quần đảo Trường Sa (Khánh Hòa) của Việt Nam, có nhãn, ở mọi chế độ.
- Biển ghi là "Biển Đông". Không vẽ bất kì đường yêu sách nào trên biển.
- Dùng 34 đơn vị hành chính cấp tỉnh có hiệu lực từ 1/7/2025.
DỮ LIỆU (tên | loại | vĩ độ, kinh độ | mô tả):
[dán bảng]
TƯƠNG TÁC: lọc theo loại, phóng to, bấm vào điểm hiện thẻ thông tin, danh sách bên cạnh liên kết với bản đồ.
HIỂN THỊ: chú giải, nguồn số liệu và năm.
Ranh giới tỉnh: dùng dữ liệu tôi đính kèm, không tự vẽ theo trí nhớ.
```

Mẹo: đính kèm [file dữ liệu ranh giới 34 tỉnh, thành phố](../05-bai-tap/du-lieu/vn-34-tinh.js) vào cuộc trò chuyện.

## Prompt kiểm định và cải tiến

### Tự phản biện

```text
Đóng vai giáo viên [môn] khó tính. Kiểm tra trang vừa tạo và lập bảng:
(1) công thức hoặc sự kiện có thể sai, (2) đơn vị, (3) trường hợp biên, (4) chỗ lời văn mâu thuẫn với hình,
(5) quan niệm sai mà học sinh có thể rút ra. Chưa sửa vội; chờ tôi chọn mục cần sửa.
```

Claude tự phản biện giúp tìm thêm lỗi nhưng không thay được bước tính tay của giáo viên.

### Bộ ca kiểm thử

```text
Tính tay từng bước ba trường hợp sau rồi so với giá trị trang hiển thị: [trường hợp 1], [2], [3 – giá trị biên].
Lập bảng: tính tay | trang hiển thị | sai lệch.
```

### Phiếu học tập đi kèm

```text
Từ mô phỏng này, soạn phiếu học tập một trang A4 cho học sinh lớp [..], 15 phút, theo Dự đoán – Quan sát – Giải thích:
2 câu dự đoán, bảng số liệu trống, 2 câu giải thích, 1 câu vận dụng. Kèm đáp án riêng cho giáo viên.
```

### Phân hoá

```text
Tạo ba mức nhiệm vụ trên cùng mô phỏng: cơ bản (có hướng dẫn từng bước), chuẩn, nâng cao (tự thiết kế phép đo).
Học sinh tự chọn mức; không gắn nhãn giỏi hay yếu.
```

## Khối nâng cấp

Dùng ở giai đoạn 2, sau khi khung cơ bản đã đúng. Gửi tiếp trong cùng cuộc trò chuyện.

```text
Nâng cấp trang này, giữ nguyên nội dung đã đúng.
- Kéo thả phải làm được bằng chuột, bằng chạm, và bằng bấm chọn thẻ rồi bấm vào chỗ.
- Chỉ dùng bàn phím (Tab, Enter, mũi tên) vẫn làm được mọi việc; thấy rõ đang đứng ở đâu.
- Nút "Nghe" đọc tiếng Việt bằng giọng của trình duyệt. Máy không có giọng Việt thì hiện dòng báo, không im lặng.
- Nút Trước, Phát, Sau, Nghe là biểu tượng SVG vẽ trong trang, không dùng chữ. Mỗi nút vẫn có aria-label và hiện tên khi rê chuột.
- Phản hồi đúng, sai bằng chữ kèm gợi ý, không chỉ bằng màu.
- Mỗi ảnh có chữ thay thế tả điều nhìn thấy. Chuyển động có nút tạm dừng.
```

### Xoá nhãn, kéo thả

```text
Thêm nút "Xoá hết nhãn". Bấm vào thì mọi tên trên hình thành thẻ xáo trộn trong khay.
Học sinh kéo thẻ về đúng chỗ. Đúng thì giữ lại. Sai thì trả về khay và gợi ý, chưa nói đáp án.
Đếm số lần đúng ngay. Có nút Chơi lại và Xem đáp án.
```

### Ảnh thật

```text
Mỗi mục có một ảnh, để src="ANH_ten" (ví dụ ANH_hue). Không dùng địa chỉ ảnh từ web, không tự vẽ ảnh thay thế.
Dưới ảnh ghi tên tác giả và giấy phép. Alt tả điều nhìn thấy.
```

Tải file về, mở [công cụ chèn ảnh](../05-bai-tap/mau-thiet-lap/chen-anh.html) rồi chọn ảnh. Nguồn ảnh nên dùng: [Wikimedia Commons](https://commons.wikimedia.org/), ảnh thầy cô tự chụp. Có sẵn [18 ảnh đã ghi nguồn](../hinh/tu-lieu/NGUON-ANH.html).

### Giọng đọc

```text
Thêm nút "Nghe" ở mỗi mục và nút "Bật giọng đọc" cho cả trang, dùng speechSynthesis, giọng vi-VN.
Nếu máy không có giọng tiếng Việt, hiện dòng "Máy này chưa có giọng đọc tiếng Việt". Có nút dừng.
```

Giọng đọc có sẵn hay không tuỳ máy và trình duyệt, nên phải thử trên chính máy học sinh sẽ dùng.

### Kiểm tra tiếp cận

```text
Hãy rà trang này cho học sinh khuyết tật: chỉ dùng bàn phím; nhìn kém, phóng chữ 200%; không phân biệt được màu; dùng trình đọc màn hình.
Liệt kê chỗ chưa dùng được, xếp theo mức cản trở, rồi chờ tôi chọn cái cần sửa.
```
