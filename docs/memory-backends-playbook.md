# **Xem dữ liệu Memory trong giao diện quản lý riêng của từng nhà cung cấp**

Tab **Memory** trong Arena đọc dữ liệu từ tất cả backend thông qua `FactStore` của Waku. Vì vậy, nó hiển thị cùng sáu phương thức cho tất cả backend.

Đó chính là mục đích của contract, nhưng đồng thời cũng là điểm hạn chế của nó.

Bên dưới, mỗi nhà cung cấp lưu trữ dữ liệu theo một cách _khác nhau_. Cách duy nhất để biết chính xác họ đã xử lý những câu bạn gửi như thế nào là mở giao diện quản lý riêng của họ.

Đây là hướng dẫn giúp bạn thực hiện điều đó: dữ liệu được lưu ở đâu, bạn sẽ nhìn thấy những gì mà giao diện Waku đã đơn giản hóa hoặc lược bỏ, và cách dọn dẹp dữ liệu sau khi chạy benchmark.

| Backend  | Giao diện quản lý                                                                         | Những gì giao diện Waku không hiển thị                         |
| -------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Mem0     | [app.mem0.ai](https://app.mem0.ai?utm_source=chatgpt.com) → Memories                      | Các quyết định trích xuất thông tin và lịch sử của từng memory |
| Zep      | [app.getzep.com](https://app.getzep.com?utm_source=chatgpt.com) → Project của bạn → Graph | Đồ thị entity/edge và các khoảng thời gian hiệu lực            |
| LangMem  | **Không có — đây là thư viện, không phải dịch vụ**                                        | Không có gì; không tồn tại server để kiểm tra                  |
| Supabase | Project của bạn → Table editor → Bảng vector                                              | Các dòng dữ liệu thô và embeddings                             |
| sqlite   | Trang **Memory** của chính Waku hoặc `~/.waku/state.db`                                   | Không có gì — backend này đã hiển thị đầy đủ                   |

## **Trước tiên: Bạn đang xem tài khoản và người dùng nào?**

Mỗi backend được lưu trữ trên nền tảng bên ngoài đều phân chia dữ liệu theo user ID. Waku ghi dữ liệu bằng một giá trị mặc định ổn định để bản cài đặt chỉ có một người dùng không tạo ra một vùng dữ liệu mới sau mỗi lần chạy.

| Backend | Biến môi trường                       | Giá trị mặc định |
| ------- | ------------------------------------- | ---------------- |
| Mem0    | `MEM0_USER_ID`                        | `waku`           |
| Zep     | `ZEP_USER_ID`                         | `waku`           |
| LangMem | _(namespace được cố định trong code)_ | —                |

Nếu giao diện quản lý hiển thị trống, hãy kiểm tra điều này trước tiên.

Lọc theo sai user ID sẽ tạo ra cảm giác giống hệt như "không có dữ liệu nào được lưu", nhưng thực tế hai trường hợp này hoàn toàn khác nhau.

## **Mem0 — [app.mem0.ai](https://app.mem0.ai?utm_source=chatgpt.com)**

1. Đăng nhập bằng tài khoản sở hữu `MEM0_API_KEY` trong file `.env` của bạn.
2. Mở **Memories** và lọc theo user `waku`.

**Cần quan sát điều gì?**

Sản phẩm của Mem0 tập trung vào việc quyết định thông tin nào đáng được ghi nhớ. Vì vậy, hãy so sánh câu bạn đã gửi với dòng dữ liệu mà nó lưu lại.

Thông thường, nội dung được lưu sẽ không giống hoàn toàn với câu ban đầu.

Đó là tính năng của hệ thống, không phải lỗi.

**Một lưu ý quan trọng khi đánh giá kết quả.**

Adapter của Waku gọi `add()` với `infer=False`, vì contract `FactStore` quy định rằng thao tác ghi phải luôn lưu dữ liệu.

Điều này chủ động tắt chức năng trích xuất thông tin (extraction) của Mem0. Vì vậy, kết quả trong Arena đo lường khả năng **truy xuất (retrieval)** của Mem0, chứ không phải khả năng trích xuất.

Nếu muốn quan sát chức năng extraction hoạt động, hãy thêm memory thông qua playground riêng của Mem0 thay vì thông qua Waku.

## **Zep — [app.getzep.com](https://app.getzep.com?utm_source=chatgpt.com)**

1. Đăng nhập và chọn project có API key được cấu hình trong `ZEP_API_KEY`.
2. Chọn **Users** → `waku` → **Graph** để xem trực quan, hoặc **Episodes** để xem văn bản thô bạn đã gửi.

**Cần quan sát điều gì — đây là phần đáng để quay video nhất.**

Zep không lưu dữ liệu dưới dạng các dòng (rows). Thay vào đó, nó xây dựng một đồ thị tri thức theo thời gian (temporal knowledge graph), bao gồm:

- Các thực thể (entities).
- Các mối quan hệ giữa chúng (edges).
- Các khoảng thời gian hiệu lực (validity intervals).

Khi bạn hỏi về thời điểm ra mắt, Zep không đơn giản xếp hạng hai thông tin mâu thuẫn với nhau.

Thay vào đó, edge cũ sẽ được đánh dấu là đã bị thay thế (superseded) tại một thời điểm cụ thể.

Đây là một thiết kế thực sự khác biệt so với tất cả các hệ thống lưu trữ dạng bảng (row-based store) trong danh sách. Bạn có thể quan sát điều này trực tiếp trong giao diện Graph.

**Hai điều có thể khiến bạn nhầm lẫn nếu không được giải thích trước:**

- **Quá trình tiếp nhận dữ liệu diễn ra bất đồng bộ (asynchronous).** `graph.add()` trả về sau khoảng 0,2 giây với `processed=False`. Dữ liệu bạn vừa ghi có thể chưa thể tìm kiếm được trong một phút hoặc lâu hơn. Adapter của Waku thực hiện polling cho đến khi Zep trả về `processed=True` (giới hạn bởi `ZEP_MAX_WAIT_SECONDS`, mặc định là 120 giây). Điều này giúp tránh đánh giá sai rằng Zep đã quên dữ liệu trong khi thực tế nó vẫn đang xử lý dữ liệu đó.
- **Episodes không đồng nghĩa với dữ liệu bạn nhận lại.** Kết quả tìm kiếm trả về cách Zep biểu diễn một edge hoặc node, chứ không phải câu văn bạn đã gửi. Vì vậy, câu trả lời có thể được diễn đạt khác với các backend khác dù độ chính xác tương đương.

## **LangMem — Không có giao diện quản lý**

LangMem là một **thư viện**, không phải dịch vụ được lưu trữ trên nền tảng bên ngoài.

Điều này thường khiến mọi người nhầm lẫn vì LangMem xuất hiện cùng danh sách với hai sản phẩm có dashboard riêng.

- **Nếu không có** `WAKU_LANGMEM_POSTGRES`, LangMem sử dụng `InMemoryStore` của LangGraph — memory được lưu trong tiến trình Python. Khi dashboard khởi động lại, dữ liệu sẽ biến mất. Không có giao diện nào để mở và cũng không có dữ liệu nào cần dọn dẹp.
- **Nếu có** `WAKU_LANGMEM_POSTGRES=postgresql://…`, nó sử dụng `PostgresStore`. Khi đó, "xem memory của bạn" có nghĩa là truy vấn trực tiếp cơ sở dữ liệu PostgreSQL đó.

Đây cũng là lý do card của LangMem trong Arena hiển thị trạng thái không thể đọc (unreadable), thay vì hiển thị "0 facts".

Mỗi lần đọc sẽ tạo ra một store mới, trống. Nếu báo cáo kết quả là 0, điều đó sẽ tạo ra một nhận định sai về một store trống, thay vì phản ánh chính xác rằng dữ liệu không thể đọc được.

## **Supabase — Table editor của project**

Mở project → **Table editor** → chọn bảng được xác định bởi `SUPABASE_TABLE`.

Các dòng dữ liệu có thể được xem trực tiếp, bao gồm cả embeddings.

Đây là lựa chọn minh bạch nhất trong số các backend được lưu trữ trên nền tảng bên ngoài: những gì bạn nhìn thấy chính là những gì adapter đã ghi vào.

## **Sau khi chạy benchmark: Dọn dẹp dữ liệu**

**Các backend tham gia Arena chạy trong những thư mục home tạm thời (throwaway homes)**, vì vậy một cuộc đua benchmark sẽ không tác động đến `~/.waku/state.db`.

Tuy nhiên, các backend được lưu trữ trên nền tảng bên ngoài không có cơ chế cách ly tương tự.

Mem0 và Zep ghi dữ liệu trực tiếp vào tài khoản thật của bạn dưới user `waku`, và những memory này vẫn tồn tại sau khi lần chạy kết thúc.

Có hai cách để tránh đưa dữ liệu benchmark vào tài khoản thật:

1. **Trỏ Arena sang một vùng dữ liệu khác** — thiết lập `MEM0_USER_ID=waku-bench` và `ZEP_USER_ID=waku-bench` trước khi chạy benchmark. Khi đó, dữ liệu memory sử dụng hằng ngày vẫn nằm trong partition `waku`.
2. **Xóa user benchmark** trong giao diện quản lý của từng nhà cung cấp khi hoàn tất.

Hãy thực hiện việc này trước khi quay video.

Một card hiển thị memory thật của bạn có thể làm lộ địa chỉ và tên đồng nghiệp trên màn hình.

Arena được thiết kế để đọc dữ liệu trực tiếp (live data), vì vậy nó không thể biết thông tin nào bạn không muốn công khai.

## **Nên so sánh điều gì khi đã xem được tất cả backend?**

Câu hỏi thú vị không phải là "ai đạt điểm cao hơn".

Mà là **mỗi hệ thống đã chọn lưu giữ những thông tin nào**:

- Gửi cho tất cả backend cùng một câu và so sánh cách chúng lưu trữ. Mem0 viết lại nội dung, Zep phân tách nội dung thành một đồ thị, còn sqlite lưu gần như nguyên văn.
- Đưa ra một thông tin mâu thuẫn với thông tin cũ, sau đó quan sát cách hệ thống xử lý thông tin trước đó. Các hệ thống lưu trữ dạng bảng vẫn giữ thông tin cũ và có thể truy xuất nó như bình thường. Zep đánh dấu thông tin cũ là đã bị thay thế (superseded).
- Sau đó, đặt câu hỏi bằng một ngôn ngữ khác hoặc diễn đạt theo cách khác, rồi xem backend nào vẫn có thể tìm thấy thông tin đó.

Điểm cuối cùng này là nơi FTS5 store của chính Waku yếu nhất, còn các dịch vụ sử dụng vector store lại mạnh nhất.

Đây là điều đáng biết trước khi bạn đưa ra bất kỳ nhận định nào trước camera.
