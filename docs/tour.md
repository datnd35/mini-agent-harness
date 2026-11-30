# **Tổng quan về Waku (The tour)**

Waku làm được những gì, từng trụ cột hoạt động ra sao và cách quan sát chúng khi chạy. Hãy bắt đầu bằng dashboard:

```
waku dashboard          # khởi chạy local server → http://localhost:7777
```

## **Dashboard**

Đây là một web server nhỏ do bạn sở hữu (`127.0.0.1`, không sử dụng cloud). Trình duyệt chỉ đóng vai trò giao diện UI — cùng một tiến trình sẽ xử lý mọi lượt chạy. Đây là cách nhanh nhất để hiểu hệ thống.

Một khung chat luôn xuất hiện trên mọi tab. Bạn có thể nhập văn bản hoặc **nói chuyện**, rồi quan sát luồng xử lý trên sơ đồ Overview:

Gate sáng lên → Loop gọi tool → Trả lời được gửi về → Memory được cập nhật.

Frontend chỉ là các file static đơn giản, không cần bước build.

Mỗi tab tương ứng với một trụ cột và được liên kết trực tiếp với các file thực tế:

| Tab               | Nội dung hiển thị                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Overview**      | Chi phí, độ trễ, tỷ lệ gate chọn skip/retrieve và sơ đồ kiến trúc có thể tương tác. Panel LLM Ops ("watch, judge, ship") chạy theo luồng Trace → Observability → Evals → Release. Mỗi mục Observability mở tab tương ứng. Evals hiển thị "your turns n/m" (số lượt vượt qua tất cả kiểm tra) và kết quả của release gate. Mũi tên trong Release kết thúc tại ô LOOP                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Gateway**       | Một cuộc hội thoại xuyên suốt tất cả channel. Mỗi tin nhắn được gắn nhãn nguồn: dashboard / telegram / voice / cli                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Loop**          | Từng lượt chạy cùng quyết định của gate, các tool call, token và chi phí                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Graph**         | Các graph workflow: cấu trúc triage đang chạy thực tế (được dựng từ chính engine) và nhánh mà mỗi lượt chạy đã đi qua                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Memory**        | Các tab con tương ứng với từng trụ cột: dữ kiện semantic, episodes, skills có thể chỉnh sửa + SOUL và consolidation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Tools**         | Các tool agent có thể sử dụng (được nhóm theo nguồn), kết quả trả về và MCP connector                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Data**          | Trình duyệt SQLite trực tiếp: các tab theo từng bảng, schema và SQL console chỉ đọc trên `state.db`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Observability** | Bốn thẻ tương ứng với bốn tab, giữ nguyên thứ tự và tên gọi. Mỗi thẻ mở tab tương ứng. Có thể xem dữ liệu hôm nay, 7 ngày hoặc toàn bộ: **Turns** (số lượt và số vòng lặp trung bình; mỗi dòng có nhãn kiểm tra lượt chạy như "5 of 5 checks" hoặc lỗi đầu tiên như "spend claim: fail". Mỗi lượt mở ra một dòng mô tả quy trình, ví dụ "question → gate retrieve → 5 loops → 3 treg calls $0.0089 · 42.1s · $0.93". Mỗi bước lỗi có một thông báo riêng. Biểu đồ dùng chung một trục thời gian, mỗi vòng lặp có một dòng riêng đã đóng. Hai bước tiêu tốn nhiều thời gian nhất và nhiều chi phí nhất được đánh dấu là "slowest" và "most $". Input và output của từng bước nằm trong mục "details"), **Tools** (số lần gọi theo nguồn và lỗi; nhóm theo treg với endpoints, Waku Memory và local), **Memory** (số lần retrieval, ghi dữ liệu và quyết định retrieve/skip của gate; memory được sử dụng và lưu giữ trong mỗi lượt), **Spend** (tổng chi phí thực tế đã tính cộng với chi phí ước tính, phân tách theo model, treg và memory để tổng các phần bằng tổng chi phí; hiển thị token đầu vào và đầu ra). `#ops` vẫn mở được tab này |
| **Evals**         | Đánh giá một lượt chạy hoặc một bản release có tốt hay không. **Your turns** xuất hiện đầu tiên: mỗi lượt có năm tiêu chí kiểm tra (spend claim, one report, grounded numbers, errors handled, under budget), được thống kê thành passed, failed và n/a cho hôm nay, 7 ngày hoặc toàn bộ. Mỗi tiêu chí có nút mở lượt chạy lỗi gần nhất. Tab cũng hiển thị số lượt được AI judge đánh giá ("Judge this turn" trong waterfall, với chi phí được hiển thị trước). Tiếp theo là **This release**: các deterministic test và judge suite hiện có, release gate gần nhất và lịch sử của nó. `#observability/evals` vẫn mở được tab này                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

Sidebar và khung chat có thể kéo để thay đổi kích thước hoặc ẩn đi. Chat cũng có chức năng _New chat_ và lịch sử như các ứng dụng chat thông thường.

## **Những thứ nên thử**

Nhập các câu sau vào khung chat (hoặc chạy `make run`) và quan sát dashboard thay đổi:

| Thử yêu cầu này                                                                       | Nó minh họa điều gì?                              | Quan sát ở đâu?                                                                         |
| ------------------------------------------------------------------------------------- | ------------------------------------------------- | --------------------------------------------------------------------------------------- |
| _"Schedule a tennis game with Raj this Saturday at 8am"_                              | Loop gọi một tool (`create_event`)                | Ô **LOOP** nhấp nháy; tab **Loop** hiển thị `iter 2`                                    |
| _"What's on my calendar today?"_                                                      | Đọc lịch bằng `list_events`                       | Agent trả lời từ `state.db`, không tự bịa sự kiện                                       |
| _"When am I swimming with Sergey?"_ rồi hỏi _"what's 12 × 8?"_                        | **Retrieval gate** — quyết định retrieve hay skip | Thanh gate trong Overview; **Observability ▸ Memory** hiển thị quyết định cho từng lượt |
| _"Remember that Raj prefers evening games"_                                           | Agent tự quản lý memory bằng `save_note`          | **Memory ▸ Semantic** xuất hiện một dữ kiện mới; `MEMORY.md` được cập nhật              |
| _"Search for the World Cup games still left to play and add each one to my calendar"_ | **Multi-tool loop engineering**                   | Tab **Loop** hiển thị `iter 8`: `search_web` × N → `create_event` × N                   |
| Chat từ `make run` **và** trình duyệt                                                 | Một bộ não, nhiều gateway                         | Tab **Gateway** gắn nhãn mỗi tin nhắn là `cli` / `dashboard`                            |

Ví dụ World Cup là trường hợp ấn tượng nhất.

Trong một lượt chạy, Waku tìm kiếm web nhiều lần, phân tích kết quả và thêm tất cả các trận đấu còn lại vào lịch — thực hiện trực tiếp qua **8 vòng lặp**.

Tính năng này cần một `TAVILY_API_KEY` miễn phí (dán key vào mục **Connections**).

## **Loop**

Đúng vậy, Waku có một agent loop thực sự. Toàn bộ logic chỉ khoảng 95 dòng Python đơn giản — không dùng LangGraph, không có luồng điều khiển ẩn.

Khi một tác vụ cần cấu trúc bao quanh loop, phần cấu trúc đó chỉ thêm khoảng 200 dòng code dễ đọc (xem phần Graph workflows bên dưới).

```
while not done:    response = llm(messages, tools)      # suy luận    if response wants tools:        results = run(tool_calls)        # hành động        messages += results              # quan sát    else:        done                             # trả lời người dùng
```

Có hai cơ chế bảo vệ để kết thúc mỗi lượt chạy:

1. Model ngừng yêu cầu gọi tool — kết thúc tự nhiên.
2. Model đạt đến `max_iterations` — dừng cứng, không bao giờ lặp vô hạn.

Khi đạt giới hạn này, loop thực hiện thêm một lần gọi cuối cùng với tools bị tắt. Nhờ vậy, câu trả lời cuối cùng vẫn dựa trên những gì lượt chạy đã thu thập được, thay vì vứt bỏ toàn bộ kết quả.

Đó chính là **loop engineering**: điều kiện thoát, quy trình gọi tool và nhận kết quả, rồi đưa kết quả trở lại làm working memory.

**Tự quan sát cách nó hoạt động:**

1. Nhập _"schedule a swim with Sergey Saturday at 5pm"_ vào khung chat. Quan sát ô **LOOP** trên sơ đồ Overview sáng lên theo trình tự: reason → `create_event` → reason → reply.
2. Mở tab **Loop** — mỗi lượt chạy được liệt kê cùng quyết định của gate, từng tool call, **số vòng lặp**, token và chi phí. Một lượt có sử dụng tool hiển thị `iter 2` (suy luận, hành động, rồi suy luận lần nữa để trả lời); một câu trả lời thông thường hiển thị `iter 1`.
3. Mở tab **Ops** (hoặc file `~/.waku/traces/<today>.jsonl`) để xem lượt chạy đó dưới dạng các sự kiện thô theo đúng thứ tự: `turn_start → gate → llm → tool → llm → turn_end`.

**Multi-tool loop.**

Sử dụng một tool đã là loop; nhưng khi _kết hợp nhiều tool liên tiếp_, loop engineering mới thực sự phát huy vai trò.

Hãy thử yêu cầu:

_"Search for the World Cup games still left to play and add each one to my calendar."_

Agent sẽ lặp qua hai tool:

- `search_web` tìm kiếm thông tin trên web.
- Agent phân tích kết quả.
- Sau đó gọi `create_event` một lần cho mỗi trận đấu.

Bạn sẽ thấy `iter 4`, `iter 5`… trên tab Loop.

`search_web` có thể hoạt động mà không cần API key thông qua DuckDuckGo. Tuy nhiên, endpoint này giới hạn tốc độ truy cập từ bot. Vì vậy, để chạy ổn định, hãy thiết lập một `TAVILY_API_KEY` miễn phí (xem `.env.example`).

## **Graph workflows**

Loop đại diện cho một lượt chạy của agent: model lựa chọn các tool cho đến khi dừng. Cách này đáp ứng tốt nhu cầu chat.

Tuy nhiên, một số công việc có **cấu trúc rõ ràng** — chẳng hạn các bước có thể chạy _đồng thời_, hoặc cần quy tắc điều hướng cụ thể kiểu "nếu điều này xảy ra thì đi đến bước kia".

**Graph workflow** biến cấu trúc đó thành thành phần chính thức của hệ thống:

- **Node:** Mỗi node thực hiện một nhiệm vụ — có thể là một function, một lần gọi LLM hoặc toàn bộ một lượt chạy loop.
- **Edge:** Xác định bước tiếp theo sẽ diễn ra như thế nào.

Graph workflow mở rộng trụ cột Loop chứ không thay thế nó. File `loop/agent.py` không cần thay đổi dù chỉ một dòng, vì graph chỉ sắp xếp các lần gọi _xung quanh_ và _đến_ loop.

Toàn bộ graph engine nằm trong một file duy nhất, dễ đọc.

\#chatgpt-mermaid-\_r_2ps\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_2ps\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_2ps\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_2ps\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_2ps\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_2ps\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_2ps\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_2ps\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_2ps\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_2ps\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_2ps\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_2ps\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_2ps\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_2ps\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_2ps\_ p{margin:0;}#chatgpt-mermaid-\_r_2ps\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_2ps\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_2ps\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_2ps\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_2ps\_ .label text,#chatgpt-mermaid-\_r_2ps\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_2ps\_ .node rect,#chatgpt-mermaid-\_r_2ps\_ .node circle,#chatgpt-mermaid-\_r_2ps\_ .node ellipse,#chatgpt-mermaid-\_r_2ps\_ .node polygon,#chatgpt-mermaid-\_r_2ps\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_2ps\_ .rough-node .label text,#chatgpt-mermaid-\_r_2ps\_ .node .label text,#chatgpt-mermaid-\_r_2ps\_ .image-shape .label,#chatgpt-mermaid-\_r_2ps\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_2ps\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_2ps\_ .rough-node .label,#chatgpt-mermaid-\_r_2ps\_ .node .label,#chatgpt-mermaid-\_r_2ps\_ .image-shape .label,#chatgpt-mermaid-\_r_2ps\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_2ps\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_2ps\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_2ps\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_2ps\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_2ps\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_2ps\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_2ps\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_2ps\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_2ps\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_2ps\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_2ps\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_2ps\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_2ps\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_2ps\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_2ps\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_2ps\_ .icon-shape,#chatgpt-mermaid-\_r_2ps\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_2ps\_ .icon-shape p,#chatgpt-mermaid-\_r_2ps\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_2ps\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_2ps\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_2ps\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_2ps\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_2ps\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_2ps\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_2ps\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_2ps\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_2ps\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2ps\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_2ps\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2ps\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_2ps\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_2ps\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_2ps\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_2ps\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_2ps\_ .node rect,#chatgpt-mermaid-\_r_2ps\_ .node circle,#chatgpt-mermaid-\_r_2ps\_ .node ellipse,#chatgpt-mermaid-\_r_2ps\_ .node polygon,#chatgpt-mermaid-\_r_2ps\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_2ps\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_2ps\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_2ps\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_2ps\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_2ps\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Graph workflow — sơ đồ các bướcLoop — một luồng, từng bước nối tiếp nhauSTARTclassifysmall modelcheck calendarlocal readroutequick replysmall modelENDfull agentTHE loop, as a nodethinkactobservequickfull

**Ví dụ đã được triển khai: triage.**

Thiết lập `WAKU_GRAPH_WORKFLOWS=1` (trong `.env` hoặc Settings của dashboard). Khi đó, mọi tin nhắn đều đi vào triage graph trước tiên.

Bạn không cần chọn chế độ — harness tự quyết định.

Một model nhỏ sẽ phân loại tin nhắn **đồng thời** với việc tải lịch của ngày hôm nay.

- Nếu người dùng nói _"thanks!"_, hệ thống trả lời nhanh bằng model nhỏ và không cần đánh thức model lớn.
- Nếu người dùng nói _"schedule a swim Saturday"_, yêu cầu sẽ được điều hướng vào chính loop trước đây, chạy dưới dạng một node.

Nếu bất kỳ bước nào gặp lỗi, hệ thống sẽ **fail open** và quay về loop thông thường. Vì vậy, bật graph workflow chỉ có thể giúp tiết kiệm thời gian và token, không làm mất khả năng xử lý của hệ thống.

Graph không phải một nhóm agent trò chuyện qua lại với nhau. Các edge quyết định toàn bộ luồng xử lý theo cách xác định trước (deterministic). Nhờ vậy, mọi thứ đều có thể được trace và đánh giá bằng eval giống như các thành phần khác.

Bạn có thể đọc phần giải thích chi tiết hơn trong [loop-vs-graph.md](https://loop-vs-graph.md?utm_source=chatgpt.com).

**Tự quan sát cách nó hoạt động:**

1. Bật flag, sau đó gửi _"thanks!"_. Trên **Overview**, graph panel sẽ sáng ở nhánh quick, trong khi các ô LOOP vẫn tối: model lớn chưa được kích hoạt.
2. Gửi _"schedule a swim Saturday 9am"_. Quan sát `route → full_agent` sáng lên, sau đó animation của loop quen thuộc tiếp tục chạy.
3. Mở tab **Graph**. Topology trực tiếp được dựng từ `describe()` của chính engine, vì vậy sơ đồ luôn khớp với code. Trace (`~/.waku/traces/<today>.jsonl`) hiển thị quy trình dưới dạng `graph_start → node_start … route → graph_end`.

## **Retrieval gate**

Hầu hết agent đều truy cập memory store trong mọi lượt chạy. Điều này làm hệ thống chậm hơn. Tệ hơn, những memory không liên quan có thể làm sai lệch câu trả lời.

Ở đây, một model nhỏ và ít tốn kém sẽ trả lời câu hỏi đầu tiên:

_Tin nhắn này có thực sự cần truy cập memory không?_

Hãy quan sát trong terminal:

```
you > what's 2+2?
  gate · skip — pure math

you > when am I meeting Alex?
  gate · retrieve — references user's plans
```

## **Agent tự quản lý memory**

Agent có các tool để tự duy trì và cải thiện memory của mình — không có hộp đen nào ở đây:

- **manage_memory** — chỉnh sửa hoặc quên một dữ kiện khi bạn nói rằng nó không chính xác.
- **update_soul** — lưu một sở thích lâu dài mà bạn cung cấp (được lưu trong `SOUL.md`).
- **create_skill** — khi bạn hướng dẫn agent một quy trình có thể tái sử dụng, nó sẽ đề nghị lưu quy trình đó thành skill (ghi vào `~/.waku/skills/`, có thể sử dụng ngay trong cùng session).

Bạn cũng có thể chỉnh sửa trực tiếp những nội dung này trong tab Memory của dashboard (sửa hoặc xóa dữ kiện, viết lại `SOUL.md`) hoặc trong Settings (đổi provider hoặc model, dán API key — các key được lưu trong file `.env` trên máy của bạn, không bao giờ gửi đến trình duyệt).

Waku lưu memory có thể truy vấn trong `state.db` và tạo lại file `~/.waku/MEMORY.md` dưới dạng dễ đọc sau mỗi lượt chạy.

[architecture.md](https://architecture.md?utm_source=chatgpt.com#memorymd-vs-statedb) giải thích lý do tại sao cần có cả hai.

## **Thêm skills — của bạn hoặc từ cộng đồng**

Skills là **procedural memory**: các hướng dẫn dạng Markdown chỉ được tải khi thực sự liên quan.

```
waku skill install https://github.com/<someone>/<repo>/blob/main/skills/<skill>/SKILL.md
waku skill export --to claude,codex     # sao chép skills của Waku sang Claude Code và Codex
```

**Đóng góp một skill — nó chỉ đơn giản là một file Markdown.**

Sao chép `skills/TEMPLATE.md`, sau đó gửi PR vào `skills/community/`.

CI sẽ xác thực frontmatter và kiểm tra những tin nhắn nào sẽ kích hoạt việc tải skill đó.

Xem thêm CONTRIBUTING.md.
