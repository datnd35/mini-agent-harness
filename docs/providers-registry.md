# **Thêm nhà cung cấp: Registry**

Trạng thái: Đã triển khai ngày 2026-09-22.

Thay thế cho hướng dẫn "thường chỉ cần thêm một dòng trong `PROVIDERS`" tại [conventions §3](https://context/conventions.md?utm_source=chatgpt.com#3-where-new-capability-goes-the-footprint-ladder), vốn đúng với code nhưng chưa phản ánh đầy đủ khối lượng công việc thực tế.

## **Vấn đề**

Tài liệu hướng dẫn quy định rằng việc thêm một provider mới "thường chỉ cần thêm một dòng trong `PROVIDERS`".

Tuy nhiên, hai Pull Request về provider đang mở tại thời điểm viết tài liệu này lại cho thấy điều ngược lại:

```
waku/loop/models.py              Thêm một dòng và một dòng trong KEY_URLS
waku/ops/pricing.py              Thêm một dòng trong PRICING
.env.example                     Thêm một block được generate nhưng vẫn phải chỉnh sửa thủ công
waku/ops/static/logos/<name>.svg Thêm logo
README.md                        Thêm một đề cập
evals/deterministic/…            Thêm từ hai đến bốn file test riêng biệt
```

Có từ 7 đến 9 file nằm trong 3 thư mục, trong đó có 4 file test, chỉ để thực hiện một thay đổi mà tài liệu gọi là "thay đổi một dòng".

Trong tổng số 18 Pull Request đang mở vào ngày 2026-09-22, có 9 Pull Request liên quan đến provider hoặc phần kết nối model. Pull Request cũ nhất đã tồn tại 39 ngày.

Chúng không khó để review, nhưng lại gây mất thời gian khi review. Điều này còn tệ hơn, bởi vì những công việc review nhàm chán thường bị trì hoãn.

## **Thay đổi**

Các provider được chuyển ra khỏi Python và đưa vào file `waku/providers.toml`.

Mỗi provider có một bảng chứa toàn bộ thông tin cần thiết:

- Định dạng giao tiếp (wire format).
- Biến môi trường chứa API key.
- Các model mặc định.
- Cặp model flagship/fast.
- URL catalog.
- Các endpoint theo khu vực.
- Nơi người dùng lấy API key.
- Giá cả ước tính.

```
[anthropic]
kind = "anthropic"
key_env = "ANTHROPIC_API_KEY"
model = "claude-sonnet-5"
small_model = "claude-haiku-4-5-20251001"
catalog_url = "https://api.anthropic.com/v1/models"
flagship = "claude-opus-4-8"
fast = "claude-sonnet-5"
key_url = "https://console.anthropic.com/settings/keys"
price = [3.0, 15.0]
```

`waku/loop/models.py` tạo `PROVIDERS` và `KEY_URLS` từ file này khi import.

`waku/ops/pricing.py` tạo `PRICING` từ chính những dòng dữ liệu đó.

`waku/integrations.py` vốn đã tự động tạo block trong `.env.example` từ `PROVIDERS`, vì vậy phần này cũng được xử lý tự động mà không cần làm thêm gì.

Những contributor chỉnh sửa file đó bằng tay thực chất đang làm công việc mà generator đã thực hiện.

Giờ đây, việc thêm một provider chỉ cần:

1. Thêm một bảng vào `waku/providers.toml`.
2. Thêm file `waku/ops/static/logos/<name>.svg`.
3. Chạy `python scripts/generate_env_example.py` — đây là bước tự động và CI sẽ kiểm tra kết quả.

Không cần chỉnh sửa bất kỳ file test nào đối với một dòng provider thông thường.

`test_providers.py` vốn đã được tham số hóa dựa trên `PROVIDERS`, còn `test_providers_registry.py` kiểm tra toàn bộ file:

- Mỗi dòng dữ liệu phải đầy đủ.
- Wire format phải tồn tại.
- URL lấy API key phải truy cập được.
- Logo phải tồn tại trên ổ đĩa.
- Phải có thông tin giá.
- Không được có hai provider dùng chung một biến API key.
- Endpoint theo khu vực phải có biến môi trường riêng, thay vì sử dụng chung biến môi trường toàn cục.

Một dòng provider kích hoạt một trong bảy trường tùy chọn (xem phần header của `waku/providers.toml`) là trường hợp ngoại lệ.

Khi thêm provider `waku-platform` được lưu trữ trên nền tảng bên ngoài, cần chỉnh sửa `test_providers.py` và `test_integrations.py`, đồng thời bổ sung `test_platform_provider.py` để kiểm thử những trường mà hai file kia chưa bao phủ.

## **Tại sao chọn TOML thay vì một Python package?**

Provider là dữ liệu.

`tomllib` đã có sẵn trong thư viện chuẩn của Python, vì vậy không cần thêm dependency nào.

Một file dữ liệu cũng không thể thực thi bất kỳ thứ gì khi import. Điều này rất quan trọng khi mục tiêu là cho phép review và merge Pull Request từ người lạ một cách an toàn chỉ bằng cách kiểm tra nhanh nội dung.

TOML cũng giữ lại được các comment.

Những lý do khiến một model ID được cố định (ví dụ `gpt-5.5` thay vì alias `-latest`, hoặc Kimi không có model `k2.7` dạng thông thường) được đặt ngay bên cạnh dòng dữ liệu mà chúng giải thích.

Đó chính là vị trí trước đây của chúng và cũng là nơi chúng nên thuộc về.

## **Những gì không thay đổi**

`Provider` và `ProviderEndpoint` vẫn là các frozen dataclass giống như trước, được xây dựng với cùng các trường dữ liệu khi file này thay thế danh sách viết thủ công.

Trước khi xóa code cũ, registry được tạo ra đã được so sánh từng trường một với danh sách cũ và kết quả hoàn toàn trùng khớp.

Sau đó, `Provider` được bổ sung bảy trường tùy chọn:

- `label`
- `hidden_unless_env`
- `claims_families`
- `catalog_from_base_url`
- `model_env`
- `small_model_env`
- `scoped_credentials`

Mỗi trường đều có giá trị mặc định tương ứng với cách hoạt động hiện tại của tất cả provider khác và chỉ được sử dụng bởi provider `waku-platform` được lưu trữ trên nền tảng bên ngoài.

Một provider không sử dụng bất kỳ wire format nào trong hai định dạng hiện có vẫn cần code và vẫn cần một đề xuất triển khai (proposal).

Thay đổi này giúp giảm chi phí cho trường hợp phổ biến, chứ không loại bỏ quy trình review đối với những trường hợp đặc biệt.
