# **Tóm tắt Writing Rules – Quy tắc viết nội dung của Waku**

## **1. Writing Rules là gì?**

`Writing Rules` là bộ quy tắc chuẩn hóa cách viết nội dung trong toàn bộ dự án Waku.

Các quy tắc này áp dụng cho:

- Tài liệu kỹ thuật (Documentation).
- Nội dung giao diện Dashboard và CLI.
- Nội dung bên trong `SKILL.md`.
- Mô tả Pull Request (PR).
- Commit messages.

**Mục tiêu:** Giúp một developer mới hiểu đúng vấn đề trong vòng 30 giây và có thể bắt tay xây dựng ngay mà không cần hỏi thêm.

Hãy tưởng tượng người đọc vừa mở repository lần đầu. Họ chưa biết Waku là gì, chưa hiểu kiến trúc dự án và chỉ có một khoảng thời gian ngắn để tìm thông tin. Vì vậy, nội dung phải trực tiếp, rõ ràng và có thể hành động ngay.

## **2. Quy tắc viết nội dung**

Waku đưa ra 11 quy tắc chính.

### **1. Mỗi câu phải có chủ ngữ, động từ và đối tượng**

Một câu phải trả lời được ai thực hiện hành động gì lên đối tượng nào.

| Không nên                                   | Nên viết                                                |
| ------------------------------------------- | ------------------------------------------------------- |
| This is the first screen that shows anyone. | This is the first screen that shows the failure reason. |

Câu đầu tiên không nói rõ màn hình hiển thị nội dung gì. Câu thứ hai xác định rõ đối tượng mà màn hình hiển thị.

### **2. Không sử dụng danh từ trừu tượng thiếu ngữ cảnh**

Tránh những cụm từ như:

- The count.
- The payoff.
- The flow.
- The real thing.

Thay vào đó, hãy diễn đạt bằng thông tin cụ thể.

Ví dụ:

- Không nên: `The count is the payoff.`
- Nên: `This number is what the user has been waiting for: 3 files produced 6 memories.`

Người đọc cần biết con số đó đại diện cho điều gì, thay vì phải tự suy luận.

### **3. Không viết câu thiếu thành phần**

Không sử dụng những câu chỉ gồm vài cụm từ ngắn nhưng thiếu chủ ngữ và động từ.

Ví dụ:

- Không nên: `Borrowed, not rebuilt.`
- Không nên: `Quiet, not disabled.`

Hãy viết thành câu hoàn chỉnh để người đọc hiểu chính xác hành động hoặc trạng thái đang được mô tả.

### **4. Mỗi câu chỉ thực hiện một nhiệm vụ**

Không trộn lẫn mô tả và đánh giá trong cùng một câu.

Ví dụ, khi mô tả giao diện:

- Phần mô tả chỉ nói giao diện hiển thị những gì.
- Phần đánh giá phải nằm trong một khu vực riêng có nhãn rõ ràng.

Điều này giúp người đọc phân biệt được thông tin thực tế và nhận xét của người viết.

### **5. Không bóp méo câu để tạo ấn tượng**

Không đảo ngược cấu trúc, rút gọn hoặc lược bỏ từ ngữ chỉ để tạo ra một câu kết mạnh mẽ.

Waku ưu tiên câu trần thuật đơn giản, trực tiếp và đầy đủ.

Ví dụ:

Thay vì cố tạo ra những câu ngắn mang tính khẩu hiệu, hãy diễn đạt đầy đủ ai làm gì và chuyện gì xảy ra.

### **6. Mỗi câu phải trả lời được: Ai làm gì với cái gì?**

Đây là cách kiểm tra chất lượng câu viết.

Ví dụ:

`The user uploads three files.`

- Ai? User.
- Làm gì? Uploads.
- Với cái gì? Three files.

Nếu câu không trả lời được ba câu hỏi này, hãy viết lại hoặc loại bỏ câu đó.

### **7. Đưa kết luận lên đầu tiên**

Đừng bắt người đọc phải đọc hết một đoạn mới hiểu được ý chính.

Ví dụ:

Không nên

The person has nothing to look at while we read the three files, so we are proposing a screen. This screen does not exist yet.

Nên viết

This screen does not exist yet. The person has nothing to look at while we read the three files, so we are proposing one.

Cách viết thứ hai đưa ra kết luận ngay trong câu đầu tiên. Người đọc hiểu vấn đề trước khi đọc phần giải thích.

### **8. Viết về sản phẩm, không viết về tài liệu**

Người đọc muốn hiểu sản phẩm hoạt động như thế nào, chứ không muốn biết người viết đã tạo tài liệu ra sao.

Ví dụ:

\- Không nên: `A dashed edge marks every control the prototype does not answer for.`

Câu này mô tả cách tài liệu hoặc prototype biểu diễn thông tin, thay vì giải thích hành vi thực tế của sản phẩm.

**Nguyên tắc:** Nếu một câu chỉ mô tả tài liệu, cách xây dựng tài liệu hoặc những gì tài liệu chưa thể hiện, hãy xóa câu đó thay vì cố chỉnh sửa.

### **9. Sử dụng từ ngữ mà người đọc đã quen thuộc**

Không sử dụng tên nội bộ của module, database table hoặc background job khi người đọc không cần biết những chi tiết đó.

Ví dụ:

Ngôn ngữ nội bộ

`A file took too long and the reaper stopped it.`

Ngôn ngữ người dùng

`A file hangs long enough that we give up on it.`

Câu thứ hai mô tả trải nghiệm mà người dùng thực sự gặp phải, thay vì bắt họ hiểu thuật ngữ kỹ thuật bên trong hệ thống.

### **10. Trích dẫn đúng nội dung trên màn hình và sử dụng con số cụ thể**

Khi mô tả UI, hãy sử dụng đúng nội dung mà người dùng nhìn thấy.

Ví dụ:

- Không nên: `It says how many files were queued, and stops there.`
- Nên: `The person sends three files, sees '3 files queued,' and never hears another word.`

Quy tắc này có hai yêu cầu:

1. Trích dẫn chính xác nội dung hiển thị trên giao diện.
2. Sử dụng con số cụ thể thay vì mô tả chung chung.

Ngoài ra, hãy chọn một ví dụ và sử dụng nhất quán ví dụ đó trong toàn bộ tài liệu.

### **11. Mọi tuyên bố về sản phẩm phải đúng với code**

Không được mô tả hành vi của sản phẩm dựa trên suy đoán hoặc mong muốn thiết kế.

Ví dụ:

Tài liệu viết:

`Dead controls drop to the disabled colour.`

Nhưng code thực tế lại áp dụng `opacity` và `grayscale filter`, trong khi Design System cấm cả hai.

Như vậy, tài liệu đã mô tả sai sản phẩm.

**Nguyên tắc:** Trước khi phát hành tài liệu, hãy kiểm tra code để xác nhận mọi tuyên bố về hành vi sản phẩm.

## **3. Quy tắc đặt tên (Naming)**

Waku yêu cầu sử dụng một nhãn duy nhất cho mỗi trạng thái.

Ví dụ:

- Không nên: `SENT / Just sent`
- Nên: `Just sent` hoặc `SENT`

Không nên sử dụng hai nhãn để diễn đạt cùng một trạng thái. Hãy chọn một nhãn và sử dụng nhất quán trên toàn bộ hệ thống.

### **Không đặt tên theo thuộc tính có thể thay đổi**

Ví dụ, không nên đặt tên một biểu tượng là `orange diamond`.

Vì màu sắc có thể thay đổi theo Light Theme và Dark Theme. Khi người dùng chuyển theme, tên `orange diamond` có thể không còn chính xác.

Hãy đặt tên dựa trên ý nghĩa hoặc chức năng ổn định của biểu tượng.

## **4. Quy tắc về chú giải (Legends)**

Legend là phần giải thích ý nghĩa của các ký hiệu xuất hiện trong tài liệu hoặc sơ đồ.

Waku yêu cầu:

- Chỉ giải thích những ký hiệu thực sự xuất hiện.
- Xóa những mục chú giải không được sử dụng.
- Không thêm chú giải chỉ để làm tài liệu trông đầy đủ hơn.

Ví dụ: Nếu sơ đồ chỉ sử dụng ba loại đường nối, Legend chỉ cần giải thích ba loại đường nối đó.

## **5. Những quy tắc khác được quản lý ở đâu?**

Không phải tất cả quy tắc viết đều nằm trong `Writing Rules`.

| Nội dung         | Nơi quy định                                  |
| ---------------- | --------------------------------------------- |
| Commit messages  | `conventions.md`, mục 5 – Git Commits and PRs |
| Mô tả `SKILL.md` | Phần Skill trong `CONTRIBUTING.md`            |

Đặc biệt, mô tả `SKILL.md` phải tuân thủ quy định trong `CONTRIBUTING.md` vì dự án có một bài kiểm tra xác định những message nào sẽ được tải skill.

## **6. Tổng kết: Tư duy cốt lõi của Writing Rules**

Có thể cô đọng 11 quy tắc thành 5 nguyên tắc:

**1. Rõ ràng**

Viết câu có chủ ngữ, động từ và đối tượng cụ thể.

**2. Trực tiếp**

Đưa kết luận lên đầu, không bắt người đọc tự suy luận.

**3. Lấy người đọc làm trung tâm**

Sử dụng ngôn ngữ người dùng hiểu, không lạm dụng thuật ngữ nội bộ.

**4. Chính xác**

Mọi thông tin mô tả sản phẩm phải khớp với code thực tế.

**5. Nhất quán**

Sử dụng một tên cho mỗi trạng thái và giữ cách diễn đạt thống nhất.

## **7. Liên hệ với dự án AI Agent Harness**

Writing Rules không chỉ hữu ích khi viết tài liệu. Bạn có thể áp dụng chúng để thiết kế cách Agent giao tiếp với người dùng.

Ví dụ, khi xây dựng Stock Analysis Agent:

Agent trả lời chưa tốt

"The analysis is complete. The result is positive. Several factors contributed to the outcome."

Agent trả lời tốt hơn

"VND tăng 3% trong phiên giao dịch hôm nay. Giá cổ phiếu tăng cùng thanh khoản cao hơn mức trung bình 20 phiên. Nhà đầu tư nên kiểm tra thêm kết quả kinh doanh và xu hướng thị trường trước khi quyết định mua."

Câu trả lời thứ hai đưa ra thông tin cụ thể, sử dụng con số, giải thích nguyên nhân và đưa ra hành động tiếp theo. Tuy nhiên, Agent vẫn phải kiểm tra dữ liệu thực tế trước khi đưa ra nhận định.

**Bài học quan trọng:** Một Agent thông minh không chỉ cần suy luận tốt. Agent còn phải trình bày kết quả sao cho người dùng hiểu nhanh, kiểm chứng được và biết phải làm gì tiếp theo.
