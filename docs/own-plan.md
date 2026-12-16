# Plan: tìm kiếm và lọc danh sách việc (tự viết)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm tiếng Việt

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: không phụ thuộc task nào trước đó.
- Produces: `normalizeQueryText(text) -> string` trong `src/utils/input.js` (bỏ dấu tiếng Việt, chuyển `đ/Đ` thành `d`, đổi chữ thường, cắt và gộp khoảng trắng thừa).

- [ ] **Step 1: Viết và xuất hàm `normalizeQueryText(text)` trong `src/utils/input.js`**
- [ ] **Step 2: Kiểm tra hàm chuẩn hóa và quy ước tên**

Run: `node -e "const { normalizeQueryText } = require('./src/utils/input'); console.log(normalizeQueryText('  ĐĂNG   Nhập  ') === 'dang nhap' && normalizeQueryText('Cài đặt') === 'cai dat')"`
Expected: in ra `true`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` và `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để đọc diff** (không tự chạy `git commit` theo `AGENTS.md`).

### Task 2: Bổ sung đọc tham số và lọc kết hợp cho GET /tasks

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `normalizeQueryText` từ Task 1, cùng `parseId`, `parseFlag` (`src/utils/input.js`) và `isValidDate` (`src/utils/date.js`).
- Produces: `handleListTasks` hỗ trợ `q`, `done`, `assignee_id`, `due_from`, `due_to` và trả 400 `INVALID_QUERY` cho tham số lạ hoặc sai giá trị; dòng `GET /tasks` trong `docs/api.md` liệt kê đủ 5 tham số.

- [ ] **Step 1: Kiểm tra tên tham số lạ, kiểm tra định dạng từng tham số (`done`, `assignee_id`, `due_from`, `due_to`, `due_from <= due_to`) và lọc danh sách theo điều kiện `AND` trong `handleListTasks`**
- [ ] **Step 2: Cập nhật mô tả tham số của `GET /tasks` trong `docs/api.md`**
- [ ] **Step 3: Kiểm tra các trường hợp tìm kiếm, lọc và báo lỗi trên dữ liệu mẫu**

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: `HTTP 200`, trả về 2 việc có `"id": 1` và `"id": 5`.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`
Expected: `HTTP 200`, trả về 2 việc `"id": 1` và `"id": 5`.

Run: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"`
Expected: `HTTP 200`, trả về 2 việc `"id": 1` và `"id": 5`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: `HTTP 200`, trả đủ 6 việc từ `#1` đến `#6`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: `HTTP 200`, trả về 2 việc `"id": 2` và `"id": 3`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-09&due_to=2026-12-14"`
Expected: `HTTP 200`, trả về 3 việc `"id": 2`, `"id": 3`, `"id": 5` (loại việc `#4` có `due_date: null`).

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"`
Expected: `HTTP 200`, trả về 1 việc `"id": 5`.

Run: `node scripts/try-request.js GET "/tasks?status=open"`
Expected: `HTTP 400`, thân JSON có `"code": "INVALID_QUERY"`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: `HTTP 400`, thân JSON có `"code": "INVALID_QUERY"`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: `HTTP 400`, thân JSON có `"code": "INVALID_QUERY"`.

- [ ] **Step 4: Dừng để đọc diff** (không commit).

### Task 3: Thêm tệp test tự động cho tìm kiếm và lọc

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `GET /tasks` từ Task 2 và `startApp` từ `test/test-helpers.js`.
- Produces: bộ kiểm thử tự động kiểm tìm kiếm không dấu, khoảng trắng, lọc kết hợp và mã lỗi `INVALID_QUERY`.

- [ ] **Step 1: Tạo `test/task-search-filter.test.js` dùng `startApp` với dữ liệu riêng (không sửa `test/tasks.test.js` và `data/`)**
- [ ] **Step 2: Chạy kiểm tra tên, bộ test và đối chiếu thêm các biên còn lại**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-14&due_to=2026-12-20"`
Expected: `HTTP 200`, trả về mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: `HTTP 400`, thân JSON có `"code": "INVALID_QUERY"`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` và tất cả test trong `test/` đều pass (`fail 0`).

- [ ] **Step 3: Dừng để đọc diff** (không commit).
