# **Lộ trình phát triển (Roadmap)**

Bảng kế hoạch (whiteboard) có nhiều hạng mục khác ngoài nhiệm vụ lập lịch trọng tâm (flagship scheduling task).

Trang này cho biết những hạng mục nào đã hoạt động, những hạng mục nào vẫn chỉ là bộ khung (skeleton), và cách nâng cấp từng thành phần mặc định khi nhu cầu của bạn phát triển.

## **Các hạng mục ngoài nhiệm vụ trọng tâm**

Những công cụ này nằm trong `waku/tools/experimental.py` và mặc định bị tắt.

Thiết lập `WAKU_EXPERIMENTAL=1` để đăng ký các công cụ này.

**Sub-Agents đã hoạt động.**

`delegate_task` chuyển một công việc lập trình cho [pi](https://github.com/earendil-works/pi?utm_source=chatgpt.com) — một coding agent mã nguồn mở tối giản của Mario Zechner — thông qua chế độ chạy không giao diện (headless print mode): `pi -p "task"`.

Waku vẫn đóng vai trò điều phối (orchestrator), chịu trách nhiệm về memory, context và evals.

Pi đóng vai trò như một chuyên gia được thuê để thực hiện công việc cụ thể (specialist contractor), với các khả năng đọc file, chạy lệnh bash, chỉnh sửa và ghi file.

Thử nghiệm:

```
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
WAKU_EXPERIMENTAL=1 uv run waku
# "have pi fix the failing test in ~/my-project"
```

Toàn bộ nhật ký hoạt động của pi được lưu tại `.waku/outbox/delegate-*.log`.

Điều chỉnh ngân sách thời gian thực thi bằng `WAKU_DELEGATE_TIMEOUT` (mặc định 300 giây).

Hướng dẫn chi tiết về pi nằm tại lab/pi-agent/.

Các hạng mục còn lại vẫn được cố ý giữ ở trạng thái **skeleton (bộ khung)**: ý tưởng đã được thể hiện để sơ đồ có ý nghĩa tương ứng với hệ thống, nhưng không hứa hẹn quá mức về những chức năng chưa triển khai.

Chúng hiển thị trạng thái "coming soon", và tab **Tools** trên dashboard liệt kê chúng trong mục **Coming soon**:

| Hạng mục trên Whiteboard | Tool            | Trạng thái                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------ | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sub-Agents               | `delegate_task` | **Đã hoạt động** — chuyển giao các công việc lập trình cho pi                                                                                                                                                                                                                                                                                                        |
| Graph workflows          | `waku/graph/`   | **Đã hoạt động** khi bật `WAKU_GRAPH_WORKFLOWS=1` — [các lượt xử lý ưu tiên triage](https://tour.md?utm_source=chatgpt.com#graph-workflows)                                                                                                                                                                                                                          |
| Terminal tool            | `run_command`   | Bộ khung — cần xây dựng sandbox thực sự và cơ chế bảo vệ an toàn trước tiên                                                                                                                                                                                                                                                                                          |
| Browser tool             | `browse_web`    | Bộ khung — `search_web` đã đáp ứng các nhu cầu tra cứu chỉ đọc                                                                                                                                                                                                                                                                                                       |
| Cron Job                 | `schedule_task` | **Đã hoạt động** — một công cụ cốt lõi: agent thiết lập bộ hẹn giờ chạy một lần hoặc lặp lại mỗi ngày hay mỗi ngày trong tuần. Sau đó, `waku serve` sẽ đánh thức agent khi đến thời điểm đã đặt. Ví dụ: "Gửi cho tôi bản tóm tắt mỗi sáng lúc 9 giờ" là một bộ hẹn giờ lặp lại. Cách sử dụng `make brief` kết hợp với một dòng system cron vẫn hoạt động bình thường |

Mục tiêu của một repo phục vụ học tập là có phần lõi dễ đọc và dễ hiểu. Vì vậy, các chức năng này sẽ được triển khai lần lượt, từng cái một và có kiểm thử.

## **Các hướng nâng cấp**

| Mặc định (không cần cấu hình)                | Nâng cấp                                  | Cách thực hiện                                                                                                                                                                                                                                                         |
| -------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bộ nhớ từ khóa SQLite FTS5                   | Tìm kiếm ngữ nghĩa bằng Supabase pgvector | `WAKU_SEMANTIC_STORE=supabase` + `sql/init_supabase.sql` — sử dụng chính xác schema từ [launch-rag](https://github.com/ShenSeanChen/launch-rag?utm_source=chatgpt.com)/[launch-agentic-rag](https://github.com/ShenSeanChen/launch-agentic-rag?utm_source=chatgpt.com) |
| Lịch giả lập (ICS + SQLite)                  | Apple Calendar / Google Calendar          | `WAKU_APPLE_CALENDAR=1` (macOS) hoặc `WAKU_GOOGLE_CALENDAR=1` kết hợp với `pip install -e '.[gcal]'` — schema của tool vẫn được giữ nguyên                                                                                                                             |
| Các thành phần memory được xây dựng thủ công | mem0 / Zep / LangMem                      | `pip install -e '.[arena]'` và thiết lập `WAKU_SEMANTIC_STORE` — sau đó cho chúng chạy đua với nhau trong tab Memory của Arena. [Xem memory trong giao diện riêng của từng provider](https://memory-backends-playbook.md?utm_source=chatgpt.com)                       |
| Memory cục bộ trên một máy                   | Waku Memory, chia sẻ giữa các agent       | `waku plugin install waku@waku-memory` — xem [integrations](https://integrations.md?utm_source=chatgpt.com#share-one-memory-with-your-other-agents-waku-memory)                                                                                                        |

## **Các repo liên quan (những thành phần nền tảng)**

[launch-rag](https://github.com/ShenSeanChen/launch-rag?utm_source=chatgpt.com) ·

[launch-agentic-rag](https://github.com/ShenSeanChen/launch-agentic-rag?utm_source=chatgpt.com) ·

[launch-agent-skills](https://github.com/ShenSeanChen/launch-agent-skills?utm_source=chatgpt.com) ·

[launch-mcp-demo](https://github.com/ShenSeanChen/launch-mcp-demo?utm_source=chatgpt.com) ·

[launch-DeepResearch-Backend](https://github.com/ShenSeanChen/launch-DeepResearch-Backend?utm_source=chatgpt.com)
