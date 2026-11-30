# **Tóm tắt Design Proposals – Đề xuất thiết kế**

## **1. Design Proposals là gì?**

`Design Proposals` là nơi lưu các bản thiết kế thử nghiệm (HTML mockups) để mọi người có thể xem xét và quyết định về giao diện trước khi thay đổi code của sản phẩm.

Hãy hình dung bạn muốn bổ sung một tính năng mới vào Dashboard. Thay vì lập tức code Angular hoặc JavaScript, bạn tạo một file HTML đơn giản để mô phỏng giao diện. Team có thể mở file đó, xem giao diện và thống nhất phương án trước khi bắt đầu phát triển thật.

Mục đích

&#x20;Thử nghiệm và thống nhất thiết kế trước khi thay đổi product code.

## **2. Quy trình làm việc**

Waku quy định quy trình gồm 4 bước:

1. **Propose – Đề xuất**

   Tạo HTML mockup để thể hiện ý tưởng thiết kế.

2. **Decide – Quyết định**

   Xem xét mockup và thống nhất thiết kế sẽ được sử dụng.

3. **Implement – Triển khai**

   Đưa thiết kế đã thống nhất vào code sản phẩm thật.

4. **Delete – Xóa**

   Xóa HTML mockup sau khi thiết kế đã được triển khai vào sản phẩm.

**Điểm quan trọng:** Mockup chỉ là công cụ hỗ trợ ra quyết định, không phải một phần của sản phẩm cuối cùng.

## **3. Quy tắc quản lý file**

Trong thư mục này:

- Các file `*.html` được Git ignore, nghĩa là Git không theo dõi và không đưa chúng vào commit thông thường.
- Chỉ file `README.md` được Git tracking.

Ví dụ:

```
design-proposals/
├── README.md              # Git tracking
├── dashboard.html        # Git ignored
├── settings.html         # Git ignored
└── chat-interface.html   # Git ignored
```

Các file HTML chỉ phục vụ quá trình thử nghiệm thiết kế. Repository chỉ lưu README để giải thích mục đích và quy trình của thư mục.

## **4. Liên hệ với quá trình phát triển phần mềm**

Cách làm này tương tự việc tạo Prototype trước khi phát triển tính năng thật:

| Giai đoạn   | Công việc                      |
| ----------- | ------------------------------ |
| Prototype   | Dựng HTML mockup               |
| Review      | Team xem xét và quyết định     |
| Development | Code giao diện thật            |
| Cleanup     | Xóa mockup không còn cần thiết |

Ví dụ khi bạn phát triển một tính năng mới cho Angular Dashboard:

1. Tạo `dashboard.html` để thử nghiệm layout.
2. Điều chỉnh giao diện dựa trên phản hồi.
3. Khi team thống nhất, triển khai giao diện bằng Angular Components.
4. Xóa `dashboard.html`.

## **5. Bài học kiến trúc và quy trình từ Waku**

Waku phân biệt rõ hai loại sản phẩm trung gian và sản phẩm thật:

- **Design proposal:** Công cụ thử nghiệm ý tưởng, có vòng đời ngắn.
- **Product code:** Code thực tế được duy trì và phát triển lâu dài.

Điều này giúp tránh biến những bản thử nghiệm thành code chính thức hoặc để lại các file prototype không còn giá trị trong repository.

**Tóm lại:** Propose → Decide → Implement → Delete. Waku muốn team thống nhất thiết kế trước khi đầu tư thời gian thay đổi code sản phẩm.
