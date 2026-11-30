# **Tóm tắt Conventions – Quy tắc phát triển dự án Waku Agent**

## **1. Conventions là gì?**

`Conventions` là bộ quy tắc hướng dẫn cách con người và AI Agent cùng phát triển dự án Waku.

Hãy tưởng tượng đây là **sổ tay hướng dẫn làm việc của một đội kỹ sư phần mềm**.

Nó quy định:

- Khi nào được sửa code trực tiếp?
- Khi nào cần lên kế hoạch trước?
- Khi nào phải xin ý kiến trước khi thay đổi kiến trúc?
- Viết test như thế nào?
- Tổ chức code và tài liệu ra sao?
- Commit và tạo Pull Request như thế nào?

Mục tiêu là giúp dự án phát triển mà không trở nên phức tạp, khó bảo trì.

## **2. Mức độ quy trình khi thay đổi code**

Không phải thay đổi nào cũng cần quy trình giống nhau. Thay đổi càng ảnh hưởng lớn thì càng cần chuẩn bị kỹ.

Có 3 cấp độ:

Level 1 – Direct

**Sửa trực tiếp**

Ví dụ: sửa bug, sửa nội dung, thêm test, thêm provider.

→ Có thể code và tạo Pull Request ngay. Test và review sẽ kiểm tra chất lượng.

Level 2 – Short plan

**Lên kế hoạch ngắn trước**

Ví dụ: thêm gateway, dashboard hoặc một tool tùy chọn.

→ Viết kế hoạch khoảng 5–10 dòng trên Issue trước khi code để maintainer góp ý.

Level 3 – Proposal

**Thiết kế và xin duyệt trước**

Ví dụ:

- Thêm package cấp cao mới.
- Thay đổi cách Agent hoạt động (loop).
- Thay đổi Memory Interface.
- Thay đổi Graph Engine hoặc Tool-call contract.

→ Phải viết tài liệu thiết kế trong `docs/` và được maintainer đồng ý trước khi code.

**Hình dung:** Sửa một cái bóng đèn thì làm ngay. Thay đường điện thì cần kế hoạch. Đập bỏ một bức tường chịu lực thì phải có bản thiết kế và được phê duyệt.

## **3. Nguyên tắc thêm tính năng mới – Footprint Ladder**

Đây là một trong những nguyên tắc quan trọng nhất của Waku.

**Đừng vội thêm tính năng vào lõi hệ thống (Core). Hãy tận dụng những gì đã có trước.**

Waku chia việc mở rộng thành 6 cấp độ:

## **Thứ tự ưu tiên khi mở rộng Waku**

1. **Mở rộng tính năng hiện có**

   Ví dụ: thêm AI Provider mới vào `providers.toml`, thay vì viết lại cơ chế quản lý provider.

2. **Skill**

   Viết hướng dẫn cho Agent trong file `SKILL.md`. Ví dụ: hướng dẫn Agent cách phân tích chứng khoán.

   Không cần thêm Python, không tốn context cho đến khi Agent cần sử dụng.

3. **CLI**

   Tạo chương trình dòng lệnh và README. Waku có thể chạy chương trình trên máy tính nên không nhất thiết phải biến mọi thứ thành tool.

4. **Tool tùy chọn (Extra)**

   Thêm tool vào `waku/tools/`, nhưng thư viện nặng chỉ được cài khi người dùng thực sự cần.

5. **Gateway**

   Tạo cầu nối nhận và gửi tin nhắn thông qua `waku.respond()`.

   Gateway chỉ xử lý việc truyền tải nội dung, không tự quản lý Memory, Tools hay vòng lặp Agent.

6. **Core Tool**

   Đây là lựa chọn cuối cùng. Chỉ thêm khi thực sự cần thiết vì tool này sẽ xuất hiện trong mọi prompt của Agent.

**Tại sao phải làm như vậy?**

Hãy tưởng tượng Core là bộ não của Agent.

Nếu mỗi lần muốn thêm khả năng mới bạn đều sửa bộ não, hệ thống sẽ ngày càng phức tạp.

Thay vào đó, hãy cung cấp cho Agent những công cụ bên ngoài để mở rộng khả năng.

## **4. Testing – Kiểm thử**

Waku có nguyên tắc rất đáng chú ý:

**Một bài test tốt phải chứng minh được rằng nó có thể phát hiện lỗi.**

Có 3 loại kiểm thử:

| Loại               | Ý nghĩa                                        |
| ------------------ | ---------------------------------------------- |
| Deterministic eval | Test đúng/sai, chạy offline, không cần API Key |
| Judge eval         | Dùng LLM đánh giá và chấm điểm kết quả         |
| Hosted Docker eval | Test đúng/sai, cần Docker chạy                 |

Một số nguyên tắc quan trọng:

- Mỗi khi thay đổi hành vi, phải có deterministic eval tương ứng.
- Sửa bug phải thêm test để lần sau không mắc lại lỗi đó.
- Phải thử cố tình phá code để xem test có thất bại không.
- Test hành vi thực tế, không chỉ kiểm tra tên hàm hoặc nội dung source code.
- Chạy `make gate` và `make lint` trước khi push code.
- Nếu thay đổi giao diện Dashboard thì phải kiểm tra trực tiếp trên trình duyệt.

**Ví dụ dễ hiểu:**

Bạn viết chức năng đăng nhập.

Một test tốt không chỉ kiểm tra hàm `login()` có tồn tại hay không, mà phải kiểm tra:

- Đăng nhập đúng mật khẩu → thành công.
- Sai mật khẩu → thất bại.
- Không có tài khoản → trả về lỗi phù hợp.

Sau đó thử cố tình sửa logic đăng nhập để xem test có phát hiện lỗi không.

## **5. Git, Commit và Pull Request**

Waku yêu cầu mọi thay đổi phải đi qua Pull Request.

Các nguyên tắc:

1. Không push trực tiếp lên `main`.
2. Mỗi commit chỉ nên chứa một thay đổi logic.
3. Commit message phải mô tả thay đổi code, không kể lại câu chuyện làm việc.
4. PR phải ghi rõ đã chạy test gì và kết quả ra sao.
5. Maintainer sẽ review và squash-merge.

Ví dụ:

**Commit message tốt**

```
fix: handle empty provider response
```

**Commit message không tốt**

```
update code after discussing with AI
```

Mục tiêu là để người khác đọc lịch sử Git và hiểu được dự án đã thay đổi những gì.

## **6. Phân biệt examples/ và lab/**

Hai thư mục này phục vụ mục đích khác nhau.

**examples/**

Chứa các ví dụ nhỏ giúp người khác học cách sử dụng Waku.

Ví dụ: một Agent đơn giản minh họa 3 bước hoạt động của Agent Loop.

**lab/**

Chứa các thử nghiệm với công nghệ bên ngoài như Agent khác, AI Model, Memory.

Ví dụ: nghiên cứu cách Waku kết nối với một hệ thống Agent khác.

Một số quy tắc:

- Code trong `waku/` và `evals/` không được import từ `examples/` hoặc `lab/`.
- `lab/` không được đóng gói khi phát hành sản phẩm.
- Không thêm dependency mặc định chỉ để phục vụ một ví dụ.
- Nếu dùng SDK bên ngoài, phải ghi rõ phiên bản đã kiểm chứng.

Khi code trong `lab/` đủ tốt và muốn đưa vào sản phẩm thật, phải trải qua quy trình Proposal/PR phù hợp.

## **7. Dependencies – Quản lý thư viện**

Waku muốn giữ hệ thống nhẹ nhất có thể.

- Mặc định chỉ cài các thư viện cần thiết.
- Tính năng tùy chọn phải nằm trong `extra`.
- Nếu thiếu thư viện tùy chọn, hệ thống phải hướng dẫn cách cài đặt thay vì crash.
- Thêm dependency cốt lõi mới phải thảo luận trước.

Ví dụ:

Thay vì bắt tất cả người dùng cài thư viện Elasticsearch dù họ không sử dụng, hãy thiết kế nó thành một tính năng tùy chọn.

## **8. Scope – Phạm vi phát triển**

Waku đang phát triển từ một Agent phục vụ lập lịch thành một trợ lý AI đa năng hơn.

Dự án khuyến khích:

- Thêm AI Provider.
- Thêm Tool.
- Thêm Gateway.
- Thêm Integration.

Nhưng các tính năng phải độc lập, có test và không làm Core phức tạp hơn.

## **9. Mỗi file có một nhiệm vụ riêng**

Đây là quy tắc tổ chức tài liệu trong dự án.

| File               | Nhiệm vụ                                |
| ------------------ | --------------------------------------- |
| `AGENTS.md`        | Quy tắc chung và hướng dẫn cho AI Agent |
| `conventions.md`   | Quy trình phát triển, test, Git         |
| `architecture.md`  | Giải thích kiến trúc hệ thống           |
| `design-system.md` | Quy chuẩn giao diện                     |
| `writing-rules.md` | Quy tắc viết tài liệu                   |
| `gotchas.md`       | Những lỗi và vấn đề từng gặp            |
| `status.md`        | Trạng thái hiện tại của dự án           |
| `maintainers.md`   | Hướng dẫn dành cho người quản lý dự án  |

Điểm quan trọng: Không nên nhồi nhét tất cả quy tắc vào một file.

Mỗi file có một trách nhiệm rõ ràng, giống như mỗi module trong phần mềm có một nhiệm vụ riêng.

## **10. Tổng kết: 7 nguyên tắc cốt lõi cần nhớ**

**1. Thay đổi càng lớn, quy trình càng chặt chẽ.**

**2. Ưu tiên mở rộng bên ngoài, hạn chế sửa Core.**

**3. Mọi thay đổi hành vi đều phải có test.**

**4. Test phải chứng minh được khả năng phát hiện lỗi.**

**5. Mọi thay đổi đều đi qua Pull Request.**

**6. Hạn chế dependency và chỉ cài khi thực sự cần.**

**7. Tổ chức code và tài liệu rõ ràng, mỗi nơi một nhiệm vụ.**

## **Liên hệ với việc bạn đang học AI Agent Harness**

Có một tư duy rất đáng học từ Waku:

**Đừng xây dựng một Agent bằng cách liên tục nhồi thêm tính năng vào lõi. Hãy xây dựng một Core nhỏ, ổn định và cho phép mở rộng thông qua Skill, Tool, CLI và Gateway.**

Ví dụ nếu bạn xây dựng một Stock Analysis Agent (Agent phân tích chứng khoán):

- Core: quản lý vòng đời Agent, hội thoại và thực thi.
- Skill: hướng dẫn phân tích cơ bản, phân tích kỹ thuật, quản trị rủi ro.
- Tool: lấy giá cổ phiếu, báo cáo tài chính, tin tức.
- CLI: chạy phân tích một mã cổ phiếu.
- Gateway: kết nối Telegram hoặc ứng dụng khác.
- Eval: kiểm tra Agent có trích xuất đúng dữ liệu và phân tích đúng yêu cầu hay không.

Đây là cách thiết kế giúp bạn học được cả **AI Agent Architecture, Software Architecture và System Design** thông qua một dự án thực tế.

Pasted text(20261128-075635).txt
