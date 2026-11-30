# **Kỹ thuật vòng lặp (Loop Engineering) và kỹ thuật đồ thị (Graph Engineering)**

> **Loop** khám phá xem cần làm gì tiếp theo.
>
> **Graph** xác định trước những gì sẽ xảy ra tiếp theo.

Cả hai đều được triển khai trong repo này và cùng giải quyết một nhiệm vụ. Vì vậy, bạn có thể đọc và so sánh chúng: `waku brief` sử dụng Loop, còn `waku gather` sử dụng Graph. Toàn bộ nội dung bên dưới đều được đo lường trên hai thành phần này.

## **Lộ trình phát triển — mỗi cấp độ là một thứ bạn giành quyền kiểm soát**

Các thuật ngữ phổ biến xuất hiện theo một trình tự nhất định, và trình tự đó không phải ngẫu nhiên. Mỗi thuật ngữ đại diện cho một phần của hệ thống mà bạn không còn phó mặc cho sự may rủi.

|                         | Bạn kiểm soát                                | Bạn không còn phải lo lắng về               |
| ----------------------- | -------------------------------------------- | ------------------------------------------- |
| **Prompt Engineering**  | Câu lệnh (prompt)                            | Cách diễn đạt                               |
| **Context Engineering** | Những gì nằm trong ngữ cảnh (context window) | Những gì model có thể nhìn thấy             |
| **Skills**              | Quy trình thực hiện                          | _Cách_ model thực hiện một nhiệm vụ đã biết |
| **Loop Engineering**    | Những gì xảy ra giữa các lần gọi             | Tools, memory, retries                      |
| **Graph Engineering**   | Cấu trúc các lần gọi                         | Thứ tự và khả năng chạy đồng thời           |

Có hai lưu ý quan trọng cần hiểu rõ:

- **Các cấp độ này chồng lấn lên nhau, chứ không thay thế nhau.** Context Engineering và Loop phát triển song song, còn RAG nằm ở giữa cả hai.
- **Mọi người vẫn sử dụng cả năm cấp độ.** Graph không khiến bạn ngừng viết prompt.

### **Cấp độ mà nhiều người thường bỏ qua: Skills**

> \*\*Skill là một quy trình được viết bằng ngôn ngữ tự nhiên mà model _có thể_ làm theo.
>
> Graph là chính quy trình đó được viết bằng code mà model _không thể không_ tuân theo.\*\*

Repo này có cả hai.

`skills/weekly-brief/SKILL.md` mô tả từng bước của quy trình buổi sáng. Loop đọc nội dung đó và phần lớn làm theo. Tuy nhiên, vào những ngày hoạt động không tốt, nó có thể bỏ qua một bước, thay đổi thứ tự hoặc quên một nguồn dữ liệu.

Phiên bản Graph thì không thể bỏ qua một node.

Điều này giúp bạn có một nguyên tắc để quyết định: "Khi nào nên xây dựng Graph?"

**Hãy viết Skill trước. Chỉ chuyển nó thành Graph khi quy trình không còn thay đổi.**

Một Skill chỉ mất 10 giây để chỉnh sửa, không cần code hay deploy. Còn Graph thì bạn phải sửa code. Hãy chấp nhận chi phí đó khi cấu trúc quy trình đã ổn định, không phải trước đó.

## **Khi nào nên sử dụng từng loại?**

**Loop phù hợp khi bạn không thể xác định trước các bước cần thực hiện.**

Ví dụ: "Xử lý PR này".

Model cần đọc phần diff, chạy test, phát hiện rằng cần rebase rồi quyết định bước tiếp theo.

Bước thứ ba phụ thuộc vào kết quả tìm được ở bước thứ hai. Vì vậy, bất kỳ Graph nào bạn xác định trước cũng có thể trở nên không còn phù hợp.

Đây là phần lớn công việc mà một AI Assistant thường thực hiện.

**Graph phù hợp khi bạn đã biết trước cấu trúc quy trình và một số công việc có thể chạy đồng thời.**

Ví dụ: "Tóm tắt thông tin cho tôi mỗi buổi sáng".

Các nguồn dữ liệu gồm GitHub, Web, Calendar và Memory.

Bạn không cần khám phá danh sách này. Bạn đã biết nó trước khi thức dậy.

Việc để model tự quyết định từng lần gọi tool không mang lại lợi ích gì, mà còn tốn thêm một lượt xử lý cho mỗi lần gọi.

## **Đo lường thực tế**

Cùng một nhiệm vụ, chạy trên cả hai engine trong repo này. Kết quả đầy đủ có trong lịch sử commit.

**Loop** — model tự quyết định cần gọi tool nào:

```
 5701ms  tool  github_read
 6078ms  tool  github_read
 6740ms  tool  list_events
 TOTAL: 15297ms
```

**Graph** — cấu trúc đã được xác định trước nên các tác vụ quét dữ liệu chạy đồng thời:

```
    0ms  START scan_github · scan_web · scan_calendar · scan_memory
 1889ms  done  scan_github   (1506ms)
 1890ms  done  scan_web      (1887ms)
 1890ms  done  scan_calendar    (2ms)
 1890ms  done  scan_memory      (1ms)
13170ms  done  synthesize   (11279ms)
 TOTAL: 13171ms
```

### **Hãy đọc kỹ phần này, vì con số nổi bật nhất chưa phải điều quan trọng nhất**

**Thời gian thu thập dữ liệu: 1,9 giây so với 6,7 giây — nhanh hơn 3,5 lần.**

Đây mới là tác động thực sự.

**Tổng thời gian: 13,2 giây so với 15,3 giây — giảm 14%.**

Lý do là vì bước tổng hợp (synthesis) mất 11 giây và chiếm phần lớn thời gian ở cả hai lần chạy.

> **Graph tăng tốc phần công việc có thể chạy song song, và không làm thay đổi những phần còn lại.**
>
> Nếu workflow của bạn chỉ là một lần gọi model lớn được bao bọc bởi nhiều thành phần khác, Graph gần như không mang lại lợi ích.

### **Phát hiện quan trọng không liên quan đến tốc độ**

Loop thực hiện **ba lần gọi tool**. Nó không tìm kiếm trên Web và cũng không tìm kiếm trong Memory.

Nó không gặp lỗi. Nó chỉ tự quyết định rằng đã có đủ thông tin và dừng lại.

Graph thu thập dữ liệu từ **bốn nguồn**, vì cấu trúc của nó quy định phải làm như vậy.

> **Graph không thể quên.**

Đối với một quy trình chạy mỗi buổi sáng, độ tin cậy này đáng giá hơn hai giây tiết kiệm được.

Đây mới là lợi ích quan trọng nhất cần nhấn mạnh.

## **"Đây chẳng phải chỉ là workflow có tính xác định từ năm 2023 sao?"**

Phần lớn là đúng, và bạn nên thẳng thắn thừa nhận điều đó.

Airflow, Temporal và Step Functions đã hỗ trợ các DAG có điều kiện và chạy song song trong suốt một thập kỷ qua.

Cấu trúc này không mới.

Điểm thực sự mới nằm ở ba khía cạnh cụ thể sau:

1. **Các node không có tính xác định (non-deterministic).** Một node là một lần gọi model; cùng một đầu vào nhưng có thể tạo ra những kết quả khác nhau.
2. **Model có thể lựa chọn nhánh tiếp theo (edge).** Việc định tuyến phụ thuộc vào dữ liệu theo cách mà một DAG scheduler truyền thống chưa từng phải xử lý.
3. **Do đó, bạn cần những cơ chế bảo vệ mà Airflow trước đây không cần.** Engine của Waku giới hạn số lần một node được thực thi và tổng số bước, vì một Graph có chứa model bên trong có thể lặp vô hạn với sự tự tin tuyệt đối nếu không được kiểm soát.

Cấu trúc cũ, nội dung mới.

## **Điều đáng để nhận ra**

Hãy mở sơ đồ kiến trúc của Waku:

`gateway → memory → loop → tools → reply`

Thứ tự này luôn giống nhau trong mỗi lượt xử lý.

**Đó vốn đã là một Graph.**

Chỉ là trước đây nó được hardcode trong Python thay vì được biểu diễn bằng các node và edge.

Vì vậy, Graph Engine không tạo ra cấu trúc mới cho bạn. Bạn vốn đã có cấu trúc đó.

Điều Graph Engine mang lại là biểu diễn cấu trúc dưới dạng **dữ liệu thay vì code**:

- Có thể kiểm tra và quan sát.
- Có thể trực quan hóa trực tiếp từ chính code.
- Một phần công việc có thể chạy song song.
- Có thể thay đổi hướng định tuyến mà không cần viết lại một function.

Đó là giá trị thực sự của Graph.

Nó không hào nhoáng như những lời quảng bá, nhưng hữu ích hơn nhiều.

## **Cách triển khai trong dự án này**

```
waku/graph/engine.py             nodes, edges, waves — toàn bộ cơ chế
waku/graph/nodes.py              tool_node / llm_node / agent_node / key_router
waku/graph/workflows/triage.py   điểm tiếp nhận cho từng message
waku/graph/workflows/gather.py   quy trình thu thập thông tin buổi sáng
waku/ops/gather.py               nơi workflow thuần túy kết nối với engine
```

**Engine được xây dựng dựa trên ba ý tưởng chính.**

**1. State**

State là một dictionary duy nhất mà mọi node đều có thể đọc và cập nhật.

Các node chạy song song phải ghi vào những key riêng biệt. Nếu xảy ra xung đột, hệ thống sẽ báo lỗi thay vì âm thầm làm mất dữ liệu đã ghi.

**2. Router**

Router là các hàm Python thông thường hoạt động dựa trên State:

- Model ghi dữ liệu vào State.
- Code đọc dữ liệu từ State.
- **Không có model nào trực tiếp quyết định luồng điều khiển (control flow).**

**3. Guard**

Guard là phiên bản tổng quát hóa của cơ chế hai lớp bảo vệ trong Loop:

- Giới hạn số lần mỗi node được thực thi để kiểm soát chu kỳ lặp.
- Giới hạn tổng số bước trên toàn bộ Graph.

### **Loop trở thành một node**

`agent_node` thực thi toàn bộ một lượt `run_loop`.

Đây là điểm mà nhiều người thường bỏ qua:

Graph không thay thế Loop, mà _sắp xếp các lần gọi đến Loop_.

Trong `triage`, node `full_agent` chính là Loop thông thường, không có bất kỳ thay đổi nào.

### **Waves thay vì Scheduler**

Các node đã thỏa mãn toàn bộ dependency sẽ chạy đồng thời trong một thread pool.

Wave tiếp theo phải chờ node chạy chậm nhất hoàn thành.

Đây là một sự đánh đổi thực sự: nhánh chạy nhanh sẽ phải chờ tại điểm đồng bộ (barrier).

Đổi lại, cấu trúc hệ thống dễ đọc và dễ hiểu hơn.

Dashboard hiển thị khoảng thời gian chờ này thay vì che giấu nó.

### **Hai workflow phục vụ hai nhiệm vụ khác nhau**

|                        | **triage**                      | **gather**                           |
| ---------------------- | ------------------------------- | ------------------------------------ |
| Trigger                | Tự động chạy mỗi khi có message | Bạn chủ động chạy bằng `make gather` |
| Tần suất               | Mỗi lượt xử lý                  | Một lần mỗi buổi sáng                |
| `WAKU_GRAPH_WORKFLOWS` | Bị kiểm soát bởi biến này       | **Không bị ảnh hưởng bởi biến này**  |

Cần nói rõ điều này vì khi nhìn thấy hai biểu đồ trên cùng một trang, bạn có thể nghĩ rằng đây là hai lựa chọn để thay thế cho nhau.

Nhưng thực tế không phải vậy.

### **Thử nghiệm**

```
make gather            # Graph — thu thập dữ liệu từ bốn nguồn cùng lúc
make brief             # Loop — cùng nhiệm vụ, model tự quyết định
make dashboard         # localhost:7777 → Graph → Run gather
```

Tab Graph hiển thị cả cấu trúc topology và một hàng card cập nhật theo thời gian thực.

- Biểu đồ cho bạn thấy cấu trúc.
- Các card cho bạn thấy quy trình đang thực thi.

Các thanh biểu diễn từng wave có cùng điểm bắt đầu trên biểu đồ vì các node trong cùng wave được khởi chạy đồng thời.

## **An toàn — vì một quy trình buổi sáng có thể hành động thay bạn là một câu chuyện hoàn toàn khác**

`gather` **chỉ đề xuất, không bao giờ tự thực hiện hành động**.

Điều này không được đảm bảo bằng hướng dẫn dành cho model, mà được đảm bảo ngay từ cách thiết kế hệ thống:

- Không có `agent_node`, `run_loop` hay `ToolRegistry` ở bất kỳ đâu trong workflow.
- Lần gọi model duy nhất không truyền tham số `tools`, vì vậy model không bao giờ được cung cấp schema để gửi, hợp nhất hoặc tạo bất kỳ thứ gì.
- Hành động ghi duy nhất là tạo một file Markdown trong `~/.waku/outbox/` để con người đọc.

Một bài kiểm thử ở cấp độ source code sẽ khiến CI thất bại nếu bất kỳ điều kiện nào trong số này thay đổi.

Bởi vì nếu một ngày nào đó có người thêm một node sử dụng tool với mục đích "làm cho bản tổng hợp thông minh hơn", sẽ không có cơ chế nào khác phát hiện ra thay đổi nguy hiểm đó.

**Một model không bao giờ được cung cấp tools thì không thể sử dụng chúng.**

Đây là sự đảm bảo dựa trên năng lực thực tế mà hệ thống cho phép, chứ không phải dựa trên những chỉ dẫn dành cho model.

Và đây mới là loại đảm bảo duy nhất đáng để tin tưởng.
