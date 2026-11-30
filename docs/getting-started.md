# **Bắt đầu**

Năm bước đưa bạn từ con số 0 đến một Waku có khả năng ghi nhớ bạn. Mỗi bước đều kết thúc bằng một bước kiểm tra để bạn biết nó đã hoạt động trước khi chuyển sang bước tiếp theo.

Mọi thứ đều chạy trên máy tính của chính bạn.

## **1. Cài đặt**

```
pip install waku-agent
```

Để đọc hoặc thay đổi mã nguồn, hãy clone repository:

```
git clone https://github.com/ShenSeanChen/waku-agent && cd waku-agent
uv venv && uv pip install -e .
```

### **Các cách chạy khác**

Trong thư mục đã checkout, `uv run waku …` không cần kích hoạt venv.

Có ba cách chạy:

| Lệnh                                           | Khi nào sử dụng                                                                   |
| ---------------------------------------------- | --------------------------------------------------------------------------------- |
| `uv run waku dashboard`                        | Khởi động nhanh, không cần kích hoạt venv (khuyến nghị)                           |
| `source .venv/bin/activate` → `waku dashboard` | Kích hoạt một lần, sau đó dùng lệnh `waku` trực tiếp trong toàn bộ phiên làm việc |
| `uv tool install .` → `waku dashboard`         | Cài đặt `waku` **toàn cục**, sử dụng lâu dài                                      |

**Kiểm tra:** `waku connections` in ra danh sách các tích hợp.

## **2. Thêm một API key**

```
cp .env.example .env
```

Thiết lập `WAKU_PROVIDER=` và dán API key của nhà cung cấp tương ứng.

Anthropic là mặc định. OpenAI, Gemini, DeepSeek, MiniMax, Kimi, GLM, xAI, OpenRouter, Groq, Amazon Bedrock, OpenCode Zen và OpenCode Go cũng hoạt động theo cách tương tự.

Bạn cũng có thể dán API key vào dashboard sau này.

Dù sử dụng cách nào, API key vẫn nằm trong file `.env` trên máy của bạn và không bao giờ được gửi đến trình duyệt.

Waku đọc model key từ ba nơi, và nơi đầu tiên có key sẽ được ưu tiên:

1. Các biến môi trường được thiết lập trước khi Waku khởi động.
2. File `.env` trong thư mục bạn chạy Waku (hoặc thư mục gần nhất phía trên nó).
3. `~/.waku/.env`.

Một key bạn dán vào dashboard sẽ được lưu vào file `.env` của thư mục nếu file này tồn tại. Nếu không, key sẽ được lưu vào `~/.waku/.env`, để Waku có thể tìm thấy nó từ bất kỳ thư mục nào.

Khi Waku không tìm thấy key, trang “Set up Waku” trên dashboard sẽ liệt kê các đường dẫn đã kiểm tra. Lệnh `waku connections` cũng in ra cùng danh sách bên dưới mục “Model key”.

Một git worktree không nhìn thấy file `.env` của main checkout. Hãy khởi động Waku trong main checkout hoặc sao chép dòng chứa key vào `~/.waku/.env`.

**Kiểm tra:** chạy `waku` và nói lời chào. Waku sẽ trả lời trong terminal.

### **Chạy bằng mô hình trên máy tính của bạn**

Waku không cần API key khi sử dụng một model server trên máy của bạn.

Cài đặt [Ollama](https://ollama.com/download?utm_source=chatgpt.com), tải một mô hình có khả năng gọi công cụ và trỏ Waku đến mô hình đó:

```
ollama pull qwen3:8b
WAKU_PROVIDER=local waku
```

Nội dung bạn nhập sẽ nằm trên máy của bạn.

LM Studio, server của llama.cpp và vLLM cũng hoạt động tương tự: thiết lập `WAKU_LOCAL_BASE_URL` thành địa chỉ của server, ví dụ `http://localhost:1234/v1` đối với LM Studio.

Mô hình phải hỗ trợ tool calls vì mỗi lượt tương tác của Waku đều cung cấp các công cụ. `llama3` không hỗ trợ điều này, vì vậy server sẽ từ chối lượt tương tác.

### **Chạy các mô hình mở trên cloud**

Groq và Amazon Bedrock chạy các mô hình open-weight như gpt-oss-120b và Qwen3 trên phần cứng của riêng họ. Trang Models liệt kê cả hai bên dưới mục “Inference platforms”.

Groq đọc `GROQ_API_KEY`.

Bedrock đọc Bedrock API key từ `AWS_BEARER_TOKEN_BEDROCK`, biến môi trường mà các công cụ của chính AWS sử dụng. Vì vậy, một key bạn đã export cho AWS CLI có thể được sử dụng nguyên trạng:

```
WAKU_PROVIDER=bedrock waku
```

Bedrock mặc định trả lời từ us-east-1.

Thiết lập `WAKU_BEDROCK_BASE_URL` để sử dụng địa chỉ của một region khác, ví dụ:

`https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1`

Waku khởi động với mô hình `openai.gpt-oss-120b-1:0`.

Các mô hình `deepseek.v3.2`, `qwen.qwen3-32b-v1:0`, `nvidia.nemotron-super-3-120b` và `mistral.devstral-2-123b` đều đã gọi một công cụ vào ngày 2026-11-24 và chỉ cần chọn một lần trong trang Models.

Một mô hình phải được bật trong tài khoản AWS của bạn trước khi Bedrock có thể trả lời bằng mô hình đó.

## **3. Mở dashboard**

```
waku dashboard          # → http://localhost:7777
```

`waku` và `waku dashboard` là hai cách truy cập vào **cùng một** Waku.

Dashboard là một web server nhỏ chạy trên máy của bạn (`127.0.0.1`):

- Trình duyệt là giao diện người dùng.
- Cùng một tiến trình xử lý mọi lượt tương tác.

Thiết lập `TELEGRAM_BOT_TOKEN` và Waku cũng sẽ khởi động Telegram bot của bạn.

**Kiểm tra:** gửi một tin nhắn từ chat dock và quan sát sơ đồ Overview sáng lên khi tin nhắn đi qua harness.

## **4. Theo dõi cách Waku ghi nhớ**

Nói:

“Remember that Alex prefers morning meetings.”

Thoát và khởi động lại Waku. Sau đó nói:

“Book a catch-up with Alex on Friday.”

**Kiểm tra:** Waku đặt lịch lúc 9 giờ sáng và **Memory ▸ Semantic** hiển thị thông tin đã lưu.

Memory của bạn là một file:

`~/.waku/state.db`

File này được sử dụng giống nhau từ mọi thư mục.

Thiết lập `WAKU_HOME` nếu muốn lưu nó ở một nơi khác.

Nếu bạn đã chạy Waku trước phiên bản v0.2, memory nằm trong thư mục `.waku/` nơi bạn đã chạy Waku. Waku sẽ tiếp tục sử dụng thư mục đó cho đến khi bạn sao chép dữ liệu:

```
mkdir -p ~/.waku && cp -R ./.waku/. ~/.waku/
```

## **5. Chia sẻ memory với các agent khác của bạn (tùy chọn)**

[Waku Memory](https://www.waku.one?utm_source=chatgpt.com) là một hệ thống memory được lưu trữ trên cloud và được chia sẻ giữa nhiều agent.

Vì vậy, một thông tin được lưu trong Claude Code có thể được truy xuất tại đây và ngược lại.

```
waku plugin install waku@waku-memory    # hoặc /plugin install waku@waku-memory trong dashboard chat
waku mcp login waku_memory              # đăng nhập một lần trong trình duyệt
waku skill export --to claude,codex     # tùy chọn: mang theo cả skills của Waku
```

Khởi động lại Waku để tải các công cụ `waku_memory_*`.

**Kiểm tra:** `waku mcp` hiển thị tên tài khoản bạn đã đăng nhập và `waku connections` liệt kê Waku Memory là đã kết nối.

Để kết nối Claude Code, Codex, Hermes hoặc Grok Bot với cùng memory, xem [integrations](https://integrations.md?utm_source=chatgpt.com#share-one-memory-with-your-other-agents-waku-memory).

Bên cạnh đó, [treg](https://treg.to?utm_source=chatgpt.com) cung cấp dữ liệu trực tiếp cho Waku khi nó thực hiện nghiên cứu, thông qua tài khoản treg của riêng bạn:

```
waku connect treg                       # hoặc /connect treg trong dashboard chat
```

**Kiểm tra:** `waku connections` liệt kê treg là đã kết nối, trang **Connections** cũng hiển thị trạng thái này.

Xem thêm tại [integrations](https://integrations.md?utm_source=chatgpt.com#live-data-for-research-treg).

## **Tiếp theo**

- [The tour](https://tour.md?utm_source=chatgpt.com): các tab của dashboard, những thứ có thể thử và vòng lặp hoạt động chi tiết.
- [Integrations](https://integrations.md?utm_source=chatgpt.com): giọng nói, Telegram, lịch và MCP servers.
- [Commands](https://commands.md?utm_source=chatgpt.com): tất cả các lệnh `waku` và `make`.
