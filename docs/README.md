# **docs — Nội dung bên trong thư mục này**

Bắt đầu với file AGENTS.md tại thư mục gốc của repo. File này hướng dẫn bạn đến đúng tài liệu tương ứng với từng loại thay đổi.

Thư mục này chứa các tài liệu đó, được chia thành bốn nhóm.

## **Bắt đầu tại đây (Start here)**

- [getting-started.md](https://getting-started.md?utm_source=chatgpt.com) — Cài đặt, chạy lần đầu và kết nối Waku Memory. Mỗi bước đều có phần kiểm tra kết quả ở cuối.
- [tour.md](https://tour.md?utm_source=chatgpt.com) — Dashboard, các chức năng nên thử, Loop, Graph workflows và Skills.
- [status.md](https://status.md?utm_source=chatgpt.com) — Những gì đang hoạt động, những lỗi đã biết và những gì được chủ động không triển khai. Tài liệu này được viết lại toàn bộ thay vì liên tục bổ sung nội dung, nhằm tránh biến nó thành một changelog. Hãy đọc trước khi mở Pull Request.

## **Bộ quy tắc (The rulebook)**

| File                                                                                | Nội dung giải đáp                                                                                                     |
| ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| [context/conventions.md](https://context/conventions.md?utm_source=chatgpt.com)     | Một thay đổi cần quy trình xử lý phức tạp đến mức nào, nên đặt chức năng mới ở đâu, kiểm thử, Git và phạm vi thay đổi |
| [context/design-system.md](https://context/design-system.md?utm_source=chatgpt.com) | Dashboard trông như thế nào và nên sử dụng thành phần giao diện nào                                                   |
| [context/writing-rules.md](https://context/writing-rules.md?utm_source=chatgpt.com) | Cách viết tài liệu, nội dung UI và commit message                                                                     |
| [context/gotchas.md](https://context/gotchas.md?utm_source=chatgpt.com)             | Những vấn đề mà người khác đã từng gặp phải                                                                           |
| [context/maintainers.md](https://context/maintainers.md?utm_source=chatgpt.com)     | Cách maintainer review, merge và release. Contributor có thể bỏ qua tài liệu này                                      |

## **Tài liệu tham khảo — Cách hệ thống hoạt động (Reference)**

| File                                                                                      | Nội dung giải đáp                                                                                |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [architecture.md](https://architecture.md?utm_source=chatgpt.com)                         | Bốn trụ cột và file tương ứng với từng thành phần trong sơ đồ kiến trúc                          |
| [loop-vs-graph.md](https://loop-vs-graph.md?utm_source=chatgpt.com)                       | Khi nào một lượt xử lý cần có cấu trúc xác định trước và tại sao Loop không bao giờ thay đổi     |
| [agent-graphs-design.md](https://agent-graphs-design.md?utm_source=chatgpt.com)           | Thiết kế Graph Engine và quy tắc fail-open                                                       |
| [providers-registry.md](https://providers-registry.md?utm_source=chatgpt.com)             | Cách thêm một model provider: chỉ cần một bảng trong `waku/providers.toml`                       |
| [memory-backends-playbook.md](https://memory-backends-playbook.md?utm_source=chatgpt.com) | Cách xem memory trong giao diện quản lý riêng của từng provider                                  |
| [benchmarks.md](https://benchmarks.md?utm_source=chatgpt.com)                             | Những gì đã được đo lường và cách thực hiện                                                      |
| [integrations.md](https://integrations.md?utm_source=chatgpt.com)                         | Voice, Telegram, Apple, Google Calendar, MCP, Waku Memory — tất cả đều là các tính năng tùy chọn |
| [commands.md](https://commands.md?utm_source=chatgpt.com)                                 | Toàn bộ các lệnh `waku` và `make`                                                                |
| [evals.md](https://evals.md?utm_source=chatgpt.com)                                       | Hai loại eval, Docker tier, release gate, traces và chi phí sử dụng                              |
| [roadmap.md](https://roadmap.md?utm_source=chatgpt.com)                                   | Những gì đã hoạt động, những gì vẫn là bộ khung và các hướng nâng cấp                            |

## **Sơ đồ Whiteboard**

Mỗi whiteboard đều là một **file nguồn&#x20;**`.excalidraw`**&#x20;có thể chỉnh sửa**.

Bạn có thể tải file xuống, mở bằng [excalidraw.com](https://excalidraw.com?utm_source=chatgpt.com) và tùy chỉnh lại cho đội nhóm của mình.

- Các sơ đồ giải thích về Waku nằm trong whiteboards/.
- Các sơ đồ từ video về những dự án khác nằm trong thư mục chủ đề tương ứng tại ../lab/.

| Sơ đồ                                                                                                     | Nội dung giải thích                                                                                                                                                                                                                                                                                                                                                      |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`waku-architecture.excalidraw`](https://whiteboards/waku-architecture.excalidraw?utm_source=chatgpt.com) | Chính Waku — harness, loop, các trụ cột memory và LLM Ops. Đây là phiên bản dựng lại có thể chỉnh sửa từ [whiteboard gốc](https://architecture-whiteboard.png?utm_source=chatgpt.com). Phần LLM Ops sử dụng nội dung của whiteboard gốc, bao gồm observe, hai eval và release gate, chứ không phải bốn thành phần trên dashboard (Trace, Observability, Evals, Release). |
| [`loop-vs-graph.excalidraw`](https://whiteboards/loop-vs-graph.excalidraw?utm_source=chatgpt.com)         | Loop Engineering so với Graph Engineering — lộ trình phát triển và hai dòng thời gian từ kết quả đo lường thực tế giữa `waku brief` và `waku gather` ([bài viết giải thích](https://loop-vs-graph.md?utm_source=chatgpt.com)).                                                                                                                                           |
| `k3-architecture.excalidraw`                                                                              | Kimi K3: kiến trúc MoE 16/896, cơ chế attention KDA + AttnRes và lý do khiến agent loop trở nên rẻ hơn.                                                                                                                                                                                                                                                                  |
| `pi-architecture.excalidraw`                                                                              | pi (coding agent có 72K lượt đánh giá sao): lõi gồm 4 tools, extensions và một EventStream.                                                                                                                                                                                                                                                                              |

Các sơ đồ mới sẽ được bổ sung cùng với mỗi video.

Nếu thấy chúng hữu ích, hãy [star repo](https://github.com/ShenSeanChen/waku-agent?utm_source=chatgpt.com) để giúp dự án tiếp tục phát triển. Ngoài ra, việc [tài trợ](https://github.com/sponsors/ShenSeanChen?utm_source=chatgpt.com) sẽ giúp bạn tiếp cận các whiteboard mới sớm hơn.

`script/whiteboard/build_*.py` tạo ra các sơ đồ Waku để chúng khớp với bản vẽ gốc được thực hiện thủ công.

Hãy chỉnh sửa file builder, không chỉnh sửa JSON.

## **Những nội dung được chủ động đặt ngoài docs/**

- ../examples/ — Các bài học ngắn, có thể chạy trực tiếp, về chính Waku.
- ../lab/ — Mỗi chủ đề bên ngoài có một thư mục riêng (Kimi K3, pi, các sản phẩm memory), bao gồm bài viết giải thích, sơ đồ và code. Các công việc liên quan đến video bắt đầu từ đây.

[conventions §6](https://context/conventions.md?utm_source=chatgpt.com#6-examples-and-video-material) chứa các quy tắc áp dụng cho cả hai nhóm nội dung trên.
