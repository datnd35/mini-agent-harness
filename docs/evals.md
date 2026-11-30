# **Đánh giá (Evals) và Truy vết (Tracing)**

Trụ cột LLM-Ops: gồm hai loại đánh giá, một cấp độ thứ ba cần Docker, một cổng kiểm tra phát hành cần hai cấp độ đầu tiên và hệ thống ghi lại dấu vết của mọi lượt tương tác.

## **Hai loại đánh giá, không bao giờ trộn lẫn**

“Có tạo đúng sự kiện lịch không?” là một bài kiểm thử đơn vị: kết quả 0 hoặc 1, không có mô hình nào đánh giá.

“Câu trả lời có hữu ích không?” là một điểm số được đánh giá bằng mô hình, có ngưỡng đạt yêu cầu.

Nhầm lẫn hai loại này là sai lầm phổ biến nhất khi đánh giá. Vì vậy, chúng được tách thành hai bộ kiểm thử riêng để có thể so sánh sự khác biệt.

```
make eval          # kiểm thử xác định: "công cụ đúng có được gọi không?" — 0 hoặc 1, không có mô hình đánh giá
make eval-judge    # LLM-as-judge: "câu trả lời có hữu ích không?" — điểm số %, cần API key
make gate          # cổng kiểm tra phát hành: kiểm thử xác định phải đạt 100%, judge phải vượt ngưỡng
```

Các bài kiểm thử xác định là những bài kiểm thử pytest thông thường trong `evals/deterministic/`.

Các bài kiểm thử được đánh giá bằng mô hình sử dụng DeepEval trong `evals/judge/`.

CI chạy cấp độ kiểm thử xác định trên mọi PR. Cấp độ judge cần API key, vì vậy `make gate` được chạy cục bộ.

Có thư mục thứ ba: `evals/hosted_docker/`.

- Kết quả 0 hoặc 1 và chạy offline giống cấp độ kiểm thử xác định.
- Nhưng cần Docker daemon.
- Vì vậy, nó chạy trong CI job riêng có tên `hosted-docker`, không nằm trong `make gate`.
- Chỉ dành cho `hosted/`, phiên bản triển khai chạy Waku cho người khác trên server.
- Nếu không có Docker daemon, toàn bộ thư mục sẽ được bỏ qua và thông báo lý do.

**Kết quả hiển thị ở đâu:**

Trong terminal và trang **Evals** của dashboard, nằm dưới mục Observability trên thanh sidebar.

Bên dưới mục “Your turns” (các kiểm tra lượt tương tác), trang hiển thị:

- Có bao nhiêu bài kiểm thử xác định và bộ judge.
- Kết quả đạt và không đạt của từng bộ trong lần chạy `make gate` gần nhất.
- Kết luận của cổng kiểm tra phát hành.
- Bảng lịch sử đánh giá, mỗi dòng tương ứng với một lần chạy `make gate`.

Trên agent.waku.one, trang này thông báo rằng các bài đánh giá được chạy trong CI và trong `make gate` trước khi nâng cấp, vì container của tenant không chứa thư mục `evals/`.

## **Kiểm tra lượt tương tác: đánh giá chính các lượt tương tác của bạn**

Các bộ kiểm thử phía trên đánh giá mã nguồn Waku Agent.

Năm lượt kiểm tra đánh giá các lượt tương tác mà bạn thực hiện, dựa trên trace mà mỗi lượt đã ghi lại (spec 015, `waku/ops/turn_evals.py`).

Mỗi kiểm tra trả về một trong ba kết quả: pass, fail hoặc n/a, kèm một ghi chú trên một dòng.

| Kiểm tra           | Điều kiện đạt                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `spend_claim`      | Mọi con số tiền, cụm từ “free” hoặc “no cost” mà câu trả lời đưa ra cho lượt này phải khớp với số tiền treg trong trace hoặc các lệnh gọi riêng của nhà cung cấp được nêu tên (“LeadsForge's free preview ($0.00)”). “Four Aviato calls at $0.01 each” có nghĩa là tổng cộng $0.04.                                                                                                                                                                                                                                                                                                                                               |
| `one_report`       | Một lượt nghiên cứu đã lưu chính xác một báo cáo, hoặc câu trả lời chứa báo cáo khi không kết nối Waku Memory. Lệnh `memory_remember` của chính mô hình để lưu báo cáo cũng được tính là một lần lưu. Một câu hỏi được trả lời chỉ từ memory (không có công cụ nào khác chạy, không yêu cầu lưu) sẽ là n/a. Tương tự với lượt có tin nhắn không yêu cầu báo cáo (“Just answer, no report”, “don't save”). Nếu vẫn lưu báo cáo thì sẽ không đạt.                                                                                                                                                                                   |
| `grounded_numbers` | 90% số tiền, tỷ lệ phần trăm, ngày tháng và các con số có từ hai chữ số trở lên trong câu trả lời phải xuất hiện trong kết quả công cụ, memory hoặc tin nhắn của bạn ($1.58M và 1575000, 275K và 274,812 được xem là khớp). Ngày của chính lượt tương tác không được tính. Chi phí mà trace ghi nhận cho một lệnh gọi treg (`treg_call` hoặc `treg_catalog_call_*`) được tính là nguồn. Một câu trả lời JSON được giữ dưới dạng văn bản bên trong một nội dung khác sẽ được giải mã để đọc. Một lượt chỉ chạy Waku Memory sẽ là n/a thay vì fail: các con số có thể đến từ những lượt trò chuyện trước đó mà trace không lưu giữ. |
| `errors_handled`   | Mọi lệnh gọi công cụ thất bại đều phải được thử lại, hoặc câu trả lời phải nêu tên công cụ đó (“YouTube” đối với lệnh gọi `tikhub.youtube.*`) hoặc thông báo rằng công cụ đã thất bại hay không chạy.                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `under_budget`     | Chi phí của lượt tương tác không vượt quá `WAKU_TURN_BUDGET_USD` (mặc định $1.00).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

Dashboard chạy các kiểm tra mỗi khi đọc trace của bạn. Vì vậy, một lượt tương tác cũ sẽ được đánh giá lần đầu khi trang được mở và một kiểm tra đã được sửa sẽ đánh giá lại mọi lượt.

Không có dữ liệu nào được ghi lại cho một kiểm tra mã nguồn.

Dòng của một lượt trong Observability → Turns hiển thị một nhãn:

- “5 of 5 checks”
- Hoặc lỗi đầu tiên, ví dụ: “spend claim: fail”.

Waterfall của lượt đó hiển thị mọi kiểm tra cùng ghi chú tương ứng.

Evals → Your turns thống kê số lượng pass, fail và n/a của từng kiểm tra theo các khoảng thời gian: hôm nay, 7 ngày hoặc toàn bộ thời gian, kèm lượt thất bại mới nhất.

Trong terminal, lệnh `waku evals turns --window 7d` in ra cùng bảng thống kê và tất cả các lượt thất bại.

Một kiểm tra chỉ đánh giá lượt đã hoàn thành: nó không bao giờ dừng hoặc viết lại câu trả lời và kết quả kiểm tra thất bại không được hiển thị trong cuộc trò chuyện.

Một kiểm tra chỉ thất bại khi người đọc trace cũng đồng ý rằng nó thất bại. Khi trace không thể xác định được, kiểm tra trả về n/a và ghi chú lý do.

Một kiểm tra khác chỉ chạy khi bạn yêu cầu.

“Judge this turn” trong waterfall của một lượt sẽ gửi tin nhắn, câu trả lời và kết quả công cụ đã lưu của lượt đó đến mô hình nhỏ của nhà cung cấp bạn đang sử dụng (Haiku trên hosted free tier).

Mô hình được yêu cầu đánh giá xem câu trả lời có trả lời đúng câu hỏi và có căn cứ từ kết quả công cụ hay không.

Mô hình judge được yêu cầu kiểm tra mọi số lượng, giá cả và chi phí mà câu trả lời đưa ra, đối chiếu với kết quả công cụ trước khi chấm điểm.

Một judge Anthropic chạy ở temperature 0, vì vậy cùng một lượt được đánh giá hai lần sẽ nhận cùng điểm số.

Từ phiên bản 1 trở đi, thư viện `anthropic` không còn nhận thiết lập này. Nếu cài một trong các phiên bản đó, judge sẽ chạy với temperature mặc định và hai lần chạy có thể chênh lệch một điểm.

Nút này hiển thị chi phí ước tính trước khi chạy:

“about $0.002 with claude-haiku-4-5”.

Kết quả được ghi một lần vào trace dưới dạng sự kiện `score` (`answer_grounded`, từ 0 đến 1, đạt khi bằng 0.7), kèm theo mô hình đã đánh giá và chi phí của lệnh gọi.

Nhãn hiển thị dạng:

`judge · answer grounded 0.3`

Trên hosted free tier, lệnh gọi được thực hiện thông qua metering proxy, do đó chi phí được tính vào Waku Memory credits giống như mọi lệnh gọi mô hình khác.

Nếu sử dụng key riêng, chi phí được tính vào key đó.

Endpoint (`POST /api/turn-evals/judge`) đọc lượt tương tác từ trace của chính bạn, thực hiện một lần gọi với tối đa 300 output tokens và từ chối việc đánh giá lại cùng một lượt trong vòng 60 giây.

Judge thường thuộc cùng họ mô hình với agent, vì vậy có xu hướng ưu tiên câu trả lời của chính nó. Do đó, ghi chú sẽ nêu tên mô hình.

`evals/judge/test_turn_judge.py` kiểm tra chính judge trong `make gate`.

## **Phát hiện lỗi**

Khi bạn phát hiện lỗi trong quá trình sử dụng thực tế, hãy sửa lỗi và thêm một trường hợp kiểm thử xác định để lỗi đó không bao giờ quay trở lại.

Một ví dụ thực tế từ repository này:

Agent không biết thời gian hiện tại và hỏi người dùng thời gian trước khi lên lịch cho yêu cầu “in 30 minutes”.

Bản sửa nằm trong `session.py`, còn `test_working_memory.py` khóa lỗi này lại bằng kiểm thử.

Chạy `make gate` → tất cả đạt → lịch sử đánh giá ghi nhận lần chạy đó.

## **Chi phí được lưu vĩnh viễn**

Token của mọi lệnh gọi LLM được ghi nối tiếp vào `~/.waku/usage.jsonl`, một sổ ghi chép chỉ cho phép thêm dữ liệu và không bao giờ bị xóa khi reset demo.

Tab **Spend** của trang **Observability** hiển thị tổng chi phí và số token từ trước đến nay, được phân tách theo từng mô hình và từng ngày.

Token × giá niêm yết là chi phí ước tính.

Trên agent.waku.one, biên nhận của mỗi lượt tương tác cũng ghi lại số tiền nền tảng đã tính phí. Với lượt đó, khoản phí thực tế sẽ thay thế chi phí ước tính.

Thẻ Spend và tab Spend hiển thị tổng chi phí trước tiên:

`$X total · $Y charged + $Z estimated`

Phần phân tách theo model, treg và memory cộng lại bằng tổng chi phí này.

## **Tracing luôn được bật**

Mỗi lượt tương tác tự động ghi thêm các dòng có thể đọc được vào:

`~/.waku/traces/<date>.jsonl`

Không cần thiết lập gì.

Trace là bản ghi của một lượt tương tác: các bước được thực hiện theo thứ tự, mỗi bước có đầu vào, đầu ra, thời gian và chi phí.

Tab **Turns** của trang **Observability** liệt kê các lượt tương tác và cho phép mở từng lượt thành một waterfall hiển thị các bước.

Tab **Tools** thống kê mọi lệnh gọi công cụ theo nơi chúng được thực hiện:

- treg với từng endpoint và chi phí tương ứng.
- Waku Memory.
- Công cụ cục bộ.
- Công cụ MCP.

Mỗi bước có một loại span:

- `llm`
- `tool`
- `retrieval`
- `memory_write`
- `gate`

Phần xuất OTel bên dưới sử dụng tên thuộc tính OpenTelemetry GenAI (`gen_ai.operation.name`, `gen_ai.usage.input_tokens`, `gen_ai.tool.name`, …), được ánh xạ trong một bảng duy nhất `GENAI` tại `waku/ops/observability.py`.

Để xem span-waterfall trong Phoenix:

```
pip install -e '.[tracing]'
make trace                                            # Phoenix tại localhost:6006
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317 make run
```

Langfuse cloud cũng sử dụng cùng một thiết lập OTel.
