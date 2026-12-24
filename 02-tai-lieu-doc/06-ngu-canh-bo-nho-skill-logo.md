# Thiết lập Claude một lần: ngữ cảnh, bộ nhớ, skill và logo trường

*Kiểm tra ngày 24/12/2026. Tên nút có thể khác nhẹ giữa giao diện cũ và mới.*

Mỗi cuộc trò chuyện mới, Claude không tự biết thầy cô dạy lớp nào, trường nào, dùng bộ sách gì. Thông tin đó gọi là **ngữ cảnh** (context). Bài này chỉ cách đặt ngữ cảnh đúng chỗ để không phải nhắc lại.

## Năm lớp ngữ cảnh

| Lớp | Ai viết | Có tác dụng ở đâu | Đặt gì vào đây |
|---|---|---|---|
| **1. System prompt** | Anthropic viết cho claude.ai; nếu dùng API thì mình viết | Mọi cuộc trò chuyện | Quy tắc nền của trợ lí. Trên claude.ai mình không sửa được, chỉ thêm lớp 2 và 3 |
| **2. Chỉ dẫn chung** (Instructions) | Thầy cô | Mọi cuộc trò chuyện của mình | Dạy môn gì, cách xưng hô, luôn dùng tiếng Việt, dấu phẩy thập phân |
| **3. Project** | Thầy cô | Chỉ trong project đó | Chỉ dẫn cho một lớp hoặc một môn, kèm tài liệu: phân phối chương trình, dàn ý, logo |
| **4. Skill** | Thầy cô, đồng nghiệp hoặc Anthropic | Khi Claude thấy yêu cầu khớp với mô tả | Quy trình lặp lại: "mọi học liệu của trường phải có…" |
| **5. Tin nhắn và file** | Thầy cô | Chỉ cuộc trò chuyện này | Yêu cầu cụ thể của lần này |

Hình dung như trường học: system prompt là nội quy có sẵn; chỉ dẫn chung là lời dặn trợ giảng ngày đầu; project là cặp hồ sơ của từng lớp; skill là quy trình in sẵn, cần thì rút ra; tin nhắn là việc hôm nay.

### Đặt chỉ dẫn chung

Bấm tên mình ở góc dưới trái > **Settings > Your Claude > Instructions** (giao diện cũ: Settings > Account > Instructions for Claude). Dán [mẫu chỉ dẫn chung](../05-bai-tap/mau-thiet-lap/chi-dan-chung.md) rồi sửa cho đúng mình.

### Tạo Project

1. Mở **Projects > + New project**, đặt tên theo lớp, ví dụ "Toán 11, năm học 2026 – 2027". Gói miễn phí có tối đa 5 project.
2. Bấm **Set project instructions**, dán [mẫu chỉ dẫn project](../05-bai-tap/mau-thiet-lap/chi-dan-project.md).
3. Bấm **+** để thêm tài liệu: [ngữ cảnh lớp học](../05-bai-tap/mau-thiet-lap/ngu-canh-lop-hoc.md), dàn ý bài dạy, logo.
4. Từ nay tạo cuộc trò chuyện **bên trong** project. Chat ngoài project không thấy tài liệu này.

## Cung cấp ngữ cảnh cho tốt

- **Đưa tài liệu gốc, đừng kể lại.** Dán dàn ý hoặc đính kèm file. Mỗi cuộc trò chuyện nhận tối đa 20 file.
- **Ảnh nằm trong file Word không được đọc.** Claude chỉ lấy phần chữ của .docx. Đề có hình hãy lưu thành PDF hoặc gửi ảnh riêng.
- **Nói rõ mức tin cậy:** "Chỉ dùng số liệu trong file. Thiếu thì hỏi tôi."
- **Ít mà đúng.** Năm trang liên quan tốt hơn cả cuốn sách. Tài liệu dài tốn hạn mức và làm loãng yêu cầu.
- **Mỗi bài một cuộc trò chuyện.** Chat quá dài sẽ được tóm tắt tự động, chi tiết ở đầu có thể rơi mất và tốn nhiều hạn mức hơn.

## Làm sao để Claude nhớ

| Cách | Claude nhớ gì | Lưu ý |
|---|---|---|
| **Chỉ dẫn chung, Project** | Đúng những gì mình viết | Chắc chắn nhất. Dùng cho thông tin quan trọng |
| **Bộ nhớ** (Memory) | Điều Claude tự rút ra từ các cuộc trò chuyện | Bật sẵn ở mọi gói cá nhân. Có thể nhớ thiếu hoặc nhớ sai |
| **"Hãy nhớ rằng…"** | Điều mình vừa dặn | Ví dụ: "Hãy nhớ: lớp 11A2 chưa học đạo hàm." |
| **Tìm chat cũ** | Nội dung các cuộc trò chuyện trước | Chỉ có ở gói trả phí |
| **Phiếu bàn giao** | Tóm tắt do mình yêu cầu | Dùng được mọi gói, mọi công cụ |

Xem và sửa bộ nhớ tại **Settings > Your Claude**, mục bộ nhớ, bấm **Open**. Mỗi project có bộ nhớ riêng. Nên xem lại mỗi tháng và xoá điều sai, cũ hoặc riêng tư.

**Phiếu bàn giao.** Trước khi bỏ một cuộc trò chuyện dài, gửi:

```text
Tóm tắt cuộc trò chuyện này thành phiếu bàn giao để tôi dán sang cuộc trò chuyện mới:
mục tiêu, quyết định đã chốt, công thức và số liệu đã kiểm tra, việc còn lại.
Không quá 200 từ.
```

Dán phiếu này kèm file HTML mới nhất vào cuộc trò chuyện mới là làm tiếp được ngay.

**Không đưa vào bộ nhớ, chỉ dẫn hay project:** họ tên, điểm, hoàn cảnh của học sinh. Xem [an toàn và pháp lí](03-an-toan-phap-li.md).

## Skill: đóng gói cách làm của trường

Skill là một thư mục hướng dẫn mà Claude tự mở khi gặp đúng loại việc. Nội dung tối thiểu là file `SKILL.md`, có thể kèm logo, mẫu, bảng màu.

```text
hoc-lieu-truong/
  SKILL.md            tên, mô tả, quy trình
  resources/
    logo.svg          logo của trường
```

Phần đầu `SKILL.md` có hai dòng quan trọng nhất:

- `name`: tên skill, tối đa 64 kí tự, trùng tên thư mục.
- `description`: skill làm gì và **khi nào dùng**, tối đa 1.024 kí tự. Claude dựa vào dòng này để quyết định có mở skill hay không.

**Tạo skill, ba cách**

1. **Nói với Claude.** Sau khi làm xong một học liệu ưng ý, nhắn: "Biến cách làm trong cuộc trò chuyện này thành một skill." Đọc lại rồi lưu.
2. **Sửa từ mẫu.** Tải [hoc-lieu-truong.zip](../05-bai-tap/mau-thiet-lap/hoc-lieu-truong.zip), thay logo và nội dung, nén lại cả thư mục.
3. **Nhận từ đồng nghiệp.** Gói cá nhân: gửi nhau file zip. Gói Team: chia sẻ trong tổ chức.

**Cài skill:** bật **Code execution and file creation** trong Settings > Capabilities, rồi vào mục Skills hoặc Plugins trên giao diện, chọn thêm và tải file zip lên. Các trang hướng dẫn chính thức hiện mô tả hai đường dẫn khác nhau, tuỳ giao diện tài khoản. Skill dùng được ở mọi gói.

Chỉ cài skill từ người mình tin. Mở `SKILL.md` đọc trước, vì skill có thể chứa lệnh ngoài ý muốn.

**Project hay skill?** Project trả lời "lớp này là ai, đang học gì". Skill trả lời "loại việc này làm thế nào". Dùng cả hai cùng lúc được.

## Đưa logo trường vào học liệu

Artifact chặn ảnh lấy từ trang web khác, nên dán đường dẫn logo thường chỉ ra ô ảnh vỡ. Logo phải được **nhúng thẳng** vào file.

| Cách | Làm thế nào | Khi nào dùng |
|---|---|---|
| **A. Chừa chỗ rồi chèn** (nên dùng) | Dặn Claude đặt `<img src="LOGO_TRUONG" alt="Logo trường">` ở đầu trang. Tải file HTML về, mở [công cụ chèn logo](../05-bai-tap/mau-thiet-lap/chen-logo.html), chọn file và logo | Mọi gói, không tốn hạn mức, logo đúng nguyên bản |
| **B. Đính kèm logo** | Gửi file PNG hoặc SVG nhỏ và nhắn: "Nhúng đúng file logo này vào trang dưới dạng data URI, không vẽ lại" | Khi muốn thấy logo ngay trong Claude |
| **C. Đặt logo trong skill hoặc project** | Để logo trong thư mục `resources` của skill, quy trình ghi rõ vị trí và kích thước | Trường làm nhiều học liệu |
| **D. Design system** | Trong chat, gửi logo, màu, phông và nhờ Claude tạo design system; quản lí ở Settings > Capabilities | Gói trả phí, làm slide và thiết kế |

Ảnh tư liệu làm tương tự: dặn Claude đặt `src="ANH_hue"`, `src="ANH_hoi-an"`…, tải file về rồi mở [công cụ chèn ảnh](../05-bai-tap/mau-thiet-lap/chen-anh.html). Nhớ ghi tác giả và giấy phép dưới mỗi ảnh.

**Chuẩn bị logo:** ưu tiên SVG; nếu là ảnh thì PNG nền trong suốt, cao 200 – 300 px, dưới 100 KB. Ảnh lớn làm tốn hạn mức vì phải chuyển thành chữ.

**Luôn kiểm tra:**

- So logo trong sản phẩm với bản gốc. Nếu không dặn, Claude có thể **tự vẽ lại** một logo gần giống.
- Không để Claude tự tạo logo của trường hoặc của cơ quan khác.
- Trường có quy định sử dụng logo thì theo quy định đó.

Với Word và PowerPoint, đính kèm logo và yêu cầu: "Tạo file .docx, đặt đúng file logo đính kèm ở đầu trang, cao 1,5 cm."

## Danh sách 10 phút

- [ ] Dán chỉ dẫn chung.
- [ ] Tạo một project cho lớp đang dạy, thêm ngữ cảnh lớp học.
- [ ] Mở chat mới trong project, hỏi: "Bạn biết gì về lớp tôi dạy?" để kiểm tra.
- [ ] Làm thử một trang có logo.
- [ ] Mở mục bộ nhớ, xoá điều không muốn lưu.

## Nguồn

- [Chỉ dẫn chung, project, skill](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features) · [Tạo và quản lí project](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Tìm chat cũ và bộ nhớ](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Chat ẩn danh](https://support.claude.com/en/articles/12260368-use-incognito-chats)
- [Dùng skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Tạo skill](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) · [Tạo skill qua trò chuyện](https://academy.claude.com/tutorials/how-to-create-a-skill-with-claude-through-conversation)
- [Gửi file cho Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude) · [Giới hạn độ dài và mức dùng](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- [Artifact và ảnh bên ngoài](https://code.claude.com/docs/en/artifacts) · [Design system](https://support.claude.com/en/articles/14604397) · [System prompt của claude.ai](https://platform.claude.com/docs/en/release-notes/system-prompts)
