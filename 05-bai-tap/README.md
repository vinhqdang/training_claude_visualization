# Bài tập

> **Lưu ý:** Nội dung chỉ mang tính minh hoạ (demo) và có thể chưa hoàn toàn chính xác. Kiến thức Vật lí, Hoá học, Sinh học, Lịch sử, Địa lí… trong tài liệu có thể có sai sót. Thầy cô cần đối chiếu công thức, số liệu và sự kiện với sách giáo khoa hoặc nguồn chính thức trước khi dùng trên lớp.

Mọi bài đều đi theo bốn bước:

1. **Bài toán:** tình huống dạy học và yêu cầu sản phẩm.
2. **Hướng làm:** các bước gợi ý, chưa có đáp án.
3. **Thực hành:** thầy cô tự làm theo cặp, tự kiểm tra, tự gỡ khi vướng.
4. **Lời giải:** chỉ mở sau khi hết giờ thực hành.

| Bài | Chủ đề | Bài toán | Thực hành |
|---|---|---|---|
| [0](#bài-0-thiết-lập-claude-một-lần-học-liệu-có-logo-trường) | Thiết lập | Project, ngữ cảnh lớp, logo trường (mọi môn) | 7 phút |
| [1](#bài-1-thí-nghiệm-ảo-chuẩn-độ-acid--base) | Thí nghiệm ảo | Chuẩn độ acid – base (Hoá học 11) | 10 phút |
| [2](#bài-2-mô-hình-3d-hình-chóp-và-thiết-diện) | Mô hình 3D | Hình chóp và thiết diện (Toán 11) | 9 phút |
| [3](#bài-3-đồ-thị-động-dao-động-điều-hoà) | Đồ thị động | Dao động điều hoà (Vật lí 11) | 9 phút |
| [4](#bài-4-sơ-đồ-tư-duy-cơ-chế-di-truyền-phân-tử) | Sơ đồ tư duy | Cơ chế di truyền phân tử (Sinh học 12) | 9 phút |
| [5](#bài-5-dòng-thời-gian-chiến-dịch-điện-biên-phủ) | Dòng thời gian | Chiến dịch Điện Biên Phủ (Lịch sử 12) | 9 phút |
| [6](#bài-6-bản-đồ-tương-tác-di-sản-thế-giới-tại-việt-nam) | Bản đồ tương tác | Di sản thế giới tại Việt Nam (Địa lí 12) | 9 phút |
| [7](#bài-7-tìm-sáu-lỗi) | Kiểm định | Sáu lỗi trong mô phỏng ném xiên (Vật lí 10) | 7 phút |
| [8](#bài-8-dự-án-học-liệu-cho-bài-dạy-của-tôi) | Dự án | Học liệu cho bài dạy của mình | 4 phút + 2 tuần |

Bài 0 dùng cho mọi môn. Bài 1 đến 6 trải đều sáu môn: Hoá học, Toán, Vật lí, Sinh học, Lịch sử, Địa lí. Thầy cô môn khác giữ nguyên yêu cầu và thay nội dung theo gợi ý "Môn khác" ở mỗi bài.

## Cách tự làm việc trong giờ thực hành

Giờ thực hành do thầy cô tự chủ. Mỗi cặp một máy: một người gõ, một người đọc đề và kiểm tra; đổi vai ở bài sau.

| Khi vướng | Làm lần lượt |
|---|---|
| Không biết viết prompt thế nào | Đọc lại mục Hướng làm, ghép vào [khung prompt 6 phần](../01-tai-lieu-dao-tao/02-so-tay-hoc-vien.md#2-khung-prompt-6-phần) |
| Trang lỗi hoặc trắng | Bấm "Try fixing with Claude", hoặc tả: đang thấy gì, cần thấy gì |
| Hết lượt dùng | Chuyển sang máy của bạn cùng cặp |
| Vẫn vướng sau 3 phút | Hỏi cặp bên cạnh, ghi lại câu hỏi để nêu ở phần Lời giải |
| Xong sớm | Làm mục Nâng cao, hoặc thay bằng nội dung môn mình |

---

## Bài 0. Thiết lập Claude một lần: học liệu có logo trường

**Mọi môn, mẫu Toán 11 · thực hành 7 phút**

### Bài toán 0

Mỗi lần mở chat mới, thầy cô phải gõ lại: tôi dạy lớp nào, dùng kí hiệu gì, trình bày ra sao. Sản phẩm mỗi người một kiểu, không có logo trường. Hãy thiết lập một lần để từ nay Claude tự biết.

Sản phẩm cần đạt:

- Một project cho lớp đang dạy, có chỉ dẫn và ngữ cảnh lớp
- Chat mới trong project trả lời đúng về lớp mà không cần nhắc
- Một trang học liệu có logo ở đầu trang

### Hướng làm bài 0

1. Tạo project, dán [chỉ dẫn mẫu](mau-thiet-lap/chi-dan-project.md) và sửa phần trong ngoặc vuông.
2. Điền [ngữ cảnh lớp học](mau-thiet-lap/ngu-canh-lop-hoc.md), thêm vào project. Không ghi thông tin riêng của học sinh.
3. Mở chat mới trong project, yêu cầu một trang ngắn, chừa chỗ `LOGO_TRUONG` ở đầu trang.
4. Tải file HTML về, mở [công cụ chèn logo](mau-thiet-lap/chen-logo.html), chọn file và [logo mẫu](mau-thiet-lap/logo-mau.svg) hoặc logo trường.

### Thực hành bài 0 (7 phút)

Làm theo hướng trên, rồi tự đánh dấu:

- [ ] Hỏi "Bạn biết gì về lớp tôi dạy?" thì Claude trả lời đúng
- [ ] Ngắt mạng rồi mở lại file, logo vẫn hiện
- [ ] Logo giống hệt bản gốc, không bị vẽ lại

| Nếu gặp | Thử |
|---|---|
| Claude không biết gì về lớp | Kiểm tra: chat đang nằm trong project chưa, file đã thêm vào project chưa. |
| Logo thành ô ảnh vỡ | Nhắn: "Giữ nguyên src=LOGO_TRUONG, không dùng đường dẫn Internet", rồi dùng công cụ chèn logo. |

**Nâng cao:** Cài [skill mẫu](mau-thiet-lap/hoc-lieu-truong.zip) để mọi học liệu tự theo chuẩn của trường, kể cả ngoài project.

**Môn khác:** đổi môn, lớp và kí hiệu trong hai file mẫu.

### Lời giải bài 0

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm mẫu](../06-loi-giai/bai-0-cap-so-cong-co-logo.html).

**Câu hỏi thảo luận khi chữa bài:** Thông tin nào nên để ở chỉ dẫn chung, thông tin nào để trong project, thông tin nào không được đưa vào đâu cả?

---

## Bài 1. Thí nghiệm ảo: chuẩn độ acid – base

**Hoá học 11 · thực hành 10 phút**

### Bài toán 1

Phòng thí nghiệm chỉ đủ dụng cụ cho 4 nhóm. Thầy cô cần một thí nghiệm ảo để cả lớp tập chuẩn độ trước: 10,0 mL dung dịch HCl **chưa biết nồng độ**, burette chứa NaOH 0,100 M. Học sinh phải tự nhỏ dung dịch, đọc thể tích, tính ra nồng độ HCl.

Sản phẩm cần đạt:

- Nhỏ được từng lượng 1 mL, 0,1 mL và 1 giọt (0,05 mL)
- Chỉ thị đổi màu ở điểm cuối
- Nồng độ HCl bị ẩn; học sinh nhập kết quả thì mới biết đúng hay sai

### Hướng làm bài 1

1. Viết ra giấy phần nội dung chuẩn: phản ứng, thể tích, nồng độ NaOH, khoảng ẩn 0,080 – 0,150 M, khoảng pH đổi màu của chỉ thị.
2. Xin Claude nêu kế hoạch trước khi viết mã. Đọc kĩ cách tính pH: phải dùng [H⁺] − [OH⁻] = Δ cùng với Kw và có tính thể tích tăng thêm.
3. Cho tạo bản đầu, chạy thử một lần chuẩn độ từ đầu đến cuối.
4. Kiểm tra bằng số biết trước, rồi mới thêm bảng ghi ba lần đo.

### Thực hành bài 1 (10 phút)

Làm theo hướng trên, rồi tự đánh dấu:

- [ ] HCl 0,100 M có pH ban đầu 1,00
- [ ] Thêm đúng 10,0 mL NaOH 0,100 M vào HCl 0,100 M thì pH = 7,00 (25 °C)
- [ ] Trang không để lộ nồng độ thật trước khi học sinh nhập kết quả

| Nếu gặp | Thử |
|---|---|
| Không kiểm tra được pH vì nồng độ bị ẩn | Nhắn: "Thêm chế độ giáo viên cho phép đặt nồng độ HCl để tôi kiểm tra." |
| pH ra vô cực hoặc NaN | Nhắn: "Giải phương trình bậc hai với Kw = 10⁻¹⁴, không chia cho Δ." |

**Nâng cao:** Thêm đường cong pH – V và ba chỉ thị để học sinh lí giải việc chọn chỉ thị.

**Môn khác:** chọn một thí nghiệm có một đại lượng cần tìm, ví dụ tiêu cự thấu kính, tốc độ quang hợp, xác suất của đồng xu lệch.

### Lời giải bài 1

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm mẫu](../06-loi-giai/bai-1-chuan-do-axit-bazo.html).

**Câu hỏi thảo luận khi chữa bài:** Kĩ năng nào của chuẩn độ mà mô phỏng này không rèn được?

---

## Bài 2. Mô hình 3D: hình chóp và thiết diện

**Toán 11 · thực hành 9 phút**

### Bài toán 2

Học sinh lớp 11 khó hình dung cạnh khuất và thiết diện. Cần một hình chóp S.ABCD đáy vuông xoay được, có mặt phẳng song song với đáy cắt cạnh SA tại M.

Sản phẩm cần đạt:

- Kéo để xoay; các đỉnh có nhãn
- Cạnh khuất vẽ nét đứt và tự cập nhật khi xoay
- Thay đổi được tỉ số k = SM/SA; thiết diện được tô màu

### Hướng làm bài 2

1. Đặt kí hiệu: cạnh đáy a, chiều cao h, tỉ số k. Tự tính trước cạnh, diện tích thiết diện và thể tích theo k.
2. Nêu quy tắc cạnh khuất cho Claude: một cạnh khuất khi cả hai mặt chứa nó đều quay lưng về người xem.
3. Ghi rõ "không dùng thư viện ngoài, tự chiếu 3D lên canvas" để trang chạy được khi mất mạng.
4. Tạo bản đầu, xoay đủ một vòng để xem nét đứt, rồi mới thêm thiết diện.

### Thực hành bài 2 (9 phút)

Làm theo hướng trên, rồi tự đánh dấu:

- [ ] a = 4, h = 6, k = 0,5: diện tích thiết diện bằng 4
- [ ] Cùng số liệu đó: thể tích khối chóp lớn 32, khối chóp nhỏ 4
- [ ] Xoay một vòng, nét đứt luôn nằm ở phía sau

| Nếu gặp | Thử |
|---|---|
| Nét đứt sai khi xoay | Nhắn lại quy tắc ở bước 2 và nói: "Tính lại cạnh khuất ở mỗi lần vẽ, không gán cố định theo tên cạnh." |
| Hình méo hoặc quá dẹt | Nhắn: "Dùng phép chiếu song song, thêm nút Đặt lại góc nhìn." |

**Nâng cao:** Hiển thị diện tích, thể tích theo k; thêm lựa chọn SA vuông góc với đáy và nút về góc nhìn giống sách giáo khoa.

**Môn khác:** mô hình tế bào, mạng tinh thể NaCl, Trái Đất và các mùa. Nhớ đưa số đo thật.

### Lời giải bài 2

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm mẫu](../06-loi-giai/bai-2-hinh-chop-thiet-dien.html).

**Câu hỏi thảo luận khi chữa bài:** Cho học sinh xoay hình ngay từ đầu, hay yêu cầu vẽ ra giấy trước?

---

## Bài 3. Đồ thị động: dao động điều hoà

**Vật lí 11 · thực hành 9 phút**

### Bài toán 3

Học sinh thuộc công thức x = A cos(ωt + φ) nhưng không nối được công thức với chuyển động tròn và đồ thị. Cần một trang cho thấy cả ba cùng lúc.

Sản phẩm cần đạt:

- Thanh trượt cho biên độ A, chu kì T, pha ban đầu φ
- Vòng tròn có vectơ quay chạy đồng bộ với đồ thị x – t
- Có nút phát, tạm dừng; trục có tên và đơn vị

### Hướng làm bài 3

1. Chọn khoảng giá trị hợp lí: A 1 – 10 cm, T 0,5 – 4 s, φ từ −π đến π.
2. Tả rõ quy ước: vectơ quay ngược chiều kim đồng hồ, chiếu xuống trục Ox **nằm ngang** vì công thức dùng cos.
3. Tạo bản đầu chỉ có x, kiểm tra xong mới thêm v và a.
4. Dừng ở một thời điểm và so với giá trị tính tay.

### Thực hành bài 3 (9 phút)

Làm theo hướng trên, rồi tự đánh dấu:

- [ ] A = 5 cm, T = 2 s, φ = 0: tại t = 0,5 s có x = 0
- [ ] Cùng thời điểm đó v ≈ −15,7 cm/s, vật đi theo chiều âm
- [ ] Hình chiếu trên vòng tròn và điểm trên đồ thị luôn cùng giá trị x

| Nếu gặp | Thử |
|---|---|
| Vectơ quay ngược chiều | Nhắn: "Trục y của màn hình hướng xuống. Đổi dấu để vectơ quay ngược chiều kim đồng hồ." |
| Đồ thị nhảy thang khi kéo A | Nhắn: "Giữ cố định trục tung từ −10 đến 10 cm." |

**Nâng cao:** Thêm v và a (chuẩn hoá theo biên độ riêng, ghi rõ) cùng một câu hỏi về độ lệch pha.

**Môn khác:** tăng trưởng quần thể, cung – cầu, lãi kép, tháp dân số theo năm.

### Lời giải bài 3

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm mẫu](../06-loi-giai/bai-3-do-thi-dao-dong.html).

**Câu hỏi thảo luận khi chữa bài:** Hiện cùng lúc x, v, a trên một hệ trục có gây hiểu lầm gì về đơn vị?

---

## Bài 4. Sơ đồ tư duy: cơ chế di truyền phân tử

**Sinh học 12 · thực hành 9 phút**

### Bài toán 4

Tiết ôn tập chương di truyền phân tử có quá nhiều khái niệm rời rạc: tái bản, phiên mã, dịch mã, điều hoà, đột biến. Cần một sơ đồ để học sinh tự hệ thống lại rồi tự kiểm tra trí nhớ. Sơ đồ chỉ được chứa nội dung thầy cô đã duyệt.

Sản phẩm cần đạt:

- 5 – 6 nhánh chính, thu và mở được
- Chế độ tự kiểm tra: che chữ các ý nhỏ, bấm để lộ
- Không có ý nào nằm ngoài dàn ý

### Hướng làm bài 4

1. Tự viết dàn ý trong 3 phút: gene và mã di truyền, tái bản DNA, phiên mã, dịch mã, điều hoà operon lac, đột biến gene.
2. Dán dàn ý vào prompt, ghi "CHỈ dùng nội dung trong dàn ý; thấy thiếu hoặc mâu thuẫn thì liệt kê riêng cho tôi".
3. Yêu cầu thuật ngữ theo Chương trình GDPT 2018: gene, DNA, RNA, nucleotide, amino acid.
4. Tạo bản đầu, đối chiếu từng nút với dàn ý, xong mới thêm chế độ che chữ.

### Thực hành bài 4 (9 phút)

Làm theo hướng trên, rồi tự đánh dấu:

- [ ] Mỗi nút đều tìm thấy trong dàn ý của thầy cô
- [ ] Chiều đúng: mạch khuôn đọc 3′→5′, mRNA tổng hợp 5′→3′; gene lacI nằm ngoài operon lac
- [ ] Thu hết và mở hết, chữ không chồng lên nhau

| Nếu gặp | Thử |
|---|---|
| Chữ chồng lên nhau | Nhắn: "Tính lại khoảng cách giữa các nút sau mỗi lần thu/mở; tự xuống dòng ở 24 kí tự." |
| Claude tự thêm ý | Nhắn: "Liệt kê những nút không có trong dàn ý rồi xoá chúng." |

**Nâng cao:** Thêm ô tìm kiếm tự mở nhánh có từ khoá, hoặc bản khuyết 40% số nút cho học sinh điền.

**Môn khác:** ôn một chương sắp kiểm tra, dùng đúng dàn ý thầy cô đang có.

### Lời giải bài 4

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm mẫu](../06-loi-giai/bai-4-so-do-tu-duy-di-truyen.html).

**Câu hỏi thảo luận khi chữa bài:** Học sinh học được nhiều hơn khi đọc sơ đồ có sẵn hay khi tự dựng? Thầy cô sẽ giao sơ đồ này ở bước nào của tiết ôn?

---

## Bài 5. Dòng thời gian: chiến dịch Điện Biên Phủ

**Lịch sử 12 · thực hành 9 phút**

### Bài toán 5

Học sinh nhớ ngày 7/5/1954 nhưng không nắm diễn biến ba đợt tiến công và bước ngoặt đổi phương châm tác chiến. Cần một dòng thời gian làm rõ hai điều đó.

Sản phẩm cần đạt:

- Tối thiểu 8 mốc, lấy từ bảng đã đối chiếu sách giáo khoa
- Khoảng cách trên trục đúng tỉ lệ thời gian; ba đợt tiến công có dải màu
- Thẻ chi tiết với nút Trước/Sau

### Hướng làm bài 5

1. Lập bảng ngày | sự kiện từ sách giáo khoa. Đây là phần việc của giáo viên, đừng để Claude tự nhớ.
2. Ghi "CHỈ dùng các mốc trong bảng, giữ nguyên ngày".
3. Đưa ngày bắt đầu và kết thúc của ba đợt: 13/3 – 17/3, 30/3 – 26/4, 1/5 – 7/5.
4. Tạo bản đầu, đếm số mốc trên trang rồi so với bảng.

### Thực hành bài 5 (9 phút)

Làm theo hướng trên, rồi tự đánh dấu:

- [ ] Số mốc trên trang bằng số mốc trong bảng
- [ ] Tính 13/3/1954 là ngày thứ 1 thì 7/5/1954 là ngày thứ 56
- [ ] Các mốc không cách đều nhau

| Nếu gặp | Thử |
|---|---|
| Nhãn chồng nhau vào tháng 5/1954 | Nhắn: "Xếp nhãn so le nhiều tầng, hoặc chỉ hiện chấm và mở thẻ khi bấm." |
| Xuất hiện số liệu lạ | Nhắn: "Xoá mọi con số không có trong bảng." |

**Nâng cao:** Thêm nút tự chạy, chỉ báo "Ngày thứ n/56" và bốn câu hỏi nhanh.

**Môn khác:** các mô hình nguyên tử, cuộc đời một tác giả, lịch sử máy tính.

### Lời giải bài 5

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm mẫu](../06-loi-giai/bai-5-dong-thoi-gian-dien-bien-phu.html).

**Câu hỏi thảo luận khi chữa bài:** Mốc nào Claude tự thêm mà bảng của thầy cô không có? Mốc đó có đúng không?

---

## Bài 6. Bản đồ tương tác: di sản thế giới tại Việt Nam

**Địa lí 12 · thực hành 9 phút**

### Bài toán 6

Chuẩn bị chuyên đề du lịch và bảo tồn, cần bản đồ 9 di sản thế giới tại Việt Nam trên nền 34 tỉnh, thành phố. Dữ liệu cho sẵn: [ranh giới tỉnh](du-lieu/vn-34-tinh.js) và [danh sách di sản](du-lieu/di-san.csv).

Sản phẩm cần đạt:

- Luôn có quần đảo Hoàng Sa và quần đảo Trường Sa của Việt Nam, kèm nhãn
- 9 điểm di sản, bấm hiện thông tin, lọc theo loại
- Có chú giải và ghi thời điểm của dữ liệu

### Hướng làm bài 6

1. Tải hai file dữ liệu, đính kèm vào cuộc trò chuyện mới.
2. Ghi "Vẽ bằng SVG từ dữ liệu đính kèm, không tải bản đồ nền từ Internet, không tự vẽ ranh giới theo trí nhớ".
3. Thêm yêu cầu bắt buộc về Hoàng Sa, Trường Sa, nhãn "Biển Đông" và không vẽ bất kì đường yêu sách nào.
4. Tạo bản đầu, kiểm tra hai quần đảo **trước tiên**, sau đó mới thêm bộ lọc.

### Thực hành bài 6 (9 phút)

Làm theo hướng trên, rồi tự đánh dấu:

- [ ] Hoàng Sa và Trường Sa có mặt; phóng to rồi thu nhỏ vẫn còn
- [ ] Đủ 9 điểm: 6 văn hoá, 2 thiên nhiên, 1 hỗn hợp
- [ ] Hội An, Mỹ Sơn thuộc Đà Nẵng; Phong Nha – Kẻ Bàng thuộc Quảng Trị

| Nếu gặp | Thử |
|---|---|
| Khung bản đồ trắng | Nhắn: "Không dùng Leaflet hay Google Maps. Vẽ đa giác SVG từ biến TINH trong file đính kèm." |
| Việt Nam bị lộn ngược hoặc bẹt | Nhắn: "Trục y là −vĩ độ; nhân kinh độ với cos(16°)." |

**Nâng cao:** Thanh trượt theo năm ghi danh; nút phóng vào miền Bắc và miền Trung; một câu hỏi về phân bố không gian.

**Môn khác:** bản đồ hành trình của nhân vật lịch sử, quê hương các tác giả, phân bố khoáng sản.

### Lời giải bài 6

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm mẫu](../06-loi-giai/bai-6-ban-do-di-san.html).

**Câu hỏi thảo luận khi chữa bài:** Dữ liệu ở đây tính đến tháng 7/2025. Làm sao biết danh sách còn đúng vào ngày thầy cô dạy?

---

## Bài 7. Tìm sáu lỗi

**Vật lí 10 · thực hành 7 phút**

### Bài toán 7

Một đồng nghiệp gửi thầy cô [mô phỏng ném xiên](bai-7-nem-xien-co-loi.html) và định dùng ngày mai. Trang chạy trơn tru nhưng có **sáu lỗi**. Hãy tìm lỗi trước khi học sinh nhìn thấy.

### Hướng làm bài 7

1. **Tính tay:** chọn v₀ = 20 m/s, góc 45°, g = 9,8 m/s². Tính tầm xa, độ cao cực đại rồi so với trang.
2. **Đổi một thứ mỗi lần:** giữ v₀ và góc, chỉ đổi khối lượng.
3. **Dừng ở điểm đặc biệt:** đỉnh quỹ đạo.
4. **Đọc từng chữ:** đơn vị, tên trục, lời giải thích.

### Thực hành bài 7 (7 phút)

| # | Lỗi | Phát hiện bằng cách nào | Câu lệnh yêu cầu sửa |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |

Tìm được bốn lỗi là tốt. Giáo viên môn khác nên ghép với một giáo viên Vật lí: người có chuyên môn tính, người không chuyên hỏi "vì sao chỗ này lại thế?".

### Lời giải bài 7

Hết giờ mới mở: [bảng sáu lỗi](../06-loi-giai/README.md#bài-7-sáu-lỗi-trong-mô-phỏng-ném-xiên), [bản đã sửa](../06-loi-giai/bai-7-nem-xien-da-sua.html).

---

## Bài 8. Dự án: học liệu cho bài dạy của tôi

**Mọi môn · 4 phút tại lớp, hoàn thiện trong hai tuần**

### Bài toán 8

Chọn một bài thầy cô dạy trong tháng này mà học sinh thường vướng. Làm một học liệu thuộc sáu chủ đề để gỡ đúng chỗ vướng đó.

### Hướng làm bài 8

1. Bắt đầu từ chỗ vướng của học sinh, sau đó mới chọn chủ đề.
2. Viết trước con số hoặc sự kiện dùng để kiểm tra.
3. Quyết định học sinh sẽ dự đoán điều gì trước khi chạm vào học liệu.
4. Nghĩ sẵn phương án khi mất mạng hoặc thiếu thiết bị.

### Thực hành bài 8

Tại lớp, điền [phiếu kế hoạch dự án](phieu-ke-hoach-du-an.md). Sau hai tuần, nộp:

1. Học liệu dạng file HTML.
2. [Phiếu học tập](phieu-hoc-tap-mau.md) theo Dự đoán – Quan sát – Giải thích.
3. [Phiếu kiểm định](../01-tai-lieu-dao-tao/04-phieu-kiem-dinh.md) do một đồng nghiệp cùng môn kiểm chéo.
4. Ba dòng ghi lại sau khi dạy: điều gì chạy tốt, học sinh vướng ở đâu, lần sau sửa gì.

### Lời giải bài 8

Dự án không có đáp án duy nhất. Xem [dự án mẫu](../06-loi-giai/README.md#bài-8-dự-án-mẫu) để biết mức độ chi tiết cần đạt.
