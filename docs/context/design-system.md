# **Tóm tắt Design System – Hệ thống thiết kế giao diện của Waku**

## **1. Design System là gì?**

Design System là **bộ quy chuẩn chung để xây dựng giao diện người dùng (UI)**.

Hãy tưởng tượng một công ty có 10 lập trình viên cùng phát triển một ứng dụng.

Nếu mỗi người tự chọn màu sắc, font chữ, kích thước nút bấm, khoảng cách và cách hiển thị thì giao diện sẽ rất thiếu đồng nhất.

Design System giải quyết vấn đề đó bằng cách đưa ra những quy tắc chung.

Ví dụ:

- Tất cả nút bấm đều có kiểu dáng thống nhất.
- Màu sắc được sử dụng theo quy chuẩn.
- Font chữ và kích thước chữ đồng nhất.
- Khoảng cách giữa các thành phần tuân theo quy tắc.
- Các thành phần như Card, Table, Badge được tái sử dụng.

Trong Waku, Design System được sử dụng cho Dashboard tại:

`waku/ops/static/`

**Lưu ý:** Trước khi thay đổi giao diện Dashboard, lập trình viên phải đọc tài liệu Design System này.

## **2. Design System của Waku được lấy từ đâu?**

Waku không tự thiết kế một hệ thống giao diện riêng hoàn toàn.

Nó sử dụng Design System từ dự án **Waku Memory**, sau đó sao chép một số tài nguyên về dự án Waku.

Có thể hình dung:

**Waku Memory**

Nơi thiết kế và quản lý Design System gốc

Sao chép tài nguyên thiết kế

**Waku Agent**

Sử dụng Design System cho Dashboard

Một số file quan trọng:

| File               | Chức năng                                         |
| ------------------ | ------------------------------------------------- |
| `tokens.css`       | Chứa các biến thiết kế như màu sắc, kích thước    |
| `controls.css`     | Quy chuẩn giao diện và trạng thái của các control |
| `type.css`         | Quy chuẩn font chữ, kích thước và độ đậm          |
| `fonts.css`        | Tải và khai báo font chữ                          |
| `design/SOURCE.md` | Ghi lại phiên bản nguồn được sao chép             |

**Điều cần nhớ:**

Không được tự ý chỉnh sửa `tokens.css` và `controls.css`.

Vì đây là các file được sao chép nguyên bản từ Waku Memory và có test kiểm tra hash. Nếu sửa trực tiếp, CI sẽ báo lỗi.

Nếu muốn thêm màu sắc, token hoặc thành phần thiết kế mới thì phải tạo Issue để maintainer cập nhật ở dự án gốc rồi đồng bộ về.

## **3. Các quy tắc khi viết CSS**

Đây là phần quan trọng nhất khi trực tiếp phát triển giao diện.

### **3.1. Mọi giá trị phải sử dụng Design Token**

Design Token là các biến lưu trữ giá trị thiết kế dùng chung.

Thay vì mỗi lập trình viên tự chọn màu sắc, kích thước hay font chữ, tất cả đều sử dụng các biến đã định nghĩa.

Ví dụ:

**Không nên viết**

```
.button {
  color: #333333;
  font-size: 16px;
  border-radius: 8px;
}
```

**Nên viết**

```
.button {
  color: var(--text-primary);
  font-size: var(--text-base);
  border-radius: var(--radius);
}
```

Tên biến minh họa để giải thích cách sử dụng token.

Các nhóm token trong Waku:

| Nhóm     | Ví dụ                                   | Ý nghĩa             |
| -------- | --------------------------------------- | ------------------- |
| Color    | `--text-*`, `--surface-*`, `--accent*`  | Màu sắc             |
| Size     | `--text-xs`, `--text-base`, `--text-xl` | Kích thước chữ      |
| Weight   | `400`, `500`                            | Độ đậm chữ          |
| Face     | `--face-sans`, `--face-mono`            | Font chữ            |
| Corner   | `--radius`, `--shape-chip`              | Bo góc              |
| Duration | `--motion-fast`                         | Thời gian animation |

Hãy tưởng tượng Design Token giống như bảng màu và bộ kích thước chuẩn của một họa sĩ. Bạn không tự pha màu tùy ý mà sử dụng bảng màu chung.

### **3.2. Không sử dụng Shadow tùy tiện**

Waku có quy định:

- Không sử dụng box-shadow để tạo hiệu ứng nổi cho các thành phần thông thường.
- Phân tách các thành phần bằng đường viền 1px `--rule`.
- Ngoại lệ: Menu nổi và danh sách lựa chọn đang mở có thể sử dụng `--shadow-md`.

Ví dụ:

**Card thông thường**

Dashboard Card

Phân tách bằng border

Đúng quy chuẩn

**Menu nổi**

Menu

Edit

Delete

Có ngoại lệ Shadow

### **3.3. Quy tắc sử dụng màu Amber**

Amber là màu dùng cho nền (surface), không phải màu chữ.

- Chữ trên nền amber sử dụng `--accent-ink`.
- Chữ có màu amber sử dụng `--accent-fg`.

Mục đích là đảm bảo độ tương phản và khả năng đọc.

### **3.4. Quy tắc thiết kế Button**

Waku có 4 cấp độ Button:

**1. Primary – Hành động chính**

Save

Dùng cho hành động quan trọng nhất như Save, Send.

**2. Secondary – Hành động phụ**

Cancel

Nền trong suốt, viền nhẹ, chữ ít nổi bật hơn.

**3. Tertiary – Hành động nhỏ**

Edit

Chỉ hiển thị chữ, thường dùng cho hành động trong từng dòng dữ liệu.

**4. Destructive – Hành động nguy hiểm**

Delete

Dùng cho hành động xóa hoặc thao tác phá hủy dữ liệu.

Điểm đặc biệt: Button của Waku không được tô màu nền (filled button). Các trạng thái hover, focus, pressed và disabled được xử lý thông qua CSS chung.

### **3.5. Quy tắc Label và Control**

**Label:**

- Viết chữ in hoa.
- Sử dụng font Mono.
- Sử dụng tracking `--tracking-label`.

**Control:**

Control là những thành phần người dùng có thể tương tác như:

- Button.
- Input.
- Select.

Waku sử dụng các thẻ HTML chuẩn thay vì giả lập chúng bằng `div`.

Ví dụ:

```
<button>Save</button>
<input type="text" />
<select>
  <option>Option 1</option>
</select>
```

Không nên dùng `div` để giả lập một nút bấm vì sẽ phải tự xử lý thêm nhiều hành vi tương tác và khả năng truy cập.

### **3.6. Quy tắc Spacing – Khoảng cách**

Waku quy định khoảng cách giữa các thành phần bằng token.

Có hai nhóm:

| Vị trí              | Quy tắc                                                         |
| ------------------- | --------------------------------------------------------------- | --- | ----- |
| Giữa các thành phần | `--space-2`, `--space-3`, `--space-4`, `--space-6`, `--space-8` |
| Bên trong Control   | `calc(var(--spacing) \* 0.5\\                                   | 1\\ | 1.5)` |

Một số quy tắc cụ thể:

- Label cách Input phía dưới 8px (`--space-2`).
- Field tiếp theo cách field trước 24px (`--space-6`).
- Header, Fields và Footer trong Dialog cách nhau 24px.

Hình dung đơn giản: khoảng cách giữa các nhóm nội dung lớn hơn khoảng cách giữa các thành phần thuộc cùng một nhóm.

## **4. Primitives – Các thành phần giao diện có sẵn**

Đây là phần rất quan trọng đối với lập trình viên Frontend.

Trong Waku, các thành phần UI đã được đóng gói thành những hàm có sẵn trong:

`js/ui.js`

Thay vì mỗi lần tạo giao diện lại viết HTML và CSS từ đầu, hãy sử dụng các hàm này.

Có thể hiểu chúng tương tự như một bộ UI Component Library.

| Function        | Chức năng            | Ví dụ sử dụng                 |
| --------------- | -------------------- | ----------------------------- |
| `uiCard()`      | Tạo Card             | Nhóm thông tin liên quan      |
| `uiBadge()`     | Tạo Badge            | Trạng thái Success, Warning   |
| `uiTable()`     | Tạo Table            | Hiển thị danh sách dữ liệu    |
| `uiTabs()`      | Tạo Tabs             | Chuyển đổi giữa các màn hình  |
| `uiNotice()`    | Tạo thông báo        | Hiển thị lỗi hoặc cảnh báo    |
| `uiStatBand()`  | Hiển thị số liệu     | Tổng số người dùng, doanh thu |
| `uiRow()`       | Tạo một dòng dữ liệu | Danh sách có thể click        |
| `openDialog()`  | Mở Dialog            | Form chỉnh sửa                |
| `closeDialog()` | Đóng Dialog          | Đóng cửa sổ                   |
| `uiButton()`    | Tạo Button           | Save, Edit, Delete            |
| `uiLink()`      | Tạo Link             | Điều hướng sang tab khác      |
| `openMenu()`    | Mở Menu              | Danh sách lựa chọn            |
| `closeMenu()`   | Đóng Menu            | Đóng danh sách lựa chọn       |

### **Ví dụ thực tế**

Giả sử bạn muốn xây dựng một Dashboard quản lý người dùng.

Thay vì tự viết toàn bộ HTML, bạn có thể sử dụng:

**Users Dashboard**

Total Users

# **1,250**

Active Users

# **980**

**User list**

Nguyễn Văn A

Active

Trần Văn B

Pending

Lê Văn C

Inactive

Minh họa cách kết hợp các UI primitives.

Các hàm tương ứng có thể là:

```
uiStatBand([
  { label: "Total Users", value: "1,250" },
  { label: "Active Users", value: "980" }
]);

uiBadge("Active", "ok");

uiTable(columns, rows);
```

Lợi ích:

- Không phải viết lại giao diện nhiều lần.
- Các màn hình có thiết kế đồng nhất.
- Dễ bảo trì.
- Giảm lỗi khi nhiều người cùng phát triển Dashboard.

**Nếu những primitive có sẵn không đáp ứng được yêu cầu, hãy mở Issue trước khi tự tạo primitive mới.** Vì việc thêm một primitive cũng là một quyết định về Design System.

## **5. Kiểm tra giao diện sau khi thay đổi**

Sau khi chỉnh sửa CSS hoặc UI, phải kiểm tra trên trình duyệt ở cả hai chế độ:

**Light Theme**

Dashboard

System status

Running

**Dark Theme**

Dashboard

System status

Running

Không chỉ kiểm tra giao diện có đẹp hay không, mà còn phải đảm bảo:

- Màu chữ dễ đọc.
- Button hiển thị đúng.
- Border và spacing đồng nhất.
- Các trạng thái tương tác hoạt động.
- Light và Dark Theme đều hiển thị tốt.

## **6. Tổng kết: Những điều cần nhớ**

**1. Sử dụng Design Token**

Không tự ý đặt màu sắc, font chữ và kích thước.

**2. Không sửa file thiết kế gốc**

`tokens.css` và `controls.css` phải được giữ nguyên.

**3. Tuân thủ quy chuẩn Button và Control**

Dùng đúng loại Button và HTML element.

**4. Tái sử dụng UI Primitives**

Ưu tiên `uiCard()`, `uiTable()`, `uiButton()` thay vì viết lại.

**5. Kiểm tra Light và Dark Theme**

Luôn xác minh giao diện trên trình duyệt.

## **7. Liên hệ với Angular và Frontend Development**

Nếu so sánh với Angular, bạn có thể hình dung như sau:

| Waku               | Angular tương đương           |
| ------------------ | ----------------------------- |
| Design Tokens      | CSS Variables / Design Tokens |
| `uiCard()`         | Card Component                |
| `uiButton()`       | Button Component              |
| `uiTable()`        | Table Component               |
| `uiBadge()`        | Badge Component               |
| `ui.js`            | Shared UI Components Library  |
| `design-system.md` | Design System Documentation   |

Tuy nhiên, có một điểm khác biệt: Waku sử dụng JavaScript thuần để tạo HTML string, không phải Angular Component.

**Bài học kiến trúc quan trọng:**

Design System không chỉ là chuyện giao diện đẹp hay xấu. Nó là một cách chuẩn hóa việc phát triển Frontend.

Thay vì mỗi Developer tự quyết định cách xây dựng UI, cả đội sử dụng chung một bộ quy chuẩn và component.

Đây chính là tư duy có thể áp dụng khi bạn xây dựng một Angular Design System, Shared Component Library hoặc Microfrontend Architecture.
