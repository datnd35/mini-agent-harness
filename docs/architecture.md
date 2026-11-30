Dưới đây là phiên bản được chuẩn hóa bằng **tiếng Việt**, giữ nguyên cấu trúc, thuật ngữ kỹ thuật và nội dung kiến trúc của tài liệu Waku. Các tên file, thư mục, hàm và thuật ngữ trong code vẫn được giữ nguyên để thuận tiện khi đối chiếu với source code.

# **Kiến trúc Waku – Bức tranh tổng thể**

## **1. Tổng quan kiến trúc**

Waku được xây dựng từ 4 thành phần chính:

1. **Gateway Interface (Cổng giao tiếp):** Tiếp nhận và gửi tin nhắn.
2. **Agent Run (Vòng đời thực thi Agent):** Xử lý yêu cầu, gọi LLM và sử dụng Tools.
3. **Memory (Bộ nhớ):** Lưu trữ và truy xuất thông tin.
4. **LLM Ops (Vận hành LLM):** Theo dõi, đánh giá và kiểm soát chất lượng Agent.

[Designing a Personal AI Assistant - Architecture & Design - DEV Community](https://images.openai.com/static-rsc-4/E6B5tiWQbyLIhxaFBrIJO37TbIm_-5cIzK8PhmoWUMOft5T-5hY8X2T06XY3BXs57_e4xObSW1DjI1c1qPp45LmWNaeB2ce3cCegr2opfNOtP22AXqP7P97md7ciNP4tdOCYAMli-BvBPcaSo3e_rQywkNYuyMpMLRY5QwZ29LQ?purpose=inline)

[dev.to](https://dev.to/dgwange/designing-a-personal-ai-assistant-architecture-design-25fc?utm_source=chatgpt.com)

### **1.1. Gateway Interface – Cổng giao tiếp**

Thư mục: `waku/gateway/`

Đây là nơi người dùng tương tác với Agent.

Các kênh giao tiếp gồm:

- `cli.py`: Giao tiếp qua Terminal (mặc định).
- `voice.py`: Giao tiếp bằng giọng nói (wake word).
- `telegram.py`: Telegram.
- `discord.py`: Discord.
- `whatsapp.py`: WhatsApp.

**Vai trò:** Tiếp nhận yêu cầu từ người dùng, chuyển đến Agent và gửi câu trả lời trở lại.

### **1.2. Agent Run – Vòng đời thực thi Agent**

Đây là nơi xử lý yêu cầu của người dùng. Mỗi lần người dùng gửi một yêu cầu, hệ thống tạo một phiên thực thi mới.

Gồm 3 thành phần:

**Working Memory – Bộ nhớ làm việc**

File: `waku/runtime/session.py`

Chứa:

- `SOUL.md`: Định nghĩa tính cách, vai trò và nguyên tắc của Agent.
- Memory Context: Thông tin được truy xuất từ bộ nhớ dài hạn.
- Chat History: Lịch sử hội thoại.

**The Loop – Vòng lặp Agent**

File: `waku/loop/agent.py`

Đây là trung tâm xử lý của Agent.

Quy trình:

1. LLM nhận yêu cầu và ngữ cảnh.
2. LLM quyết định trả lời hoặc gọi Tool.
3. Nếu gọi Tool, hệ thống thực thi Tool.
4. Kết quả Tool được trả lại cho LLM.
5. LLM tiếp tục suy nghĩ và xử lý.
6. Lặp lại cho đến khi có câu trả lời cuối cùng.

**Tools – Công cụ**

Thư mục: `waku/tools/`

Ví dụ:

- Calendar: Quản lý lịch.
- Notes: Ghi chú.
- Messages: Gửi tin nhắn.
- Search: Tìm kiếm.
- MCP: Kết nối các công cụ bên ngoài.

**Guardrails – Cơ chế bảo vệ**

Giới hạn vòng lặp:

- Dừng khi LLM không yêu cầu gọi Tool nữa.
- Dừng khi đạt số lần lặp tối đa.

### **1.3. Memory – Hệ thống bộ nhớ**

Thư mục: `waku/memory/`

Waku chia bộ nhớ thành 3 loại:

| Loại bộ nhớ | Vai trò                          | Ví dụ                                |
| ----------- | -------------------------------- | ------------------------------------ |
| Procedural  | Ghi nhớ cách thực hiện công việc | Cách viết báo cáo                    |
| Semantic    | Ghi nhớ kiến thức và sự kiện     | Người dùng đang làm dự án Angular    |
| Episodic    | Ghi nhớ sự kiện theo thời gian   | Ngày 28/11 đã nghiên cứu Agent Graph |

**Retrieval Gate – Cổng truy xuất**

File: `retrieval_gate.py`

Trước khi truy xuất bộ nhớ, hệ thống kiểm tra:

> Yêu cầu hiện tại có thực sự cần sử dụng bộ nhớ không?

Nếu cần, hệ thống mới tìm kiếm thông tin trong Semantic và Episodic Memory.

Mục đích: Tránh truy xuất bộ nhớ không cần thiết, giảm chi phí và hạn chế thông tin không liên quan ảnh hưởng đến câu trả lời.

**Consolidation – Tổng hợp bộ nhớ**

File: `consolidation.py`

Sau mỗi N cuộc hội thoại, hệ thống tổng hợp thông tin mới thành các dữ kiện có giá trị để lưu trữ lâu dài.

Ví dụ:

- Người dùng thường xuyên làm việc với Angular.
- Người dùng đang phát triển một dự án AI Agent.
- Người dùng đang học System Design.

Thay vì lưu toàn bộ hội thoại, hệ thống chắt lọc những thông tin quan trọng.

### **1.4. LLM Ops – Vận hành và đánh giá LLM**

Thư mục: `waku/ops/` và `evals/`

Có 3 nhiệm vụ chính:

- **Tracing:** Theo dõi từng lần thực thi, từng lần gọi LLM và Tool.
- **Evaluation:** Đánh giá chất lượng Agent.
- **Release Gate:** Kiểm tra điều kiện trước khi đưa phiên bản mới vào sử dụng.

Có 2 loại đánh giá:

| Loại               | Cách đánh giá               | Ví dụ                         |
| ------------------ | --------------------------- | ----------------------------- |
| Deterministic Eval | Kết quả đúng/sai (0 hoặc 1) | Agent có gọi đúng Tool không? |
| Judge Eval         | Chấm điểm chất lượng        | Câu trả lời có hữu ích không? |

## **2. Luồng hoạt động tổng thể**

[AI Agent Platform: Tutorial & Must-Have Features - FME by Safe Software](https://images.openai.com/static-rsc-4/RKh2qTOLWzcQijtnU9IIcSXax65ULh8xbvc8cwHCw0j83EdSEeSZRioniVtiY2DY3NQVlOCxCuMFxCiYKOxK6P2ovFtALFGqSsPlJbiO3wbAFliyYURGwhp6jTcdj5cMKUwadBDBVvx8B5V_JZ_BE-fQmOWKSLDuZPAdzN9yhH4?purpose=inline)

[fme.safe.com](https://fme.safe.com/guides/ai-agent-architecture/ai-agent-platform/?utm_source=chatgpt.com)

Có thể hình dung quy trình như sau:

1. Người dùng gửi yêu cầu qua Telegram.
2. Gateway tiếp nhận yêu cầu.
3. Working Memory tập hợp System Prompt, Memory và Chat History.
4. LLM phân tích yêu cầu.
5. Nếu cần, LLM gọi Tool.
6. Tool thực thi và trả kết quả.
7. LLM sử dụng kết quả để tạo câu trả lời.
8. Agent gửi câu trả lời về Gateway.
9. Hội thoại được lưu lại.
10. Memory được tổng hợp định kỳ.
11. LLM Ops ghi nhận và đánh giá quá trình thực thi.

## **3. Always-on Agent – Agent hoạt động liên tục**

Thư mục: `waku/alwayson/`

Khác với Agent thông thường chỉ hoạt động khi người dùng gửi yêu cầu, Always-on Agent có thể tiếp nhận sự kiện từ nhiều nguồn và tự động thực thi công việc.

Ví dụ:

- Có người nhắc đến Agent trong Slack.
- Có GitHub Issue mới.
- Đến thời gian nhắc lịch.
- Có tin nhắn mới trên Telegram.

### **3.1. Kiến trúc hoạt động**

[Architecting a Production-Grade Messaging & Queueing System | by Tanuj Garg | Medium](https://images.openai.com/static-rsc-4/DdZGJUuB7vzMdrxj8aemdV5FynSTOTq_wbqrKjz0HZKxca_MG9HFfhdA3FzHyED97S6xpKf7X_TOQxoIfURwiJRj12H6BQlKpf9gOGGYpnVYJb91IaiIKnywnmDIhaaAXEbF7uSo8n3XxoJ3mS8PZdfG1PESs284P-mA-pwGjCs?purpose=inline)

[medium.com](https://medium.com/%40thisistanujgarg/architecting-a-production-grade-messaging-queueing-system-989a1c4e6054?utm_source=chatgpt.com)

Hệ thống gồm 4 thành phần:

| Thành phần | Vai trò                           |
| ---------- | --------------------------------- |
| Events     | Hàng đợi sự kiện đầu vào          |
| Worker     | Lấy sự kiện và thực thi Agent     |
| Timers     | Quản lý các tác vụ theo thời gian |
| Outbox     | Hàng đợi tin nhắn đầu ra          |

Luồng xử lý:

1. Telegram, Slack hoặc GitHub gửi sự kiện.
2. Sự kiện được lưu vào bảng `events` trong `state.db`.
3. Worker lấy sự kiện đang chờ xử lý.
4. Worker gọi `waku.respond()` để thực thi Agent.
5. Kết quả được lưu vào `outbox`.
6. Dispatcher gửi kết quả đến người nhận.

**Lưu ý:** Agent không gửi tin nhắn trực tiếp mà đưa tin nhắn vào Outbox. Dispatcher chịu trách nhiệm gửi tin nhắn.

### **3.2. Những cơ chế quan trọng**

**Idempotency – Chống xử lý trùng lặp**

Nếu một sự kiện được gửi nhiều lần, hệ thống sử dụng:

`UNIQUE(source, external_id)`

để tránh lưu trùng sự kiện.

**Recovery – Khôi phục khi gặp sự cố**

Nếu hệ thống khởi động lại, những sự kiện đang ở trạng thái `claimed` sẽ được đưa về `pending` để xử lý lại.

**Session Isolation – Phân tách phiên hội thoại**

Mỗi cuộc hội thoại có một Session riêng.

Ví dụ:

- `telegram:<chat id>`
- `slack:<channel>:<thread>`
- `github:<owner>/<repo>#<number>`

Điều này giúp các cuộc hội thoại không bị trộn lẫn ngữ cảnh.

## **4. Timer – Cơ chế lập lịch**

Agent có thể tự tạo lịch thực hiện công việc thông qua `schedule_task(when, note, repeat)`.

Ví dụ:

Người dùng yêu cầu:

> Thứ Năm lúc 09:00, hãy kiểm tra GitHub Issue số 12.

Agent sẽ tạo một Timer trong database.

Khi đến thời gian:

1. Timer được kích hoạt.
2. Hệ thống tạo một Event mới.
3. Worker nhận Event.
4. Agent thực thi công việc.
5. Kết quả được gửi về cuộc hội thoại ban đầu.

Có 2 loại Timer:

- **One-time:** Chỉ chạy một lần.
- **Recurring:** Chạy lặp lại mỗi ngày hoặc các ngày trong tuần.

Đặc biệt, Timer vẫn được giữ lại khi `waku serve` dừng. Khi hệ thống khởi động lại, các Timer đến hạn sẽ được xử lý theo quy tắc của hệ thống.

## **5. Hosted Agent – Agent chạy trên Cloud**

Waku hỗ trợ chạy Agent trong môi trường Cloud thông qua Hosted Container.

Có thể hiểu đơn giản:

- Gateway: Tiếp nhận sự kiện và quản lý kết nối.
- Tenant Container: Môi trường chạy Agent của từng người dùng.
- Scheduler: Kiểm tra thời điểm cần khởi động Container.
- Relay: Trung gian giao tiếp với các dịch vụ bên ngoài.

Điểm quan trọng:

**Mỗi người dùng có một Tenant Container riêng.**

Container có thể được dừng khi không còn hoạt động và khởi động lại khi có sự kiện hoặc Timer cần xử lý.

Điều này giúp tiết kiệm tài nguyên Cloud.

### **5.1. Quản lý kết nối bên ngoài**

Các dịch vụ như Slack, Gmail, Notion và Linear được kết nối thông qua Gateway.

Ví dụ với Gmail:

- Gateway quản lý thông tin đăng nhập Google.
- Container không trực tiếp giữ OAuth Token.
- Container yêu cầu Gateway đọc email hoặc tạo bản nháp.
- Gateway thực hiện thao tác và trả kết quả.

Một điểm cần chú ý: `mail_draft` chỉ tạo bản nháp, không tự gửi email.

## **6. Approval – Cơ chế phê duyệt hành động**

Không phải hành động nào Agent cũng được phép thực hiện ngay lập tức.

Waku chia Tool thành 2 chế độ:

| Chế độ  | Ý nghĩa                  |
| ------- | ------------------------ |
| `allow` | Được phép thực hiện ngay |
| `ask`   | Phải xin xác nhận trước  |

Ví dụ:

Agent muốn đăng bình luận lên GitHub Issue.

Quy trình:

1. Agent tạo yêu cầu gọi Tool.
2. Approval Gate kiểm tra quyền.
3. Nếu cần phê duyệt, hệ thống lưu yêu cầu.
4. Gửi thông báo đến chủ sở hữu.
5. Chủ sở hữu trả lời Yes hoặc No.
6. Nếu Yes, hệ thống thực hiện chính xác Tool Call đã lưu.
7. Nếu No, yêu cầu bị hủy.

**Điểm quan trọng:** Khi người dùng phê duyệt, hệ thống không yêu cầu LLM suy nghĩ và tạo lại Tool Call. Nó thực thi chính xác yêu cầu đã lưu trước đó.

Điều này giúp tránh việc nội dung hành động thay đổi giữa lúc yêu cầu và lúc được phê duyệt.

## **7. Memory.md và state.db khác nhau thế nào?**

Waku sử dụng cả Database và Markdown để quản lý bộ nhớ.

| Thành phần       | Vai trò                                                 |
| ---------------- | ------------------------------------------------------- |
| `state.db`       | Nơi lưu trữ dữ liệu bộ nhớ có cấu trúc, hỗ trợ truy vấn |
| `MEMORY.md`      | Bản Markdown dễ đọc, được tạo lại từ Database           |
| `memory/<id>.md` | Mỗi dữ kiện được lưu thành một file riêng               |

Có thể hình dung:

- `state.db` giống như kho dữ liệu chính.
- `MEMORY.md` giống như bản tổng hợp để con người đọc.
- `memory/<id>.md` giống như từng thẻ thông tin riêng biệt.

Waku sử dụng SQLite và FTS5 để tìm kiếm dữ liệu.

Ngoài ra, hệ thống có thể nâng cấp lên Supabase pgvector để hỗ trợ tìm kiếm vector.

## **8. Plugins và Hooks**

### **8.1. Plugin là gì?**

Plugin là một gói mở rộng chức năng cho Agent.

Một Plugin có thể bao gồm:

- MCP Servers.
- Hooks.
- Skills.

Ví dụ:

Plugin GitHub có thể cung cấp các công cụ đọc Issue, xem Pull Request và hỗ trợ thao tác với repository.

### **8.2. Hooks là gì?**

Hooks là những điểm kiểm soát được kích hoạt tại các thời điểm cụ thể trong vòng đời Agent.

| Hook             | Thời điểm              | Vai trò                         |
| ---------------- | ---------------------- | ------------------------------- |
| SessionStart     | Bắt đầu phiên          | Khởi tạo ngữ cảnh               |
| UserPromptSubmit | Người dùng gửi yêu cầu | Bổ sung ngữ cảnh                |
| PreToolUse       | Trước khi gọi Tool     | Kiểm tra và kiểm soát hành động |
| Stop             | Sau khi trả lời        | Xử lý hậu kỳ                    |

Ví dụ:

Agent muốn xóa một file.

Hook `PreToolUse` có thể kiểm tra hành động này trước khi Tool thực thi.

Nếu Hook từ chối, Tool sẽ không được gọi.

## **9. Research Report – Báo cáo nghiên cứu**

Waku hỗ trợ tạo báo cáo nghiên cứu theo một định dạng Markdown thống nhất.

Báo cáo có thể chứa:

- Số liệu.
- Biểu đồ.
- So sánh.
- Dòng thời gian.
- Nguồn tham khảo.

Khi báo cáo được lưu thành công vào Waku Memory:

1. Hệ thống lưu toàn bộ báo cáo.
2. Trả về thông tin tóm tắt.
3. Tạo một thẻ báo cáo trong giao diện.
4. Người dùng có thể mở lại báo cáo sau này.

### **9.1. Research đọc Memory trước**

Khi người dùng yêu cầu nghiên cứu một công ty hoặc thị trường, Agent sẽ:

1. Tìm kiếm thông tin đã có trong Company Brain.
2. Đọc các báo cáo nghiên cứu trước đó.
3. Kiểm tra thời điểm dữ liệu được cập nhật.
4. Chỉ nghiên cứu những phần còn thiếu hoặc đã cũ hơn 30 ngày.
5. Tạo báo cáo mới.

Mục tiêu: Không phải nghiên cứu lại từ đầu mỗi lần người dùng đặt câu hỏi.

## **10. Turn Receipt – Biên nhận mỗi lượt thực thi**

Mỗi lượt thực thi Agent đều có một bản ghi tổng kết.

Ví dụ:

```
claude-sonnet-5
12.4k input / 1.9k output
$0.064 estimated

treg: 2 calls
$0.030

memory: 4 used / 2 kept
report saved

Total: $0.094
```

Thông tin bao gồm:

- Model được sử dụng.
- Số lượng Token đầu vào và đầu ra.
- Chi phí ước tính.
- Số lần gọi Tool.
- Số Memory được truy xuất.
- Số Memory được lưu.
- Báo cáo có được lưu hay không.

Mục đích: Giúp người phát triển theo dõi chi phí và hiệu suất của từng lượt Agent.

## **11. Cấu trúc thư mục quan trọng**

| Thư mục / File            | Chức năng                        |
| ------------------------- | -------------------------------- |
| `waku/gateway/`           | Tiếp nhận và gửi tin nhắn        |
| `waku/alwayson/`          | Xử lý sự kiện liên tục           |
| `waku/runtime/session.py` | Quản lý Working Memory           |
| `waku/loop/agent.py`      | Vòng lặp thực thi Agent          |
| `waku/plugins/`           | Quản lý Plugin và Hooks          |
| `waku/graph/`             | Engine và Workflow Graph         |
| `waku/tools/`             | Các công cụ Agent có thể sử dụng |
| `waku/memory/`            | Quản lý bộ nhớ                   |
| `waku/ops/`               | Theo dõi và đánh giá Agent       |
| `evals/deterministic/`    | Kiểm thử đúng/sai                |
| `evals/judge/`            | Đánh giá bằng AI                 |
| `hosted/`                 | Hạ tầng triển khai Cloud         |
| `~/.waku/`                | Dữ liệu runtime                  |

## **12. Những quyết định kiến trúc đáng học hỏi**

Đây là những ý tưởng quan trọng nhất có thể áp dụng khi xây dựng AI Agent Harness.

**1. Retrieval Gate – Chỉ truy xuất Memory khi cần**

Không phải câu hỏi nào cũng cần bộ nhớ dài hạn.

Ví dụ:

- "2 + 2 bằng bao nhiêu?" → Không cần Memory.
- "Dự án tôi đang làm sử dụng công nghệ gì?" → Cần Memory.

**2. Consolidation – Tổng hợp bộ nhớ theo từng đợt**

Không lưu toàn bộ hội thoại một cách máy móc.

Thay vào đó, hệ thống chắt lọc thông tin quan trọng sau mỗi N cuộc hội thoại.

**3. Tách biệt hai loại Evaluation**

- Deterministic Eval: Kiểm tra kết quả có đúng không.
- Judge Eval: Đánh giá câu trả lời có tốt không.

Không nên trộn hai loại đánh giá này với nhau.

**4. Có mặc định đơn giản và khả năng nâng cấp**

Ví dụ:

- SQLite FTS5 → PostgreSQL pgvector.
- JSONL → Phoenix hoặc Langfuse.
- Mock Calendar → Google Calendar.

Bắt đầu đơn giản, chỉ nâng cấp khi thực sự cần.

**5. Graph bao quanh Loop, không thay thế Loop**

Waku sử dụng Graph để tổ chức những quy trình phức tạp.

Tuy nhiên, Agent Loop vẫn giữ nguyên.

Graph chỉ quyết định thứ tự thực hiện, phân nhánh và điều phối các bước.

## **13. Những điều Waku không hướng đến**

Theo tài liệu, Waku không phải là:

- Một Agent Framework hoàn chỉnh.
- Một hệ thống Multi-Agent.
- Một sản phẩm Production độc lập.

Graph Workflow không biến Waku thành Multi-Agent.

Các Node vẫn sử dụng cùng một Agent Loop, không có cơ chế giao tiếp độc lập giữa nhiều Agent.

Waku chủ yếu là một bản thiết kế kiến trúc dễ đọc để nghiên cứu cách xây dựng Agent Harness.

## **14. Tổng kết – Bức tranh cần ghi nhớ**

## **Waku Agent Architecture**

**Gateway – Cổng giao tiếp**

Telegram · Discord · CLI · Voice

**Agent Runtime – Bộ máy thực thi**

Working Memory · LLM Loop · Tools

**Memory**

Semantic · Episodic · Procedural

**LLM Ops**

Tracing · Evaluation · Release Gate

**Always-on & Hosted Infrastructure**

Events · Workers · Timers · Approvals · Outbox

Hãy ghi nhớ 4 ý cốt lõi:

1. **Gateway:** Nhận yêu cầu và trả kết quả.
2. **Loop:** Là bộ não điều phối LLM và Tools.
3. **Memory:** Giúp Agent ghi nhớ và sử dụng kiến thức cũ.
4. **LLM Ops:** Giúp theo dõi, đánh giá và cải thiện chất lượng Agent.

**Góc nhìn khi học kiến trúc:** Đừng chỉ tập trung vào cách gọi API của LLM. Điều quan trọng hơn là cách xây dựng hệ thống xung quanh LLM: quản lý trạng thái, bộ nhớ, công cụ, quyền hạn, khả năng phục hồi và đánh giá chất lượng.

Nguồn: Tài liệu Architecture của Waku được cung cấp. Nội dung đã được chuyển ngữ và sắp xếp lại để dễ học, giữ nguyên các khái niệm kiến trúc chính.
