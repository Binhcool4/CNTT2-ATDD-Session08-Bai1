# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: Google Antigravity (cùng Triệu Quốc Bình) · Người duyệt: Triệu Quốc Bình · Trạng thái: Đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là thành viên dùng màn hình "Việc của nhóm" trên app di động (và chị Linh khi họp nhóm đầu tuần), mình muốn tìm việc theo một phần tên và lọc kết hợp theo người phụ trách, trạng thái hoàn thành và khoảng ngày hạn, để tìm nhanh việc cần xem mà không bị sót khi gõ không dấu, chữ hoa hay thừa khoảng trắng.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự hiện có (hoặc mã lỗi).

1. Tìm theo một phần tên việc có dấu: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, trả về việc #1, #5.
2. Tìm không phân biệt chữ hoa, chữ thường (Caps Lock): `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, trả về việc #1, #5.
3. Tìm khi gõ tiếng Việt không dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, trả về việc #1, #5.
4. Tìm không dấu với chữ `đ`: `node scripts/try-request.js GET "/tasks?q=cai dat"` → HTTP 200, trả về việc #6.
5. Tìm khi thừa dấu cách ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"` → HTTP 200, trả về việc #1, #5.
6. Ô tìm gửi giá trị rỗng (người dùng xóa hết chữ): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trả đủ 6 việc #1, #2, #3, #4, #5, #6.
7. Ô tìm chỉ chứa khoảng trắng coi như chưa tìm: `node scripts/try-request.js GET "/tasks?q=%20%20%20"` → HTTP 200, trả đủ 6 việc #1, #2, #3, #4, #5, #6.
8. Tìm không có kết quả khớp trong `title`: `node scripts/try-request.js GET "/tasks?q=khong-co-viec"` → HTTP 200, trả về mảng rỗng `[]`.
9. Chỉ tìm trong `title`, không tìm sang tên người phụ trách: `node scripts/try-request.js GET "/tasks?q=Binh"` → HTTP 200, trả về mảng rỗng `[]`.
10. Lọc theo người phụ trách (`assignee_id`): `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, trả về việc #2, #3.
11. Lọc theo `assignee_id` nguyên dương hợp lệ nhưng chưa có việc nào: `node scripts/try-request.js GET "/tasks?assignee_id=99"` → HTTP 200, trả về mảng rỗng `[]`.
12. Lọc theo khoảng hạn từ ngày đến ngày (tính cả hai ngày biên, loại việc #4 có `due_date: null`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-09&due_to=2026-12-14"` → HTTP 200, trả về việc #2, #3, #5.
13. Lọc chỉ có mốc bắt đầu `due_from` (loại việc #4 chưa đặt hạn): `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, trả về việc #3, #6.
14. Lọc chỉ có mốc kết thúc `due_to` (loại việc #4 chưa đặt hạn): `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, trả về việc #1, #2.
15. Kết hợp tìm không dấu và lọc trạng thái chưa xong: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"` → HTTP 200, trả về việc #5.
16. Kết hợp lọc người phụ trách và hạn trong tuần (việc #4 của thành viên #1 chưa đặt hạn nên không tính): `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, trả về mảng rỗng `[]`.
17. Đầu vào sai cho `assignee_id` (không phải số nguyên dương hoặc rỗng): `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
18. Đầu vào sai cho ngày lọc hạn (ngày không có thật hoặc sai dạng `YYYY-MM-DD`): `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY`.
19. Khoảng ngày hạn bị ngược (`due_from` lớn hơn `due_to`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY`.
20. Gửi tham số lạ server không hỗ trợ (tránh gõ nhầm tên tham số mà server lờ đi): `node scripts/try-request.js GET "/tasks?status=open"` → HTTP 400, mã lỗi `INVALID_QUERY`.
21. Giữ phần cũ chạy đúng và tuân thủ quy ước tên: `npm run check` → `Kiểm tên: 0 lỗi.`, toàn bộ test qua hết (`fail 0`).

## Ngoài phạm vi
- Tìm kiếm theo tên người phụ trách (chị Linh chốt để lần sau, lần này chỉ tìm trong `title`).
- Sắp xếp danh sách việc (giữ nguyên thứ tự hiện có trong dữ liệu).
- Chia trang (pagination) danh sách việc.
- Thêm route mới hoặc đổi cấu trúc JSON trả về của mỗi việc trong `GET /tasks`.
- Thiết kế giao diện ô tìm kiếm và các nút lọc trên app di động (phần của Hà).

## Quy ước thiết kế đã chốt
- Các tham số truy vấn hợp lệ của `GET /tasks` (viết `snake_case` theo `AGENTS.md`): `q`, `done`, `assignee_id`, `due_from`, `due_to`. Mọi tên tham số khác trả HTTP 400 `INVALID_QUERY`.
- Chuẩn hóa khi so khớp `q` với `title`: bỏ dấu tiếng Việt (`NFD` + đổi `đ/Đ` thành `d`), đổi chữ thường, cắt khoảng trắng hai đầu và gộp nhiều khoảng trắng liên tiếp thành một dấu cách. Nếu sau chuẩn hóa `q` là chuỗi rỗng thì bỏ qua điều kiện tìm tên.
- Kết hợp nhiều bộ lọc theo quan hệ `AND` (kết quả phải thỏa tất cả tham số đang gửi).
- Lọc hạn (`due_from`, `due_to`): dùng `isValidDate` kiểm tra ngày có thật dạng `YYYY-MM-DD`, tính cả ngày biên (`due_from <= due_date <= due_to`), loại mọi việc có `due_date === null`. Nếu cả hai cùng có mặt mà `due_from > due_to` thì trả HTTP 400 `INVALID_QUERY`.
- Cập nhật dòng `GET /tasks` trong `docs/api.md` khi triển khai để Hà gọi đúng tên tham số.
