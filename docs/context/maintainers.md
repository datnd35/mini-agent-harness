# **Tóm tắt Maintainers – Quy trình quản lý và phát hành dự án Waku**

## **1. Maintainers là gì?**

Maintainers là những người chịu trách nhiệm quản lý và duy trì dự án phần mềm.

Nếu Contributor là người đóng góp code, thì Maintainer là người chịu trách nhiệm đảm bảo những đóng góp đó đủ chất lượng để đưa vào sản phẩm chính thức.

Hãy tưởng tượng một dự án Open Source giống như một công ty phần mềm:

- **Contributor:** Developer đóng góp tính năng, sửa lỗi.
- **Maintainer:** Người review code, quyết định chấp nhận hay từ chối thay đổi.
- **Repository:** Nơi lưu trữ toàn bộ source code.
- **Release:** Phiên bản chính thức được phát hành cho người dùng.

Tài liệu này hướng dẫn Maintainer cách review Pull Request, quản lý cộng đồng, merge code và phát hành phiên bản mới.

**Lưu ý:** Đây là tài liệu nội bộ dành cho Maintainer, Contributor thông thường không cần đọc.

## **2. Giao tiếp với Sean**

Sean là người quản lý dự án và có một nguyên tắc giao tiếp:

**Be concise – Ngắn gọn, đi thẳng vào vấn đề.**

Khi báo cáo:

- Nêu kết luận trước.
- Không cần mở đầu dài dòng.
- Không lặp lại những thông tin đã biết.
- Chỉ giải thích thêm khi được yêu cầu.

Ví dụ:

Không nên:

"Xin chào Sean, sau khi xem xét toàn bộ nội dung Pull Request và phân tích các thay đổi, tôi nhận thấy có một số vấn đề..."

Nên:

"PR #123 sửa lỗi OAuth nhưng thiếu test cho trường hợp Token hết hạn. Tôi đề xuất yêu cầu chỉnh sửa."

## **3. Bắt đầu mỗi phiên làm việc bằng Community Queue**

Đây là một nguyên tắc rất quan trọng.

Mỗi khi bắt đầu một phiên làm việc mới, Maintainer phải kiểm tra các Pull Request và Issue đang chờ xử lý trước khi làm bất cứ việc gì khác.

Chạy hai lệnh:

```
gh pr list --state open
gh issue list --state open
```

Trong đó:

- `gh pr list`: Xem các Pull Request đang mở.
- `gh issue list`: Xem các công việc hoặc lỗi đang chờ giải quyết.

### **Phải báo cáo những gì?**

Tạo bảng ngắn gọn:

| Thông tin | Ý nghĩa             |
| --------- | ------------------- |
| Number    | Số thứ tự PR/Issue  |
| Title     | Tiêu đề             |
| Author    | Người tạo           |
| Size      | Quy mô thay đổi     |
| CI State  | Trạng thái kiểm thử |
| Age       | Đã tồn tại bao lâu  |

Ngoài ra cần phát hiện:

- Lockfile bị thay đổi không liên quan.
- PR liên kết sai Issue.
- Branch bị `BEHIND`, tức là chưa cập nhật theo nhánh gốc.

### **Thứ tự review**

Nguyên tắc là **Smallest first – Review những thay đổi nhỏ nhất trước.**

Sau khi báo cáo, đề xuất thứ tự xử lý rồi dừng lại chờ Sean.

Không được tự ý review và merge hàng loạt.

## **4. Review Pull Request theo 4 bước**

Maintainer phải review từng PR một, sử dụng đúng 4 phần:

1. **What this is – PR này làm gì?**

   Giải thích bằng ngôn ngữ đơn giản, không cần đưa toàn bộ code diff.

2. **Why this is important – Tại sao cần thay đổi?**

   Nêu vấn đề thực tế mà PR giải quyết, không chỉ nói lợi ích chung chung.

3. **How do I test this – Kiểm tra như thế nào?**

   Đưa ra các lệnh có thể copy và chạy trực tiếp. Phải nói rõ đã chạy những lệnh nào.

4. **Merge / modify / close, and why – Quyết định thế nào?**

   Chọn một trong ba phương án:
   - Merge: Chấp nhận.
   - Modify: Yêu cầu chỉnh sửa.
   - Close: Đóng PR.

   Giải thích lý do và dừng lại.

**Nguyên tắc quan trọng nhất:**

Sau khi review một PR, phải dừng lại chờ Sean quyết định.

Ví dụ:

- Sean đồng ý kế hoạch review PR #10 không có nghĩa là đồng ý merge.
- Sean đồng ý merge PR #10 không có nghĩa là đồng ý merge PR #11.

Mỗi PR cần có sự chấp thuận riêng.

### **Kiểm tra code an toàn**

Không được dùng:

```
gh pr checkout
```

Thay vào đó, phải sử dụng `pr-worktree` skill để kiểm tra trong một Git Worktree riêng biệt.

Đối với Frontend và TUI:

- Chạy trên port `7778`.
- Không đụng đến ứng dụng đang chạy trên port `7777`.
- Gửi URL cho Sean tự kiểm tra.
- Không được tự merge chỉ dựa vào ảnh chụp màn hình của Agent.

## **5. Giữ các công việc nhỏ cho Contributor**

Đây là một tư duy rất hay về quản lý cộng đồng Open Source.

Một dự án Open Source muốn phát triển cần có những công việc nhỏ để người mới có thể tham gia.

Ví dụ:

- Sửa lỗi nhỏ.
- Bổ sung tài liệu.
- Viết thêm test.
- Cải thiện thông báo lỗi.
- Bổ sung ví dụ sử dụng.

Waku sử dụng nhãn `good first issue` để đánh dấu những công việc phù hợp với người mới.

# **5**

**Số Issue chưa được nhận tối thiểu**

Nếu có ít hơn 5 Issue `good first issue` chưa có người nhận, Maintainer cần chuẩn bị thêm Issue mới.

### **Lấy ý tưởng từ đâu?**

Không tạo công việc một cách tùy tiện.

Hãy tìm từ những vấn đề đã xuất hiện trong quá trình phát triển:

1. Một lỗi được phát hiện khi review nhưng chưa được sửa.
2. Một PR bị từ chối nhưng Contributor được khuyến khích tiếp tục đóng góp.
3. Một vấn đề được ghi trong `docs/status.md` ở mục Known broken nhưng chưa có ai xử lý.

Sau đó sử dụng `seed-issues` skill để tạo bản nháp.

Sean phải duyệt từng Issue trước khi đăng chính thức.

Sau mỗi đợt merge hoặc close PR, cũng phải kiểm tra lại số lượng Issue dành cho người mới.

**Hình dung:** Một dự án giống như một đội bóng. Nếu người mới gia nhập mà không có nhiệm vụ phù hợp, họ sẽ khó hòa nhập và có thể rời đi.

## **6. Merging – Quy trình Merge code**

Waku sử dụng GitHub Branch Protection để bảo vệ nhánh `main`.

Điều đó có nghĩa:

- Không ai được push trực tiếp lên `main`.
- Tất cả thay đổi phải đi qua Pull Request.
- CI phải chạy thành công.
- Maintainer cũng phải tuân thủ quy định giống Contributor.

Quy trình chuẩn:

## **Quy trình đưa code vào Main**

1. **Tạo Branch**
   ```
   git checkout -b feature/new-feature
   ```
2. **Tạo Pull Request**
   ```
   gh pr create --fill
   ```
3. **Theo dõi CI**
   ```
   gh pr checks --watch
   ```
4. **Merge và xóa Branch**
   ```
   gh pr merge --squash --delete-branch
   ```

### **Squash Merge là gì?**

Giả sử bạn có 5 commit trong quá trình phát triển một tính năng:

```
commit 1: create component
commit 2: fix component
commit 3: update styles
commit 4: fix styles
commit 5: add tests
```

Squash Merge gộp chúng thành một commit duy nhất khi đưa vào `main`.

```
main:
  └── feat: add new component
```

Lợi ích:

- Lịch sử Git sạch hơn.
- Dễ theo dõi thay đổi.
- Dễ rollback khi có lỗi.

Nếu gặp lỗi:

```
GH006: Protected branch update failed
```

Đây không phải lỗi cần tìm cách vượt qua. Đó là cơ chế bảo vệ nhánh đang hoạt động đúng.

## **7. Commit và Ship mọi Milestone**

Một quy tắc rất đáng chú ý:

**Khi một Milestone đã hoàn thành và được kiểm tra thành công, hãy commit và đưa nó lên GitHub ngay.**

Không nên:

- Làm quá nhiều thay đổi rồi mới commit.
- Chuyển branch khi vẫn còn code chưa commit.
- Kết thúc phiên làm việc với những thay đổi quan trọng chưa được lưu.

Mỗi Milestone nên có một commit logic riêng và sử dụng `/ship` skill để phát hành thay đổi.

Hình dung đơn giản: Xây xong tầng 1 thì nghiệm thu và lưu lại, sau đó mới tiếp tục xây tầng 2.

## **8. Releases – Phát hành phiên bản**

Đây là phần quan trọng nhất về quản lý sản phẩm.

Waku có một nguyên tắc:

Nguyên tắc cốt lõi

**PyPI không được chậm hơn Main.**

### **PyPI là gì?**

Python Package Index

PyPI là kho thư viện Python, nơi Developer có thể tải và cài đặt thư viện bằng:

```
pip install waku-agent
```

Ví dụ:

- GitHub `main` đã có 20 tính năng mới.
- Nhưng PyPI vẫn phát hành phiên bản cũ.
- Người dùng cài thư viện sẽ nhận code cũ thay vì những tính năng mới.

Đây là vấn đề Waku từng gặp.

Trong quá khứ, phiên bản `0.1.1` đã tồn tại trên PyPI trong khi `main` đã đi trước 67 commits.

Ngoài ra, `v0.1.3` và `v0.1.4` đã được tạo tag và build nhưng chưa upload lên PyPI.

**Bài học:** Tạo Git Tag không đồng nghĩa với việc đã phát hành sản phẩm.

### **8.1. Quản lý Version tại một nơi duy nhất**

Waku chỉ cho phép khai báo version tại:

```
waku/__init__.py
```

`pyproject.toml` sẽ đọc version từ đây:

```
dynamic = ["version"]
```

Tại sao?

Nếu khai báo version ở nhiều nơi, chúng có thể không đồng bộ.

Ví dụ:

```
waku/__init__.py = 0.1.5
pyproject.toml   = 0.1.4
```

Điều này dễ khiến quá trình build và release gặp lỗi.

Waku sử dụng test `test_version.py` để ngăn việc khai báo version thứ hai.

### **8.2. Khi nào cần Release?**

Khi một thay đổi ảnh hưởng đến người dùng được đưa vào `main`, Waku muốn thực hiện Release ngay trong cùng phiên làm việc.

Ngoài ra, đầu mỗi phiên làm việc cần kiểm tra khoảng cách giữa phiên bản Release gần nhất và `main`.

Nếu đáp ứng một trong hai điều kiện:

- Phiên bản cuối cùng đã phát hành cách đây ít nhất 14 ngày và có thay đổi hướng tới người dùng kể từ đó.
- Có ít nhất 10 commits mới, bất kể thời gian.

Thì cần đề xuất phiên bản Release tiếp theo.

Tuy nhiên, Sean phải đồng ý trước khi tăng version hoặc tạo tag.

### **8.3. Tự động kiểm tra Release bằng GitHub Actions**

Waku sử dụng:

`.github/workflows/release-due.yml`

Workflow chạy vào thứ Ba và thứ Sáu.

Nếu đến thời điểm Release, nó sẽ tự tạo Pull Request dạng:

```
release/vX.Y.Z
```

PR này chỉ thay đổi version trong `__version__`.

Sau đó:

1. Mở PR.
2. Nhấn `Approve and run workflows`.
3. Chờ kiểm tra CI.
4. Merge PR.

Khi PR được merge, `release-tag.yml` sẽ tạo Git Tag và kích hoạt `release.yml`.

Nếu bước tạo Tag tự động thất bại thì Maintainer phải tạo tag thủ công.

### **8.4. Quy trình Release hoàn chỉnh**

## **Từ Source Code đến PyPI**

1. **Code được merge vào Main**

   Tính năng mới đã nằm trong source code chính thức.

2. **Tăng Version**

   Ví dụ `0.1.5` thành `0.1.6`.

3. **Tạo Git Tag**
   ```
   git tag v0.1.6
   git push origin v0.1.6
   ```
4. **GitHub Actions chạy Release**

   Chạy test, build package và chuẩn bị phát hành.

5. **Publish lên PyPI**

   Sử dụng Trusted Publishing, không cần lưu PyPI Token.

6. **Tạo GitHub Release**

   Đính kèm các file build và Release Notes.

Hoàn tất phát hành

Điểm quan trọng: Workflow sẽ từ chối phát hành nếu Git Tag và `__version__` không trùng nhau.

### **8.5. Tại sao phải kiểm tra bằng cách cài đặt thật?**

Không nên chỉ mở trang PyPI và nhìn thấy version mới rồi kết luận Release thành công.

Phải kiểm tra thực tế:

```
python -m venv test-release
source test-release/bin/activate

pip install waku-agent
```

Sau đó kiểm tra:

```
import wakuprint(waku.__version__)
```

Cuối cùng, kiểm tra xem file mới được thêm trong phiên bản này có thực sự xuất hiện hay không.

**Hình dung:** Bạn không thể khẳng định một sản phẩm đã giao thành công chỉ vì hệ thống báo đã gửi hàng. Bạn cần kiểm tra người nhận thực sự nhận được hàng.

### **8.6. Thông báo cho người dùng khi có Release**

Một điểm đáng chú ý:

GitHub Star không đồng nghĩa với việc người dùng sẽ nhận được thông báo khi có phiên bản mới.

Chỉ những người Watch Repository và bật thông báo Releases mới nhận được thông báo tương ứng.

Vì vậy, mỗi lần Release cần thêm:

- Một bài đăng trên X.
- Một thông báo trong GitHub Discussions.

AI Agent có thể chuẩn bị nội dung, nhưng Sean là người đăng.

Ngoài ra, PyPI Token cá nhân của Sean tuyệt đối không được giao cho Agent quản lý.

## **9. Syncing Design System – Đồng bộ giao diện**

Phần cuối nói về cách cập nhật Design System.

Nếu muốn thay đổi một Design Token, không được chỉnh trực tiếp trong Waku Agent.

Quy trình:

1. Mở Frontend của Waku Memory.
2. Thay đổi token tại dự án gốc.
3. Commit thay đổi ở Waku Memory.
4. Chạy script đồng bộ.

```
python scripts/sync_design.py \
  <path-to-waku-memory-frontend>
```

Script sẽ:

- Sao chép `tokens.css`.
- Sao chép `controls.css`.
- Cập nhật Hash trong `waku/ops/static/design/SOURCE.md`.

Điều này đảm bảo Waku Agent luôn sử dụng phiên bản Design System được quản lý từ nguồn gốc.

## **10. Tổng kết: 8 nguyên tắc quan trọng**

**1. Kiểm tra Community Queue trước khi làm việc.**

**2. Review từng PR, chờ Sean quyết định.**

**3. Luôn duy trì công việc nhỏ cho Contributor.**

**4. Không bypass Branch Protection.**

**5. Commit mỗi Milestone ngay khi hoàn thành.**

**6. PyPI phải luôn theo kịp Main.**

**7. Kiểm tra Release bằng cách cài đặt thực tế.**

**8. Design System phải đồng bộ từ nguồn gốc.**

## **11. Bài học về AI Agent Harness**

Nếu nhìn dưới góc độ xây dựng AI Agent Harness, tài liệu Maintainers cho thấy một điều rất quan trọng:

**AI Agent không chỉ cần biết viết code. Nó còn cần biết giới hạn quyền hạn, quy trình phê duyệt và trách nhiệm của mình.**

Ví dụ, khi xây dựng Agent quản lý GitHub:

| Năng lực           | Vai trò                                      |
| ------------------ | -------------------------------------------- |
| Repository Monitor | Theo dõi PR và Issue                         |
| PR Reviewer        | Phân tích thay đổi và phát hiện lỗi          |
| Test Runner        | Chạy test và kiểm tra CI                     |
| Release Assistant  | Đề xuất phiên bản mới                        |
| Approval Gate      | Chờ con người phê duyệt hành động quan trọng |

Có thể phân biệt hai nhóm hành động:

- **Agent được tự thực hiện:** Đọc PR, phân tích code, chạy test trong môi trường an toàn, tạo báo cáo.
- **Agent cần con người phê duyệt:** Merge PR cộng đồng, phát hành phiên bản, đăng thông báo chính thức.

Đây chính là tư duy Human-in-the-loop: AI đảm nhận công việc, nhưng con người giữ quyền quyết định ở những bước quan trọng.
