# Lời giải

> Chỉ mở sau khi hết giờ thực hành của từng bài. Đề bài ở [đây](../05-bai-tap/README.md).

> **Lưu ý:** Nội dung chỉ mang tính minh hoạ (demo) và có thể chưa hoàn toàn chính xác. Kiến thức Vật lí, Hoá học, Sinh học, Lịch sử, Địa lí… trong tài liệu có thể có sai sót. Thầy cô cần đối chiếu công thức, số liệu và sự kiện với sách giáo khoa hoặc nguồn chính thức trước khi dùng trên lớp.

Mỗi bài có một prompt mẫu, một sản phẩm chạy được và ghi chú kiểm định. Sản phẩm của thầy cô không cần giống bản mẫu: cùng một prompt, Claude cho kết quả khác nhau ở mỗi lần chạy. Hãy so bằng phần **Kiểm tra**, không so bằng giao diện.

| Bài | Chủ đề | Giai đoạn 1: khung cơ bản | Giai đoạn 2: nâng cấp |
|---|---|---|---|
| 0 | Thiết lập | [Cấp số cộng, có logo ở đầu trang](bai-0-cap-so-cong-co-logo.html) | [Công cụ chèn logo](../05-bai-tap/mau-thiet-lap/chen-logo.html) |
| 1 | Thí nghiệm ảo | [Chuẩn độ acid – base](bai-1-chuan-do-axit-bazo.html) | [Phản ứng ở cấp phân tử](bai-1-nang-cap-phan-ung-phan-tu.html) |
| 2 | Mô hình 3D | [Hình chóp và thiết diện](bai-2-hinh-chop-thiet-dien.html) | [Cắt khối chóp](bai-2-nang-cap-cat-khoi-chop.html) |
| 3 | Đồ thị động | [Dao động điều hoà](bai-3-do-thi-dao-dong.html) | [Từ lò xo đến đồ thị](bai-3-nang-cap-con-lac-lo-xo.html) |
| 4 | Sơ đồ tư duy | [Cơ chế di truyền phân tử](bai-4-so-do-tu-duy-di-truyen.html) | [Từ gene đến protein](bai-4-nang-cap-tu-gene-den-protein.html) |
| 5 | Dòng thời gian | [Chiến dịch Điện Biên Phủ](bai-5-dong-thoi-gian-dien-bien-phu.html) | [Bản đồ chiến dịch theo từng mốc](bai-5-nang-cap-ban-do-dien-bien-phu.html) |
| 6 | Bản đồ tương tác | [Di sản thế giới tại Việt Nam](bai-6-ban-do-di-san.html) | [Di sản thế giới qua ảnh](bai-6-nang-cap-di-san-co-anh.html) |
| 7 | Kiểm định | [Ném xiên, bản đã sửa](bai-7-nem-xien-da-sua.html) | [Cách sửa từng lỗi](#bài-7-sáu-lỗi-trong-mô-phỏng-ném-xiên) |
| 8 | Dự án | [Bài mẫu bên dưới](#bài-8-dự-án-mẫu) | Hai điều nâng cấp thầy cô tự chọn |

Prompt giai đoạn 1 dùng kèm [khối ràng buộc chung](../01-tai-lieu-dao-tao/03-thu-vien-prompt.md#khối-ràng-buộc-chung). Prompt giai đoạn 2 gửi tiếp trong cùng cuộc trò chuyện, sau khi khung cơ bản đã đúng, kèm [khối nâng cấp](../01-tai-lieu-dao-tao/03-thu-vien-prompt.md#khối-nâng-cấp).

Sản phẩm mẫu giai đoạn 2 đã qua nhiều vòng sửa. Đừng chờ một prompt ra đủ như vậy: làm từng phần, kiểm từng phần.

---

## Bài 0. Học liệu có logo trường

**Bước 1.** Tạo project "Toán 11", dán [chỉ dẫn project](../05-bai-tap/mau-thiet-lap/chi-dan-project.md), thêm file [ngữ cảnh lớp học](../05-bai-tap/mau-thiet-lap/ngu-canh-lop-hoc.md) đã điền.

**Bước 2.** Mở chat mới trong project:

```text
Tạo artifact HTML tương tác về cấp số cộng: thanh trượt u₁ (−10 đến 10), d (−5 đến 5), n (3 đến 15).
Hiện biểu đồ điểm (n; uₙ), bảng giá trị, uₙ và Sₙ kèm phép thay số.
Đầu trang theo đúng chỉ dẫn của project, giữ nguyên LOGO_TRUONG.
Kiểm tra: u₁ = 2, d = 3, n = 10 phải cho u₁₀ = 29, S₁₀ = 155.
```

Prompt ngắn vì môn, lớp, quy ước và bố cục đã nằm trong project.

**Bước 3 (giai đoạn 2).** Tải file HTML, mở [công cụ chèn logo](../05-bai-tap/mau-thiet-lap/chen-logo.html), chọn file và logo, bấm tải về.

**Kiểm tra.** Hỏi "Bạn biết gì về lớp tôi dạy?" trong và ngoài project để thấy khác biệt. Ngắt mạng, mở lại file: logo vẫn hiện.

**Lỗi thường gặp**
- Tạo chat ở ngoài project, nên Claude không thấy tài liệu.
- Dán đường dẫn logo từ trang web của trường: artifact chặn ảnh bên ngoài.
- Claude tự vẽ một logo gần giống. Nhắn: "Không vẽ logo. Chỉ để `<img src="LOGO_TRUONG">`."

**Câu hỏi thảo luận.** Chỉ dẫn chung: điều đúng với mọi lớp (môn dạy, ngôn ngữ, quy ước). Project: điều riêng của một lớp. Không đưa vào đâu cả: họ tên, điểm, hoàn cảnh học sinh.

---

## Bài 1. Chuẩn độ acid – base

### Bài 1, giai đoạn 1

```text
Tôi dạy Hoá học 11. Hãy tạo thí nghiệm ảo "Chuẩn độ acid – base".
MỤC TIÊU: học sinh thực hiện đúng trình tự, đọc thể tích, tính nồng độ HCl chưa biết.
NỘI DUNG CHUẨN: 10,0 mL HCl nồng độ ẩn, ngẫu nhiên 0,080–0,150 M; burette NaOH 0,100 M, 25 mL.
Tính pH từ [H+] - [OH-] = Δ và Kw = 10^-14, có tính thể tích tăng thêm, không dùng công thức gần đúng.
Chỉ thị: phenolphthalein 8,2–10,0; methyl orange 3,1–4,4; bromothymol blue 6,0–7,6.
TƯƠNG TÁC: nhỏ 1 mL, 0,1 mL, 1 giọt (0,05 mL); chọn chỉ thị; bảng ba lần chuẩn độ;
ô nhập nồng độ tính được, chấp nhận sai lệch 2%; đường cong pH – V bật/tắt được.
TỰ KIỂM TRA: HCl 0,100 M có pH đầu 1,00; tại điểm tương đương pH = 7,00.
```

**Kiểm tra.** Trước điểm tương đương, [H⁺] dư = (0,1·10 − 0,1·V)/(10 + V). Với V = 9,0 mL: 0,1/19 ≈ 5,26·10⁻³ M, pH ≈ 2,28. Tại V = 10,0 mL: pH = 7,00.

**Lỗi thường gặp**
- pH nhảy thẳng thành 7 hoặc vô cực gần điểm tương đương do chia cho 0. Yêu cầu giải phương trình bậc hai với Kw.
- Quên tính thể tích tăng thêm nên pH sai ở vùng dư base.
- Phenolphthalein vẽ hồng đậm ngay từ giọt đầu. Học sinh cần thấy màu hồng nhạt ở điểm cuối.

**Câu hỏi suy ngẫm.** Mô phỏng không rèn được việc tráng burette, đuổi bọt khí, đọc mặt khum và phối hợp hai tay khi lắc bình. Vì vậy dùng nó trước buổi thực hành, không dùng thay.

### Bài 1, giai đoạn 2: phân tử phản ứng với nhau

Sản phẩm mẫu: [Phản ứng ở cấp phân tử](bai-1-nang-cap-phan-ung-phan-tu.html).

```text
Giữ nguyên trang chuẩn độ. Tạo thêm trang "Phản ứng nhìn từ bên trong".
DỮ LIỆU: 2H2 + O2 -> 2H2O. Mỗi vế có 4 H và 2 O. H2O gấp khúc.
TƯƠNG TÁC: học sinh kéo phân tử H2, O2 vào bình (tối đa 12 mỗi loại), bấm Chạy.
Đủ 2 H2 và 1 O2 lại gần nhau thì: liên kết cũ kéo dài rồi đứt, nguyên tử sắp xếp lại, liên kết mới hình thành.
Có chế độ xem chậm 4 bước, nút Bước trước, Bước sau.
Bảng đếm từng nguyên tố trước và sau; số phân tử tạo thành; chất dư.
THỬ THÁCH: cho số phân tử ban đầu, học sinh dự đoán sản phẩm và chất dư rồi mới chạy.
TỰ KIỂM TRA: 4 H2 và 3 O2 cho 4 H2O, dư 1 O2. Nguyên tử không tự sinh ra hay mất đi.
GHI RÕ: cơ chế thật gồm nhiều bước; kích thước không đúng tỉ lệ; không tự làm thí nghiệm này.
```

**Kiểm tra**
- 4 H₂ và 3 O₂ cho 4 H₂O, dư 1 O₂
- Số nguyên tử mỗi nguyên tố trước và sau bằng nhau
- Trang ghi rõ: cơ chế thật có nhiều bước, hình không đúng tỉ lệ

**Lỗi thường gặp:** nguyên tử biến mất giữa chừng; H₂O vẽ thẳng.

## Bài 2. Hình chóp và thiết diện

### Bài 2, giai đoạn 1

```text
Tôi dạy Toán 11. Hãy tạo hình 3D xoay được của hình chóp S.ABCD đáy là hình vuông cạnh a, chiều cao h.
Không dùng thư viện ngoài: tự chiếu 3D lên canvas.
TƯƠNG TÁC: thanh trượt a (2–6), h (2–8), k = SM/SA (0,1–0,9); chọn chóp đều hoặc SA vuông góc đáy;
kéo để xoay; nút "Hình biểu diễn SGK".
QUY ƯỚC VẼ: cạnh khuất nét đứt, tự cập nhật khi xoay: một cạnh khuất khi cả hai mặt chứa nó đều quay lưng về người xem.
Mặt phẳng (P) qua M, song song với đáy, cắt các cạnh bên tại M, N, P, Q; tô màu MNPQ.
HIỂN THỊ: cạnh thiết diện k·a, diện tích k²a², thể tích khối chóp a²h/3, thể tích S.MNPQ = k³V.
TỰ KIỂM TRA: a = 4, h = 6, k = 0,5 cho diện tích 4; V = 32; thể tích nhỏ 4.
```

**Kiểm tra.** Diện tích (0,5)²·16 = 4. V = 16·6/3 = 32. Thể tích nhỏ (0,5)³·32 = 4.

**Lỗi thường gặp**
- Nét đứt cố định theo tên cạnh, nên sai ngay khi xoay. Đây là phép thử đầu tiên cần làm.
- Nhầm tỉ số thể tích là k hoặc k². Đổi k thành 0,5 là lộ.

**Câu hỏi suy ngẫm.** Nên yêu cầu học sinh vẽ trước ra giấy rồi mới xoay để đối chiếu. Nếu xoay ngay, các em ít phải hình dung.

### Bài 2, giai đoạn 2: cắt rời khối chóp

Sản phẩm mẫu: [Cắt khối chóp](bai-2-nang-cap-cat-khoi-chop.html).

```text
Nâng cấp trang hình chóp vừa tạo, giữ quy tắc nét khuất.
1. Kéo trực tiếp điểm M trên SA để đổi k (vẫn giữ thanh trượt). Nút "Cắt": khối S.MNPQ tách ra và nhấc lên, thấy thiết diện
   và khối chóp cụt. Nút "Ghép lại". Hai cột so sánh thể tích k³ và 1 − k³.
2. Nút "Xoá hết nhãn": học sinh kéo thẻ tên đỉnh vào đúng chỗ. M thuộc SA, N thuộc SB, P thuộc SC, Q thuộc SD.
   Thả sai thì nói lí do, ví dụ "Điểm này nằm trên SB nên là N".
3. Thử thách: đặt mặt phẳng để hai phần có thể tích bằng nhau, dung sai 0,01. Hỏi dự đoán trước.
TỰ KIỂM TRA: k = 0,5 cho 1/8; hai phần bằng nhau khi k = 0,794.
```

**Kiểm tra**
- k = 0,5: chóp nhỏ chiếm 1/8 thể tích
- Hai phần bằng nhau khi k ≈ 0,794
- Thả sai nhãn thì có gợi ý bằng chữ, không chỉ đổi màu

**Lỗi thường gặp:** tỉ số thể tích thành k²; nhãn trôi khỏi đỉnh khi xoay.

## Bài 3. Dao động điều hoà

### Bài 3, giai đoạn 1

```text
Tôi dạy Vật lí 11. Hãy tạo đồ thị động cho x = A cos(ωt + φ), liên hệ với chuyển động tròn đều.
TƯƠNG TÁC: A 1–10 cm; T 0,5–4 s; φ từ -π đến π, bước π/12, hiển thị dạng phân số của π;
phát, tạm dừng, tua thời gian; bật/tắt v và a.
HIỂN THỊ: vòng tròn có vectơ quay với trục Ox nằm ngang, hình chiếu xuống Ox; đồ thị x–t đồng bộ;
giá trị tức thời x (cm), v (cm/s), a (cm/s²).
Khi vẽ v và a chung hệ trục với x, chuẩn hoá theo biên độ riêng và ghi rõ điều đó.
TỰ KIỂM TRA: A = 5, T = 2, φ = 0: tại t = 0,5 s có x = 0, v ≈ -15,7 cm/s.
```

**Kiểm tra.** ω = π rad/s. v = −Aω sin(ωt) = −5π ≈ −15,7 cm/s. Gia tốc cực đại Aω² ≈ 49,3 cm/s².

**Lỗi thường gặp**
- Vectơ quay theo chiều kim đồng hồ do trục y của màn hình hướng xuống. Phải quay ngược chiều kim đồng hồ.
- Chiếu xuống trục đứng trong khi công thức dùng cos, làm lệch pha π/2.
- Vẽ x, v, a cùng thang đo khiến học sinh so sánh cm với cm/s.

### Bài 3, giai đoạn 2: từ lò xo thật đến đồ thị

Sản phẩm mẫu: [Từ lò xo đến đồ thị](bai-3-nang-cap-con-lac-lo-xo.html).

```text
Tạo trang nâng cấp "Từ lò xo đến đồ thị", dùng cùng kí hiệu với trang trước.
1. Con lắc lò xo nằm ngang: học sinh kéo vật rồi thả. m từ 0,1 đến 1 kg, k từ 10 đến 100 N/m, T = 2π√(m/k).
   Thả không vận tốc đầu nên biên độ bằng độ lệch lúc thả. Đồ thị x – t vẽ ra đồng bộ với vật.
2. "Đồ thị bí ẩn": cho đồ thị nét đứt, học sinh chỉnh A, T, φ cho trùng. Ba mức khó. Gợi ý từng đại lượng.
3. "Nghe đồ thị": cao độ theo li độ, thấp nhất ở x = −A, cao nhất ở x = +A. Chỉ phát khi bấm, tối đa 6 giây, có nút dừng.
TỰ KIỂM TRA: m = 0,1 kg, k = 10 N/m cho T ≈ 0,63 s. Kéo xa gấp đôi, T không đổi.
```

**Kiểm tra**
- m = 0,1 kg, k = 10 N/m: T ≈ 0,63 s
- Kéo xa gấp đôi, chu kì không đổi
- Không dùng chuột vẫn kéo và thả được vật

**Lỗi thường gặp:** kéo xa thì chu kì đổi theo; âm thanh tự phát.

## Bài 4. Cơ chế di truyền phân tử

### Bài 4, giai đoạn 1

```text
Hãy tạo sơ đồ tư duy tương tác "Cơ chế di truyền ở cấp độ phân tử" cho Sinh học 12.
CHỈ dùng nội dung trong dàn ý. Nếu thấy thiếu hoặc mâu thuẫn, liệt kê riêng, không tự thêm vào sơ đồ.
Thuật ngữ theo Chương trình GDPT 2018 (gene, DNA, RNA, nucleotide, amino acid).
TƯƠNG TÁC: thu/mở nhánh; ô tìm kiếm tự mở nhánh có từ khoá;
chế độ tự kiểm tra che chữ các nút lá bằng "?", bấm để lộ, đếm số ý đã nhớ.
DÀN Ý:
1. Gene và mã di truyền: mã bộ ba; đọc liên tục, không gối; đặc hiệu; thoái hoá; phổ biến
2. Tái bản DNA: bổ sung và bán bảo toàn; DNA polymerase kéo dài mạch 5'→3'; mạch dẫn đầu liên tục;
   mạch theo sau từng đoạn Okazaki; ligase nối
3. Phiên mã: RNA polymerase; mạch khuôn 3'→5'; mRNA 5'→3'; cắt intron, nối exon ở nhân thực
4. Dịch mã: hoạt hoá amino acid; mở đầu AUG; kéo dài; kết thúc UAA, UAG, UGA; polyribosome
5. Operon lac: lacI ngoài operon; vùng P; vùng O; lacZ, lacY, lacA; có lactose thì protein ức chế bất hoạt
6. Đột biến gene: thay thế; thêm hoặc mất gây dịch khung; tác nhân; hậu quả
```

**Kiểm tra.** Đối chiếu từng nút với dàn ý. Ba chỗ dễ sai nhất: chiều 5′→3′, vị trí của gene lacI, ba bộ ba kết thúc.

**Lỗi thường gặp**
- Đảo chiều mạch khuôn và mRNA. Sai một mũi tên là sai cả cơ chế.
- Trộn thuật ngữ cũ và mới (gen/gene, axit amin/amino acid).
- Quá nhiều chữ trong mỗi nút. Giữ dưới 15 từ, phần dài đưa vào khung bên.

**Câu hỏi suy ngẫm.** Tự dựng sơ đồ thường có lợi hơn chỉ đọc. Gợi ý: cho nhóm tự vẽ ra giấy trước, rồi dùng bản này để đối chiếu và tự kiểm tra ở nhà.

### Bài 4, giai đoạn 2: tự ghép từ gene đến protein

Sản phẩm mẫu: [Từ gene đến protein](bai-4-nang-cap-tu-gene-den-protein.html).

```text
Nâng cấp sơ đồ tư duy vừa tạo.
1. Nút "Xoá hết nhãn": các ý nhỏ thành thẻ xáo trộn, học sinh kéo về đúng nhánh.
2. "Tự phiên mã, dịch mã". Mạch khuôn DNA 3'-TAC CGA AAA GTC ATT-5'. Học sinh ghép từng nucleotide để được mRNA
   5'-AUG GCU UUU CAG UAA-3', rồi chọn amino acid cho từng codon: AUG Met, GCU Ala, UUU Phe, CAG Gln, UAA kết thúc.
   Thả sai thì nhắc nguyên tắc bổ sung. Luôn ghi 5' và 3'.
3. "Đột biến": chỉ ba trường hợp. GCU thành GCC vẫn là Ala; UUU thành UCU là Ser; CAG thành UAG là kết thúc sớm.
   Hỏi dự đoán trước khi hiện kết quả.
Không thêm codon hay amino acid nào ngoài danh sách này.
```

**Kiểm tra**
- mRNA là 5′-AUG GCU UUU CAG UAA-3′
- Chuỗi amino acid là Met – Ala – Phe – Gln
- Thẻ nào cũng thả được bằng bấm hoặc bàn phím

**Lỗi thường gặp:** đảo chiều mRNA; thêm amino acid cho UAA.

## Bài 5. Chiến dịch Điện Biên Phủ

### Bài 5, giai đoạn 1

```text
Hãy tạo dòng thời gian tương tác "Chiến dịch Điện Biên Phủ 1954" cho Lịch sử 12.
CHỈ dùng các mốc trong bảng, giữ nguyên ngày. Trục đúng tỉ lệ thời gian.
Dải nền ba đợt: đợt 1 từ 13/3 đến 17/3; đợt 2 từ 30/3 đến 26/4; đợt 3 từ 1/5 đến 7/5.
TƯƠNG TÁC: nút phát tự chạy, Trước/Sau, thẻ chi tiết, chỉ báo "Ngày thứ n/56" (13/3 là ngày 1).
Bốn câu hỏi trắc nghiệm, đáp án lấy từ bảng.
BẢNG:
20/11/1953 | Quân Pháp nhảy dù chiếm Điện Biên Phủ
6/12/1953 | Bộ Chính trị quyết định mở chiến dịch
26/1/1954 | Chuyển phương châm sang "đánh chắc, tiến chắc"
13/3/1954 | Mở màn, tiến công Him Lam
15/3/1954 | Làm chủ Độc Lập
17/3/1954 | Làm chủ Bản Kéo, kết thúc đợt 1
30/3/1954 | Mở đợt 2, các cao điểm phía đông
1/5/1954 | Mở đợt 3
6/5/1954 | Khối bộc phá gần một tấn nổ trên đồi A1
7/5/1954 | Chiến dịch toàn thắng
8/5/1954 | Hội nghị Giơ-ne-vơ bắt đầu thảo luận vấn đề Đông Dương
21/7/1954 | Hiệp định Giơ-ne-vơ được kí kết
```

**Kiểm tra.** Tháng 3 còn 19 ngày (13 – 31), tháng 4 có 30 ngày, tháng 5 thêm 7 ngày: 19 + 30 + 7 = 56.

**Lỗi thường gặp**
- Lệch một ngày do không tính ngày đầu, ra 55.
- Các mốc cách đều nhau. Học sinh mất cảm nhận về thời gian chuẩn bị dài và ba đợt dồn dập.
- Claude thêm số liệu thương vong hoặc quân số không có trong bảng. Mỗi con số như vậy đều phải tra nguồn.

### Bài 5, giai đoạn 2: bản đồ chiến dịch theo từng mốc

Sản phẩm mẫu: [Bản đồ chiến dịch theo từng mốc](bai-5-nang-cap-ban-do-dien-bien-phu.html).

```text
Nâng cấp dòng thời gian thành bản đồ chiến dịch Điện Biên Phủ theo từng mốc, vẽ bằng SVG.
Đặt vị trí tương đối theo ảnh bản đồ tôi đính kèm. Ghi trên trang: "Sơ đồ, vị trí gần đúng".
Mỗi mốc: cứ điểm đổi chủ thì đổi màu, có mũi tên tiến công kèm tên đơn vị, vùng quân Pháp còn giữ co lại dần.
CHỈ dùng bảng dưới đây. Thiếu gì thì hỏi tôi, không tự điền.
BẢNG (mốc | cứ điểm quân ta làm chủ | đơn vị):
13/3 | Him Lam | Đại đoàn 312
15/3 | Độc Lập | ...
17/3 | Bản Kéo | ...
[thầy cô điền tiếp từ sách giáo khoa và nguồn chính thức]
TƯƠNG TÁC: nút Phát, Mốc trước, Mốc sau; nút "Xoá hết tên" để học sinh kéo tên cứ điểm vào chỗ; nút Nghe đọc nội dung mốc.
ẢNH TƯ LIỆU: để src="ANH_ten", có dòng nguồn dưới ảnh. Không tự vẽ hay tạo ảnh thay ảnh tư liệu.
```

**Kiểm tra**
- Quân ta làm chủ Him Lam 13/3, Độc Lập 15/3, Bản Kéo 17/3
- Chiều 7/5, mọi cứ điểm trung tâm đã đổi màu
- Ảnh nào cũng có nguồn; không có ảnh do máy vẽ giả ảnh tư liệu

**Lỗi thường gặp:** tên cứ điểm Pháp và Việt lẫn nhau; ảnh giả tư liệu.

## Bài 6. Di sản thế giới tại Việt Nam

### Bài 6, giai đoạn 1

```text
Hãy tạo bản đồ tương tác "Di sản thế giới tại Việt Nam" cho Địa lí 12, vẽ bằng SVG.
Dùng ranh giới trong vn-34-tinh.js và dữ liệu điểm trong di-san.csv (đính kèm). Không tự vẽ ranh giới theo trí nhớ.
BẮT BUỘC: luôn hiển thị quần đảo Hoàng Sa (Đà Nẵng) và quần đảo Trường Sa (Khánh Hòa) kèm nhãn;
ghi "Biển Đông"; không vẽ bất kì đường yêu sách nào trên biển.
TƯƠNG TÁC: lọc theo loại (văn hoá – tròn, thiên nhiên – tam giác, hỗn hợp – hình thoi);
danh sách bấm được; thẻ thông tin; thanh trượt năm ghi danh; nút phóng vào miền Bắc và miền Trung.
Chân trang ghi thời điểm của dữ liệu.
```

**Kiểm tra.** Đủ 9 điểm: 6 văn hoá, 2 thiên nhiên, 1 hỗn hợp. Hoàng Sa và Trường Sa có mặt ở chế độ mặc định và xem lại được sau khi phóng to.

**Lỗi thường gặp**
- Thiếu hai quần đảo. Lỗi này xảy ra ngay cả khi phần còn lại hoàn hảo. Không dùng bản đồ cho tới khi sửa xong.
- Ghi tên tỉnh trước sắp xếp, ví dụ Hội An thuộc Quảng Nam.
- Cố tải bản đồ nền từ Internet nên khung bản đồ trắng trơn.

**Câu hỏi suy ngẫm.** Tra danh sách tại [trang của UNESCO](https://whc.unesco.org/en/statesparties/vn) trước khi dạy, và luôn ghi "tính đến tháng…" trên bản đồ.

### Bài 6, giai đoạn 2: di sản qua ảnh thật

Sản phẩm mẫu: [Di sản thế giới qua ảnh](bai-6-nang-cap-di-san-co-anh.html).

```text
Nâng cấp bản đồ di sản vừa tạo. Giữ nguyên quần đảo Hoàng Sa, quần đảo Trường Sa và chữ "Biển Đông" trong mọi chế độ.
1. Mỗi di sản một ảnh, để src="ANH_hue", "ANH_ha-long", "ANH_hoi-an"... Dưới ảnh có tên tác giả và giấy phép (tôi sẽ điền).
   Bấm vào di sản thì mở ảnh lớn cùng thông tin.
2. Nút "Xoá hết nhãn": chín ảnh xáo trộn trong khay, học sinh kéo từng ảnh vào đúng chấm trên bản đồ.
   Sai lần đầu: gợi ý theo vùng miền. Sai lần hai: gợi ý đặc điểm. Có nút xem đáp án.
3. Hội An và Mỹ Sơn rất gần nhau: tách hai ô thả ra xa và nối bằng nét dẫn.
Lúc chơi, chữ thay thế của ảnh tả cảnh, không nêu tên di sản.
```

**Kiểm tra**
- Ngắt mạng, chín ảnh vẫn hiện
- Ảnh đúng di sản: tự mở từng ảnh ra xem
- Hoàng Sa, Trường Sa vẫn có mặt trong lúc chơi

**Lỗi thường gặp:** dán đường dẫn ảnh từ web nên ảnh vỡ; quên ghi nguồn.

## Bài 7. Sáu lỗi trong mô phỏng ném xiên

| # | Lỗi | Cách phát hiện | Câu lệnh sửa |
|---|---|---|---|
| 1 | Tầm xa hiển thị dùng v₀² sin α / g, thiếu sin **2α** | Tính tay v₀ = 20, α = 45°: phải là 40,8 m, trang ghi 28,9 m. Số cũng lệch với hình. | "Tầm xa phải là v₀² sin(2α)/g. Sửa công thức và đối chiếu với điểm chạm đất trên hình." |
| 2 | Độ cao cực đại sai vì chưa đổi độ sang radian | Đúng phải là 10,2 m. Tăng góc thì độ cao lên xuống thất thường. | "Đổi góc sang radian trước khi dùng Math.sin." |
| 3 | Đơn vị của g ghi m/s | Đọc kĩ nhãn | "Gia tốc trọng trường có đơn vị m/s²." |
| 4 | Khối lượng làm thay đổi quỹ đạo, kèm lời giải thích sai | Giữ v₀ và góc, chỉ đổi khối lượng | "Bỏ qua sức cản không khí thì quỹ đạo không phụ thuộc khối lượng. Sửa cả mã lẫn lời giải thích." |
| 5 | Ghi "Tại đỉnh, vận tốc bằng 0" | Hỏi: nếu v = 0 ở đỉnh, vì sao vật vẫn đi tiếp sang phải? | "Tại đỉnh chỉ có v_y = 0, còn v = v_x. Sửa vectơ và ghi chú." |
| 6 | Trục đồ thị không có tên và đơn vị | Hỏi: con số trên trục là mét hay giây? | "Thêm nhãn x (m) và y (m)." |

**Điều đáng bàn:** lỗi 4 và 5 trùng với quan niệm sai có sẵn của học sinh, nên mô phỏng sẽ *củng cố* cái sai. Đây là loại lỗi nguy hiểm nhất và cũng khó thấy nhất với người không dạy Vật lí. Có thể dùng chính trang lỗi này làm hoạt động cho học sinh lớp 10 sau khi học xong bài ném xiên.

## Bài 8. Dự án mẫu

**Môn, lớp:** Hoá học 10. **Bài dạy:** Hình học phân tử. **Chủ đề chọn:** Mô hình 3D. **Sản phẩm:** [demo phân tử](../04-demo/02-hoa-hoc-phan-tu-3d.html).

| Mục | Nội dung |
|---|---|
| Chỗ học sinh vướng | Thấy H₂O có công thức giống CO₂ nên cho rằng phân tử thẳng |
| Học sinh làm được | Dự đoán hình dạng từ số cặp electron liên kết và cặp electron riêng, giải thích vì sao góc giảm dần từ CH₄ đến H₂O |
| Vị trí trong tiết | Hình thành kiến thức, 12 phút, nhóm 3 |
| Tiến trình | Dự đoán hình dạng H₂O ra giấy (3 phút) → xoay mô hình, bật cặp electron riêng, ghi góc của CH₄, NH₃, H₂O (5 phút) → giải thích và chơi "Đố em" (4 phút) |
| Khi mất mạng | File HTML và thư viện đi kèm chạy ngoại tuyến; dự phòng bằng bóng bay buộc chụm |
| Kiểm chéo | Đồng nghiệp đo lại góc của 3 phân tử, đối chiếu sách giáo khoa |
| Sau khi dạy | Ghi ba dòng: điều chạy tốt, chỗ vướng, việc sửa |

**Vì sao đây là dự án tốt:** nó nhắm vào một quan niệm sai cụ thể, học sinh phải dự đoán trước, và mô hình làm được điều hình vẽ phẳng không làm được.
