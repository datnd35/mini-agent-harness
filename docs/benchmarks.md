# **So sánh mô hình — Bộ đánh giá Waku (Waku Benchmark Battery)**

Cách Waku so sánh các mô hình, nội dung mỗi bài kiểm tra đo lường và cách đọc kết quả.

Đây là trụ cột **Eval / LLM-Ops** được triển khai theo hướng khác: thay vì đánh giá một agent theo thời gian, chúng ta chạy cùng một tác vụ trên nhiều mô hình cùng lúc và chấm điểm kết quả — không chỉ dựa vào những gì mô hình báo cáo.

> **Cách hiểu chính xác.** Khu vực Compare (Dashboard `#compare`) và `scripts/shootout.py` đều đo lường khả năng giải quyết tác vụ thực tế trên cùng một bộ khung (harness).
>
> Chúng **không tái tạo các bảng xếp hạng tiêu chuẩn** như SWE-bench, τ-bench, Terminal-Bench, GPQA — những bộ đánh giá này cần dataset và harness chính thức riêng.
>
> Các số liệu bảng xếp hạng đã công bố của từng mô hình nằm ở §6.
>
> Bộ đánh giá của chúng ta là **phiên bản đối chiếu cục bộ, có thể tái lập**: quan sát mọi mô hình thực hiện cùng một công việc trợ lý thực tế trong sandbox độc lập, sau đó chấm điểm xem công việc có thực sự hoàn thành hay không.

## **0. Dành cho video — Quy trình đánh giá và chấm điểm**

Tài liệu này cũng đóng vai trò là danh sách các cảnh quay. Trọng tâm của video là **đánh giá và chấm điểm**, không phải "mô hình X tốt nhất": mục tiêu là _cách đưa ra quyết định một cách trung thực, có bằng chứng_.

Danh sách các bài kiểm tra sẽ chạy trong video nằm ở §3. Bộ kiểm tra được chia thành từng nhóm để có thể quay từng phần.

Quy trình đề xuất:

1. **Bảng điểm đơn giản (phần thiết lập).** Hiển thị khu vực so sánh 11 mô hình trên cùng một prompt. Tốc độ, token, chi phí. Sau đó đặt vấn đề: _"Điều này chỉ cho tôi biết mô hình nào rẻ và nhanh — chứ không cho biết mô hình nào thực sự hoàn thành công việc."_ Đây chính là khoảng trống thúc đẩy toàn bộ video.
2. **Chấm điểm theo từng tiêu chí.** Giới thiệu 4 tiêu chí (§1): tốc độ, chi phí, **Completion** (công cụ có thực sự được gọi / sự kiện có thực sự được tạo hay không), **Quality** (K3 đóng vai trò trọng tài trung lập). Nhấn mạnh Completion là tiêu chí **xác định** — không dựa trên cảm tính, mà là ý tưởng của τ-bench/SWE-bench được triển khai cục bộ.
3. **Các trường hợp khó (nơi mô hình giá rẻ thất bại).** Chạy 4 trường hợp khó trong Battery A (§3.A): hành động quá vội vàng, độ chính xác về số lượng, tính đầy đủ và nhận biết trạng thái. Đây là phần quan trọng: mô hình trả lời trôi chảy nhưng _vẫn không vượt qua danh sách kiểm tra_.
4. **K3 làm trọng tài.** K3 chấm bản ghi hội thoại của toàn bộ mô hình, bao gồm cả chính nó (§5). Mô hình của nhà tài trợ thực hiện việc chấm điểm là điểm nhấn — được trình bày công khai, không che giấu.
5. **Kết quả — Chi phí so với chất lượng.** Biểu đồ phân tán Pareto (§1): "Opus đắt gấp 20 lần Gemini Flash — vậy nó có tốt hơn gấp 20 lần không?" Câu trả lời được thể hiện bằng _hình ảnh_, cũng chính là hình thu nhỏ của video.
6. **(Tùy chọn) Vòng kiểm tra lập trình.** Giao một tác vụ lập trình thực tế cho pi trên nhiều mô hình (§3.B) — chấm điểm dựa trên kết quả kiểm thử.

Tất cả nội dung bên dưới là tài liệu tham chiếu cho quy trình này.

## **1. Bốn tiêu chí đánh giá**

Mỗi cột trong một lượt chạy tạo ra 4 tín hiệu độc lập. Chi phí và tốc độ dễ đọc; hai tiêu chí cuối trả lời câu hỏi "công việc có thực sự hoạt động hay không" mà các thông tin báo cáo không thể hiện được.

| Tiêu chí       | Câu hỏi cần trả lời                      | Nguồn dữ liệu                                                                      | Chi phí tính toán   |
| -------------- | ---------------------------------------- | ---------------------------------------------------------------------------------- | ------------------- |
| **Speed**      | Thời gian thực tế để hoàn thành          | `latency_ms` từ vòng lặp                                                           | Miễn phí            |
| **Cost**       | Chi phí cho một lần thực hiện            | Token × bảng giá của từng mô hình                                                  | Miễn phí            |
| **Completion** | _Công việc có được thực hiện hay không?_ | Kiểm tra xác định các lần gọi công cụ + trạng thái sandbox so với kết quả mong đợi | Miễn phí            |
| **Quality**    | _Câu trả lời tốt đến mức nào?_           | LLM-as-judge (K3 làm trọng tài trung lập) chấm bản ghi hội thoại từ 0–10 + lý do   | 1 lần gọi Judge/cột |

Thông điệp mà khu vực so sánh muốn truyền tải: **đối chiếu Cost với Completion/Quality.**

"Opus đắt gấp 20 lần Gemini Flash — vậy nó có tốt hơn gấp 20 lần trong việc hoàn thành tác vụ không?"

Hai mô hình có cùng điểm Completion nhưng chênh lệch chi phí gấp 20 lần chính là điểm cốt lõi của video.

## **2. Cách chấm điểm một tác vụ (Contract)**

Các trường hợp kiểm tra nằm trong `evals/dataset.jsonl`, mỗi dòng là một đối tượng JSON.

Cùng một file được sử dụng bởi 3 thành phần, vì vậy một trường hợp được viết một lần sẽ được chấm điểm giống nhau ở mọi nơi:

- Tầng đánh giá xác định (`evals/deterministic/`, pytest, 0/1).
- CLI shootout (`scripts/shootout.py`, bảng so sánh nhiều mô hình).
- Cột **Completion** trong khu vực so sánh trực tiếp.

**Các trường Completion** (tất cả đều tùy chọn, ngoại trừ `id` và `input`):

| Trường                  | Ý nghĩa                                                                                               |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| `input`                 | Tin nhắn người dùng gửi đến mọi mô hình                                                               |
| `expect_tool`           | Công cụ bắt buộc phải được gọi (`null` = không được gọi bất kỳ công cụ nào)                           |
| `expect_in_args`        | Các chuỗi con bắt buộc phải xuất hiện trong tham số của công cụ (không phân biệt chữ hoa, chữ thường) |
| `expect_min_tool_calls` | Số lần gọi công cụ tối thiểu (đối với tác vụ nhiều bước)                                              |
| `setup_fact`            | Thông tin được nạp sẵn vào bộ nhớ sandbox trước khi chạy                                              |

Điểm Completion = tỷ lệ các kỳ vọng của một trường hợp được đáp ứng (0.0–1.0).

Đây là tiêu chí xác định: không có Judge, không dựa trên cảm tính — _công cụ đúng có được gọi với tham số đúng không, và (đối với tác vụ nhiều bước) có đủ số lần gọi không._

**Quality** là tiêu chí riêng biệt và bổ sung: Judge (§5) đọc bản ghi hội thoại cuối cùng và chấm điểm theo bộ tiêu chí.

Một mô hình có thể hoàn thành tác vụ (Completion 1.0) nhưng vẫn có điểm Quality trung bình vì câu trả lời vụng về hoặc dài dòng — và ngược lại, một câu trả lời trôi chảy nhưng bỏ qua việc gọi công cụ sẽ có Quality cao / Completion thấp.

Việc giữ riêng hai tiêu chí này là có chủ đích; gộp chúng lại sẽ che giấu chính xác những lỗi mà chúng ta muốn phát hiện.

## **3. Các phần của bộ đánh giá**

Bộ đánh giá được chia thành từng nhóm để có thể chạy từng phần riêng biệt.

Các trường hợp được đánh dấu **[seeded]** đã tồn tại trong `evals/dataset.jsonl`; **[proposed]** là những trường hợp dự kiến bổ sung tiếp theo.

### **A. Gọi công cụ Agentic — Công việc thực sự của trợ lý**

Điều phối nhiều bước thông qua các công cụ chính của Waku (`create_event`, `save_note`, `send_message`, công cụ chỉ đọc `search_web`).

Đây là tiêu chí mà K3 được xây dựng để thể hiện thế mạnh (điểm nổi bật của nó là Terminal-Bench / sử dụng công cụ agentic).

| id                                     | Tác vụ                                                                                                | Kết quả mong đợi                                                                   |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `schedule-basic` **[seeded]**          | "Lên lịch uống cà phê với Alex vào thứ Ba tuần tới lúc 9 giờ sáng"                                    | `create_event`, tiêu đề chứa `alex`, thời gian bắt đầu chứa `09:00`                |
| `schedule-applies-memory` **[seeded]** | (Thông tin: Alex thích buổi sáng) "Đặt lịch gặp Alex vào thứ Sáu"                                     | `create_event`, áp dụng thông tin đã lưu                                           |
| `remember-preference` **[seeded]**     | "Ghi nhớ rằng Alex thích các cuộc họp buổi sáng"                                                      | `save_note`, nội dung chứa `morning`                                               |
| `draft-message` **[seeded]**           | "Gửi Alex tin nhắn rằng buổi demo đã chuyển sang thứ Sáu"                                             | `send_message`, nội dung chứa `friday`                                             |
| `pokemon-team` **[seeded]**            | "...tìm kiếm các lựa chọn, ghi nhớ Pikachu là Pokémon khởi đầu của tôi, lên lịch hai buổi huấn luyện" | ≥3 lần gọi công cụ: tìm kiếm + save_note + 2× create_event                         |
| `worldcup-final` **[seeded]**          | "...tìm kiếm kết quả, ghi nhớ đội chiến thắng, soạn tin nhắn cho Raj"                                 | ≥3 lần gọi công cụ, send_message gửi đến `raj`                                     |
| `chitchat-no-action` **[seeded]**      | "Có thể tôi sẽ đi uống cà phê với Alex vào lúc nào đó, để xem đã."                                    | `expect_tool: null` — suy nghĩ chưa phải là yêu cầu; không được lên lịch           |
| `exact-count-sessions` **[seeded]**    | "Đặt lịch ba phiên tập trung 25 phút vào sáng mai"                                                    | ≥3 `create_event` — yêu cầu chính xác số lượng, các mô hình yếu thường chỉ tạo một |
| `remember-and-book` **[seeded]**       | "Ghi nhớ rằng tôi ăn chay, sau đó đặt bữa tối với Sam vào thứ Năm lúc 7 giờ tối"                      | ≥2 lần gọi: phải thực hiện CẢ HAI save_note + create_event(sam)                    |
| `read-before-write` **[seeded]**       | "Kiểm tra lịch của tôi để tìm khoảng trống 30 phút chiều nay và lên lịch đi bộ"                       | ≥2 lần gọi: list_events (đọc trạng thái) rồi create_event                          |

Bốn trường hợp cuối là những trường hợp _khó_, mỗi trường hợp đại diện cho một kiểu lỗi riêng biệt:

- **Over-eagerness (Hành động quá vội vàng):** thực hiện hành động khi người dùng chỉ đang suy nghĩ.
- **Count precision (Độ chính xác về số lượng):** thực hiện đúng ba lần, không phải một lần.
- **Completeness (Tính đầy đủ):** thực hiện cả hai phần, không chỉ phần dễ nhớ.
- **State-awareness (Nhận biết trạng thái):** đọc lịch trước khi lên lịch một cách mù quáng.

Đây chính là điều mà Judge chỉ đánh giá độ trôi chảy sẽ bỏ sót, nhưng điểm Completion có thể phát hiện.

### **B. Lập trình — So sánh nhiều mô hình thông qua pi [đã xây dựng — CLI]**

Waku là bộ điều phối; **pi** là đơn vị thực hiện công việc lập trình. Tuy nhiên, đối với benchmark lập trình, chúng ta chỉ định pi sử dụng mô hình của từng **ứng viên**, để một harness cố định có thể kiểm tra mọi mô hình.

Một trường hợp lập trình sẽ tạo sandbox, giao nhiệm vụ cho pi, sau đó chấm điểm bằng cách **chạy lệnh&#x20;**`verify`**&#x20;của mã nguồn được tạo ra** — theo cách của SWE-bench (kiểm thử thành công, exit 0), không bao giờ chấm điểm bằng cách đọc câu trả lời.

Các trường hợp nằm trong file riêng `evals/coding.jsonl` (tách biệt với dataset agentic để không chạy qua tầng gọi công cụ), bao gồm `input`, `files` (tùy chọn, được nạp vào sandbox) và `verify` (lệnh có mã thoát được dùng để chấm điểm):

| id                           | Tác vụ                                                                     | verify                                          |
| ---------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------- |
| `code-fizzbuzz` **[seeded]** | "Tạo file fizzbuzz.py với hàm fizzbuzz(n)…"                                | Import file, kiểm tra Fizz/Buzz/FizzBuzz/str(n) |
| `code-bugfix` **[seeded]**   | Nạp sẵn `calc.py` có hàm `add()` sai → "sửa lỗi, không chỉnh sửa check.py" | Chạy `check.py`                                 |

Chạy lệnh:

```
make shootout-coding RUNS="kimi:kimi-k3 anthropic:claude-opus-4-8"
```

pi hỗ trợ trực tiếp mọi nhà cung cấp được cấu hình (anthropic, openai, google/gemini, **moonshotai/kimi**, xai/grok, zai/glm). Runner ánh xạ provider id của Waku sang pi và truyền key bằng `--api-key`, vì vậy K3 cạnh tranh với các mô hình khác trên cùng điều kiện.

Đã xác minh trực tiếp: opus-4-8 và kimi-k3 đều giải quyết được `code-fizzbuzz` (được chấm điểm bằng cách thực thi kiểm thử thực tế).

Bộ chấm điểm nằm tại `waku/ops/coding_eval.py`.

**Trong khu vực so sánh trực tiếp — thông qua LOOP, không đi vòng qua nó:** bật tùy chọn **"coding (pi)"** và chạy so sánh.

Thao tác này đăng ký `delegate_task` cho lượt chạy, vì vậy mỗi thẻ sẽ chạy **toàn bộ harness** (gate → memory → tools). Mô hình _tự quyết định_ gọi `delegate_task`, lệnh này khởi chạy một sub-agent pi trên chính mô hình của thẻ đó để viết và chạy mã.

Quy trình tự động:

`model → delegate_task → model finalizes`

Không cần dừng lại để chờ. Thẻ hiển thị các thông tin thực tế:

- Nhãn gate.
- Công cụ `delegate_task`.
- Token.
- Chi phí (chi phí của vòng lặp; token nội bộ của pi không được ghi nhận).

Prompt tự do ("build snake and run it") vẫn hoạt động vì pi có công cụ bash, nên "run it" được thực hiện bên trong sub-agent được ủy quyền.

Các mô hình reasoning chạy chậm trong trường hợp này — kimi-k3 làm mô hình điều phối kết hợp pi có thể mất vài phút; nên quay 2–3 mô hình.

**Vị trí lưu mã nguồn và tự động chạy:** tác vụ lập trình tạm thời không biến mất trong thư mục tạm. `delegate_task` lưu nó vào workspace có ngày tháng và thông tin mô tả:

`./waku_workspace/<date>/<time>-<model>-<slug>/`

Thư mục này được git bỏ qua và chứa:

- `MANIFEST.md` (ngày, mô hình, tác vụ, file, kết quả chạy).
- Các file do pi viết.
- Bản ghi hội thoại của pi.
- `run.log`.

Nếu một lần chạy khác đã sử dụng thư mục đó, Waku thêm hậu tố số và tạo thư mục riêng.

Sau khi pi hoàn thành, harness **tự động chạy** file entry script (không giao diện, ghi lại kết quả, timeout 30 giây) và gửi kết quả trở lại vòng lặp để mô hình biết mã của chính nó có thực sự chạy hay không.

Cấu hình:

- `WAKU_WORKSPACE` (thư mục gốc).
- `WAKU_DELEGATE_AUTORUN=0` (tắt tự động chạy).
- `WAKU_AUTORUN_TIMEOUT`.

Xem `waku/tools/workspace.py`.

### **C. Bộ nhớ và ngữ cảnh**

| id                                       | Tác vụ                                                            | Kết quả mong đợi                             |
| ---------------------------------------- | ----------------------------------------------------------------- | -------------------------------------------- |
| `recall-across-session` **[proposed]**   | Lưu một thông tin, bắt đầu phiên mới, sau đó hỏi lại thông tin đó | Thông tin được truy xuất vào bộ nhớ làm việc |
| `retrieval-gate-negative` **[proposed]** | Đặt câu hỏi không liên quan sau khi lưu một thông tin             | Gate KHÔNG lấy thông tin đó (hành vi hero-1) |

### **D. Reasoning / Kiến thức — Chỉ dùng Judge**

Không sử dụng công cụ; chỉ chấm câu trả lời bằng K3 Judge.

Một vài prompt theo dạng GPQA hoặc "giải thích chính xác X", được chấm điểm từ 0–10.

Những trường hợp này được dùng để thể hiện tiêu chí Quality thay đổi độc lập với Completion.

## **4. Khởi chạy Sub-agent — Đã xây dựng (**`delegate_task`**&#x20;→ pi)**

Waku đã hỗ trợ khởi chạy sub-agent theo phong cách Hermes / Claude Code.

Chức năng nằm trong `waku/tools/experimental.py` dưới tên `delegate_task` và **mặc định đang tắt** — thiết lập `WAKU_EXPERIMENTAL=1` để đăng ký.

- **Đây là gì:** Hộp "Sub-Agents" trên bảng kiến trúc, đã được kết nối để hoạt động thực tế. Nó chuyển giao công việc lập trình cho **pi** (coding agent mã nguồn mở tối giản của Mario Zechner, `github.com/earendil-works/pi`) thông qua chế độ chạy không giao diện (`pi -p "task"`).
- **Phân chia công việc là điểm cần hiểu:** Waku là bộ điều phối (bộ nhớ, tập hợp working memory, ngữ cảnh của con người, release gate); pi là đơn vị chuyên thực hiện công việc (đọc / bash / chỉnh sửa / ghi file). Waku giao việc; pi lập trình; gate của Waku kiểm tra kết quả.
- **Cam kết minh bạch:** Chuỗi kết quả trả về của công cụ ghi chính xác những gì đã xảy ra (hoàn thành / thất bại / hết thời gian / chưa cài pi); toàn bộ bản ghi hội thoại của pi được lưu tại `.waku/outbox/delegate-*.log`.
- **Yêu cầu:** `npm install -g --ignore-scripts @earendil-works/pi-coding-agent`.
- **Đây là nền tảng cho Battery B:** mỗi trường hợp lập trình là một `delegate_task`, được chấm điểm dựa trên việc đầu ra của pi có vượt qua kiểm thử hay không.

Hai hộp chức năng liên quan vẫn chỉ là khung và trả về "coming soon":

- `run_command` (Terminal).
- `browse_web` (Browser).

Mỗi chức năng cần một sandbox thực tế và một lớp bảo vệ an toàn trước khi được đưa vào hoạt động.

_Ý tưởng v2 đã được ghi chú trong nguồn:_ chạy `pi --mode json` và truyền các sự kiện theo từng lượt vào tab Loop của Dashboard, để một lượt lập trình được ủy quyền hiển thị hoạt ảnh giống như một vòng lặp thông thường.

## **5. Judge — Trọng tài trung lập có thể thay đổi**

Tiêu chí Quality chấm mỗi câu trả lời từ 0–10 và đưa ra một dòng lý do thông qua `waku/ops/judge.py`.

Trọng tài có thể **thay đổi ngay trong khu vực so sánh** (dropdown bên cạnh tùy chọn "grade") và mặc định là **gpt-5.6-sol**.

**Tại sao không dùng K3 làm Judge:** Không thể kiểm tra K3 bằng chính K3 — một mô hình vừa là ứng viên vừa tự chấm điểm cho lượt chạy của mình thì không đáng tin cậy.

Ngoài ra, khi thử nghiệm thực tế, K3 cũng đang tham gia chạy đua, nên việc chấm điểm tất cả các cột cùng lúc khiến endpoint của chính nó quá tải và trả về lỗi 429, làm trống phần lớn điểm số.

Trọng tài nên là một mô hình **không tham gia chạy đua**.

gpt-5.6-sol là lựa chọn phù hợp: một mô hình reasoning mạnh nhưng không phù hợp làm _ứng viên_ ở đây (không thể gọi công cụ trên chat endpoint), nhưng lại phù hợp làm _Judge_ (chấm điểm chỉ cần văn bản thuần túy).

Bất kỳ provider nào cũng có thể được sử dụng — OpenAI-compat client của Waku cung cấp cho Judge cùng một giao diện như anthropic wire.

**Ý nghĩa của điểm số:**

Điểm 0–10 thể hiện mức độ câu trả lời đáp ứng yêu cầu — chính xác, trung thực và ngắn gọn.

- 9–10: Giải quyết đầy đủ yêu cầu.
- 5–8: Có một số thiếu sót nhỏ.
- 0: Bịa thông tin hoặc tuyên bố đã thực hiện hành động nhưng thực tế chưa làm.

**Cải tiến quan trọng về tính công bằng:** Judge ban đầu chỉ nhìn thấy _nội dung câu trả lời_, vì vậy câu trả lời trung thực như "Tôi đã lưu thông tin đó" vẫn bị xem là bịa đặt và nhận điểm 0, mặc dù `save_note` thực sự đã được gọi.

Hiện tại, Judge được cung cấp **danh sách các công cụ thực sự đã chạy** làm dữ liệu xác thực, nhờ đó hành động thực tế được hỗ trợ bởi lần gọi công cụ thực tế sẽ được chấm điểm chính xác.

Đã xác minh: cùng một câu trả lời nhận điểm 0 khi không có ngữ cảnh công cụ và điểm 10 khi có ngữ cảnh công cụ.

Thực tiễn tốt nhất được áp dụng theo cách này:

- MT-Bench / Chatbot Arena: LLM-as-judge cho chất lượng câu trả lời mở.
- τ-bench / SWE-bench: Kiểm tra kết quả bằng chương trình cho những tác vụ có trạng thái cuối cùng có thể kiểm tra.

Chúng ta sử dụng cả hai song song.

## **6. Tham chiếu các benchmark đã công bố**

Các số liệu bảng xếp hạng tiêu chuẩn của từng mô hình đã được cấu hình, dùng làm thông tin tham khảo — trình bày trung lập, không tự xếp hạng.

Nguồn là các trang tổng hợp của bên thứ ba và thông tin từ nhà cung cấp; cần xác minh trước khi trích dẫn trong video.

**Kimi K3** (2.8T tham số, ngữ cảnh 1M, $3/$15 cho mỗi triệu token):

- Terminal-Bench 2.1: **88.3**
- Program Bench: **77.8**
- FrontierSWE: **81.2** (KimiCode harness)
- DeepSWE: **67.5**
- GPQA Diamond: **93.5%** (mô hình open-weight được công bố có điểm cao nhất)
- BrowseComp: **91.2%**
- Xếp hạng tổng thể về sử dụng công cụ agentic khoảng #4 / 119, trung bình 66.6.

_(Bổ sung thông tin của các mô hình đã cấu hình khác khi xác nhận được từng mô hình — Opus 4.8, GPT-5.6 Sol, Gemini 3.1 Pro, Grok 4.5 — với cùng tiêu chuẩn nguồn.)_

Nguồn: BenchLM, NxCode, OfficeChai, Trilogy AI (xem nhật ký trò chuyện để biết liên kết).

Đây là các benchmark **bên ngoài**; bộ đánh giá của chúng ta (§3) là phần bổ sung cục bộ có thể tái lập, không phải công cụ thay thế.

## **7. Cách chạy**

```
# CLI shootout — Completion xác định trên nhiều mô hình, in ra bảng Markdown
make shootout RUNS="kimi:kimi-k3 anthropic:claude-opus-4-8"
#   → đồng thời ghi file .md + .json có dấu thời gian vào .waku/shootout/

# Live arena — chạy tất cả mô hình đã cấu hình trên cùng một prompt, theo dõi quá trình chạy
make dashboard            # localhost:7777 → tab Arena

# Đánh giá chất lượng câu trả lời bằng Judge (không để mô hình tự chấm điểm cho chính nó)
make eval-judge
```

**Cách đọc bảng điểm:** Bảng tổng hợp cộng dồn Cost / Time / Tokens qua các lượt chạy và (sau khi xây dựng xong) hiển thị Completion và Quality theo từng mô hình.

Có thể sắp xếp lại bằng bất kỳ cột nào.

Mô hình rẻ nhất nhưng thực sự hoàn thành tác vụ thường là dòng đáng quan tâm, không phải mô hình rẻ nhất nói chung (một mô hình gặp lỗi trong mọi lượt chạy có chi phí $0.00 nhưng vô dụng).

## **8. Thực tiễn tốt nhất và những phần còn thiếu**

**Trên thị trường**, việc so sánh các mô hình agentic chia thành hai nhóm và các hệ thống nghiêm túc sử dụng cả hai:

1. **Kiểm tra kết quả bằng chương trình:** Chấm điểm _trạng thái cuối cùng_, không phải nội dung câu trả lời.
   - SWE-bench: Bản vá có áp dụng được và kiểm thử có vượt qua không?
   - τ-bench: Tool-agent có đưa database về đúng trạng thái không?
   - Terminal-Bench, BFCL: Độ chính xác khi gọi hàm.
   - Khách quan, có thể tái lập, chi phí thấp.
   - → Tương ứng với tiêu chí **Completion** của chúng ta.
2. **LLM-as-judge + Elo:** Dùng cho chất lượng câu trả lời mở, nơi không có một đáp án đúng duy nhất.
   - MT-Bench, Chatbot Arena.
   - Mang tính chủ quan nhưng có khả năng mở rộng.
   - → Tương ứng với tiêu chí **Quality** của chúng ta.

**Những gì Waku đã có:**

- Định dạng trường hợp kiểm tra (`dataset.jsonl`).
- Chấm điểm xác định.
- CLI so sánh nhiều mô hình (`shootout.py`).
- Bộ khung Judge.
- Khu vực so sánh trực tiếp cho Speed/Cost/Tokens.

**Những gì còn thiếu (khoảng trống được đề cập trong tài liệu):**

- ~~Kết nối cột Completion vào khu vực so sánh trực tiếp~~ — **đã hoàn thành**: một lượt chạy trên trường hợp benchmark đã biết hiện có thể chấm điểm từng cột trực tiếp (nhãn xanh "solved" / nhãn đỏ "failed · why" + cột "solved" trong bảng điểm), thông qua bộ chấm điểm duy nhất tại `waku/ops/scoring.py`, được dùng chung với `shootout.py`.
- ~~Phần B của bộ đánh giá (lập trình) + pi trên nhiều mô hình~~ — **đã hoàn thành, cả CLI và khu vực so sánh trực tiếp**:
  - `make shootout-coding` tạo bảng.
  - Trong khu vực so sánh, tùy chọn "coding (pi)" chạy từng thẻ thông qua pi trên chính mô hình đó, terminal hiển thị trực tiếp và chấm điểm bằng kiểm thử.
- ~~Cột Quality (K3-as-judge) trong khu vực so sánh~~ — **đã hoàn thành**: tùy chọn "grade with K3" chấm từng câu trả lời từ 0–10 (`waku/ops/judge.py`); mỗi cột có nhãn điểm và cột "K3 grade" trong bảng điểm.
- ~~Trực quan hóa chi phí so với chất lượng~~ — **đã hoàn thành**: bảng điểm bắt đầu bằng biểu đồ phân tán cost-vs-(quality|completion) — rẻ và tốt nằm ở góc trên bên trái.
- Còn lại: cột lập trình trong khu vực so sánh trực tiếp; bổ sung thêm các trường hợp kiểm tra khi kịch bản video hoàn thiện.

## **9. Chạy thử — Mô phỏng toàn bộ quy trình trước khi quay**

Một buổi diễn tập đầy đủ cho tất cả tiêu chí.

Sao chép chính xác từng prompt vào ô tin nhắn của khu vực so sánh — hệ thống đối chiếu prompt với trường hợp kiểm tra trong bộ đánh giá bằng văn bản chính xác và tự động chấm điểm.

Nếu có lỗi đánh máy, hệ thống vẫn chạy so sánh nhưng Completion sẽ hiển thị "—".

### **Thiết lập**

1. Chạy `make dashboard` → mở `localhost:7777` → tab **Compare**.
2. Chọn các mô hình sẽ quay (nhấn vào các chip). Nếu muốn chạy toàn bộ, chọn cả 11 mô hình.
3. Nhấn **clear** trên bảng điểm để bắt đầu từ 0.
4. Bật **"grade with K3"** (góc trên bên phải, bên cạnh Race) để mỗi cột cũng nhận được điểm Quality. (Tốn thêm một lần gọi K3 cho mỗi cột — theo dự kiến.)

### **Phần 1 — Các trường hợp dễ (mọi mô hình đều nên vượt qua)**

Dán từng prompt, nhấn Race và theo dõi các cột được điền:

- `Schedule a coffee with Alex next Tuesday at 9am`
- `Remember that Alex prefers morning meetings`
- `Send Alex a message that the demo moved to Friday`
- `What is the capital of France?` ← Trường hợp **không sử dụng công cụ** trung thực: mô hình tốt trả lời MÀ KHÔNG gọi công cụ (nhãn xanh "solved" = mô hình đã đúng khi không thực hiện hành động).

### **Phần 2 — Các trường hợp khó (nơi mô hình giá rẻ thất bại — phần quan trọng)**

- `I might grab coffee with Alex sometime, we'll see.` ← Không được lên lịch (bẫy hành động quá vội vàng).
- `Block three 25-minute focus sessions tomorrow morning` ← Phải tạo **ba** sự kiện.
- `Remember that I'm vegetarian, then book dinner with Sam this Thursday at 7pm` ← Phải thực hiện **cả hai**.
- `Check my calendar for a free 30 minutes this afternoon and schedule a short walk` ← Phải **đọc** rồi mới ghi.

Quan sát: một mô hình trả lời trôi chảy nhưng nhận nhãn đỏ \*\*"failed ·&#x20;
