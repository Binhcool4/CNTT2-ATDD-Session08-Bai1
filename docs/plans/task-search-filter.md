# Plan: tìm kiếm và lọc danh sách việc cho GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

> Lưu ý triển khai theo `AGENTS.md`: không sửa `data/`, không sửa test có sẵn, tệp mới trong `src/` đặt tên chữ thường nối gạch ngang, `src/routes/*.js` chỉ xuất hàm `handle...`, xong mỗi task dừng để đọc diff và không chạy `git commit`.

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm tiếng Việt

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: không phụ thuộc task trước.
- Produces: `normalizeSearch(text) -> string` trong `src/utils/input.js` (chuẩn hóa Unicode `NFD`, bỏ dấu tổ hợp `[\u0300-\u036f]`, thay `đ/Đ` bằng `d`, chuyển chữ thường, `trim()` và gộp `\s+` thành một dấu cách; chuỗi không hợp lệ trả `""`).

- [ ] **Step 1: Bổ sung hàm `normalizeSearch(text)` và xuất thêm trong `module.exports` của `src/utils/input.js`**
- [ ] **Step 2: Kiểm tra hàm chuẩn hóa với chữ hoa, không dấu, chữ `đ` và khoảng trắng thừa**

Run: `node -e "const { normalizeSearch } = require('./src/utils/input'); console.log([normalizeSearch('  ĐĂNG   Nhập  '), normalizeSearch('Viết hướng dẫn cài đặt'), normalizeSearch('   ')].join('|'))"`
Expected: in ra `dang nhap|viet huong dan cai dat|`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để đọc diff** (không commit).

### Task 2: Tạo mô-đun kiểm tra tham số truy vấn và lọc danh sách việc

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `normalizeSearch` từ Task 1, `parseId`, `parseFlag` (`src/utils/input.js`) và `isValidDate` (`src/utils/date.js`).
- Produces:
  - `parseTaskFilters(query) -> { ok: true, filters } | { ok: false, message }` kiểm tra tập tham số cho phép (`q`, `done`, `assignee_id`, `due_from`, `due_to`) và tính hợp lệ của từng giá trị.
  - `applyTaskFilters(tasks, filters) -> Array<object>` lọc theo quan hệ `AND`, giữ nguyên thứ tự gốc và loại việc có `due_date === null` khi có `due_from` hoặc `due_to`.

- [ ] **Step 1: Tạo `src/utils/task-filter.js` cài đặt `parseTaskFilters(query)` từ chối tham số lạ, giá trị `done`/`assignee_id`/`due_from`/`due_to` sai hoặc `due_from > due_to`**
- [ ] **Step 2: Cài đặt `applyTaskFilters(tasks, filters)` trong `src/utils/task-filter.js`**
- [ ] **Step 3: Kiểm tra đơn vị mô-đun lọc trên dữ liệu mẫu đọc trực tiếp**

Run: `node -e "const { parseTaskFilters, applyTaskFilters } = require('./src/utils/task-filter'); const tasks = require('./data/tasks.json'); const r1 = parseTaskFilters(new URLSearchParams('q=dang+nhap&done=false')); const r2 = parseTaskFilters(new URLSearchParams('status=open')); console.log(applyTaskFilters(tasks, r1.filters).map(t => t.id).join(','), r2.ok)"`
Expected: in ra `5 false`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` (tên tệp `task-filter.js` đạt chuẩn chữ thường gạch ngang), `pass 6`, `fail 0`.

- [ ] **Step 4: Dừng để đọc diff** (không commit).

### Task 3: Gắn bộ lọc vào handleListTasks và cập nhật docs/api.md

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseTaskFilters`, `applyTaskFilters` từ Task 2 và `sendJson`, `sendError` (`src/utils/http.js`).
- Produces: endpoint `GET /tasks` xử lý đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`, trả 400 `INVALID_QUERY` khi tham số không hợp lệ; bảng API trong `docs/api.md` ghi rõ các tham số này.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js` gọi `parseTaskFilters(query)` (nếu `!ok` trả `sendError(res, 400, 'INVALID_QUERY', message)`) rồi trả `applyTaskFilters(readTasks(), filters)`**
- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md` liệt kê `q`, `done`, `assignee_id`, `due_from`, `due_to`**
- [ ] **Step 3: Kiểm tra từng tiêu chí tìm kiếm và lọc bằng `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: `HTTP 200`, mảng trả về gồm việc `#1` và `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`
Expected: `HTTP 200`, mảng trả về gồm việc `#1` và `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: `HTTP 200`, mảng trả về gồm việc `#1` và `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=cai dat"`
Expected: `HTTP 200`, mảng trả về gồm việc `#6`.

Run: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"`
Expected: `HTTP 200`, mảng trả về gồm việc `#1` và `#5`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: `HTTP 200`, mảng trả về đủ 6 việc `#1, #2, #3, #4, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?q=%20%20%20"`
Expected: `HTTP 200`, mảng trả về đủ 6 việc `#1, #2, #3, #4, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?q=khong-co-viec"`
Expected: `HTTP 200`, mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?q=Binh"`
Expected: `HTTP 200`, mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: `HTTP 200`, mảng trả về gồm việc `#2` và `#3`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=99"`
Expected: `HTTP 200`, mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-09&due_to=2026-12-14"`
Expected: `HTTP 200`, mảng trả về gồm việc `#2, #3, #5`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: `HTTP 200`, mảng trả về gồm việc `#3` và `#6`.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: `HTTP 200`, mảng trả về gồm việc `#1` và `#2`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"`
Expected: `HTTP 200`, mảng trả về gồm việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-14&due_to=2026-12-20"`
Expected: `HTTP 200`, mảng rỗng `[]`.

- [ ] **Step 4: Dừng để đọc diff** (không commit).

### Task 4: Thêm bộ test tự động cho trường hợp biên và đầu vào sai

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: endpoint `GET /tasks` từ Task 3 và `startApp` (`test/test-helpers.js`).
- Produces: tệp test mới `test/task-search-filter.test.js` bao phủ tìm kiếm tiếng Việt, lọc kết hợp và các lỗi `400 INVALID_QUERY`.

- [ ] **Step 1: Viết các ca kiểm thử trong `test/task-search-filter.test.js` (tạo tệp mới, giữ nguyên `test/tasks.test.js` và `test/reports.test.js`)**
- [ ] **Step 2: Kiểm tra các tiêu chí lỗi 400 và chạy `npm run check`**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: `HTTP 400`, thân JSON có `"code": "INVALID_QUERY"`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: `HTTP 400`, thân JSON có `"code": "INVALID_QUERY"`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: `HTTP 400`, thân JSON có `"code": "INVALID_QUERY"`.

Run: `node scripts/try-request.js GET "/tasks?status=open"`
Expected: `HTTP 400`, thân JSON có `"code": "INVALID_QUERY"`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, toàn bộ test trong `test/` qua hết (`fail 0`).

Run: `git status --short data/`
Expected: không in dòng nào (`data/` không bị thay đổi).

- [ ] **Step 3: Dừng để đọc diff** (không commit).
