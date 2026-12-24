# Làm quen với Claude: gói, so sánh, API và tài khoản

*Giá và tính năng kiểm tra ngày 24/12/2026, tính bằng USD, chưa gồm thuế. Các hãng đổi giá thường xuyên, hãy mở lại liên kết ở cuối bài trước khi mua.*

## Claude là gì

Claude là trợ lí AI của công ty Anthropic, dùng qua trang [claude.ai](https://claude.ai), ứng dụng máy tính và điện thoại. Giáo viên có thể trò chuyện, gửi file, soạn tài liệu và tạo artifact: trang tương tác chạy được ngay cạnh khung chat.

Bên trong Claude có nhiều mô hình. **Haiku** nhanh, hợp việc ngắn. **Sonnet** cân bằng, đủ cho phần lớn học liệu. **Opus** mạnh hơn cho việc dài và khó, có từ gói Pro.

Claude viết trôi chảy cả khi sai. Công thức, ngày tháng, trích dẫn và số liệu luôn cần giáo viên kiểm tra.

## Các gói Claude

| Gói | Giá mỗi tháng | Mức dùng | Hợp với ai |
|---|---|---|---|
| **Free** | 0 | Giới hạn theo 5 giờ và theo tuần | Bắt đầu, làm vài học liệu mỗi tuần. Có artifact, bộ nhớ, tìm web, tối đa 5 project |
| **Pro** | 20 (17 nếu trả năm) | Cao hơn Free, có Opus | Giáo viên soạn học liệu hằng tuần |
| **Max** | 100 | 5 lần Pro | Người dùng gần như cả ngày |
| **Ultra** | 200 | 10 lần Pro theo tuần | Công việc rất nặng, hiếm khi cần cho giáo viên |
| **Team** | 25/người (20 nếu trả năm) | Mỗi người có hạn mức riêng, cao hơn Pro | Tổ bộ môn hoặc trường, từ 2 đến 150 người |
| **Enterprise** | 20/người, trả năm, cộng phí theo mức dùng | Tính theo giá API | Tổ chức từ 20 người, cần quản trị chặt |
| **Education** | Liên hệ | Toàn trường | Trang giới thiệu hướng tới đại học |

Chương trình Claude for Teachers miễn phí hiện chỉ dành cho giáo viên K-12 đã xác minh tại Hoa Kì, nên giáo viên Việt Nam chưa đăng kí được.

**Gợi ý:** bắt đầu bằng Free. Chỉ nâng lên Pro khi thường xuyên hết lượt giữa chừng. Buổi tập huấn này làm được trọn vẹn bằng gói Free.

## So sánh với ChatGPT, Gemini, DeepSeek và Kimi

| | Claude | ChatGPT | Gemini | DeepSeek | Kimi |
|---|---|---|---|---|---|
| Hãng | Anthropic (Hoa Kì) | OpenAI (Hoa Kì) | Google (Hoa Kì) | DeepSeek (Trung Quốc) | Moonshot AI (Trung Quốc) |
| Gói cá nhân, USD/tháng | 0; 20; 100; 200 | 0; 8; 20; từ 100 | 0; 4,99; 19,99; 99,99; 199,99 | Chưa kiểm được trang giá chính thức | 0; 19; 39; 99; 199 |
| Trang HTML tương tác | Artifacts | Xem trước khối mã HTML, React trong chat | Canvas | Chưa kiểm chứng | Gói trả phí có dựng web 3D và đưa trang lên mạng |
| Điểm đáng chú ý | Artifact mở lại, sửa tiếp, tải về; Project, Skill | Hệ sinh thái rộng, có gói Go giá thấp | Gắn với Gmail, Docs, Drive; tài khoản trường dùng được cho học sinh | Mô hình trọng số mở, giấy phép MIT | Ngữ cảnh tới 1 triệu token (K3.2 Flash, 22/12/2026); gói miễn phí có 2 project, 500 MB |
| Cần lưu ý | Người dùng từ 18 tuổi | Gói Go có thể có quảng cáo; gói cho giáo viên phổ thông chỉ ở Hoa Kì | Một số tính năng yêu cầu 18 tuổi | Chính sách ghi dữ liệu lưu tại Trung Quốc; có quyền từ chối dùng để huấn luyện | Đọc kĩ chính sách dữ liệu trước khi dùng |

Bảng này so **tính năng và điều kiện sử dụng**, không xếp hạng chất lượng. Tài liệu này không chạy thử nghiệm đối chiếu, và thứ hạng trên mạng thay đổi theo từng tháng.

### Tự so sánh trong 10 phút

1. Chọn một prompt đủ sáu phần của môn mình, có sẵn kết quả kiểm tra.
2. Gửi nguyên văn cho hai công cụ.
3. Chấm theo [phiếu kiểm định](../01-tai-lieu-dao-tao/04-phieu-kiem-dinh.md): đúng kiến thức, đúng tiếng Việt, chạy được trên điện thoại, sửa theo ý có được không.
4. Chọn công cụ thắng ở việc *thầy cô hay làm*. Trường đã dùng Google Workspace thì Gemini có lợi thế sẵn tài khoản.

Kĩ năng học hôm nay (prompt sáu phần, tính tay, kiểm định) dùng được với mọi công cụ.

## Chat, API và dịch vụ của bên khác

| | Claude chat (claude.ai) | Claude API | Claude qua dịch vụ khác |
|---|---|---|---|
| Là gì | Ứng dụng làm sẵn | Cổng để phần mềm gọi Claude | Sản phẩm của hãng khác có dùng Claude: Microsoft 365 Copilot, Poe; hoặc nền tảng đám mây Amazon Bedrock, Google Cloud, Microsoft Foundry |
| Trả tiền | Thuê bao cố định | Theo lượng chữ vào và ra (token) | Theo gói của hãng đó |
| Có artifact, Project, bộ nhớ | Có | Không có sẵn, phải tự lập trình | Tuỳ dịch vụ, thường khác hoặc không có |
| System prompt | Anthropic viết sẵn, mình thêm chỉ dẫn | Mình tự viết | Hãng đó viết, mình thường không thấy |
| Dữ liệu đi qua | Anthropic | Anthropic, theo điều khoản thương mại | Thêm một bên trung gian, có điều khoản riêng |
| Hợp với | Giáo viên soạn bài | Tổ Tin học làm phần mềm cho trường | Trường đã mua sẵn dịch vụ đó |

**Vì sao cùng là Claude mà trả lời khác nhau?** Dịch vụ trung gian có thể chọn phiên bản mô hình khác, thêm system prompt riêng, giới hạn độ dài và không có artifact. Khi so sánh, hãy hỏi: đang chạy mô hình nào, có tạo được trang tương tác không, dữ liệu đi đâu.

**Hai điều hay nhầm**

- Thuê bao Pro **không** gồm API. API tính tiền riêng qua Claude Console. Max, Ultra và Team có kèm một khoản tín dụng API hằng tháng.
- Trong Microsoft 365 Copilot, Claude được bật sẵn cho phần lớn tổ chức thương mại. Quản trị viên có thể tắt, và một số mô hình phải bật riêng.

**Ước lượng chi phí API.** Giá niêm yết của Sonnet là 2 USD cho một triệu token vào và 10 USD cho một triệu token ra. Một trang mô phỏng khoảng 10.000 token đầu ra tốn khoảng 0,1 USD, chưa kể phần mô hình suy nghĩ và các lượt sửa.

**Cẩn thận với nơi bán lại.** Trang "Claude giá rẻ", tài khoản dùng chung hoặc bán khoá API không rõ nguồn có thể đọc toàn bộ nội dung thầy cô gửi và biến mất bất cứ lúc nào.

## Tài khoản riêng hay dùng chung

**Dùng chung một tài khoản cá nhân là vi phạm điều khoản.** Điều khoản người dùng cá nhân ghi rõ không được đưa thông tin đăng nhập, khoá API cho người khác, cũng không cho người khác dùng tài khoản của mình. Ngoài điều khoản, còn có bốn rắc rối thực tế:

- Người này đọc được mọi cuộc trò chuyện và file của người kia.
- Bộ nhớ bị trộn: Claude tưởng cô dạy Văn cũng dạy Hoá.
- Hạn mức chung hết rất nhanh, một người làm bản đồ là cả tổ phải chờ.
- Tài khoản có thể bị khoá, kéo theo toàn bộ học liệu.

| Cách làm | Nên hay không |
|---|---|
| Mỗi người một tài khoản Free, chia sẻ **file HTML và prompt** | Nên. Tốn 0 đồng, đủ cho phần lớn tổ bộ môn |
| Gói Team: mỗi người một chỗ, có project chung, một hoá đơn | Nên, khi tổ dùng thường xuyên và cần kho tài liệu chung |
| Hai người ngồi cạnh nhau, chủ tài khoản gõ, người kia góp ý | Được. Đây là cách làm theo cặp trong buổi tập huấn |
| Cả tổ góp tiền mua một tài khoản Pro, đưa mật khẩu cho nhau | Không. Vi phạm điều khoản và lộ dữ liệu |
| Cho học sinh mượn tài khoản giáo viên | Không. Người dùng phải từ 18 tuổi |

Trong gói Team, mỗi chỗ dành cho một người cụ thể và hạn mức không chuyển cho nhau được.

### Bốn cài đặt nên làm ngay

1. Bật xác thực hai lớp cho email dùng để đăng nhập.
2. Vào **Settings > Privacy**, xem mục cho phép dùng hội thoại để cải thiện mô hình và tự quyết định bật hay tắt. Nếu bật, dữ liệu được giữ tới 5 năm; nếu tắt, hội thoại vẫn nằm trong lịch sử tới khi thầy cô xoá, rồi được gỡ khỏi máy chủ trong 30 ngày.
3. Đăng xuất sau khi dùng máy của trường.
4. Dùng **chat ẩn danh** (biểu tượng con ma) cho việc không muốn lưu vào bộ nhớ. Dữ liệu cá nhân của học sinh thì không nhập ở bất kì chế độ nào.

Gói Team, Enterprise và API theo điều khoản thương mại, tách khỏi chính sách huấn luyện của gói cá nhân.

## Nguồn

- [Giá các gói Claude](https://claude.com/pricing) · [Gói Team](https://support.claude.com/en/articles/9266767-what-is-the-team-plan) · [Giá API theo mô hình](https://platform.claude.com/docs/en/models/overview)
- [Vì sao API tính tiền riêng](https://support.claude.com/en/articles/9876003-i-have-a-paid-claude-subscription-pro-max-team-or-enterprise-plans-why-do-i-have-to-pay-separately-to-use-the-claude-api-and-console)
- [Điều khoản người dùng cá nhân](https://www.anthropic.com/legal/consumer-terms) · [Thời hạn lưu dữ liệu](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data) · [Cài đặt cải thiện mô hình](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings)
- [Giá ChatGPT](https://chatgpt.com/pricing/) · [Khối mã và xem trước trong ChatGPT](https://help.openai.com/en/articles/20001246-working-with-writing-blocks-and-code-blocks-in-chatgpt)
- [Giá Gemini](https://gemini.google/subscriptions/) · [Canvas](https://support.google.com/gemini/answer/16047321?hl=en) · [Gemini với tài khoản trường học](https://support.google.com/gemini/answer/14620100?hl=en-GB&co=DASHER._Family%3DEducation)
- [Chính sách dữ liệu của DeepSeek](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html) (cập nhật 10/2/2026)
- [Giá và quyền lợi các gói Kimi](https://www.kimi.com/membership/pricing) · [Kimi K3.2 Flash, tin ngày 22/12/2026](https://www.bloomberg.com/news/articles/2026-12-22/moonshot-unveils-new-ai-model-with-focus-on-speed-affordability-mxy2v6q2)
- [Claude trong Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/connect-to-ai-subprocessor) · [Trung tâm quyền riêng tư của Poe](https://poe.com/pages/privacy-center)
