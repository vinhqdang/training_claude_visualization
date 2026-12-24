# Mô phỏng và trực quan hoá kiến thức với Claude Artifacts

Bộ tài liệu tập huấn 3 giờ cho giáo viên Trường THPT Trần Phú, Hà Nội, tháng 1/2027. Toàn bộ nội dung bằng tiếng Việt, tính năng của Claude được kiểm tra lần cuối ngày 24/12/2026.

**Trang web:** [inclusive-ai-pathway.github.io/teacher-workshop.html](https://inclusive-ai-pathway.github.io/teacher-workshop.html). Buổi tập huấn là một hoạt động cộng đồng của dự án [Inclusive AI Pathway (Cất Cánh)](https://inclusive-ai-pathway.github.io/).

> **Lưu ý:** Nội dung chỉ mang tính minh hoạ (demo) và có thể chưa hoàn toàn chính xác. Kiến thức Vật lí, Hoá học, Sinh học, Lịch sử, Địa lí… trong tài liệu có thể có sai sót. Thầy cô cần đối chiếu công thức, số liệu và sự kiện với sách giáo khoa hoặc nguồn chính thức trước khi dùng trên lớp.

![Sáu demo của buổi tập huấn](hinh/tong-quan.png)

## Sáu chủ đề

| # | Chủ đề | Demo | Bài tập | Giai đoạn 1 | Giai đoạn 2 |
|---|---|---|---|---|---|
| 1 | Thí nghiệm ảo | [Con lắc đơn, đo g](04-demo/01-vat-li-con-lac-don.html) (Vật lí 11) | [Chuẩn độ acid – base](05-bai-tap/README.md#bài-1-thí-nghiệm-ảo-chuẩn-độ-acid--base) (Hoá học 11) | [Khung cơ bản](06-loi-giai/bai-1-chuan-do-axit-bazo.html) | [Phản ứng ở cấp phân tử](06-loi-giai/bai-1-nang-cap-phan-ung-phan-tu.html) |
| 2 | Mô hình 3D | [Hình dạng phân tử](04-demo/02-hoa-hoc-phan-tu-3d.html) (Hoá học 10) | [Hình chóp và thiết diện](05-bai-tap/README.md#bài-2-mô-hình-3d-hình-chóp-và-thiết-diện) (Toán 11) | [Khung cơ bản](06-loi-giai/bai-2-hinh-chop-thiet-dien.html) | [Cắt khối chóp](06-loi-giai/bai-2-nang-cap-cat-khoi-chop.html) |
| 3 | Đồ thị động | [Hàm số bậc ba](04-demo/03-toan-khao-sat-ham-so.html) (Toán 12) | [Dao động điều hoà](05-bai-tap/README.md#bài-3-đồ-thị-động-dao-động-điều-hoà) (Vật lí 11) | [Khung cơ bản](06-loi-giai/bai-3-do-thi-dao-dong.html) | [Từ lò xo đến đồ thị](06-loi-giai/bai-3-nang-cap-con-lac-lo-xo.html) |
| 4 | Sơ đồ tư duy | [Truyện ngắn *Chí Phèo*](04-demo/04-ngu-van-so-do-tu-duy.html) (Ngữ văn 11) | [Cơ chế di truyền phân tử](05-bai-tap/README.md#bài-4-sơ-đồ-tư-duy-cơ-chế-di-truyền-phân-tử) (Sinh học 12) | [Khung cơ bản](06-loi-giai/bai-4-so-do-tu-duy-di-truyen.html) | [Từ gene đến protein](06-loi-giai/bai-4-nang-cap-tu-gene-den-protein.html) |
| 5 | Dòng thời gian | [Việt Nam 1945 – 1975, có ảnh](04-demo/05b-lich-su-dong-thoi-gian-co-anh.html) (Lịch sử 12) | [Chiến dịch Điện Biên Phủ](05-bai-tap/README.md#bài-5-dòng-thời-gian-chiến-dịch-điện-biên-phủ) (Lịch sử 12) | [Khung cơ bản](06-loi-giai/bai-5-dong-thoi-gian-dien-bien-phu.html) | [Bản đồ chiến dịch theo từng mốc](06-loi-giai/bai-5-nang-cap-ban-do-dien-bien-phu.html) |
| 6 | Bản đồ tương tác | [34 tỉnh, thành phố](04-demo/06-dia-li-ban-do-34-tinh.html) (Địa lí 12) | [Di sản thế giới tại Việt Nam](05-bai-tap/README.md#bài-6-bản-đồ-tương-tác-di-sản-thế-giới-tại-việt-nam) (Địa lí 12) | [Khung cơ bản](06-loi-giai/bai-6-ban-do-di-san.html) | [Di sản thế giới qua ảnh](06-loi-giai/bai-6-nang-cap-di-san-co-anh.html) |

Sáu bài tập trải đều sáu môn: Hoá học, Toán, Vật lí, Sinh học, Lịch sử, Địa lí. [Bài 0](05-bai-tap/README.md#bài-0-thiết-lập-claude-một-lần-học-liệu-có-logo-trường) thiết lập project và logo trường. Thêm [bài 7](05-bai-tap/README.md#bài-7-tìm-sáu-lỗi) tìm sáu lỗi trong một mô phỏng ném xiên và [bài 8](05-bai-tap/README.md#bài-8-dự-án-học-liệu-cho-bài-dạy-của-tôi) làm học liệu cho bài dạy của chính mình.

## Kiến thức nền

| Câu hỏi | Trả lời ở |
|---|---|
| Claude có những gói nào? Khác ChatGPT, Gemini, DeepSeek, Kimi ra sao? | [Làm quen với Claude](02-tai-lieu-doc/05-lam-quen-claude.md) |
| Dùng chat, gọi API hay dùng qua dịch vụ khác? Tài khoản chung được không? | [Làm quen với Claude](02-tai-lieu-doc/05-lam-quen-claude.md#chat-api-và-dịch-vụ-của-bên-khác) |
| System prompt, ngữ cảnh, bộ nhớ, project, skill là gì? | [Thiết lập một lần](02-tai-lieu-doc/06-ngu-canh-bo-nho-skill-logo.md) |
| Đưa logo trường vào sản phẩm thế nào? | [Hướng dẫn](02-tai-lieu-doc/06-ngu-canh-bo-nho-skill-logo.md#đưa-logo-trường-vào-học-liệu), [công cụ chèn logo](05-bai-tap/mau-thiet-lap/chen-logo.html), [bộ mẫu thiết lập](05-bai-tap/mau-thiet-lap/) |

## Cách tổ chức bài tập

Mỗi bài có hai giai đoạn. **Giai đoạn 1** là khung cơ bản chạy đúng. **Giai đoạn 2** là nâng cấp: xoá nhãn rồi kéo thả, ảnh thật, thử thách, giọng đọc cho học sinh khuyết tật.

Mọi bài đi theo bốn bước: **Bài toán → Hướng làm → Thầy cô thực hành → Lời giải**. Đề bài có sẵn tiêu chí tự kiểm tra và bảng tự gỡ khi vướng, nên giảng viên được nghỉ khoảng 73 phút trong các giờ thực hành. [Trang đếm giờ](01-tai-lieu-dao-tao/dem-gio-thuc-hanh.html) chiếu lên màn hình sẽ tự hướng dẫn lớp trong lúc đó.

## Bắt đầu từ đâu

**Mở demo:** vào [trang web](https://inclusive-ai-pathway.github.io/teacher-workshop.html). Khi không có mạng, bấm **Code > Download ZIP**, giải nén rồi mở `index.html` bằng Chrome, Edge hoặc Firefox. Bấm vào file `.html` ngay trên GitHub chỉ thấy mã nguồn.

**Giảng viên** đọc theo thứ tự: [kịch bản 180 phút](01-tai-lieu-dao-tao/01-kich-ban-giang-vien.md) → [chuẩn bị kĩ thuật](01-tai-lieu-dao-tao/05-chuan-bi-ky-thuat.md) → [slide](03-slides/).

**Học viên** đọc trước [Artifacts, cập nhật 12/2026](02-tai-lieu-doc/01-artifacts-cap-nhat-12-2026.md) (10 phút), mang theo máy tính xách tay và dàn ý một bài sắp dạy.

## Cấu trúc

| Thư mục | Nội dung |
|---|---|
| [`01-tai-lieu-dao-tao/`](01-tai-lieu-dao-tao/) | [Kịch bản giảng viên](01-tai-lieu-dao-tao/01-kich-ban-giang-vien.md), [sổ tay học viên](01-tai-lieu-dao-tao/02-so-tay-hoc-vien.md), [thư viện prompt](01-tai-lieu-dao-tao/03-thu-vien-prompt.md), [phiếu kiểm định](01-tai-lieu-dao-tao/04-phieu-kiem-dinh.md), [chuẩn bị kĩ thuật](01-tai-lieu-dao-tao/05-chuan-bi-ky-thuat.md), [trang đếm giờ](01-tai-lieu-dao-tao/dem-gio-thuc-hanh.html) |
| [`02-tai-lieu-doc/`](02-tai-lieu-doc/) | [Tính năng tới 12/2026](02-tai-lieu-doc/01-artifacts-cap-nhat-12-2026.md), [cơ sở sư phạm](02-tai-lieu-doc/02-co-so-su-pham.md), [an toàn và pháp lí](02-tai-lieu-doc/03-an-toan-phap-li.md), [gói, so sánh, tài khoản](02-tai-lieu-doc/05-lam-quen-claude.md), [ngữ cảnh, bộ nhớ, skill, logo](02-tai-lieu-doc/06-ngu-canh-bo-nho-skill-logo.md), [học liệu cho học sinh khuyết tật](02-tai-lieu-doc/07-hoc-lieu-cho-hoc-sinh-khuyet-tat.md), [tài liệu tham khảo](02-tai-lieu-doc/04-tai-lieu-tham-khao.md) |
| [`03-slides/`](03-slides/) | 74 slide, có ghi chú người nói: [PowerPoint](03-slides/tap-huan-claude-artifacts.pptx), [PDF](03-slides/tap-huan-claude-artifacts.pdf) |
| [`04-demo/`](04-demo/) | Sáu demo tương tác, thêm một bản dòng thời gian có ảnh |
| [`05-bai-tap/`](05-bai-tap/) | [Chín bài tập](05-bai-tap/README.md), [phiếu học tập mẫu](05-bai-tap/phieu-hoc-tap-mau.md), [phiếu kế hoạch dự án](05-bai-tap/phieu-ke-hoach-du-an.md), [mẫu thiết lập](05-bai-tap/mau-thiet-lap/) (chỉ dẫn, ngữ cảnh, skill, công cụ chèn logo và [chèn ảnh](05-bai-tap/mau-thiet-lap/chen-anh.html)), dữ liệu bản đồ |
| [`06-loi-giai/`](06-loi-giai/) | [Prompt mẫu, cách kiểm tra, lỗi thường gặp](06-loi-giai/README.md) và sản phẩm chạy được của cả hai giai đoạn |
| [`ban-in/`](ban-in/) | Bản Word của sổ tay, bài làm quen và thiết lập Claude, thư viện prompt, bài tập và các phiếu để in |

Trang [`index.html`](index.html) dẫn tới mọi demo, bài tập, lời giải và bản in. Ảnh minh hoạ nằm trong [`hinh/`](hinh/).

## Lịch 180 phút

| Thời gian | Nội dung |
|---|---|
| 0:00 – 0:14 | Mở đầu, làm quen với Claude: gói, so sánh, API, tài khoản |
| 0:14 – 0:26 | Artifacts là gì, khung prompt 6 phần |
| 0:26 – 0:40 | Thiết lập một lần: ngữ cảnh, bộ nhớ, skill, logo trường |
| 0:40 – 1:32 | Chủ đề 1 – 3: thí nghiệm ảo, mô hình 3D, đồ thị động |
| 1:32 – 1:42 | Giải lao |
| 1:42 – 2:31 | Chủ đề 4 – 6: sơ đồ tư duy, dòng thời gian, bản đồ tương tác |
| 2:31 – 2:43 | Kiểm định: tìm sáu lỗi |
| 2:43 – 3:00 | Đưa vào lớp học, học sinh khuyết tật, dự án, tổng kết |

## Lưu ý khi sử dụng

- **Kiểm tra trước khi dạy.** Demo là học liệu minh hoạ, giáo viên bộ môn cần rà lại theo [phiếu kiểm định](01-tai-lieu-dao-tao/04-phieu-kiem-dinh.md).
- **Học sinh không cần tài khoản Claude.** Điều khoản yêu cầu người dùng từ 18 tuổi; học sinh dùng file HTML đã hoàn thiện.
- **File `bai-7-nem-xien-co-loi.html` cố ý sai.** Không dùng để dạy kiến thức.
- **Giá và tính năng** trong bài so sánh được kiểm tra ngày 24/12/2026, riêng giá của DeepSeek chưa kiểm được. Bài này không xếp hạng chất lượng các công cụ.
- **Giọng đọc tiếng Việt** tuỳ máy và trình duyệt. Hãy thử trên máy học sinh sẽ dùng.
- **Bản đồ Điện Biên Phủ** là sơ đồ: vị trí, vùng kiểm soát và mũi tiến công chỉ gần đúng.
- **Bản đồ** có ranh giới giản lược, chỉ để minh hoạ, không có giá trị pháp lí.
- **Tính năng và gói dịch vụ của Claude thay đổi thường xuyên.** Kiểm tra lại các liên kết chính thức trước buổi học.

## Giấy phép

Xem [LICENSE](LICENSE). Thư viện three.js dùng giấy phép MIT; dữ liệu ranh giới từ Natural Earth thuộc phạm vi công cộng. Ảnh di sản và ảnh tư liệu lấy từ Wikimedia Commons, mỗi ảnh một giấy phép riêng: xem [nguồn và giấy phép ảnh](hinh/tu-lieu/NGUON-ANH.html).
