# Kịch bản giảng viên (180 phút)

Tài liệu này dành cho người dẫn buổi tập huấn. Học viên dùng [sổ tay học viên](02-so-tay-hoc-vien.md) và [bài tập](../05-bai-tap/README.md). Trong giờ thực hành, học viên tự làm theo đề nên giảng viên có khoảng **73 phút nghỉ**, chưa kể 10 phút giải lao.

## Mục tiêu buổi học

Cuối buổi, mỗi thầy cô:

1. Tạo được ít nhất ba loại học liệu trong sáu chủ đề bằng Claude Artifacts, và biết cách làm ba loại còn lại.
2. Viết được yêu cầu (prompt) đủ sáu phần: vai trò, mục tiêu dạy học, nội dung, tương tác, ràng buộc, cách kiểm tra.
3. Phát hiện và sửa được lỗi khoa học trong một mô phỏng trông có vẻ hoàn hảo.
4. Thiết lập project, chỉ dẫn và logo một lần để Claude không phải nghe nhắc lại.
5. Mang về một học liệu cho bài dạy của chính mình, kèm phiếu học tập và phương án dùng khi mất mạng.

## Tiến trình tổng quát

| Thời gian | Nội dung | Slide | Giảng viên nghỉ |
|---|---|---|---|
| 0:00 – 0:05 | Mở đầu, kiểm tra đăng nhập | 1 – 3 | |
| 0:05 – 0:14 | Làm quen với Claude: gói, so sánh, API, tài khoản | 4 – 8 | |
| 0:14 – 0:26 | Artifacts là gì, khung prompt 6 phần | 9 – 13 | |
| 0:26 – 0:40 | **Thiết lập một lần:** ngữ cảnh, bộ nhớ, skill, logo; bài 0 | 14 – 21 | 7 phút |
| 0:40 – 0:58 | **Chủ đề 1. Thí nghiệm ảo** | 22 – 28 | 10 phút |
| 0:58 – 1:15 | **Chủ đề 2. Mô hình 3D** | 29 – 35 | 9 phút |
| 1:15 – 1:32 | **Chủ đề 3. Đồ thị động** | 36 – 42 | 9 phút |
| 1:32 – 1:42 | Giải lao | 43 | 10 phút |
| 1:42 – 1:58 | **Chủ đề 4. Sơ đồ tư duy** | 44 – 50 | 9 phút |
| 1:58 – 2:14 | **Chủ đề 5. Dòng thời gian** | 51 – 57 | 9 phút |
| 2:14 – 2:31 | **Chủ đề 6. Bản đồ tương tác** | 58 – 64 | 9 phút |
| 2:31 – 2:43 | Kiểm định: tìm sáu lỗi | 65 – 67 | 7 phút |
| 2:43 – 2:55 | Đưa vào lớp học, học sinh khuyết tật, an toàn, dự án | 68 – 73 | 4 phút |
| 2:55 – 3:00 | Tổng kết, phiếu ra về | 74 | |

## Nhịp chung của mọi bài tập

Mỗi bài có hai giai đoạn, giao cùng một lúc trước giờ thực hành:

- **Giai đoạn 1, khung cơ bản:** nội dung đúng, chạy được. Ai cũng phải xong.
- **Giai đoạn 2, nâng cấp:** kéo thả, ảnh thật, thử thách, giọng đọc. Chưa xong thì làm tiếp ở nhà.

Trang đếm giờ tự báo khi nên chuyển giai đoạn. Khi chữa bài, mở nhanh sản phẩm giai đoạn 1 để kiểm số, rồi dành phần lớn thời gian cho sản phẩm giai đoạn 2.

| Bước | Ai làm | Giảng viên |
|---|---|---|
| **1. Bài toán** | Giảng viên nêu tình huống và sản phẩm cần đạt | Đọc đề, trả lời câu hỏi về đề |
| **2. Hướng làm** | Giảng viên chỉ các bước của cả hai giai đoạn, *không* cho xem prompt mẫu | Nhấn bước dễ sai nhất |
| **3. Thực hành** | Thầy cô tự làm theo cặp | **Nghỉ.** Để màn hình đếm giờ tự chạy |
| **4. Lời giải** | Giảng viên chữa bài, một cặp đối chiếu | Mở sản phẩm mẫu, chỉ cách kiểm tra |

Để thật sự nghỉ được trong bước 3:

- Mở [trang đếm giờ](dem-gio-thuc-hanh.html), chọn bài, bấm **Bắt đầu**. Trang tự hiện việc cần làm, tiêu chí kiểm tra và cách gỡ khi vướng.
- Nói trước một câu: "Trong giờ này thầy cô tự chủ. Vướng thì xem bảng tự gỡ trong đề, rồi hỏi cặp bên cạnh. Câu hỏi còn lại xin ghi ra giấy, tôi trả lời khi chữa bài."
- Cử một giáo viên Tin học làm người hỗ trợ kĩ thuật, chỉ xử lí mạng và đăng nhập.
- Không gửi thư mục lời giải trước khi hết giờ.

## Trước giờ học

- Hoàn thành [danh mục chuẩn bị kĩ thuật](05-chuan-bi-ky-thuat.md) trước một ngày.
- Mở sẵn 7 demo, 14 sản phẩm mẫu và trang đếm giờ trong các thẻ trình duyệt.
- In [bài tập](../05-bai-tap/README.md) cho mỗi cặp một bản để không phải chuyển qua lại giữa các thẻ.
- In phiếu kiểm định và phiếu kế hoạch dự án.

## Chi tiết từng phần

### 0:00 – 0:05 | Mở đầu

**Làm:** Chiếu demo con lắc đơn, đặt nơi thí nghiệm là "Hành tinh X". Hỏi: "Nếu chỉ có đồng hồ và một sợi dây, làm sao biết trọng lực ở đây mạnh hay yếu?" Cho cả phòng đoán, rồi đo thử.

**Nói:** "Trang này không cần cài đặt và chạy được khi mất mạng. Trong ba giờ tới, thầy cô sẽ tự làm những trang như thế cho sáu loại học liệu. Mọi nội dung hôm nay chỉ là minh hoạ và có thể còn sai, nhờ thầy cô đúng chuyên môn góp ý."

**Kiểm tra:** Giơ tay xem ai chưa đăng nhập được. Ghép người đó với người đã đăng nhập, không dừng cả lớp để xử lí tài khoản.

**Lưu ý về hạn mức:** Gói miễn phí có giới hạn lượt dùng. Cho học viên làm theo cặp và luân phiên: người A tạo ở chủ đề 1, 3, 5; người B ở chủ đề 2, 4, 6.

### 0:05 – 0:14 | Làm quen với Claude

Phần này trả lời các câu hay bị hỏi để không ngắt quãng về sau. Chi tiết và nguồn ở [bài đọc 05](../02-tai-lieu-doc/05-lam-quen-claude.md).

1. (1 phút) Claude là gì. Nhấn: viết trôi chảy cả khi sai.
2. (2 phút) Các gói. Chốt: gói miễn phí đủ cho hôm nay, chỉ nâng cấp khi thường xuyên hết lượt.
3. (2 phút) So với ChatGPT, Gemini, DeepSeek, Kimi. Không xếp hạng, chỉ so tính năng và điều kiện dùng. Ai hỏi "cái nào tốt nhất", mời thử cùng một prompt trên hai công cụ rồi chấm bằng phiếu kiểm định.
4. (2 phút) Chat, API, dịch vụ khác. Chốt: cùng tên Claude nhưng khác system prompt, khác phiên bản, thường không có artifact.
5. (2 phút) Tài khoản. Chốt: mỗi người một tài khoản, chia sẻ *file và prompt*, không chia sẻ mật khẩu.

**Nếu bị hỏi sâu về giá:** mở trang giá chính thức, không trả lời theo trí nhớ.

### 0:14 – 0:26 | Artifacts và khung prompt

1. (3 phút) Phân biệt ba thứ dễ nhầm: câu trả lời bằng chữ, hình minh hoạ trong khung chat, và artifact. Hình trong chat mất hút theo cuộc trò chuyện nếu không lưu, artifact thì mở lại và sửa tiếp được.
2. (5 phút) So sánh hai prompt trên slide 11: "Làm mô phỏng con lắc đơn" và bản đủ sáu phần. Hỏi học viên: bản thứ hai có thêm thông tin nào mà chỉ giáo viên mới biết?
3. (4 phút) Học viên điền nhanh khung 6 phần cho một bài mình sắp dạy. Chưa cần gửi đi, họ sẽ dùng lại ở dự án cuối buổi.

**Ý cần chốt:** Claude viết mã, còn giáo viên quyết định học sinh cần nhìn thấy điều gì.

### 0:26 – 0:40 | Thiết lập một lần và bài 0

| Phút | Bước |
|:-:|---|
| 3 | Năm lớp ngữ cảnh, cách để Claude nhớ, skill và logo (slide 14 – 16) |
| 2 | Bài toán và hướng làm của [bài 0](../05-bai-tap/README.md#bài-0-thiết-lập-claude-một-lần-học-liệu-có-logo-trường) |
| 7 | Thực hành |
| 2 | Lời giải: [trang mẫu có logo](../06-loi-giai/bai-0-cap-so-cong-co-logo.html) |

- **Ví dụ để nói:** system prompt là nội quy có sẵn, chỉ dẫn chung là lời dặn trợ giảng ngày đầu, project là cặp hồ sơ từng lớp, skill là quy trình in sẵn, tin nhắn là việc hôm nay.
- **Hướng làm:** nhấn cụm `LOGO_TRUONG`. Không dán đường dẫn logo từ web của trường, vì artifact chặn ảnh bên ngoài.
- **Lời giải:** mở chat mới ngoài project và trong project, cùng hỏi "Bạn biết gì về lớp tôi dạy?" để thấy khác biệt.
- **Chốt:** từ đây, thầy cô làm các bài sau **bên trong project vừa tạo**. Skill để về nhà làm tiếp.

### Sáu chủ đề

| Chủ đề | Demo | Bài toán và hướng làm | Thực hành | Lời giải | Tổng |
|---|:-:|:-:|:-:|:-:|:-:|
| 1. Thí nghiệm ảo | 2 | 3 | 10 | 3 | 18 |
| 2. Mô hình 3D | 2 | 3 | 9 | 3 | 17 |
| 3. Đồ thị động | 2 | 3 | 9 | 3 | 17 |
| 4. Sơ đồ tư duy | 2 | 2 | 9 | 3 | 16 |
| 5. Dòng thời gian | 2 | 2 | 9 | 3 | 16 |
| 6. Bản đồ tương tác | 2 | 3 | 9 | 3 | 17 |

#### Chủ đề 1. Thí nghiệm ảo: chuẩn độ acid – base

- **Demo:** [con lắc đơn](../04-demo/01-vat-li-con-lac-don.html). Ghi 3 chiều dài, đọc g từ đồ thị T² – l. Tăng biên độ lên 60° và hỏi vì sao T thay đổi.
- **Bài toán:** đọc tình huống thiếu dụng cụ. Nhấn yêu cầu: nồng độ HCl phải **ẩn**.
- **Hướng làm:** nhấn bước xin kế hoạch trước khi viết mã.
- **Lời giải giai đoạn 1:** mở [sản phẩm mẫu](../06-loi-giai/bai-1-chuan-do-axit-bazo.html), chuẩn độ nhanh một lần, tính nồng độ trên bảng. Hỏi: "Trang của cặp nào để lộ đáp án?"
- **Giai đoạn 2:** mở [phản ứng ở cấp phân tử](../06-loi-giai/bai-1-nang-cap-phan-ung-phan-tu.html), cho 4 H₂ và 3 O₂, hỏi còn dư gì, rồi mới bấm chạy.
- **Chốt:** thí nghiệm ảo tốt có đại lượng để *đo*, có sai số và có điều chưa biết để tìm. Chỉ xem được thì đó là hoạt hình.

#### Chủ đề 2. Mô hình 3D: hình chóp và thiết diện

- **Demo:** [hình dạng phân tử](../04-demo/02-hoa-hoc-phan-tu-3d.html). So CH₄, NH₃, H₂O; bật cặp electron riêng.
- **Bài toán:** vẽ nhanh hình chóp trên bảng, hỏi cạnh nào khuất nếu nhìn từ phía sau.
- **Hướng làm:** nhấn quy tắc cạnh khuất.
- **Lời giải giai đoạn 1:** mở [sản phẩm mẫu](../06-loi-giai/bai-2-hinh-chop-thiet-dien.html), xoay một vòng, đặt k = 0,5 và cho cả phòng tính thể tích trước khi đọc số.
- **Giai đoạn 2:** mở [cắt khối chóp](../06-loi-giai/bai-2-nang-cap-cat-khoi-chop.html), hỏi "Cắt giữa chiều cao có chia đôi thể tích không?" rồi cắt.
- **Chốt:** phải đưa số đo thật và quy ước vẽ. Nếu không, mô hình có thể đẹp mà sai.

#### Chủ đề 3. Đồ thị động: dao động điều hoà

- **Demo:** [hàm số bậc ba](../04-demo/03-toan-khao-sat-ham-so.html). Kéo điểm M qua cực trị, hỏi hệ số góc tiếp tuyến; bấm "Không cực trị".
- **Bài toán:** hỏi "Vectơ quay bắt đầu ở đâu khi φ = 0?"
- **Hướng làm:** nhấn chiều quay và trục chiếu nằm ngang.
- **Lời giải giai đoạn 1:** mở [sản phẩm mẫu](../06-loi-giai/bai-3-do-thi-dao-dong.html), đặt A = 5, T = 2, φ = 0, dừng ở t = 0,5 s.
- **Giai đoạn 2:** mở [từ lò xo đến đồ thị](../06-loi-giai/bai-3-nang-cap-con-lac-lo-xo.html), kéo vật rồi thả; sau đó cho cả phòng nhắm mắt nghe đồ thị.
- **Chốt:** thử giá trị biên của mọi thanh trượt trước khi dạy.

#### Chủ đề 4. Sơ đồ tư duy: cơ chế di truyền phân tử

- **Demo:** [truyện ngắn *Chí Phèo*](../04-demo/04-ngu-van-so-do-tu-duy.html). Mở nhánh "Thị Nở và bát cháo hành", đọc câu hỏi thảo luận.
- **Hướng làm:** nhấn cụm "CHỈ dùng nội dung trong dàn ý".
- **Lời giải giai đoạn 1:** mở [sản phẩm mẫu](../06-loi-giai/bai-4-so-do-tu-duy-di-truyen.html), bật chế độ tự kiểm tra. Hỏi: "Nút nào trong bài của thầy cô là do Claude tự thêm?"
- **Giai đoạn 2:** mở [từ gene đến protein](../06-loi-giai/bai-4-nang-cap-tu-gene-den-protein.html), xoá hết nhãn, mời một cặp lên gắn lại.
- **Chốt:** học sinh học nhiều hơn khi tự dựng sơ đồ, nên hãy giao bản khuyết nhánh.

#### Chủ đề 5. Dòng thời gian: Điện Biên Phủ

- **Demo:** [Việt Nam 1945 – 1975, bản có ảnh](../04-demo/05b-lich-su-dong-thoi-gian-co-anh.html). Bấm "Thử tài", rồi "Xoá hết nhãn" để giấu năm trên trục. Mời một thầy cô lên kéo thả. So với [bản cơ bản](../04-demo/05-lich-su-dong-thoi-gian.html) để thấy hai giai đoạn khác nhau ở đâu.
- **Hướng làm:** nhấn việc giáo viên lập bảng sự kiện.
- **Lời giải giai đoạn 1:** mở [sản phẩm mẫu](../06-loi-giai/bai-5-dong-thoi-gian-dien-bien-phu.html), bấm Phát. Cả phòng đếm vì sao là 56 ngày.
- **Giai đoạn 2:** mở [bản đồ chiến dịch](../06-loi-giai/bai-5-nang-cap-ban-do-dien-bien-phu.html), dừng ở 13/3, 30/3 và 7/5, hỏi vùng quân Pháp còn giữ thay đổi ra sao.
- **Chốt:** ngày tháng là chỗ mô hình ngôn ngữ dễ sai mà vẫn viết rất tự tin.

#### Chủ đề 6. Bản đồ tương tác: di sản thế giới

- **Demo:** [34 tỉnh, thành phố](../04-demo/06-dia-li-ban-do-34-tinh.html), so sánh diện tích và mật độ dân số.
- **Hướng làm:** nhấn kiểm tra hai quần đảo trước tiên, và không tải bản đồ nền từ Internet vì khung bảo mật của artifact chặn ảnh bên ngoài.
- **Lời giải giai đoạn 1:** mở [sản phẩm mẫu](../06-loi-giai/bai-6-ban-do-di-san.html), rồi cho các cặp kiểm chéo bằng ba câu hỏi:
  1. Có đủ quần đảo **Hoàng Sa** và **Trường Sa**, ghi đúng tên, thuộc Việt Nam không?
  2. Có đường yêu sách phi pháp nào trên Biển Đông không? Nếu có, không được dùng.
  3. Dùng đúng 34 đơn vị hành chính cấp tỉnh (từ 1/7/2025) chưa?
- **Giai đoạn 2:** mở [di sản qua ảnh](../06-loi-giai/bai-6-nang-cap-di-san-co-anh.html), cho cả phòng kéo ba ảnh vào bản đồ.

### 1:32 – 1:42 | Giải lao

Để demo bản đồ trên màn hình cho mọi người thử.

### 2:31 – 2:43 | Bài 7. Tìm sáu lỗi

| Phút | Bước |
|:-:|---|
| 1 | Bài toán: đồng nghiệp gửi [mô phỏng ném xiên](../05-bai-tap/bai-7-nem-xien-co-loi.html), định dùng ngày mai |
| 1 | Hướng làm: tính tay, đổi một thứ mỗi lần, dừng ở đỉnh, đọc từng chữ |
| 7 | Thực hành |
| 3 | Lời giải: [bản đã sửa](../06-loi-giai/bai-7-nem-xien-da-sua.html) |

**Chốt:** giao diện đẹp không phải bằng chứng của nội dung đúng. Phần này không được cắt khi trễ giờ.

### 2:43 – 2:55 | Đưa vào lớp học và bài 8

| Phút | Bước |
|:-:|---|
| 2 | Cách đưa học liệu tới học sinh. Học sinh không cần và không nên có tài khoản Claude: điều khoản yêu cầu người dùng từ 18 tuổi |
| 2 | Học sinh khuyết tật: chiếu bản đồ Điện Biên Phủ, **cất chuột**, mời một người chỉ dùng Tab và Enter để gắn một tên. Xem [bài đọc 07](../02-tai-lieu-doc/07-hoc-lieu-cho-hoc-sinh-khuyet-tat.md) |
| 1 | Dữ liệu cá nhân, văn bản liên quan |
| 1 | Bài toán và hướng làm của bài 8 |
| 4 | Thực hành: điền [phiếu kế hoạch dự án](../05-bai-tap/phieu-ke-hoach-du-an.md) |
| 2 | Lời giải: [dự án mẫu](../06-loi-giai/README.md#bài-8-dự-án-mẫu) |

### 2:55 – 3:00 | Tổng kết

Phiếu ra về, ba câu: Tôi sẽ dùng chủ đề nào trước? Vào bài nào, tuần nào? Tôi còn vướng gì?

## Xử lí tình huống

| Tình huống | Cách xử lí |
|---|---|
| Mất mạng | Chuyển sang demo và lời giải ngoại tuyến. Thay hoạt động tạo bằng hoạt động mổ xẻ: mở file, tìm lỗi, viết prompt cải tiến ra giấy. |
| "Sao Claude của tôi khác của bạn bên cạnh?" | Khác gói, khác mô hình, khác chỉ dẫn hoặc bộ nhớ. Cùng một prompt cũng cho kết quả khác nhau mỗi lần |
| Học viên hết lượt dùng | Làm chung máy với bạn cùng cặp, hoặc viết prompt trước và gửi sau khi hạn mức được đặt lại |
| Artifact trắng hoặc báo lỗi | Bấm "Try fixing with Claude" cạnh thông báo lỗi, hoặc dán mô tả: "Trang trắng khi bấm nút X. Hãy tìm nguyên nhân và sửa." |
| Claude chỉ trả lời bằng chữ | Nói rõ: "Hãy tạo một artifact HTML tương tác." Kiểm tra mục Create and edit files trong Settings > Capabilities. |
| Học viên đi nhanh | Sang giai đoạn 2 ngay, không chờ cả lớp |
| Hết giờ mới xong giai đoạn 1 | Bình thường. Lưu trang, gửi prompt giai đoạn 2 ở nhà |
| Nút Nghe không ra tiếng | Các bản mẫu đã có giọng thu sẵn: kiểm tra loa và âm lượng. Trang thầy cô tự làm thì dùng giọng của máy: thử Microsoft Edge khi có mạng, hoặc cài thêm giọng tiếng Việt |
| Trễ giờ | Gộp Chủ đề 4 và 5: mỗi nửa phòng làm một bài rồi trình bày cho nhau (tiết kiệm khoảng 12 phút). Phần làm quen với Claude cũng có thể rút còn 5 phút và gửi bài đọc 05. |

## Sau buổi học

- Gửi [trang web](https://inclusive-ai-pathway.github.io/teacher-workshop.html), link repo và nhóm trao đổi trong ngày.
- Sau hai tuần, hẹn 30 phút trực tuyến: mỗi tổ bộ môn trình bày một học liệu đã dùng trên lớp, kèm một điều học sinh gặp khó.
