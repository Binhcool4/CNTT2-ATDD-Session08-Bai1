# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Triệu Quốc Bình
- Lớp: KS24-CNTT2
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): Google Antigravity (Gemini 4 Carbon Medium)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc dự án và hỏi: "Chị Linh và Hà cần tính năng tìm kiếm và lọc danh sách việc trên app để dùng ở màn hình nào, phục vụ nhu cầu gì?" | Câu mở | Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. | Lời Hà |
| 2 | Hỏi: "Ô tìm kiếm cần tìm trong những trường nào (chỉ `title` hay cả tên người phụ trách), và cần xử lý chữ hoa/thường, không dấu, khoảng trắng thừa ra sao?" | Lựa chọn | Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra; người dùng hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. | Lời chị Linh |
| 3 | Hỏi: "Ngoài lọc `done` đã có, Hà muốn lọc thêm theo những tiêu chí nào, kết hợp nhiều bộ lọc ra sao, và việc chưa đặt hạn (`due_date: null`) xử lý thế nào?" | Lựa chọn | Hà: Nút lọc gồm theo người phụ trách, xong hay chưa xong, và theo hạn "từ ngày ... đến ngày ..."; bật nhiều nút cùng lúc thì kết quả phải thỏa hết các nút đang bật. Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. | Lời Hà |
| 4 | Hỏi: "Khi ô tìm có giá trị rỗng, khi không tìm thấy việc nào, hoặc khi app gửi tham số sai/tham số lạ thì API nên trả về như thế nào?" | Lựa chọn | Hà: Khi xóa hết chữ trong ô tìm, app gửi tham số tìm rỗng thì hiện cả danh sách như chưa tìm; không tìm thấy gì trả mảng rỗng `[]`; gửi tham số sai hoặc tham số server không hiểu thì báo lỗi 400 `INVALID_QUERY`. Chị Linh: Lần này chưa cần sắp xếp hay chia trang, giữ nguyên thứ tự hiện nay. | Lời Hà |
| 5 | Nêu 2 cách làm: Cách 1 đặt các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` trên `GET /tasks` và tách hàm lọc riêng trong `src/utils/`; Cách 2 viết toàn bộ logic lọc trực tiếp trong `handleListTasks`. Khuyên chọn Cách 1. Bạn chọn cách nào? | Cách làm | Chọn Cách 1 vì tách mô-đun lọc giúp `handleListTasks` gọn, dễ kiểm thử đơn vị và đúng quy ước `src/routes/*.js` chỉ xuất hàm `handle...`. | Đồng ý đề xuất |
| 6 | Trình bày lại thiết kế tham số (`q`, `done`, `assignee_id`, `due_from`, `due_to`), quy tắc chuẩn hóa không dấu, xử lý `due_date: null` và lỗi `400 INVALID_QUERY`, rồi hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Đúng rồi. | Mình quyết (đã đối chiếu đủ `requester-notes.md`) |
| 7 | Báo đã ghi spec vào `docs/specs/task-search-filter.md` gồm đủ User story, Tiêu chí chấp nhận (21 tiêu chí kèm lệnh `try-request.js`) và Ngoài phạm vi, dừng chờ duyệt. | Khác | Mình duyệt spec. Dừng ở đây, chưa lập plan. | Mình quyết (sau khi chạy `check.mjs spec` đạt 7/7) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Ô tìm kiếm chỉ tìm một phần chuỗi trong `title`, chưa tìm theo tên người phụ trách (lời chị Linh).
- Tìm kiếm không phân biệt chữ hoa/chữ thường, hỗ trợ gõ không dấu (kể cả `đ/Đ`) và bỏ/gộp khoảng trắng thừa ở đầu, cuối, giữa các từ (lời Hà).
- Đặt tên 5 tham số truy vấn `snake_case` cho `GET /tasks`: `q`, `done`, `assignee_id`, `due_from`, `due_to` và cập nhật bảng `docs/api.md` khi làm (đề xuất của agent mình đồng ý).
- Kết hợp nhiều bộ lọc cùng lúc theo điều kiện `AND` (kết quả phải thỏa tất cả nút lọc đang bật) (lời Hà).
- Khi lọc theo hạn (`due_from` và/hoặc `due_to`), tính cả ngày biên và loại các việc có `due_date: null` (lời chị Linh).
- Khi tham số tìm `q` rỗng (hoặc chỉ có khoảng trắng) thì coi như chưa tìm, trả danh sách đầy đủ; không có việc khớp thì trả HTTP 200 kèm mảng rỗng `[]` (lời Hà).
- Mọi tham số lạ ngoài 5 tham số trên, hoặc giá trị sai định dạng (`assignee_id` không nguyên dương, ngày không có thật, `due_from > due_to`) đều trả HTTP 400 với mã lỗi `INVALID_QUERY` (lời Hà, đề xuất của agent mình đồng ý).
- Chưa làm sắp xếp và chia trang trong đợt này, giữ nguyên thứ tự việc và cấu trúc JSON như `GET /tasks` hiện tại (lời chị Linh, lời Hà).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 7/7 mục đạt.
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự đối chiếu từng dòng với `requester-notes.md` và đếm tay trên `data/tasks.json` (#1 đến #6); kiểm tra đủ 7/7 nhóm trường hợp biên và kết quả mã lỗi `400 INVALID_QUERY`.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt (độ phủ 20/20 tiêu chí truy vấn).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Plan chia thành 4 task nhỏ đúng thứ tự phụ thuộc (Task 1 chuẩn hóa chuỗi → Task 2 mô-đun lọc → Task 3 gắn vào `handleListTasks` & `docs/api.md` → Task 4 viết test mới), mọi task đều có lệnh `Run:` và `Expected:` cụ thể, dừng đọc diff mà không tự commit đúng quy tắc `AGENTS.md`.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 8 | 0 | Không |
| Plan | 1 | 0 | Không |
