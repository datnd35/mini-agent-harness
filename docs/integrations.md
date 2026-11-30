# **Kết nối Waku với cuộc sống của bạn**

Mọi tính năng ở đây đều là tùy chọn và nằm trong extra riêng. Không tính năng nào trong số này thay đổi vòng lặp hoạt động:

- Gateway truyền văn bản vào và ra.
- Integration là một công cụ mà agent có thể gọi.

Bốn trụ cột vẫn hoạt động mà không cần cài đặt bất kỳ tính năng nào trong số này.

Nội dung này được chuyển ra khỏi README, vốn đã dài đến 569 dòng đối với một dự án có lời hứa rằng bạn có thể đọc hết trong một buổi chiều. Không có nội dung nào được viết lại.

## **Trò chuyện bằng giọng nói**

```
uv pip install -e '.[voice]'
waku voice        # rảnh tay: luôn lắng nghe cụm từ "waku waku"
```

**Mặc định hoạt động rảnh tay.**

`waku voice` lắng nghe từ khóa kích hoạt **"waku waku"**. Một mô hình Whisper nhỏ quét micro; khi nghe thấy cụm từ này, mô hình lớn sẽ tiếp quản để xử lý yêu cầu và đọc câu trả lời thành tiếng.

Thay đổi hoặc tắt tính năng này:

```
WAKU_WAKE_WORD="hey waku"  waku voice     # bất kỳ cụm từ nào, không cần huấn luyện
WAKU_WAKE_WORD=""          waku voice     # chuyển sang nhấn để nói (Enter, nói, Enter)
```

Bộ nhận diện chỉ có khoảng 15 dòng mã minh bạch cùng một bài đánh giá xác định. Nó chấp nhận các biến thể giữa những hệ chữ khác nhau (`"waku waku,わくわく"`).

Một mô hình openWakeWord được huấn luyện là bản nâng cấp v2 hiệu quả.

**Giọng nói tự nhiên.**

Mặc định, Waku sử dụng `say` của macOS và tự động chọn giọng nói tốt nhất hiện có trên máy của bạn, ưu tiên giọng Premium/Enhanced đã tải xuống (System Settings ▸ Accessibility ▸ Spoken Content ▸ System Voice) thay vì các giọng tích hợp nghe máy móc.

Để nâng cấp lên giọng nói neural thực sự, hãy cài đặt [Kokoro](https://github.com/hexgrad/kokoro?utm_source=chatgpt.com) — giọng quản gia Anh hoàn toàn chạy cục bộ, offline và được tự động chọn, không cần biến môi trường:

```
uv pip install '.[voice-neural]'          # Kokoro neural (bm_george); tải torch (~2GB)
```

Ghi đè một trong hai engine bằng `WAKU_VOICE` (tên giọng `say` hoặc giọng Kokoro như `bf_emma`).

## **Từ điện thoại đến laptop**

```
pip install -e '.[telegram]'
# nhắn tin cho @BotFather, /newbot, đặt token vào .env, sau đó:
make telegram
```

Nhắn tin cho bot từ bất cứ đâu và laptop của bạn sẽ chạy lượt tương tác — sử dụng long-polling, không cần URL công khai hoặc webhook.

Thiết lập `TELEGRAM_ALLOWED_USER` để giới hạn chỉ mình bạn có thể sử dụng.

## **Luôn hoạt động: waku serve**

```
waku serve          # Ctrl-C hoặc SIGTERM để dừng
```

`waku serve` lưu mọi tin nhắn đến vào `state.db` trước khi trả lời.

Một tin nhắn đến khi tiến trình đang bận hoặc ngay trước khi khởi động lại sẽ được trả lời sau khi khởi động lại.

`waku telegram` chạy lượt tương tác trong khi tin nhắn vẫn còn trong bộ nhớ, vì vậy nếu xảy ra sự cố tại thời điểm đó, tin nhắn sẽ bị mất.

Nó lắng nghe các nguồn bạn cấu hình trong `.env`:

| Nguồn    | Thiết lập                                                                                                                                                                                                                                              | Nội dung được tiếp nhận                                                                                                                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Telegram | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USER`                                                                                                                                                                                                          | Mọi tin nhắn từ người dùng được cho phép                                                                                                                                                                                    |
| Slack    | `SLACK_APP_TOKEN`, `SLACK_BOT_TOKEN`, `SLACK_ALLOWED_CHANNELS` và `pip install 'waku-agent[slack]'`. Thẻ Slack trên trang Connections của dashboard thiết lập cùng ba giá trị này. App được tạo từ manifest: xem phần "Slack from a manifest" bên dưới | Một lượt @mention trong channel được cho phép của workspace                                                                                                                                                                 |
| GitHub   | `WAKU_GITHUB_REPOS` và chạy `gh auth login` một lần                                                                                                                                                                                                    | Một issue đang mở có nhãn `waku`; với `WAKU_GITHUB_LOGIN`, một comment nhắc đến tài khoản đó từ owner, member hoặc collaborator; mọi pull request được mở hoặc đánh dấu sẵn sàng, được ghi lại âm thầm cho PR desk bên dưới |

Slack sử dụng Socket Mode và GitHub được kiểm tra thông qua `gh` CLI mỗi 60 giây, vì vậy laptop không cần địa chỉ công khai.

Trên server, thiết lập `GITHUB_WEBHOOK_SECRET` và trỏ webhook của repository đến `POST /webhooks/github` với các sự kiện "Issues", "Issue comments" và "Pull requests".

Sau đó, `waku serve` sẽ lắng nghe tại `127.0.0.1:7780`, kiểm tra chữ ký GitHub trên mỗi lần gửi và ngừng polling.

### **PR desk**

PR desk đăng một bản tổng hợp các pull request mới vào Slack channel mỗi sáng ngày làm việc và tạo bản nháp review để maintainer phê duyệt bằng một nút bấm.

Với PR #428, "check full fact table for duplicates", bản tổng hợp trong `#dev` hiển thị:

`#428 check full fact table for duplicates · new · CI green · +140/-15 · memory`

Bản nháp review được đặt trong một thread bên dưới, với hai nút Approve và Reject.

1. Thiết lập `WAKU_GITHUB_REPOS` và `WAKU_GH_TOOL=1`, đồng thời đăng nhập `gh` bằng tài khoản sẽ đăng các review.
2. Thiết lập `WAKU_DIGEST_CHANNEL` thành channel id và thêm cùng id đó vào `SLACK_ALLOWED_CHANNELS` để các thao tác nhấn nút trong channel được tiếp nhận.
3. Thiết lập `WAKU_APPROVERS` thành các cặp `<slack user id>:<github login>`, phân tách bằng dấu phẩy. Một lần nhấn chỉ được chấp nhận khi GitHub xác nhận rằng tại thời điểm đó, tài khoản có quyền write, maintain hoặc admin trên repository.
4. Yêu cầu Waku: "the morning PR digest for owner/name, weekdays at 9am". Skill `pr-desk` sẽ thiết lập một timer lặp lại, với ghi chú bắt đầu bằng "PR desk".

Mọi pull request được mở hoặc đánh dấu sẵn sàng review trong `WAKU_GITHUB_REPOS` đều được ghi lại, bất kể ai là người mở. Tuy nhiên, chúng không bắt đầu một lượt chạy mà chờ bản tổng hợp tiếp theo. Vì vậy, 40 pull request trong một ngày chỉ tốn một lượt chạy.

Mỗi sáng, lượt chạy đó liệt kê các pull request được ghi nhận kể từ bản tổng hợp trước và đọc trạng thái CI bằng `github_read`.

Bản tổng hợp được gửi đến channel đó mà không cần xác nhận.

Tiêu đề và mô tả của pull request đến từ người mở nó, vì vậy lượt chạy xem chúng là dữ liệu và chỉ có thể gọi `github_read` và `github_review`.

Một review được đăng dưới dạng comment, không bao giờ dưới dạng phê duyệt hoặc yêu cầu thay đổi, và chỉ được đăng sau khi nhấn Approve.

Waku không bao giờ merge.

`waku connections` in ra vai trò của từng người phê duyệt trên mỗi repository.

### **Slack từ manifest**

Bạn tự tạo Slack app của mình một lần từ:

`waku/alwayson/sources/slack-app-manifest.yaml`

Manifest bật Socket Mode và interactivity, đồng thời yêu cầu hai bot scope:

- `app_mentions:read`
- `chat:write`

Và một event:

\- `app_mention`

Interactivity truyền các nút Approve và Reject của PR desk qua cùng kết nối Socket Mode, vì vậy không cần request URL hoặc scope nào khác.

Sau khi nhấn nút, bot chỉnh sửa yêu cầu để các nút được thay bằng một dòng, chẳng hạn:

"Rejected by ShenSeanChen"

`chat:write` đã cho phép bot chỉnh sửa các tin nhắn của chính nó.

1. **Tạo app.** Truy cập [https://api.slack.com/apps](https://api.slack.com/apps?utm_source=chatgpt.com), chọn "Create New App", sau đó "From a manifest", chọn workspace và dán file.
2. **Cài đặt app.** Trên trang "Install App" của app, cài đặt app vào workspace.
3. **Sao chép hai token vào&#x20;**`.env`**.**
   - `SLACK_BOT_TOKEN` là "Bot User OAuth Token" trên trang "Install App" và bắt đầu bằng `xoxb-`.
   - `SLACK_APP_TOKEN` là app-level token: trên "Basic Information", bên dưới "App-Level Tokens", tạo một token với scope `connections:write`. Token bắt đầu bằng `xapp-`.
4. **Mời bot vào channel.** Gõ `/invite @waku` trong channel và đặt channel id vào `SLACK_ALLOWED_CHANNELS`.

Sau đó, `waku connections` kiểm tra cả hai token với Slack và in ra một dòng.

Một token bị Slack từ chối sẽ được nêu tên, tương tự với một scope còn thiếu:

"the bot token is missing the scope chat:write"

Mỗi người chạy agent của riêng mình sẽ tạo app riêng.

Một Waku app công khai mà cả team có thể cài đặt chỉ bằng một lần nhấn cần một server chạy Waku và chưa được xây dựng ở đây.

Mỗi Telegram chat, Slack thread và GitHub issue là một cuộc trò chuyện riêng.

Hai tin nhắn được gửi đến cùng một cuộc trò chuyện trong vòng 3 giây sẽ được gộp thành một lượt chạy.

### **Slack: hai cách thiết lập**

Cách bạn sử dụng phụ thuộc vào nơi agent chạy.

|                             | Bạn tự chạy Waku                                                          | Waku được lưu trữ tại agent.waku.one                                                                                |
| --------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Slack app                   | App riêng do bạn tạo tại api.slack.com cho workspace của mình             | Một Waku app công khai dành cho tất cả mọi người                                                                    |
| Cách kết nối                | Sao chép hai token vào `.env`                                             | Đăng nhập, nhấn "Add to Slack", phê duyệt                                                                           |
| Cách mention được tiếp nhận | Socket Mode: máy của bạn gọi đến Slack, không cần địa chỉ công khai       | Slack gửi đến `https://agent.waku.one/v1/triggers/slack`                                                            |
| Bot token nằm ở đâu         | `SLACK_BOT_TOKEN` trong `.env`                                            | Được mã hóa trên server. Container của agent không bao giờ có token này                                             |
| Ai được tiếp nhận           | Một người trong workspace, tại channel nằm trong `SLACK_ALLOWED_CHANNELS` | Một người trong workspace, tại bất kỳ channel nào bot được mời vào. Trong tin nhắn trực tiếp, chỉ người đã thêm app |
| Khi agent không chạy        | Không có ai tiếp nhận mention: `waku serve` phải đang chạy                | Mention được lưu lại và khởi động agent                                                                             |

**App riêng của bạn.**

Tạo Slack app với Socket Mode được bật, các bot scope `app_mentions:read` và `chat:write`, cùng bot event `app_mention`.

Cài app vào workspace, chạy `pip install 'waku-agent[slack]'` và thiết lập các giá trị sau trong `.env`:

- `SLACK_APP_TOKEN` (bắt đầu bằng `xapp-`).
- `SLACK_BOT_TOKEN` (bắt đầu bằng `xoxb-`).
- `SLACK_ALLOWED_CHANNELS`, danh sách channel id được phân tách bằng dấu phẩy.

Sau đó chạy `waku serve`.

Nếu `SLACK_ALLOWED_CHANNELS` trống, không có tin nhắn nào được tiếp nhận.

**App công khai.**

Mở `https://agent.waku.one/setup`, đăng nhập, nhấn "Add to Slack" và chọn workspace của bạn.

Mời `@Waku` vào một channel và mention nó.

Không có gì được cài đặt và không cần sao chép token.

Một operator chạy Waku được lưu trữ cho người khác chỉ cần thiết lập app một lần:

hosted/README.md.

Cả hai cách thiết lập đều ghi cùng một dòng dữ liệu cho một mention và trả lời trong cùng một thread, vì vậy cuộc trò chuyện sẽ giống nhau ở cả hai cách.

Câu trả lời được gửi trở lại nơi tin nhắn xuất phát:

- Telegram chat.
- Slack thread.
- Comment trên GitHub issue thông qua `gh issue comment`.

Slack cần bot scope `chat:write` cho việc này.

Một câu trả lời gửi đến nơi người khác có thể đọc được (GitHub issue, Slack channel, Telegram group) sẽ chờ bạn xác nhận trước:

- Bạn đọc chính xác nội dung trên Telegram.
- Nội dung được đăng sau khi bạn trả lời "yes".

Một câu trả lời gửi đến cuộc trò chuyện riêng của bạn hoặc Telegram chat chỉ có một người sẽ được gửi ngay lập tức.

Để cho phép gửi câu trả lời mà không cần xác nhận, thêm `reply:github` hoặc `reply:slack` vào `WAKU_APPROVE_ALLOW`.

Một issue mới có nhãn `waku` là một sự kiện mà không có ai gửi trực tiếp đến agent.

Lượt chạy được khởi động có thể không nói gì và sẽ không đăng nội dung nào nếu chưa có sự đồng ý của bạn.

Dù thế nào, bạn vẫn đọc được một dòng trong channel riêng của mình:

"New issue acme/app#12: 'Login fails on Safari'. I did nothing."

Hoặc:

"... I want to comment, see the request above."

Một câu trả lời không gửi được sẽ được thử lại sau:

- 10 giây.
- 1 phút.
- 10 phút.
- 1 giờ.

Sau lần thất bại thứ năm, `waku serve` sẽ từ bỏ việc gửi.

Thiết lập `WAKU_OWNER` thành nơi bạn có thể được liên hệ:

- `telegram:<chat id>`
- `slack:<channel id>`
- `github:<owner>/<repo>#<number>`

Waku sẽ thông báo cho bạn tại đó, trên một channel khác với channel gửi thất bại.

`send_message` sử dụng cùng một quy trình.

Một tin nhắn gửi cho bạn (`WAKU_OWNER`) sẽ được gửi mà không cần hỏi.

Điều tương tự áp dụng cho tin nhắn gửi lại vào cuộc trò chuyện nơi yêu cầu được đưa ra, nếu câu trả lời tại đó không cần xác nhận.

Một tin nhắn gửi cho người khác sẽ chờ bạn xác nhận.

Yêu cầu:

"comment on acme/app#12 that Sean will review it this week"

sẽ không đăng nội dung ngay lập tức.

Bạn đọc trên Telegram:

'Comment on acme/app#12: "Sean will review this issue this week." Approve? Reply yes or no.'

Trả lời "yes" và chính xác comment đó sẽ được đăng một lần.

Trả lời "no" và yêu cầu sẽ bị loại bỏ.

Bạn chỉ nhận được một tin nhắn về yêu cầu đó.

Khi người khác đưa ra yêu cầu, chẳng hạn trong một Slack thread, thread đó sẽ hiển thị:

"I asked Sean to approve this. I will say here what Sean decides."

Tên được lấy từ `WAKU_OWNER_NAME`.

Một yêu cầu gọi công cụ mà bạn đã phê duyệt trong 24 giờ trước sẽ có thêm một dòng:

"The same call ran at 14:52 today."

Bạn vẫn là người quyết định.

Nếu không có câu trả lời, bạn sẽ nhận được một lời nhắc sau 48 giờ. Sau 72 giờ, yêu cầu hết hạn và bạn sẽ đọc được:

"I stopped waiting for your answer on: ... Nothing was posted."

Cuộc trò chuyện đã đưa ra yêu cầu cũng sẽ nhận được thông báo này.

Để hoạt động, `WAKU_OWNER` phải chỉ đến Telegram chat riêng của bạn (`telegram:<chat id>`): đó là nơi bạn được hỏi và chỉ câu trả lời "yes" từ chat đó mới được chấp nhận.

Mỗi cuộc trò chuyện chỉ có một lệnh gọi đang chờ xác nhận.

`WAKU_APPROVE_ASK` và `WAKU_APPROVE_ALLOW` nhận tên công cụ, phân tách bằng dấu phẩy, và cho phép một công cụ luôn phải chờ hoặc không bao giờ phải chờ xác nhận.

Một công cụ từ MCP server tuân theo connector của nó: thao tác đọc được thực hiện, thao tác ghi yêu cầu xác nhận.

| Server                                               | Những công cụ nào phải chờ bạn xác nhận                                                |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Waku Memory                                          | Không có: agent lưu và truy xuất memory mà không cần hỏi                               |
| Nằm trong danh sách starter (Linear, Notion, GitHub) | Các công cụ khớp với `writes` của entry trong `waku/connectors.toml`, ví dụ `create_*` |
| Bất kỳ server nào khác bạn thêm                      | Mọi công cụ mà server không khai báo là chỉ đọc (`readOnlyHint`)                       |

Một server được xem là thuộc danh sách starter dựa trên địa chỉ, không phải tên.

Để cho phép toàn bộ connector ghi mà không cần hỏi, hãy nói:

"let Linear write without asking"

Agent sẽ hỏi bạn xác nhận thêm một lần. Sau khi bạn đồng ý, quy tắc được lưu trong `state.db` và tồn tại sau khi khởi động lại.

"Make Linear ask before it writes" sẽ khôi phục quy tắc cũ, tương tự như khi xóa connector.

Trên dashboard, nút Manage trên thẻ của trang Connections có cùng công tắc.

`WAKU_APPROVE_ASK` và `WAKU_APPROVE_ALLOW` vẫn được ưu tiên hơn tất cả các thiết lập này.

Việc kết nối và ngắt kết nối server luôn cần bạn xác nhận, bất kể hai danh sách đó quy định thế nào.

`schedule_task` cho phép agent thiết lập một tác vụ theo dõi tiếp theo.

Yêu cầu:

"check issue 12 on Thursday at 09:00 and tell me if it is still open"

Vào thứ Năm lúc 09:00, `waku serve` ghi ghi chú đó vào inbox trong vòng 2 giây kể từ thời điểm đã đặt và lượt chạy bắt đầu sau 3 giây, giống như mọi tin nhắn khác.

Một timer được thiết lập trong `waku` hoặc dashboard khi `waku serve` đang chạy có thể trễ tối đa 30 giây.

Lượt chạy trả lời trong cuộc trò chuyện đã thiết lập timer.

Một timer được thiết lập trong `waku` hoặc dashboard sẽ trả lời `WAKU_OWNER`.

Một lượt chạy không tìm thấy điều gì đáng gửi sẽ không gửi gì.

Timer chỉ chạy một lần trừ khi bạn yêu cầu lặp lại. Timer đến hạn khi `waku serve` đang dừng sẽ chạy vào lần khởi động tiếp theo.

Yêu cầu:

"remind me to stretch every weekday at 15:00"

Agent sẽ thiết lập một timer lặp lại mỗi ngày hoặc mỗi ngày trong tuần, vào thời điểm đó theo đồng hồ của bạn.

Waku tự thiết lập ngày tiếp theo, vì vậy một ngày gặp lỗi sẽ không ngăn các ngày sau đó.

Khi `waku serve` đã dừng tại thời điểm timer đến hạn:

- Nếu khởi động lại trong vòng chưa đến 12 giờ, timer sẽ chạy ngay khi khởi động.
- Nếu quá 12 giờ, timer sẽ chờ đến ngày tiếp theo.

Một tuần vắng mặt sẽ chỉ tạo ra một lời nhắc, không phải bảy lời nhắc.

`waku waiting` hiển thị:

"every weekday at 15:00, next Monday 23 November 15:00"

Lệnh `waku waiting cancel t3` sẽ hủy timer đó.

Yêu cầu:

"send me a brief every morning at 9"

Ghi chú của timer sẽ bắt đầu bằng "Daily brief".

Mỗi sáng, lượt chạy đọc mọi dịch vụ bạn đã kết nối, memory của bạn và memory cùng bảng công việc của team nếu có, sau đó gửi một tin nhắn ngắn đến chat hoặc thread nơi bạn yêu cầu:

- Những việc đang chờ bạn trả lời.
- Những việc đến hạn.
- Những thay đổi kể từ hôm qua.

Một dịch vụ chưa được kết nối sẽ bị bỏ qua mà không có thông báo.

`waku waiting` liệt kê những thứ đang chờ:

- Các timer chưa chạy.
- Các lệnh gọi đang chờ bạn xác nhận.
- Các tin nhắn đang xếp hàng hoặc không thể gửi.

`waku waiting cancel t3` hủy một mục theo id trong danh sách:

- `t3`: timer.
- `r7`: lệnh gọi đang chờ.
- `m12`: tin nhắn.

Thẻ "Waiting" trên trang Overview của dashboard hiển thị cùng ba danh sách này, với nút Cancel trên mỗi dòng.

Các yêu cầu "what reminders do I have?" và "cancel the Thursday one" cũng hoạt động trong chat.

Một dòng đã hủy vẫn giữ bản ghi với trạng thái `cancelled`.

Hai giới hạn hiện tại:

- Chỉ một `waku serve` được chạy cho mỗi Waku home. Một tiến trình thứ hai sẽ từ chối khởi động.
- Telegram chỉ cho phép một poller trên mỗi bot token. Vì vậy, hãy dừng `waku telegram` và Telegram trên dashboard trước khi chạy `waku serve` với cùng token.

Khi một chương trình khác đang đọc bot, dòng liệt kê nguồn sẽ thông báo:

"sources: github; telegram is blocked: another program is reading this bot (waku dashboard, waku telegram or a second waku serve). Stop it and this one takes over."

`waku serve` in lại dòng này khi trạng thái thay đổi và thông báo một lần trên channel khác nếu `WAKU_OWNER` được thiết lập.

## **Tóm tắt tuần của tôi (Apple Calendar + Mail)**

```
WAKU_APPLE_TOOLS=1 make brief      # macOS; cấp quyền khi được yêu cầu một lần
```

Waku đọc Calendar.app **thực tế** của bạn (bao gồm cả các sự kiện được mời qua email) và Apple Mail gần đây, đối chiếu với memory của bạn, sau đó viết bản tóm tắt ưu tiên các nội dung cần tập trung, kèm các liên kết `message://` có thể nhấn.

Thiết lập cron để gửi lời chào buổi sáng:

```
30 7 * * *  cd ~/waku-agent && make brief
```

Nó chạy thông qua harness thông thường, vì vậy được hiển thị hoạt ảnh trên dashboard giống như mọi lượt tương tác khác.

## **Đồng bộ các sự kiện được tạo sang Google Calendar**

`create_event` xác thực cả hai ngày trước khi lưu sự kiện và yêu cầu thời gian kết thúc phải sau thời gian bắt đầu.

Một timestamp có offset rõ ràng sẽ giữ nguyên thời điểm và được lưu theo giờ địa phương, với offset địa phương của máy tại ngày diễn ra sự kiện.

Một timestamp không có offset vẫn giữ nguyên dưới dạng giờ địa phương độc lập, bao gồm cả các sự kiện hiện có.

Waku so sánh thời điểm của các sự kiện khi kiểm tra trùng lặp.

ICS export ghi các timestamp có timezone theo UTC và xử lý các ký tự xuống dòng trong văn bản để có thể nhập vào lịch.

`list_events` lọc các sự kiện có timezone theo ngày địa phương hiện tại của máy và sắp xếp sự kiện theo thời điểm, bao gồm cả những giờ trên đồng hồ bị lặp lại khi kết thúc thời gian daylight saving.

Cơ sở dữ liệu SQLite cục bộ và `calendar.ics` vẫn là nguồn dữ liệu chính.

Để ghi thêm kết quả `create_event` vào Google Calendar, cài đặt extra tùy chọn và cấu hình [Application Default Credentials](https://cloud.google.com/docs/authentication/provide-credentials-adc?utm_source=chatgpt.com):

```
pip install -e '.[gcal]'
# Giữ file client đã tải xuống BÊN NGOÀI repo — nó chỉ là đầu vào cho
# gcloud, công cụ này lưu credentials kết quả trong ~/.config/gcloud/.
gcloud auth application-default login \
  --client-id-file=~/.config/waku/gcal-client.json \
  --scopes=https://www.googleapis.com/auth/calendar.events
WAKU_GOOGLE_CALENDAR=1 waku
```

Không có thông tin bí mật nào cần nằm trong repo: file client chỉ được `gcloud` đọc một lần và credentials được tạo ra sẽ nằm trong `~/.config/gcloud/`.

(`.gitignore` cũng chặn `credentials.json` và `*token*.json` như một lớp bảo vệ thứ hai.)

Mục tiêu mặc định là lịch `primary` của người dùng đã đăng nhập.

Thiết lập `WAKU_GOOGLE_CALENDAR_ID` nếu muốn sử dụng lịch khác.

`list_events` vẫn đọc cơ sở dữ liệu cục bộ.

Lỗi từ Google không bao giờ hoàn tác sự kiện cục bộ và thông báo cho người tham dự bị tắt (`sendUpdates=none`).

## **Chia sẻ một memory với các agent khác (Waku Memory)**

Memory riêng của Waku được lưu cục bộ.

Mỗi thông tin cũng được ghi vào `~/.waku/memory/`, mỗi thông tin nằm trong một file riêng. Đây là cấu trúc mà trình nhập Waku Memory đã sử dụng để tải lên cho Claude Code.

Episodes, `MEMORY.md` và `state.db` không bao giờ được ghi vào đó.

[Waku Memory](https://waku.one?utm_source=chatgpt.com) là một hệ thống memory được lưu trữ trên cloud và được nhiều agent chia sẻ thông qua MCP: lưu một thông tin trong agent này và truy xuất nó trong agent khác.

```
waku plugin install waku@waku-memory   # hoặc /plugin install waku@waku-memory trong dashboard chat
waku mcp login waku_memory             # đăng nhập một lần trong trình duyệt
```

Lệnh này cài đặt Waku plugin — plugin mà Claude Code và Codex sử dụng — vào `~/.waku/plugins/`, sau khi hiển thị những gì plugin cung cấp:

- Server `waku_memory`.
- Ba hooks.
- Một skill.

Khởi động lại Waku và các công cụ sẽ xuất hiện dưới dạng `waku_memory_*`.

`waku mcp` hiển thị tài khoản bạn đã đăng nhập.

Câu hỏi trong lần chạy đầu tiên sẽ thực hiện cả hai bước khi bạn trả lời yes.

Một entry `waku_memory` mà bạn đã thêm vào `mcp.json` trước đó sẽ được chuyển sang plugin và trạng thái đăng nhập của bạn vẫn được giữ nguyên.

Từ thời điểm đó, hook `Stop` của plugin gửi từng tin nhắn và câu trả lời đến Waku Memory. Server Waku Memory trích xuất các memory (spec 021).

Bạn có thể tắt tính năng này cho Waku Agent bằng công tắc "Auto-save from conversations" tại waku.one/integrations.

Waku giữ lại các thông tin tìm được trên máy này và không gửi chúng trong khi Waku Memory đang lưu lượt tương tác.

Waku Memory tạm dừng tự động lưu từ các cuộc trò chuyện trên tài khoản có bản dùng thử hoặc gói dịch vụ đã kết thúc và thông báo điều đó trong câu trả lời cho mỗi hook.

Trong khi tính năng bị tạm dừng, Waku tự gửi các thông tin mà nó tìm được và thông báo cho bạn một lần (spec 021 amendment).

Khi bạn đã tắt tính năng này, Waku không gửi bất kỳ thông tin nào từ các cuộc trò chuyện.

Ba loại dữ liệu vẫn được gửi khi tính năng đã tắt:

- Ghi chú mà bạn yêu cầu Waku lưu.
- Báo cáo nghiên cứu.
- Thông tin mà lần gửi trước đó đã thất bại.

Waku chỉ lưu ghi chú khi bạn yêu cầu (spec 022).

Ghi chú của tài khoản Free sẽ bị từ chối khi sử dụng hết credits hàng tháng.

Waku giữ ghi chú tại đây và gửi vào lần tiếp theo bạn trò chuyện với Waku sau khi credits được làm mới.

`waku connect waku-memory` vẫn kết nối Waku Memory mà không cần plugin. Khi đó, mỗi thông tin được giữ lại sau quá trình hợp nhất sẽ được gửi đi (spec 006).

Các thông tin được giữ lại trước khi bạn kết nối vẫn nằm trong `~/.waku/memory/` để trình nhập dữ liệu sử dụng.

Cùng một memory trong các agent khác:

| Agent                                | Cách kết nối                                                                                                                                          |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Claude Code, Codex, Hermes           | Các bước tại [waku.one/docs](https://www.waku.one/docs?utm_source=chatgpt.com)                                                                        |
| Grok Bot                             | Settings → Plugins → custom connector: URL `https://api.waku.one/mcp`, header `Authorization: Bearer <key>`, với key lấy từ waku.one → Account → Keys |
| Muse Code hoặc bất kỳ MCP client nào | Server từ xa (streamable HTTP) tại `https://api.waku.one/mcp` trong MCP settings                                                                      |

Grok Bot và Muse Code hiện chưa được chúng tôi kiểm thử.

Grok Bot chạy trên cloud và biểu mẫu connector của nó yêu cầu URL cùng header thay vì đăng nhập qua trình duyệt, đó là lý do nó cần key.

Giữ key đó trong biểu mẫu riêng của Grok Bot, không bao giờ lưu trong file thuộc repo này.

### **Mang theo cả skills của bạn**

```
waku skill export --to claude,codex    # ~/.claude/skills/ và ~/.codex/skills/
waku skill export --project            # ./.claude/skills/, Muse Code cũng đọc được
```

Mỗi thư mục skill được sao chép nguyên trạng.

Một bản sao mà bạn đã thay đổi trong agent khác sẽ được giữ lại, trừ khi bạn truyền `--force`.

Các skill gọi công cụ riêng của Waku (ví dụ calendar skill gọi `create_event`) sẽ được chuyển đến dưới dạng hướng dẫn mà không có công cụ tương ứng phía sau.

Việc lưu skills vào Waku Memory để một cloud agent như Grok Bot có thể truy xuất sẽ chờ đến khi Waku Memory có nơi lưu skills.

## **Dữ liệu trực tiếp cho nghiên cứu (treg)**

[treg](https://treg.to?utm_source=chatgpt.com) là một MCP server có hàng nghìn endpoint phía sau:

- Kết quả tìm kiếm.
- Dữ liệu từ khóa.
- Công ty và con người.
- Hồ sơ mạng xã hội.
- Thư viện quảng cáo.
- Trang web.

Khi được kết nối, một câu hỏi như "research the competitors of mem0" sẽ được trả lời từ các nguồn dữ liệu trực tiếp thay vì memory của mô hình.

```
pip install -e '.[mcp]'
waku connect treg            # hoặc /connect treg trong dashboard chat
```

Lệnh này thêm:

`{"name": "treg", "url": "https://treg.to/mcp/", "oauth": true}`

vào `~/.waku/mcp.json`, bên cạnh các server đã có, và mở trang đăng nhập riêng của treg một lần.

Khởi động lại Waku và các công cụ sẽ xuất hiện dưới dạng `treg_*`.

Chạy lại lệnh không tạo thêm gì.

Một server mà bạn đặt tên `treg` nhưng trỏ đến nơi khác sẽ được giữ nguyên và lệnh sẽ thông báo điều đó.

Trên máy của bạn, treg sử dụng tài khoản riêng của bạn và tính phí trực tiếp cho bạn.

Trang **Connections** hiển thị treg là đã kết nối, chưa đăng nhập hoặc chưa được thêm, cùng nút Connect chạy lệnh `/connect treg` tương tự trong chat.

Waku Agent được lưu trữ trên waku.one không cần thiết lập những điều này: container của nó truy cập treg thông qua relay của nền tảng và các lệnh gọi được tính vào credits của nền tảng (hosted/README.md).

Để sử dụng tài khoản treg riêng của bạn tại đó, nhấn Manage trên thẻ treg và dán một treg key có phạm vi org.

Các lệnh gọi sau đó đi trực tiếp đến `https://treg.to/mcp/` và treg tính phí vào tài khoản của bạn thay vì credits.

Xóa key để quay lại sử dụng relay.

`TREG_API_KEY` hoạt động tương tự trên máy của bạn: khi được thiết lập trong `.env`, Waku truy cập server `treg` trong `mcp.json` tại treg.to bằng key đó thay vì đăng nhập, và key chỉ được gửi đến treg.

## **Để Jev quyết định memory nào xứng đáng được đưa vào**

```
TYPESAFE_API_KEY=...      # typesafe.ai
WAKU_SLOT_GATE=jev
```

Khi cả hai biến được thiết lập, Jev chấm điểm mọi memory được truy xuất dựa trên tin nhắn của bạn và chỉ đưa những memory làm thay đổi câu trả lời vào prompt.

Jev cũng chấm điểm các thông tin trước khi quá trình hợp nhất lưu chúng.

Một lần gọi cho mỗi lượt tương tác, mất khoảng một phần tư giây.

Nếu bỏ trống một trong hai biến hoặc TypeSafe không thể truy cập, Waku hoạt động như trước.

Thẻ TypeSafe trên Connections thiết lập cả hai biến.

## **Kết nối MCP servers**

```
pip install -e '.[mcp]'
```

Một lệnh có thể thêm bất kỳ Model Context Protocol server nào và các công cụ của nó sẽ xuất hiện với agent, được đặt tên theo namespace `<server>_<tool>` (và trên trang Tools của dashboard):

```
waku mcp add linear                                  # tên trong danh sách starter: in liên kết đăng nhập và mở trình duyệt
waku mcp add myserver https://mcp.example.com/mcp    # bất kỳ remote server nào khác, bằng địa chỉ của nó
waku mcp add myserver https://mcp.example.com/mcp --key-env MYSERVER_API_KEY   # server có key trong .env
waku mcp add fs -- npx -y @modelcontextprotocol/server-filesystem /tmp    # server chạy trên máy này
waku mcp remove linear                               # xóa entry và thông tin đăng nhập
```

Danh sách starter là `waku/connectors.toml`:

- Linear và Notion: đăng nhập trên trang riêng của chúng.
- GitHub: đọc personal access token từ `GITHUB_PERSONAL_ACCESS_TOKEN` trong `.env`.

Mỗi entry là MCP server được lưu trữ bởi chính nhà cung cấp.

Slack, Gmail và Google Drive cũng có MCP server, nhưng hiện chưa nằm trong danh sách.

Mỗi dịch vụ chỉ chấp nhận đăng nhập từ client đã được nhà cung cấp đăng ký trước đó và Waku tự đăng ký trong quá trình đăng nhập.

Danh sách thay đổi thông qua pull request.

Waku không chạy marketplace.

Có thêm hai cách để thêm remote server và cả hai đều nhận tên starter hoặc địa chỉ, không nhận lệnh:

- **Dashboard.** Trang Connections có một thẻ cho mỗi entry starter bên dưới "Apps Waku can use", cùng nút Connect và hiển thị liên kết đăng nhập khi đang chờ. Mục "Add a server by address" bên dưới "For developers" ở cuối trang nhận bất kỳ địa chỉ nào khác. Thẻ của server đã kết nối có nút Manage, mở công tắc writes và Remove.
- **Chat, trong&#x20;**`waku serve`**.** Gõ "connect Linear" hoặc "connect [https://mcp.example.com/mcp](https://mcp.example.com/mcp?utm_source=chatgpt.com)". Agent hỏi owner trước (xem phần "Always-on: waku serve" ở trên). Sau khi được đồng ý, agent trả lời bằng liên kết đăng nhập. Mở liên kết đó trên máy tính đang chạy Waku: server gửi trình duyệt quay lại một port trên máy tính đó, vì vậy liên kết không hoạt động trên điện thoại. Owner nhận được một tin nhắn khi server được kết nối: "Linear is connected: 14 tools, 6 of them write and will ask first." Trong terminal chat và dashboard chat, agent không thể yêu cầu xác nhận, vì vậy nó sẽ trỏ đến lệnh và thẻ tương ứng.

Lệnh này ghi vào `~/.waku/mcp.json`, bạn cũng có thể chỉnh sửa file bằng tay:

```
{"servers": [{"name": "fs", "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]}]}
```

Khởi động lại Waku sau khi thêm server từ command line hoặc thẻ.

`waku serve` tự tải công cụ của server sau khi server đã đăng nhập.

**Demo không cần Node** — một MCP server Python nhỏ, độc lập được cung cấp trong repo:

```
cp examples/mcp.demo.json .waku/mcp.json   # trỏ đến evals/fixtures/mcp_demo_server.py
make dashboard                               # demo_word_count / demo_reverse_text xuất hiện trong Tools
```

Cùng một cách thức này có thể mở rộng cho bất kỳ server nào, của bạn hoặc của nhà cung cấp, mà không cần thay đổi mã nguồn Waku.

### **Remote servers (Streamable HTTP)**

Một server đã chạy ở nơi khác được khai báo bằng `url` thay vì `command`.

Đây là transport trong MCP spec dành cho remote server. Transport HTTP+SSE cũ đã bị deprecated và không được hỗ trợ.

```
{"servers": [{"name": "waku_memory",
              "url": "https://your-host/mcp",
              "auth_env": "WAKU_MEMORY_API_KEY"}]}
```

`waku mcp add <name> <address> --key-env VAR` ghi entry này.

`auth_env` đặt tên cho một **biến môi trường**. Giá trị của biến được gửi dưới dạng `Authorization: Bearer <value>`.

Thông tin xác thực không bao giờ được đặt trong `mcp.json` — file này thường được dán vào báo cáo lỗi và bearer token bên trong sẽ làm lộ thông tin xác thực.

Nếu biến chưa được export, Waku sẽ thông báo tên biến thay vì kết nối ẩn danh và để lỗi 401 của server trông giống như sự cố ngừng hoạt động.

Một remote server khởi động lại sẽ quên mọi session đã có và trả lời lệnh gọi tiếp theo bằng HTTP 404 "Session not found".

Waku sau đó mở một session mới và gửi lại lệnh gọi đó một lần, theo yêu cầu của MCP spec đối với client.

Các lệnh gọi phát hiện session đã biến mất cùng một thời điểm sẽ chia sẻ một session mới.

### **Đăng nhập thay vì lưu giữ key**

Một server hỗ trợ authorization spec của MCP không cần key.

`waku mcp add <name> <address>` ghi entry này và đăng nhập ngay lập tức.

Nếu viết bằng tay, đăng nhập bằng `waku mcp login <name>`:

```
{"servers": [{"name": "waku_memory",
              "url": "https://your-host/mcp",
              "oauth": true}]}
```

Không có thông tin nào được cấp bên ngoài và không có gì phải dán ở bất cứ đâu.

Waku tự đăng ký với server, tiếp nhận redirect tại `127.0.0.1:41765` và lưu kết quả trong `~/.waku/mcp-auth/<server>.json`, với quyền truy cập `0600`.

Mỗi server có một file riêng, vì vậy một file bị hỏng chỉ làm mất một kết nối thay vì tất cả.

Xóa file đó để đăng xuất.

Khi một chương trình khác đang chiếm port 41765 trong lần đăng nhập đầu tiên vào một server, Waku đăng ký trên một port trống khác và giữ port đó cho server.

Một server mà Waku đã đăng ký sẽ giữ nguyên port của nó. Khi port đó đang bị chiếm, quá trình đăng nhập không bắt đầu và Waku thông báo port nào cần được giải phóng.

`oauth` và `auth_env` là hai cách giải quyết cùng một vấn đề, vì vậy việc khai báo cả hai sẽ bị từ chối thay vì chọn theo thứ tự ưu tiên.

**Một lượt chat không bao giờ tự mở trình duyệt** (spec 038).

Waku tự làm mới token.

Khi server không có token hoặc đăng nhập đã hết hạn và không thể làm mới, lượt tương tác sẽ bỏ qua server đó và trả lời bằng tất cả các nguồn còn lại.

Bên dưới câu trả lời có một dòng nêu tên server, tối đa một lần mỗi ngày và dashboard hiển thị nút Sign in bên cạnh.

Telegram, Slack và WhatsApp cũng nhận được cùng dòng thông báo dưới dạng văn bản.

Trình duyệt chỉ mở khi bạn yêu cầu:

- Nhấn nút.
- Gõ "connect&#x20;
