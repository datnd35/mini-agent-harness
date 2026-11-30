# Agent Graphs — thiết kế hệ thống

Trạng thái: giai đoạn 1–3 ĐÃ HOÀN THÀNH (engine + workflow triage graph phía sau
`WAKU_GRAPH_WORKFLOWS` + tab Graph trên dashboard). Workflow nội dung (§4.2) và
bản port AutoManus (§5) vẫn là công việc tương lai. Hai điểm lệch đã được áp dụng so
với tài liệu này: triage không có node fan-out `search_memory` (cổng truy xuất của
đường đầy đủ đã bao phủ việc này — prefetch song song sẽ truy xuất hai lần), và một
node fan-in `gather` được đặt trước router để nó chờ cả hai nhánh song song.
Phạm vi: một ứng viên trụ cột thứ năm — **Graph** — đứng cạnh Harness, Loop, Memory, Eval.

## 1. Chúng ta thêm gì và vì sao

`waku/loop/agent.py` là một lượt xử lý của agent: một vòng lặp while trong đó model
chọn tool cho đến khi dừng. Cách này đáp ứng mọi tác vụ hội thoại. Nó không thể biểu
diễn:

- **Công việc song song** — ba lần gọi nghiên cứu có thể chạy cùng lúc nhưng lại chạy
  lần lượt.
- **Định tuyến tường minh** — "nếu X thì đi đây, không thì đi kia" nằm ẩn trong prompt,
  không nằm trong cấu trúc có thể kiểm tra.
- **Pipeline nhiều bước** — generate → check (nhiều kiểm tra cùng lúc) → publish-hoặc-revise
  có hình dạng rõ ràng; một lượt loop làm phẳng nó thành một transcript dài.

**Graph** biến hình dạng đó thành thứ hạng nhất: các node (một hàm, một lần gọi LLM, hoặc
cả một lượt `run_loop`) được nối bằng edge, có edge điều kiện, có edge song song. Loop
vẫn là đường mặc định cho chat; graph là lựa chọn theo từng workflow.

**Quan hệ với sub-agent/swarm** (dùng cho tài liệu): graph là _cấu trúc_, không phải một
loại agent. Một node CÓ THỂ là sub-agent (một lần gọi `run_loop` có phạm vi), nhưng đa số
node là hàm thuần hoặc lần gọi LLM đơn. Không có nhắn tin agent-ngang-hàng, không có
swarm — việc thực thi đi theo các edge, mang tính xác định. Tính xác định đó chính là
mục đích: bạn có thể theo dõi, đánh giá và giải thích nó trên bảng trắng.

## 2. Quyết định: không dùng LangGraph

Tự xây một engine nhỏ trong repo. Lý do theo ngôn ngữ của Waku:

1. **Quy tắc không thêm dependency** — phần lõi chỉ gồm stdlib + anthropic/openai.
2. **Tiêu chuẩn dạy học:** "mỗi trụ cột phải tự đọc hiểu được." Một engine khoảng 200 dòng
   mà bạn đọc được tốt hơn một framework mà bạn phải tin tưởng. Cùng cách với
   `loop/agent.py`: trình bày toàn bộ cơ chế trong một tệp.
3. Nhu cầu của chúng ta là: fan-out/fan-in, edge điều kiện, chu trình có giới hạn, tracing.
   Điều đó chỉ cần một topological sort cộng một thread pool — không cần bề mặt API
   đồ sộ của một framework.

Chỉ xem xét lại khi graph trở thành trung tâm (checkpoint/resume giữa các tiến trình,
node phân tán). Hiện tại thì chưa.

## 3. Engine — `waku/graph/`

```
waku/graph/
  engine.py       # Graph, Node, run_graph — toàn bộ cơ chế, trong một tệp
  nodes.py        # factory cho node: llm_node, tool_node, agent_node, hàm hỗ trợ router
  workflows/      # mỗi workflow thực tế một tệp (triage.py, content.py, ...)
```

### 3.1 Mô hình cốt lõi (engine.py)

```python
NodeFn = Callable[[GraphState], dict]      # đọc state, trả về các key để gộp vào
RouteFn = Callable[[GraphState], str]      # đọc state, trả về tên node tiếp theo

@dataclass
class Node:
    name: str
    fn: NodeFn
    max_visits: int = 1        # >1 chỉ dùng cho node nằm trong một chu trình có chủ đích

class Graph:
    def add_node(self, node: Node) -> None
    def add_edge(self, src: str, dst: str) -> None            # không điều kiện
    def add_router(self, src: str, route: RouteFn,
                   targets: dict[str, str]) -> None           # có điều kiện
    # tên đặc biệt: START, END

def run_graph(graph: Graph, state: dict,
              observer: Observer | None = None,
              max_steps: int = 25) -> GraphState
```

- **State là một dict duy nhất** (blackboard). Mỗi node nhận toàn bộ state và trả về một
  dict các key cần gộp. Không có kênh có kiểu, không có reducer — người mới có thể
  `print(state)` tại bất kỳ thời điểm nào và hiểu được lần chạy. Các nhánh song song ghi
  **các key rời nhau** (được bắt buộc: gộp một key mà nhánh song song khác đang sống đã ghi
  sẽ gây lỗi — xung đột là lỗi của graph, không phải một cuộc đua âm thầm làm mất dữ liệu).
- **Thực thi**: hàng đợi sẵn sàng trên DAG. Một node sẵn sàng khi tất cả edge vào của nó
  đã kích hoạt. Các node sẵn sàng chạy **đồng thời trên ThreadPoolExecutor** (stdlib;
  toàn bộ codebase là đồng bộ — asyncio sẽ buộc phải viết lại tool và model mà không có lợi ích nào).
- **Router** là các hàm Python thông thường trên state — mặc định không phải lần gọi LLM.
  Khi một quyết định cần model, node _ngay trước_ router thực hiện lần gọi LLM và ghi ví dụ
  `state["score"]`; router chỉ đọc giá trị đó. Nhờ vậy việc định tuyến có thể kiểm thử bằng
  eval 0/1.
- **Chu trình**: chỉ cho phép qua một edge router có chủ đích trỏ ngược lại, được bảo vệ
  bởi hai lớp: `max_visits` của từng node và `max_steps` toàn cục — cùng mẫu hai lớp
  bảo vệ như natural-stop + max_iterations của `run_loop`.
- **Lỗi**: một exception của node được ghi vào `state["errors"][node]` và định tuyến tới END
  qua đích `on_error` tùy chọn — phản ánh quy tắc "hiển thị lỗi, không làm sập" của
  `ToolRegistry.execute`.

### 3.2 Các loại node (nodes.py) — factory, không phải class

Mọi thứ đều là một `NodeFn`; các hàm này chỉ dựng sẵn những node phổ biến:

| factory                                          | bao bọc                                                    | ví dụ dùng                                   |
| ------------------------------------------------ | ---------------------------------------------------------- | -------------------------------------------- |
| `tool_node(fn, in_keys, out_key)`                | hàm thuần                                                  | tra cứu DB, tìm kiếm FTS5, đọc ICS           |
| `llm_node(prompt_template, out_key, small=True)` | MỘT lần gọi model, không có tool                           | phân loại, chấm điểm, trích xuất             |
| `agent_node(system, tools, out_key)`             | một lượt `run_loop` đầy đủ với **ToolRegistry có phạm vi** | một bước thực sự cần sử dụng tool nhiều bước |
| `human_node(question, out_key)`                  | tạm dừng; gateway hỏi, câu trả lời tiếp tục                | cổng phê duyệt (từ giai đoạn 2)              |

`agent_node` là câu chuyện sub-agent: cùng loop, cùng tracing, chỉ khác là tập tool hẹp
hơn và bộ nhớ làm việc riêng. Graph không thay thế loop — graph sắp xếp các lần gọi tới loop.

### 3.3 Khả năng quan sát

`run_graph` nhận **cùng chữ ký `Observer`** như `run_loop` và phát ra:
`graph_start`, `node_start`, `node_end` (kèm thời lượng và các key state đã ghi), `route`
(tên router + đích được chọn), `graph_end`. Bên trong `agent_node`, các sự kiện `llm`/`tool`
của loop bên trong được truyền qua với trường `node=`. Trace nằm trong cùng JSONL →
dashboard sau này có thể thêm chế độ xem timeline của graph mà không cần đụng tới engine.

### 3.4 Eval

- `evals/deterministic/test_graph_engine.py` — node là hàm thuần, không dùng LLM:
  thứ tự topology, fan-out chạy song song (khẳng định thời gian thực < tổng), fan-in chờ
  đủ mọi nhánh, router chọn đúng edge, việc bắt buộc key rời nhau sẽ gây lỗi, chu trình dừng
  tại max_visits, đường lỗi định tuyến tới on_error, dừng cứng tại max_steps.
- Mỗi workflow đã phát hành có một eval xác định riêng với các node LLM được giả lập
  (tiêm `NodeFn` giả), cộng thêm judge eval trên đầu ra end-to-end thực tế ở những chỗ
  chấm điểm mơ hồ (chất lượng nội dung).

Quy tắc gate không đổi: chạy `make gate` trước khi push; lỗi trên production → sửa + thêm case hồi quy.

## 4. Workflow trong Waku (trường hợp sử dụng 2 & 3)

### 4.1 `workflows/triage.py` — phân loại tin nhắn đến (giai đoạn 2)

Với tin nhắn đến qua gateway telegram/discord: quyết định nhanh, song song, tin nhắn cần gì
trước khi loop chính tiêu tốn một lượt của model lớn.

```
START
  ├─ classify_intent   (llm_node, model nhỏ: question/task/urgent/social)
  ├─ search_memory     (tool_node: kho ngữ nghĩa FTS5)
  └─ check_calendar    (tool_node: sự kiện hôm nay từ calendar.ics)
        ↓ (fan-in)
  route(intent, urgency):
      social/trivial → quick_reply   (llm_node, model nhỏ)            → END
      task/question  → full_agent    (agent_node: loop thông thường,
                                      nạp sẵn ngữ cảnh memory+calendar) → END
      urgent         → notify_now    (tool_node: send_message)        → END
```

Giá trị so với hiện tại: ba lần lấy ngữ cảnh chạy cùng lúc, và tin nhắn tầm thường không
bao giờ chạm tới model lớn. Đây là ý tưởng cổng truy xuất được tổng quát hóa từ một cổng
thành một cấu trúc.

### 4.2 `workflows/content.py` — nháp → kiểm tra song song → publish/revise (giai đoạn 3)

```
START → draft (agent_node: có tool viết)
  ├─ check_tone       (llm_node, nhỏ)
  ├─ check_facts      (agent_node: chỉ có tool tìm kiếm)
  └─ check_length     (tool_node: hàm thuần)
        ↓ (fan-in) → aggregate (tool_node: điểm thấp nhất + phản hồi đã thu thập)
  route(score):
      pass            → save_note → END
      fixable         → revise (llm_node, nhận phản hồi) → quay lại các kiểm tra   [max_visits=2]
      unsalvageable   → human_node → END
```

Minh họa chu trình có giới hạn và cổng người duyệt — hai tính năng rủi ro nhất của engine —
trong một tác vụ cá nhân ít rủi ro.

## 5. AutoManus — đánh giá lead (trường hợp sử dụng 1)

Repo khác, ràng buộc khác. Thiết kế ở đây, xây dựng riêng.

- **Vị trí**: backend FastAPI (`app-backend-AutoManus`), KHÔNG phải frontend Next.js — quy tắc
  "AI agent nằm ở backend". Repo backend không được clone trong phiên này, nên mục này là bản đặc tả.
- **Cách làm**: port mẫu engine khoảng 200 dòng sang `ai_utils/graph/` (sao chép, không chia sẻ
  package — các repo vẫn độc lập; engine đủ nhỏ nên fork rẻ hơn một dependency dùng chung).
- **Endpoint**: `POST /api/v1/leads/qualify` (verify_token + phạm vi theo business như thường lệ).

```
START (contact_id, business_id)
  ├─ fetch_history     (Supabase: whatsapp_messages lọc theo agent_id, deals)
  ├─ research_company  (LLM + làm giàu dữ liệu web/công ty)
  └─ recent_activity   (độ mới của lần tương tác cuối, kênh, độ trễ phản hồi)
        ↓ (fan-in) → score (LLM node → {score, reasons})
  route(score):
      hot  (≥0.8)      → draft_followup (cơ chế kế hoạch follow-up hiện có) → END
      warm (0.5–0.8)   → add_to_nurture → END
      cold (<0.5)      → tag_and_skip   → END
```

- **Tín dụng**: trừ qua credit service TRƯỚC các node LLM, theo quy ước của repo.
- **Frontend**: một hook (`useLeadQualification`) gọi endpoint; kết quả hiển thị trên deal —
  không có engine graph nào trong frontend.
- **Hợp đồng đầu ra**: `{score, band, reasons[], action_taken, drafted_message?}` để UI và
  bản tóm tắt "nên theo ai hôm nay" hàng ngày dùng cùng một cấu trúc.

## 6. Các giai đoạn

| giai đoạn | sản phẩm                                                 | chứng minh                         |
| --------- | -------------------------------------------------------- | ---------------------------------- |
| 1         | `graph/engine.py` + `nodes.py` + bộ eval xác định đầy đủ | cơ chế, với chi phí LLM bằng 0     |
| 2         | `workflows/triage.py` đặt sau cờ + sự kiện tracing       | giá trị thực trên trợ lý đang chạy |
| 3         | `workflows/content.py`                                   | chu trình + cổng người duyệt       |
| 4         | Port backend AutoManus + `/leads/qualify`                | mẫu thiết kế đi được sang nơi khác |

Mỗi giai đoạn là một PR (nhánh chủ đề → gate → squash-merge), có thể phát hành độc lập.

## 7. Các quyết định đã chốt (nêu ý kiến phản đối trước giai đoạn 1)

1. **Không dùng LangGraph** — engine trong repo, chỉ dùng stdlib.
2. **Thread, không dùng asyncio** — khớp với codebase đồng bộ; song song chủ yếu là I/O
   (lần gọi API), nên GIL không ảnh hưởng.
3. **Blackboard dạng dict với ghi key rời nhau** — thay vì state có kiểu/reducer; tính dễ đọc
   được ưu tiên, xung đột thì thất bại rõ ràng.
4. **Router là code, không phải lần gọi LLM** — model tạo ra state, hàm đọc state.
5. **Graph là cấu trúc tùy chọn bao quanh loop** — `run_loop` không đổi; `agent_node` kết hợp nó.
   File của trụ cột loop không thay đổi.
6. **Sao chép engine vào AutoManus** thay vì tách thành thư viện dùng chung.
