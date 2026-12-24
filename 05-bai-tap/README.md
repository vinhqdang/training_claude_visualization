# Bài tập

> **Lưu ý:** Nội dung chỉ mang tính minh hoạ (demo) và có thể chưa hoàn toàn chính xác. Kiến thức Vật lí, Hoá học, Sinh học, Lịch sử, Địa lí… trong tài liệu có thể có sai sót. Thầy cô cần đối chiếu công thức, số liệu và sự kiện với sách giáo khoa hoặc nguồn chính thức trước khi dùng trên lớp.

Mỗi bài có **hai giai đoạn**:

- **Giai đoạn 1, khung cơ bản:** nội dung đúng, trang chạy được. Ai cũng cần xong phần này.
- **Giai đoạn 2, nâng cấp:** học sinh kéo, thả, thử, dự đoán; có ảnh thật; học sinh khuyết tật cũng dùng được.

Đừng gộp hai giai đoạn vào một prompt. Sai ở khung cơ bản mà đã thêm hiệu ứng thì rất khó tìm lỗi.

Cả hai đều đi theo bốn bước:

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
| Xong giai đoạn 1 sớm | Sang giai đoạn 2, hoặc thay bằng nội dung môn mình |
| Hết giờ mà giai đoạn 2 chưa xong | Lưu trang và prompt, làm tiếp ở nhà. Khi chữa bài sẽ xem bản hoàn chỉnh |

---

## Bài 0. Thiết lập Claude một lần: học liệu có logo trường

**Mọi môn, mẫu Toán 11 · thực hành 7 phút**

### Bài toán 0

#### Giai đoạn 1: khung cơ bản

Mỗi lần mở chat mới, thầy cô phải gõ lại: tôi dạy lớp nào, dùng kí hiệu gì, trình bày ra sao. Sản phẩm mỗi người một kiểu, không có logo trường. Hãy thiết lập một lần để từ nay Claude tự biết.

- Một project cho lớp đang dạy, có chỉ dẫn và ngữ cảnh lớp
- Chat mới trong project trả lời đúng về lớp mà không cần nhắc
- Một trang học liệu ngắn, có chừa chỗ cho logo

#### Giai đoạn 2: logo và cách làm chung

Trang đã chạy nhưng chưa ai biết là của trường nào, và tuần sau thầy cô lại phải dặn từ đầu về bố cục. Hãy đóng dấu trường và đóng gói cách làm.

- Logo trường nằm trong file, mất mạng vẫn hiện
- Trang dùng được khi cất chuột, chỉ dùng phím Tab và Enter
- Một skill hoặc một đoạn chỉ dẫn để lần sau không phải nhắc

### Hướng làm bài 0

**Giai đoạn 1**

1. Tạo project, dán [chỉ dẫn mẫu](mau-thiet-lap/chi-dan-project.md) và sửa phần trong ngoặc vuông.
2. Điền [ngữ cảnh lớp học](mau-thiet-lap/ngu-canh-lop-hoc.md), thêm vào project. Không ghi thông tin riêng của học sinh.
3. Mở chat mới trong project, yêu cầu một trang ngắn, chừa chỗ `LOGO_TRUONG` ở đầu trang.

**Giai đoạn 2**

1. Mở [công cụ chèn logo](mau-thiet-lap/chen-logo.html), chọn file và [logo mẫu](mau-thiet-lap/logo-mau.svg) hoặc logo trường.
2. Cất chuột, bấm Tab đi hết trang. Chỗ nào không tới được thì nhờ Claude sửa.
3. Tải [skill mẫu](mau-thiet-lap/hoc-lieu-truong.zip), thay logo rồi cài.

### Thực hành bài 0 (7 phút)

**Giai đoạn 1, khoảng 5 phút.** Chạy đúng rồi mới sang giai đoạn 2:

- [ ] Hỏi "Bạn biết gì về lớp tôi dạy?" thì Claude trả lời đúng
- [ ] Trang dùng đúng kí hiệu và cách trình bày đã dặn, dù prompt không nhắc lại

**Giai đoạn 2, khoảng 2 phút.** Gửi được yêu cầu nâng cấp là đạt; phần còn lại làm tiếp ở nhà:

- [ ] Ngắt mạng rồi mở lại file, logo vẫn hiện
- [ ] Logo giống hệt bản gốc, không bị vẽ lại

| Nếu gặp | Thử |
|---|---|
| Claude không biết gì về lớp | Kiểm tra: chat đang nằm trong project chưa, file đã thêm vào project chưa. |
| Logo thành ô ảnh vỡ | Nhắn: "Giữ nguyên src=LOGO_TRUONG, không dùng đường dẫn Internet", rồi dùng công cụ chèn logo. |

**Môn khác:** đổi môn, lớp và kí hiệu trong hai file mẫu.

### Lời giải bài 0

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm giai đoạn 1](../06-loi-giai/bai-0-cap-so-cong-co-logo.html).

**Câu hỏi thảo luận khi chữa bài:** Thông tin nào nên để ở chỉ dẫn chung, thông tin nào để trong project, thông tin nào không được đưa vào đâu cả?

---

## Bài 1. Thí nghiệm ảo: chuẩn độ acid – base

**Hoá học 11 · thực hành 10 phút**

### Bài toán 1

#### Giai đoạn 1: khung cơ bản

Phòng thí nghiệm chỉ đủ dụng cụ cho 4 nhóm. Thầy cô cần một thí nghiệm ảo để cả lớp tập chuẩn độ trước: 10,0 mL dung dịch HCl **chưa biết nồng độ**, burette chứa NaOH 0,100 M. Học sinh phải tự nhỏ dung dịch, đọc thể tích, tính ra nồng độ HCl.

- Nhỏ được từng lượng 1 mL, 0,1 mL và 1 giọt (0,05 mL)
- Chỉ thị đổi màu ở điểm cuối
- Nồng độ HCl bị ẩn; học sinh nhập kết quả thì mới biết đúng hay sai

#### Giai đoạn 2: phân tử phản ứng với nhau

Học sinh cân bằng được 2H₂ + O₂ → 2H₂O nhưng không hình dung điều gì xảy ra. Hãy cho các em nhìn vào trong bình: phân tử va chạm, liên kết cũ đứt, liên kết mới hình thành.

- Học sinh tự thả phân tử vào bình, chọn số lượng
- Xem chậm được từng bước: va chạm, đứt liên kết, tạo liên kết mới
- Bảng đếm nguyên tử trước và sau; chỉ ra chất dư

### Hướng làm bài 1

**Giai đoạn 1**

1. Viết ra giấy phần nội dung chuẩn: phản ứng, thể tích, nồng độ NaOH, khoảng ẩn 0,080 – 0,150 M, khoảng pH đổi màu của chỉ thị.
2. Xin Claude nêu kế hoạch trước khi viết mã. Đọc kĩ cách tính pH: phải dùng [H⁺] − [OH⁻] = Δ cùng với Kw và có tính thể tích tăng thêm.
3. Cho tạo bản đầu, chạy thử một lần chuẩn độ từ đầu đến cuối.
4. Kiểm tra bằng số biết trước, rồi mới thêm bảng ghi ba lần đo.

**Giai đoạn 2**

1. Viết trước hệ số và số nguyên tử mỗi vế, đưa vào prompt như dữ liệu, đừng để Claude tự nhớ.
2. Bắt đầu với một phản ứng 2H₂ + O₂. Chạy đúng rồi mới thêm N₂ + 3H₂, CH₄ + 2O₂ hoặc H⁺ + OH⁻.
3. Dặn: "Nguyên tử không tự sinh ra hay mất đi. Mỗi lần phản ứng, đếm lại từng nguyên tố và báo lỗi nếu lệch."
4. Thêm một thử thách có chất dư để học sinh dự đoán trước khi bấm chạy.

### Thực hành bài 1 (10 phút)

**Giai đoạn 1, khoảng 6 phút.** Chạy đúng rồi mới sang giai đoạn 2:

- [ ] HCl 0,100 M có pH ban đầu 1,00
- [ ] Thêm đúng 10,0 mL NaOH 0,100 M vào HCl 0,100 M thì pH = 7,00 (25 °C)
- [ ] Trang không để lộ nồng độ thật trước khi học sinh nhập kết quả

**Giai đoạn 2, khoảng 4 phút.** Gửi được yêu cầu nâng cấp là đạt; phần còn lại làm tiếp ở nhà:

- [ ] 4 H₂ và 3 O₂ cho 4 H₂O, dư 1 O₂
- [ ] Số nguyên tử mỗi nguyên tố trước và sau bằng nhau
- [ ] Trang ghi rõ: cơ chế thật có nhiều bước, hình không đúng tỉ lệ

| Nếu gặp | Thử |
|---|---|
| Không kiểm tra được pH vì nồng độ bị ẩn | Nhắn: "Thêm chế độ giáo viên cho phép đặt nồng độ HCl để tôi kiểm tra." |
| pH ra vô cực hoặc NaN | Nhắn: "Giải phương trình bậc hai với Kw = 10⁻¹⁴, không chia cho Δ." |

**Môn khác:** chọn một thí nghiệm có một đại lượng cần tìm, ví dụ tiêu cự thấu kính, tốc độ quang hợp, xác suất của đồng xu lệch.

### Lời giải bài 1

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm giai đoạn 1](../06-loi-giai/bai-1-chuan-do-axit-bazo.html), [sản phẩm giai đoạn 2](../06-loi-giai/bai-1-nang-cap-phan-ung-phan-tu.html).

**Câu hỏi thảo luận khi chữa bài:** Kĩ năng nào của chuẩn độ mà mô phỏng này không rèn được?

---

## Bài 2. Mô hình 3D: hình chóp và thiết diện

**Toán 11 · thực hành 9 phút**

### Bài toán 2

#### Giai đoạn 1: khung cơ bản

Học sinh lớp 11 khó hình dung cạnh khuất và thiết diện. Cần một hình chóp S.ABCD đáy vuông xoay được, có mặt phẳng song song với đáy cắt cạnh SA tại M.

- Kéo để xoay; các đỉnh có nhãn
- Cạnh khuất vẽ nét đứt và tự cập nhật khi xoay
- Thay đổi được tỉ số k = SM/SA; thiết diện được tô màu

#### Giai đoạn 2: cắt rời khối chóp

Cắt ở giữa chiều cao có chia đôi thể tích không? Nhiều học sinh trả lời "có". Hãy để các em tự cắt khối chóp, nhấc phần trên ra và so sánh hai phần.

- Kéo mặt phẳng cắt ngay trên hình, bấm Cắt thì phần trên tách ra
- Xoá hết nhãn để học sinh kéo C, D, M, N, P, Q vào đúng đỉnh
- Thử thách: đặt mặt cắt sao cho hai phần có thể tích bằng nhau

### Hướng làm bài 2

**Giai đoạn 1**

1. Đặt kí hiệu: cạnh đáy a, chiều cao h, tỉ số k. Tự tính trước cạnh, diện tích thiết diện và thể tích theo k.
2. Nêu quy tắc cạnh khuất cho Claude: một cạnh khuất khi cả hai mặt chứa nó đều quay lưng về người xem.
3. Ghi rõ "không dùng thư viện ngoài, tự chiếu 3D lên canvas" để trang chạy được khi mất mạng.
4. Tạo bản đầu, xoay đủ một vòng để xem nét đứt, rồi mới thêm thiết diện.

**Giai đoạn 2**

1. Tự tính trước: thể tích chóp nhỏ bằng k³ lần chóp lớn. Hai phần bằng nhau khi k³ = 0,5.
2. Yêu cầu hai cột thể tích đổi theo k để học sinh thấy k³ chứ không chỉ đọc công thức.
3. Nói rõ cách kéo thả phải dùng được cả bằng chạm và bằng bàn phím.
4. Hỏi dự đoán trước, rồi mới cho cắt.

### Thực hành bài 2 (9 phút)

**Giai đoạn 1, khoảng 5 phút.** Chạy đúng rồi mới sang giai đoạn 2:

- [ ] a = 4, h = 6, k = 0,5: diện tích thiết diện bằng 4
- [ ] Cùng số liệu đó: thể tích khối chóp lớn 32, khối chóp nhỏ 4
- [ ] Xoay một vòng, nét đứt luôn nằm ở phía sau

**Giai đoạn 2, khoảng 4 phút.** Gửi được yêu cầu nâng cấp là đạt; phần còn lại làm tiếp ở nhà:

- [ ] k = 0,5: chóp nhỏ chiếm 1/8 thể tích
- [ ] Hai phần bằng nhau khi k ≈ 0,794
- [ ] Thả sai nhãn thì có gợi ý bằng chữ, không chỉ đổi màu

| Nếu gặp | Thử |
|---|---|
| Nét đứt sai khi xoay | Nhắn lại quy tắc ở bước 2 và nói: "Tính lại cạnh khuất ở mỗi lần vẽ, không gán cố định theo tên cạnh." |
| Hình méo hoặc quá dẹt | Nhắn: "Dùng phép chiếu song song, thêm nút Đặt lại góc nhìn." |

**Môn khác:** mô hình tế bào, mạng tinh thể NaCl, Trái Đất và các mùa. Nhớ đưa số đo thật.

### Lời giải bài 2

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm giai đoạn 1](../06-loi-giai/bai-2-hinh-chop-thiet-dien.html), [sản phẩm giai đoạn 2](../06-loi-giai/bai-2-nang-cap-cat-khoi-chop.html).

**Câu hỏi thảo luận khi chữa bài:** Cho học sinh xoay hình ngay từ đầu, hay yêu cầu vẽ ra giấy trước?

---

## Bài 3. Đồ thị động: dao động điều hoà

**Vật lí 11 · thực hành 9 phút**

### Bài toán 3

#### Giai đoạn 1: khung cơ bản

Học sinh thuộc công thức x = A cos(ωt + φ) nhưng không nối được công thức với chuyển động tròn và đồ thị. Cần một trang cho thấy cả ba cùng lúc.

- Thanh trượt cho biên độ A, chu kì T, pha ban đầu φ
- Vòng tròn có vectơ quay chạy đồng bộ với đồ thị x – t
- Có nút phát, tạm dừng; trục có tên và đơn vị

#### Giai đoạn 2: từ lò xo thật đến đồ thị

Đồ thị ở giai đoạn 1 chỉ có thanh trượt. Hãy để học sinh kéo một vật gắn lò xo, thả tay, và thấy chính chuyển động đó vẽ ra đồ thị.

- Kéo vật rồi thả; đồ thị x – t vẽ ra cùng lúc
- Đồ thị bí ẩn: học sinh chỉnh A, T, φ cho trùng
- Nghe được đồ thị: âm cao thấp theo li độ, cho học sinh nhìn kém

### Hướng làm bài 3

**Giai đoạn 1**

1. Chọn khoảng giá trị hợp lí: A 1 – 10 cm, T 0,5 – 4 s, φ từ −π đến π.
2. Tả rõ quy ước: vectơ quay ngược chiều kim đồng hồ, chiếu xuống trục Ox **nằm ngang** vì công thức dùng cos.
3. Tạo bản đầu chỉ có x, kiểm tra xong mới thêm v và a.
4. Dừng ở một thời điểm và so với giá trị tính tay.

**Giai đoạn 2**

1. Cho công thức T = 2π√(m/k) và một bộ số tính tay.
2. Thả không vận tốc đầu thì biên độ bằng độ lệch lúc thả. Ghi điều này vào prompt.
3. Đồ thị bí ẩn nên có ba mức: chỉ A; A và T; cả ba.
4. Âm thanh chỉ phát khi bấm nút và có nút dừng.

### Thực hành bài 3 (9 phút)

**Giai đoạn 1, khoảng 5 phút.** Chạy đúng rồi mới sang giai đoạn 2:

- [ ] A = 5 cm, T = 2 s, φ = 0: tại t = 0,5 s có x = 0
- [ ] Cùng thời điểm đó v ≈ −15,7 cm/s, vật đi theo chiều âm
- [ ] Hình chiếu trên vòng tròn và điểm trên đồ thị luôn cùng giá trị x

**Giai đoạn 2, khoảng 4 phút.** Gửi được yêu cầu nâng cấp là đạt; phần còn lại làm tiếp ở nhà:

- [ ] m = 0,1 kg, k = 10 N/m: T ≈ 0,63 s
- [ ] Kéo xa gấp đôi, chu kì không đổi
- [ ] Không dùng chuột vẫn kéo và thả được vật

| Nếu gặp | Thử |
|---|---|
| Vectơ quay ngược chiều | Nhắn: "Trục y của màn hình hướng xuống. Đổi dấu để vectơ quay ngược chiều kim đồng hồ." |
| Đồ thị nhảy thang khi kéo A | Nhắn: "Giữ cố định trục tung từ −10 đến 10 cm." |

**Môn khác:** tăng trưởng quần thể, cung – cầu, lãi kép, tháp dân số theo năm.

### Lời giải bài 3

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm giai đoạn 1](../06-loi-giai/bai-3-do-thi-dao-dong.html), [sản phẩm giai đoạn 2](../06-loi-giai/bai-3-nang-cap-con-lac-lo-xo.html).

**Câu hỏi thảo luận khi chữa bài:** Hiện cùng lúc x, v, a trên một hệ trục có gây hiểu lầm gì về đơn vị?

---

## Bài 4. Sơ đồ tư duy: cơ chế di truyền phân tử

**Sinh học 12 · thực hành 9 phút**

### Bài toán 4

#### Giai đoạn 1: khung cơ bản

Tiết ôn tập chương di truyền phân tử có quá nhiều khái niệm rời rạc: tái bản, phiên mã, dịch mã, điều hoà, đột biến. Cần một sơ đồ để học sinh tự hệ thống lại rồi tự kiểm tra trí nhớ. Sơ đồ chỉ được chứa nội dung thầy cô đã duyệt.

- 5 – 6 nhánh chính, thu và mở được
- Chế độ tự kiểm tra: che chữ các ý nhỏ, bấm để lộ
- Không có ý nào nằm ngoài dàn ý

#### Giai đoạn 2: tự ghép từ gene đến protein

Sơ đồ ở giai đoạn 1 vẫn là để đọc. Hãy xoá sạch nhãn cho học sinh tự gắn lại, rồi để các em tự ghép mRNA và chuỗi amino acid.

- Nút xoá hết nhãn; kéo thẻ về đúng nhánh
- Học sinh ghép từng nucleotide để tạo mRNA, rồi chọn amino acid
- Đổi một nucleotide và thấy protein thay đổi ra sao

### Hướng làm bài 4

**Giai đoạn 1**

1. Tự viết dàn ý trong 3 phút: gene và mã di truyền, tái bản DNA, phiên mã, dịch mã, điều hoà operon lac, đột biến gene.
2. Dán dàn ý vào prompt, ghi "CHỈ dùng nội dung trong dàn ý; thấy thiếu hoặc mâu thuẫn thì liệt kê riêng cho tôi".
3. Yêu cầu thuật ngữ theo Chương trình GDPT 2018: gene, DNA, RNA, nucleotide, amino acid.
4. Tạo bản đầu, đối chiếu từng nút với dàn ý, xong mới thêm chế độ che chữ.

**Giai đoạn 2**

1. Tự viết một đoạn gene ngắn cùng đáp án: mạch khuôn 3′-TAC CGA AAA GTC ATT-5′.
2. Yêu cầu ghi 5′, 3′ ở mọi mạch, và thả sai thì nói nguyên tắc bổ sung.
3. Bảng mã di truyền chỉ gồm các codon dùng trong bài, thầy cô tự nhập.
4. Đột biến: chỉ cho những trường hợp thầy cô đã kiểm.

### Thực hành bài 4 (9 phút)

**Giai đoạn 1, khoảng 5 phút.** Chạy đúng rồi mới sang giai đoạn 2:

- [ ] Mỗi nút đều tìm thấy trong dàn ý của thầy cô
- [ ] Chiều đúng: mạch khuôn đọc 3′→5′, mRNA tổng hợp 5′→3′; gene lacI nằm ngoài operon lac
- [ ] Thu hết và mở hết, chữ không chồng lên nhau

**Giai đoạn 2, khoảng 4 phút.** Gửi được yêu cầu nâng cấp là đạt; phần còn lại làm tiếp ở nhà:

- [ ] mRNA là 5′-AUG GCU UUU CAG UAA-3′
- [ ] Chuỗi amino acid là Met – Ala – Phe – Gln
- [ ] Thẻ nào cũng thả được bằng bấm hoặc bàn phím

| Nếu gặp | Thử |
|---|---|
| Chữ chồng lên nhau | Nhắn: "Tính lại khoảng cách giữa các nút sau mỗi lần thu/mở; tự xuống dòng ở 24 kí tự." |
| Claude tự thêm ý | Nhắn: "Liệt kê những nút không có trong dàn ý rồi xoá chúng." |

**Môn khác:** ôn một chương sắp kiểm tra, dùng đúng dàn ý thầy cô đang có.

### Lời giải bài 4

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm giai đoạn 1](../06-loi-giai/bai-4-so-do-tu-duy-di-truyen.html), [sản phẩm giai đoạn 2](../06-loi-giai/bai-4-nang-cap-tu-gene-den-protein.html).

**Câu hỏi thảo luận khi chữa bài:** Học sinh học được nhiều hơn khi đọc sơ đồ có sẵn hay khi tự dựng? Thầy cô sẽ giao sơ đồ này ở bước nào của tiết ôn?

---

## Bài 5. Dòng thời gian: chiến dịch Điện Biên Phủ

**Lịch sử 12 · thực hành 9 phút**

### Bài toán 5

#### Giai đoạn 1: khung cơ bản

Học sinh nhớ ngày 7/5/1954 nhưng không nắm diễn biến ba đợt tiến công và bước ngoặt đổi phương châm tác chiến. Cần một dòng thời gian làm rõ hai điều đó.

- Tối thiểu 8 mốc, lấy từ bảng đã đối chiếu sách giáo khoa
- Khoảng cách trên trục đúng tỉ lệ thời gian; ba đợt tiến công có dải màu
- Thẻ chi tiết với nút Trước/Sau

#### Giai đoạn 2: bản đồ chiến dịch theo từng mốc

Dòng thời gian cho biết *khi nào*, chưa cho thấy *ở đâu*. Hãy làm bản đồ Điện Biên Phủ: chọn một mốc là thấy quân ta tiến tới đâu, vùng quân Pháp còn giữ thu hẹp ra sao.

- Mỗi mốc đổi màu cứ điểm, vẽ mũi tiến công và vùng Pháp còn giữ
- Ảnh tư liệu thật, có ghi nguồn
- Xoá hết tên để học sinh kéo thả; có giọng đọc cho từng mốc

### Hướng làm bài 5

**Giai đoạn 1**

1. Lập bảng ngày | sự kiện từ sách giáo khoa. Đây là phần việc của giáo viên, đừng để Claude tự nhớ.
2. Ghi "CHỈ dùng các mốc trong bảng, giữ nguyên ngày".
3. Đưa ngày bắt đầu và kết thúc của ba đợt: 13/3 – 17/3, 30/3 – 26/4, 1/5 – 7/5.
4. Tạo bản đầu, đếm số mốc trên trang rồi so với bảng.

**Giai đoạn 2**

1. Lập bảng mốc | cứ điểm đổi chủ | đơn vị tiến công từ sách và nguồn chính thức. Đây là phần khó nhất và là việc của giáo viên.
2. Đính kèm ảnh chụp bản đồ trong sách để Claude đặt vị trí tương đối. Ghi "sơ đồ, vị trí gần đúng".
3. Với ảnh tư liệu: để chỗ chờ `ANH_ten`, tải ảnh có giấy phép rồi dùng [công cụ chèn ảnh](mau-thiet-lap/chen-anh.html).
4. Làm chạy ba mốc trước, đúng rồi mới thêm đủ mốc.

### Thực hành bài 5 (9 phút)

**Giai đoạn 1, khoảng 5 phút.** Chạy đúng rồi mới sang giai đoạn 2:

- [ ] Số mốc trên trang bằng số mốc trong bảng
- [ ] Tính 13/3/1954 là ngày thứ 1 thì 7/5/1954 là ngày thứ 56
- [ ] Các mốc không cách đều nhau

**Giai đoạn 2, khoảng 4 phút.** Gửi được yêu cầu nâng cấp là đạt; phần còn lại làm tiếp ở nhà:

- [ ] Quân ta làm chủ Him Lam 13/3, Độc Lập 15/3, Bản Kéo 17/3
- [ ] Chiều 7/5, mọi cứ điểm trung tâm đã đổi màu
- [ ] Ảnh nào cũng có nguồn; không có ảnh do máy vẽ giả ảnh tư liệu

| Nếu gặp | Thử |
|---|---|
| Nhãn chồng nhau vào tháng 5/1954 | Nhắn: "Xếp nhãn so le nhiều tầng, hoặc chỉ hiện chấm và mở thẻ khi bấm." |
| Xuất hiện số liệu lạ | Nhắn: "Xoá mọi con số không có trong bảng." |

**Môn khác:** các mô hình nguyên tử, cuộc đời một tác giả, lịch sử máy tính.

### Lời giải bài 5

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm giai đoạn 1](../06-loi-giai/bai-5-dong-thoi-gian-dien-bien-phu.html), [sản phẩm giai đoạn 2](../06-loi-giai/bai-5-nang-cap-ban-do-dien-bien-phu.html).

**Câu hỏi thảo luận khi chữa bài:** Mốc nào Claude tự thêm mà bảng của thầy cô không có? Mốc đó có đúng không?

---

## Bài 6. Bản đồ tương tác: di sản thế giới tại Việt Nam

**Địa lí 12 · thực hành 9 phút**

### Bài toán 6

#### Giai đoạn 1: khung cơ bản

Chuẩn bị chuyên đề du lịch và bảo tồn, cần bản đồ 9 di sản thế giới tại Việt Nam trên nền 34 tỉnh, thành phố. Dữ liệu cho sẵn: [ranh giới tỉnh](du-lieu/vn-34-tinh.js) và [danh sách di sản](du-lieu/di-san.csv).

- Luôn có quần đảo Hoàng Sa và quần đảo Trường Sa của Việt Nam, kèm nhãn
- 9 điểm di sản, bấm hiện thông tin, lọc theo loại
- Có chú giải và ghi thời điểm của dữ liệu

#### Giai đoạn 2: di sản qua ảnh thật

Bản đồ di sản mà không có tấm ảnh nào thì học sinh không nhớ được gì. Hãy đưa ảnh thật vào, rồi cho các em kéo từng ảnh vào đúng chỗ trên bản đồ.

- Mỗi di sản một ảnh thật, có tên tác giả và giấy phép
- Xoá hết nhãn, kéo ảnh vào đúng vị trí, sai thì được gợi ý
- Có giọng đọc và cách chơi không cần chuột

### Hướng làm bài 6

**Giai đoạn 1**

1. Tải hai file dữ liệu, đính kèm vào cuộc trò chuyện mới.
2. Ghi "Vẽ bằng SVG từ dữ liệu đính kèm, không tải bản đồ nền từ Internet, không tự vẽ ranh giới theo trí nhớ".
3. Thêm yêu cầu bắt buộc về Hoàng Sa, Trường Sa, nhãn "Biển Đông" và không vẽ bất kì đường yêu sách nào.
4. Tạo bản đầu, kiểm tra hai quần đảo **trước tiên**, sau đó mới thêm bộ lọc.

**Giai đoạn 2**

1. Tìm ảnh trên Wikimedia Commons, chép tên tác giả và giấy phép của từng ảnh.
2. Dặn Claude để địa chỉ ảnh là `ANH_hue`, `ANH_ha-long`… Artifact chặn ảnh lấy thẳng từ web khác.
3. Tải trang về, mở [công cụ chèn ảnh](mau-thiet-lap/chen-anh.html), chọn các ảnh. Muốn làm nhanh, dùng [bộ ảnh có sẵn](../hinh/tu-lieu/).
4. Dặn gợi ý theo vùng miền trước, đừng hiện đáp án ngay.

### Thực hành bài 6 (9 phút)

**Giai đoạn 1, khoảng 5 phút.** Chạy đúng rồi mới sang giai đoạn 2:

- [ ] Hoàng Sa và Trường Sa có mặt; phóng to rồi thu nhỏ vẫn còn
- [ ] Đủ 9 điểm: 6 văn hoá, 2 thiên nhiên, 1 hỗn hợp
- [ ] Hội An, Mỹ Sơn thuộc Đà Nẵng; Phong Nha – Kẻ Bàng thuộc Quảng Trị

**Giai đoạn 2, khoảng 4 phút.** Gửi được yêu cầu nâng cấp là đạt; phần còn lại làm tiếp ở nhà:

- [ ] Ngắt mạng, chín ảnh vẫn hiện
- [ ] Ảnh đúng di sản: tự mở từng ảnh ra xem
- [ ] Hoàng Sa, Trường Sa vẫn có mặt trong lúc chơi

| Nếu gặp | Thử |
|---|---|
| Khung bản đồ trắng | Nhắn: "Không dùng Leaflet hay Google Maps. Vẽ đa giác SVG từ biến TINH trong file đính kèm." |
| Việt Nam bị lộn ngược hoặc bẹt | Nhắn: "Trục y là −vĩ độ; nhân kinh độ với cos(16°)." |

**Môn khác:** bản đồ hành trình của nhân vật lịch sử, quê hương các tác giả, phân bố khoáng sản.

### Lời giải bài 6

Hết giờ mới mở: [prompt mẫu và cách kiểm tra](../06-loi-giai/README.md), [sản phẩm giai đoạn 1](../06-loi-giai/bai-6-ban-do-di-san.html), [sản phẩm giai đoạn 2](../06-loi-giai/bai-6-nang-cap-di-san-co-anh.html).

**Câu hỏi thảo luận khi chữa bài:** Dữ liệu ở đây tính đến tháng 7/2025. Làm sao biết danh sách còn đúng vào ngày thầy cô dạy?

---

## Bài 7. Tìm sáu lỗi

**Vật lí 10 · thực hành 7 phút**

### Bài toán 7

**Giai đoạn 1: tìm lỗi.** Một đồng nghiệp gửi thầy cô [mô phỏng ném xiên](bai-7-nem-xien-co-loi.html) và định dùng ngày mai. Trang chạy trơn tru nhưng có **sáu lỗi**. Hãy tìm lỗi trước khi học sinh nhìn thấy.

**Giai đoạn 2: sửa.** Viết câu lệnh yêu cầu Claude sửa từng lỗi, rồi thử thêm một điều: cất chuột, học sinh không nhìn được hình có dùng nổi trang này không?

### Hướng làm bài 7

1. **Tính tay:** chọn v₀ = 20 m/s, góc 45°, g = 9,8 m/s². Tính tầm xa, độ cao cực đại rồi so với trang.
2. **Đổi một thứ mỗi lần:** giữ v₀ và góc, chỉ đổi khối lượng.
3. **Dừng ở điểm đặc biệt:** đỉnh quỹ đạo.
4. **Đọc từng chữ:** đơn vị, tên trục, lời giải thích.

### Thực hành bài 7 (7 phút)

Giai đoạn 1 khoảng 5 phút: điền hai cột đầu. Giai đoạn 2 khoảng 2 phút: điền cột cuối.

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

Tại lớp, điền [phiếu kế hoạch dự án](phieu-ke-hoach-du-an.md). Sau đó:

- **Giai đoạn 1, tuần đầu:** khung cơ bản chạy đúng, đồng nghiệp cùng môn đã kiểm.
- **Giai đoạn 2, tuần sau:** nâng cấp ít nhất hai điều: kéo thả, ảnh thật, thử thách hoặc giọng đọc.

Sau hai tuần, nộp:

1. Học liệu dạng file HTML.
2. [Phiếu học tập](phieu-hoc-tap-mau.md) theo Dự đoán – Quan sát – Giải thích.
3. [Phiếu kiểm định](../01-tai-lieu-dao-tao/04-phieu-kiem-dinh.md) do một đồng nghiệp cùng môn kiểm chéo.
4. Ba dòng ghi lại sau khi dạy: điều gì chạy tốt, học sinh vướng ở đâu, lần sau sửa gì.

### Lời giải bài 8

Dự án không có đáp án duy nhất. Xem [dự án mẫu](../06-loi-giai/README.md#bài-8-dự-án-mẫu) để biết mức độ chi tiết cần đạt.
