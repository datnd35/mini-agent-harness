# **Các lệnh (Commands)**

Lệnh `waku` được cài đặt cùng với package. Khi làm việc trong mã nguồn (checkout), các lệnh `make` là bí danh cho những chức năng tương tự, đồng thời cung cấp thêm các công cụ đánh giá (eval) và theo dõi (tracing).

## **1. Các lệnh&#x20;**`waku`

| Lệnh                                         | Chức năng                                                                                                                                                                                                                                                |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ----------------- | ---------------------------------------------------------------------------------- |
| `waku`                                       | Trò chuyện với Waku trực tiếp trong Terminal.                                                                                                                                                                                                            |
| `waku dashboard`                             | Mở giao diện điều khiển trực tiếp tại `localhost:7777` (đồng thời hỗ trợ Telegram nếu đã thiết lập `TELEGRAM_BOT_TOKEN`).                                                                                                                                |
| `waku voice`                                 | Trò chuyện bằng giọng nói thông qua từ đánh thức "waku waku" hoặc nhấn để nói (cần cài thêm `[voice]`).                                                                                                                                                  |
| `waku telegram`                              | Gửi tin nhắn cho Waku từ điện thoại (cần `TELEGRAM_BOT_TOKEN`).                                                                                                                                                                                          |
| `waku serve`                                 | Chạy liên tục: lưu từng tin nhắn từ Telegram, Slack và GitHub, sau đó phản hồi tin nhắn đó ([integrations](https://integrations.md?utm_source=chatgpt.com#always-on-waku-serve)).                                                                        |
| `waku discord`                               | Phản hồi tin nhắn trong máy chủ Discord (cần `DISCORD_BOT_TOKEN`).                                                                                                                                                                                       |
| `waku whatsapp`                              | Phản hồi tin nhắn WhatsApp (cần `WHATSAPP_TOKEN` và một URL công khai).                                                                                                                                                                                  |
| `waku brief`                                 | Tạo bản tóm tắt buổi sáng từ lịch, email và bộ nhớ, chạy dưới dạng vòng lặp.                                                                                                                                                                             |
| `waku gather`                                | Thực hiện công việc tương tự một Graph: lấy dữ liệu đồng thời từ 4 nguồn, sau đó tổng hợp thành một bản tóm tắt.                                                                                                                                         |
| `waku evals turns`                           | Đánh giá các lượt tương tác đã được ghi lại bằng 5 tiêu chí kiểm tra và liệt kê những lượt không đạt (`--window today`, `7d` hoặc `all`).                                                                                                                |
| `waku connections`                           | Hiển thị tất cả các tích hợp và trạng thái hoạt động, bao gồm Waku Memory và các Slack token của `waku serve`. Nếu Slack từ chối token hoặc thiếu quyền truy cập (scope), hệ thống sẽ chỉ rõ vấn đề.                                                     |
| `waku connect google`                        | Đăng nhập Google Calendar (mở trình duyệt).                                                                                                                                                                                                              |
| `waku connect waku-memory`                   | Kết nối Waku Memory mà không cần plugin (mở trình duyệt).                                                                                                                                                                                                |
| `waku plugin install <plugin>@<marketplace>` | Cài đặt plugin sau khi hiển thị trước các server, hook và skill của plugin. `waku plugin install waku@waku-memory` là lệnh cài Waku Memory.                                                                                                              |
| `waku plugin list`                           | Liệt kê các plugin đã cài đặt, server, hook và những cấu hình ghi đè trong `mcp.json` của server.                                                                                                                                                        |
| `waku plugin update\\                        | remove\\                                                                                                                                                                                                                                                 | enable\\                                                                       | disable <plugin>` | Quản lý plugin đã cài đặt. Thông tin đăng nhập vẫn được giữ lại khi dùng `remove`. |
| `waku plugin marketplace add <owner/repo \\  | folder>`                                                                                                                                                                                                                                                 | Thêm một marketplace (repository chứa file `.claude-plugin/marketplace.json`). |
| `waku mcp`                                   | Hiển thị các MCP server và tài khoản mà mỗi server nhận diện bạn.                                                                                                                                                                                        |
| `waku mcp login <name>`                      | Đăng nhập lại vào MCP server, có thể bằng tài khoản khác hoặc sau khi phiên đăng nhập hết hạn.                                                                                                                                                           |
| `waku mcp logout <name>`                     | Xóa token của một server.                                                                                                                                                                                                                                |
| `waku mcp add <name> [<https address>]`      | Kết nối MCP server và đăng nhập. Có thể chỉ dùng tên trong danh sách có sẵn (`linear`, `notion`, `github`) hoặc cung cấp địa chỉ của bất kỳ server nào. Dùng `--key-env VAR` cho server cần API key và `-- <command>` cho server chạy trên máy hiện tại. |
| `waku mcp remove <name>`                     | Ngắt kết nối server và xóa thông tin đăng nhập.                                                                                                                                                                                                          |
| `waku skill install <url>`                   | Cài đặt skill từ cộng đồng thông qua liên kết GitHub hoặc Gist.                                                                                                                                                                                          |
| `waku skill export --to claude,codex`        | Sao chép các skill của Waku sang Claude Code và Codex. Dùng `--project` để xuất vào `./.claude/skills`, hoặc `--force` để thay thế.                                                                                                                      |

Trong giao diện trò chuyện của Dashboard:

- `/connect google` và `/connect waku-memory`: thực hiện chức năng tương tự các lệnh `waku connect`.
- `/plugin ...`: thực hiện chức năng tương tự các lệnh `waku plugin`.
- Khi cài plugin, hệ thống chỉ hiển thị bản xem trước cho đến khi thêm `--yes`.
- `/help`: liệt kê các quy trình Graph.

## **2. Các lệnh&#x20;**`make`

| Lệnh                                               | Chức năng                                                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `make run`                                         | Trò chuyện với Waku trong Terminal.                                                                           |
| `make dashboard`                                   | Mở Dashboard tại `localhost:7777` (khởi động lại sau khi cập nhật các thay đổi ở backend).                    |
| `make voice`                                       | Sử dụng chế độ nhấn để nói hoặc chế độ luôn lắng nghe thông qua `WAKU_WAKE_WORD`.                             |
| `make telegram` · `make discord` · `make whatsapp` | Khởi chạy các cổng kết nối nhắn tin tương ứng.                                                                |
| `make brief` · `make gather`                       | Chạy bản tóm tắt buổi sáng dưới dạng vòng lặp hoặc Graph.                                                     |
| `make eval`                                        | Chạy đánh giá xác định (deterministic evals), kết quả `0/1`, không sử dụng Judge.                             |
| `make eval-judge`                                  | Chạy đánh giá bằng LLM-as-judge, kết quả tính theo phần trăm, cần API key.                                    |
| `make gate`                                        | Chạy cổng kiểm tra trước khi phát hành: các bài kiểm tra xác định phải đạt và Judge phải vượt ngưỡng yêu cầu. |
| `make lint`                                        | Chạy Ruff để kiểm tra mã nguồn và các bài đánh giá.                                                           |
| `make trace`                                       | Theo dõi trace dưới dạng biểu đồ luồng tại Phoenix ở `localhost:6006`.                                        |
| `make shootout RUNS="…"`                           | Chạy cùng một nhóm tác vụ trên nhiều model khác nhau. Ví dụ: `RUNS="kimi:kimi-k3 anthropic:claude-opus-4-8"`. |
| `make shootout-coding RUNS="…"`                    | Chạy vòng đánh giá khả năng lập trình thông qua pi và chấm điểm bằng kết quả kiểm thử.                        |

## **3. Vị trí lưu các bài kiểm thử**

Các bài kiểm thử nằm trong thư mục `evals/`, không phải `tests/`.

File [evals.md](https://evals.md?utm_source=chatgpt.com) giải thích hai loại đánh giá được sử dụng.
