# **Tóm tắt Gotchas – Những lỗi và bài học kinh nghiệm trong Waku**

## **1. Gotchas là gì?**

`Gotchas` là nơi ghi lại **những lỗi khó phát hiện, những cái bẫy kỹ thuật mà Developer đã từng gặp phải trong quá trình phát triển dự án**.

Hãy tưởng tượng:

Một Developer mất 3 tiếng để tìm ra một lỗi. Sau khi giải quyết được, thay vì để người tiếp theo mất thêm 3 tiếng, họ ghi lại lỗi đó và cách xử lý vào `gotchas.md`.

Nhờ vậy, những người phát triển sau, kể cả AI Agent, có thể tránh lặp lại sai lầm.

Nói đơn giản:

- Documentation: Hướng dẫn cách hệ thống hoạt động.
- Conventions: Quy định cách phát triển hệ thống.
- Gotchas: Ghi lại những cái bẫy đã từng khiến Developer gặp vấn đề.

## **2. Cấu trúc của một Gotcha**

Mỗi Gotcha phải có 4 thông tin:

1. **Date:** Ngày phát hiện lỗi.
2. **Title:** Mô tả ngắn gọn vấn đề.
3. **Trap & Right move:** Cái bẫy là gì và cách xử lý đúng.
4. **Retire when:** Điều kiện để xóa bài học này.

Ví dụ:

```
- **[2026-11-26] MCP SDK không nhận biết token OAuth đã hết hạn**
  — Khi đọc token từ file, SDK nghĩ token vẫn còn hợp lệ.
  Cần lưu thêm expires_at để biết thời điểm token hết hạn.

  _Retire when: SDK tự lưu thời gian hết hạn tuyệt đối._
```

Điểm đặc biệt: Gotchas là file duy nhất trong Rulebook được phép chỉ thêm nội dung (append-only).

Tuy nhiên, nếu một lỗi không còn đúng nữa thì phải xóa nó trong PR khiến điều kiện đó thay đổi.

Giới hạn tối đa là 40 Gotchas.

## **3. Phân tích 7 lỗi thực tế trong Waku**

Đây là những bài học kỹ thuật được ghi lại từ chính quá trình phát triển dự án.

### **3.1. Google Sign-in báo thành công nhưng Waku chưa có Token**

OAuth Authentication

**Vấn đề:**

Khi đăng nhập bằng Google, trình duyệt hiển thị trang thông báo hoàn tất.

Developer tưởng rằng quá trình đăng nhập đã xong.

Nhưng thực tế, Google mới chỉ trả về một mã tạm thời (One-time Code). Waku vẫn phải gửi mã này đến Google để đổi lấy Access Token.

### **Luồng đăng nhập Google**

1. Người dùng đăng nhập Google.
2. Google trả về One-time Code.
3. Trình duyệt hiển thị trang hoàn tất.
4. Waku gửi Code đến Google để đổi Token.
5. Google kiểm tra Client Secret và trả Token.

**Cái bẫy:** Trang đăng nhập báo hoàn tất không có nghĩa Waku đã nhận được Token.

Nếu gặp `InvalidClientError`, nguyên nhân được ghi nhận là Client Secret trong `.waku/credentials.json` không hợp lệ.

**Cách xử lý:** Tải lại file JSON của OAuth Client từ Google.

### **3.2. parseFloat() trả về 0 khi đọc CSS calc()**

CSS / JavaScript

**Vấn đề:**

Bạn có một CSS Variable:

```
--main-min: calc(100vw - 300px);
```

Sau đó đọc bằng JavaScript:

```
parseFloat(
  getComputedStyle(document.documentElement)
    .getPropertyValue("--main-min")
);
```

Kết quả có thể là `0` vì `parseFloat()` không thể tính toán biểu thức CSS `calc()`.

**Cách xử lý:**

Không nên cố chuyển `calc()` thành số bằng `parseFloat()`.

Thay vào đó, tạo một phần tử HTML tạm (probe element), áp dụng giá trị CSS vào nó và đọc kích thước thực tế sau khi trình duyệt tính toán layout.

**Hình dung:** Bạn không thể dùng máy tính để đọc nguyên một công thức chưa tính. Hãy để trình duyệt tính công thức trước rồi lấy kết quả.

### **3.3. Thay đổi URL Hash không làm CSS/JS được tải lại**

Browser / Cache

**Vấn đề:**

Dashboard sử dụng URL Hash để chuyển màn hình.

Ví dụ:

```
dashboard/#view=users
dashboard/#view=settings
```

Khi thay đổi CSS hoặc JavaScript nhưng chỉ chuyển Hash, trình duyệt vẫn giữ lại tài nguyên đã tải trước đó.

Vì vậy, Developer có thể tưởng rằng mình sửa CSS nhưng không thấy thay đổi.

**Cách xử lý:**

- Hard Reload trình duyệt.
- Hoặc thay đổi Query String để trình duyệt tải lại tài nguyên.

**Hình dung:** Bạn thay đổi nội dung trong một cuốn sách nhưng vẫn đang đọc bản photocopy cũ. Bạn cần lấy lại phiên bản mới.

Điều kiện bỏ Gotcha này: Dashboard phải sử dụng Content Hash cho tài nguyên CSS/JS.

### **3.4. text-overflow: ellipsis không hoạt động với Text trực tiếp trong Flex**

CSS / Flexbox

**Vấn đề:**

Bạn muốn hiển thị nội dung quá dài bằng dấu `...`.

Ví dụ:

```
.badge {
  display: flex;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

Nhưng nội dung vẫn không được rút gọn như mong muốn.

Nguyên nhân: Text trực tiếp bên trong Flex Container trở thành một Anonymous Flex Item, không có phần tử HTML cụ thể để áp dụng việc cắt chữ.

**Cách xử lý:**

Bọc nội dung text bên trong `span`.

```
<div class="badge">
  <span class="badge-t">
    Nội dung rất dài cần được rút gọn...
  </span>
</div>
```

```
.badge-t {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

**Hình dung:** Muốn cắt một đoạn văn bản, hãy đặt nó vào một chiếc hộp cụ thể rồi giới hạn kích thước chiếc hộp đó.

### **3.5. oklab() và color() sử dụng thang màu 0–1**

Color / Accessibility

**Vấn đề:**

Khi kiểm tra độ tương phản màu sắc (Contrast), Developer thường nghĩ các giá trị màu RGB nằm trong khoảng 0–255.

Nhưng `oklab()` và `color()` sử dụng cách biểu diễn giá trị khác, trong đó các thành phần màu có thể nằm trong thang 0–1.

Nếu đọc trực tiếp rồi xử lý như RGB 0–255, kết quả kiểm tra độ tương phản sẽ sai.

**Cách xử lý:**

Chuyển màu thông qua Canvas trước khi thực hiện phép tính.

**Hình dung:** Bạn đang đo chiều dài bằng mét nhưng lại tưởng đơn vị là centimet. Kết quả sẽ sai nếu không chuyển đổi đơn vị.

Gotcha này sẽ được xóa khi dự án có bài kiểm tra Contrast trong `evals/deterministic/`.

### **3.6. python-dotenv set_key() làm mất Symlink của .env**

Python / File System

**Vấn đề:**

Trong môi trường phát triển sử dụng Git Worktree, file `.env` có thể là Symlink trỏ đến một file `.env` khác.

Ví dụ:

```
project/
  .env -> ../shared/.env
```

Khi Dashboard sử dụng:

```
from dotenv import set_keyset_key(".env", "API_KEY", "new-value")
```

Thư viện `python-dotenv` có thể thay thế Symlink bằng một file thực.

Hậu quả: `.env` không còn trỏ đến file dùng chung nữa.

**Cách xử lý:**

Kiểm tra `.env` vẫn là Symlink trước khi xóa Worktree.

**Hình dung:** Bạn có một lối tắt (Shortcut) dẫn đến file gốc. Nhưng khi chỉnh sửa, chương trình lại tạo một file mới thay thế lối tắt đó.

### **3.7. MCP SDK không nhận biết OAuth Token đã hết hạn**

MCP / OAuth

Gotcha mới nhất – 26/11/2026

**Vấn đề:**

Waku lưu OAuth Token xuống ổ cứng để sử dụng lại khi khởi động.

Nhưng MCP SDK không lưu hoặc khôi phục thông tin thời điểm hết hạn của Token.

Ví dụ:

**Tình huống**

1. **10:00:** Người dùng đăng nhập và nhận Token.
2. **10:30:** Token hết hạn.
3. **11:00:** Waku khởi động lại và đọc Token từ file.
4. **11:01:** SDK tưởng Token vẫn hợp lệ và gửi Request.
5. **11:02:** Server trả về HTTP 401 vì Token đã hết hạn.

**Cái bẫy:** Có Token được lưu trên ổ cứng không đồng nghĩa Token vẫn còn hiệu lực.

**Cách xử lý của Waku:**

Lưu thêm trường `expires_at` bên cạnh Token.

Ví dụ:

```
{
  "access_token": "abc123",
  "expires_at": 1795692600
}
```

Khi khởi động lại, Waku khôi phục cả Token và thời điểm hết hạn trong `_FileSharedProvider` tại:

`waku/tools/mcp_oauth.py`

Nhờ đó, hệ thống có thể biết Token còn hạn hay cần refresh.

Gotcha này sẽ được xóa khi MCP SDK tự lưu được thời điểm hết hạn tuyệt đối.

## **4. Những bài học kỹ thuật quan trọng từ Gotchas**

Nhìn qua 7 lỗi trên, có thể rút ra 5 nhóm tư duy quan trọng:

| Nhóm        | Bài học                                                               |
| ----------- | --------------------------------------------------------------------- |
| OAuth       | Đăng nhập thành công chưa chắc đã có Access Token                     |
| CSS         | Không phải giá trị CSS nào cũng có thể đọc trực tiếp bằng JavaScript  |
| Browser     | Trình duyệt có Cache, thay đổi code chưa chắc đã thấy ngay            |
| Frontend    | Cần hiểu cách HTML và CSS thực sự hoạt động, không chỉ nhớ thuộc tính |
| File System | Phải hiểu sự khác nhau giữa File thật và Symlink                      |
| MCP         | Token phải đi kèm thông tin vòng đời (Expiration)                     |

## **5. Tại sao Waku lại có Gotchas?**

Đây là điểm đáng học nhất.

Thông thường khi Developer gặp lỗi:

1. Tìm nguyên nhân.
2. Sửa code.
3. Tiếp tục công việc.

Nhưng với Waku, quy trình được nâng cấp:

## **Vòng đời của một Gotcha**

1. **Phát hiện lỗi**

   Developer gặp một vấn đề khó nhận ra.

2. **Tìm nguyên nhân**

   Xác định chính xác cái bẫy kỹ thuật.

3. **Ghi lại bài học**

   Viết Gotcha gồm ngày, vấn đề, cách xử lý và điều kiện xóa.

4. **Chia sẻ kiến thức**

   Developer và AI Agent đọc lại để tránh mắc lỗi tương tự.

5. **Tự động hóa**

   Nếu có thể kiểm tra bằng code, chuyển Gotcha thành Test.

6. **Loại bỏ kiến thức lỗi thời**

   Khi nguyên nhân đã được xử lý triệt để, xóa Gotcha trong PR tương ứng.

## **6. Liên hệ với việc xây dựng AI Agent Harness**

Nếu bạn đang xây dựng một AI Agent Harness, đây là một ý tưởng rất đáng áp dụng.

Hãy tưởng tượng Agent của bạn thường xuyên mắc những lỗi như:

- Gọi API sai định dạng.
- Quên kiểm tra Token hết hạn.
- Đọc nhầm dữ liệu cũ từ Cache.
- Sử dụng thư viện không tương thích.
- Lặp lại một thao tác đã thất bại.

Bạn có thể xây dựng một cơ chế tương tự Gotchas:

- `gotchas.md`: Lưu các lỗi và bài học.
- `AGENTS.md`: Hướng dẫn Agent phải đọc những quy tắc nào.
- `evals/`: Chuyển những lỗi có thể kiểm thử thành test tự động.
- `skills/`: Đóng gói những quy trình xử lý có thể tái sử dụng.

**Điểm mấu chốt:** Đừng chỉ làm cho Agent thông minh hơn bằng cách thêm nhiều Prompt. Hãy làm cho Agent ít mắc lại những sai lầm đã biết.

Đó là sự khác biệt giữa một Agent chỉ biết thực hiện nhiệm vụ và một hệ thống Agent có khả năng tích lũy kinh nghiệm từ quá trình phát triển.
