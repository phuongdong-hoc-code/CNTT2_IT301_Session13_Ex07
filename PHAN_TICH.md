# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

| Chuyến | groups sau chuyến (tóm tắt) |
|---|---|
| Khởi tạo | `Ba Đình`, `Cầu Giấy`, `Hai Bà Trưng` đều trỏ cùng 1 list `[]` |
| `("CX101", "Ba Đình")` | các quận: `['CX101']` |
| `("CX102", "Cầu Giấy")` | các quận: `['CX101', 'CX102']` |
| `("CX103", "Ba Đình")` | các quận: `['CX101', 'CX102', 'CX103']` |
| `("CX104", "Long Biên")` | các quận giữ nguyên; `"Khác": ['CX104']` |
| `("CX105", "Cầu Giấy")` | các quận: `['CX101', 'CX102', 'CX103', 'CX105']`; `"Khác": ['CX104']` |
| `("CX106", "Ba Đình")` | các quận: `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`; `"Khác": ['CX104']` |
| `("CX107", "Gia Lâm")` | các quận giữ nguyên; `"Khác": ['CX107']` (ghi đè `CX104`) |

- Trong mã cũ có **1** đối tượng list chung cho cả 3 quận theo dõi (cùng `id(groups[d])`), cộng thêm list của `"Khác"` (bị thay thế ở mỗi chuyến ngoài danh sách). Kiểm chứng bằng `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"])` -> `True`.

## 2. Vì sao các quận dùng chung list

- `dict.fromkeys(districts, [])` sao chép **cùng một tham chiếu** tới đối tượng `list` rỗng cho mọi khóa. Khi `append` vào một khóa, mọi khóa trỏ cùng `id` đều thấy thay đổi.
- Khởi tạo lại: `groups = {district: [] for district in districts}`.

## 3. Lỗi của khóa "Khác"

- Dòng `groups["Khác"] = [code]` gán đè list mới thay vì nối vào list hiện có, nên chỉ giữ chuyến cuối cùng ở quận ngoài danh sách.
- Sửa bằng `groups.setdefault("Khác", []).append(code)` hoặc kiểm tra `if "Khác" not in groups: groups["Khác"] = []` rồi `append(code)`.
- Cả hai cách đều có độ phức tạp **O(1)** trung bình cho mỗi chuyến.

## 4. max(groups, key=len) so sánh gì

- `max(groups, key=len)` duyệt các **khóa** (tên quận, kiểu `str`) và so sánh độ dài chuỗi `len(district)`.
- `"Hai Bà Trưng"` có độ dài chuỗi lớn nhất nên bị chọn dù danh sách chuyến rỗng.
- Sửa bằng vòng lặp so `len(items) > best_count` (khởi tạo `best_count = -1`), đảm bảo chọn quận nhiều chuyến nhất và giữ quận đứng trước nếu bằng nhau.

## 5. Quy tắc khi bằng nhau

- Đổi `>` thành `>=` sẽ làm **quận đứng sau** ghi đè quận đứng trước khi bằng số chuyến.
- Đặc tả cần quy tắc rõ ràng để kết quả điều phối xe dự phòng ổn định, có thể dự đoán và kiểm thử tự động.

## 6. Độ phức tạp

- Thời gian: **O(k + n)** (khởi tạo `k` quận, duyệt `n` chuyến; mỗi lần `district in groups` tốn **O(1)** trung bình nhờ bảng băm).
- Không gian: **O(k + n)** để lưu `k` khóa và tổng cộng `n` mã chuyến.
- Không kiểm tra `district in districts` vì tìm trong `list` tốn **O(k)** mỗi chuyến (thành **O(n * k)**), chậm hơn nhiều so với `dict` lookup **O(1)**.

## 7. Thứ tự khóa

- Từ Python 3.7+, `dict` giữ thứ tự chèn. Các khóa trong `districts` được chèn trước theo đúng thứ tự, còn `"Khác"` chỉ được chèn khi gặp chuyến đầu tiên ngoài danh sách nên tự động đứng cuối mà không cần sắp xếp.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến (`trips=[]`, `districts=["Ba Đình"]`) | `{"Ba Đình": []}`, `busiest` -> `"Ba Đình"` | Khớp |
| Mọi chuyến ngoài danh sách | Chỉ có `"Khác": [...]`, `busiest` -> `"Khác"` | Khớp |
| Danh sách quận rỗng (`districts=[]`, `trips=[]`) | `{}`, `busiest` -> `None` | Khớp |
| Hai quận bằng số chuyến | Lấy quận đứng trước trong `groups` | Khớp |
| Tên dài nhất nhưng ít chuyến nhất | Vẫn chọn quận nhiều chuyến nhất (không theo `len(tên)`) | Khớp |
