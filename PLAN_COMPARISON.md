# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 17/20 | 20/20 |
| Số dòng của plan | 92 | 144 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Chia nhỏ trách nhiệm mô-đun: tự viết gộp kiểm tham số và lọc vào route (3 task), agent tách riêng tệp lọc độc lập (4 task) | Plan tự viết: `Task 2: Bổ sung đọc tham số và lọc kết hợp cho GET /tasks`; Plan của agent: `Task 2: Tạo mô-đun kiểm tra tham số truy vấn và lọc danh sách việc` và `Task 3: Gắn bộ lọc vào handleListTasks và cập nhật docs/api.md` | Plan của agent tốt hơn vì tách `src/utils/task-filter.js` giúp kiểm thử đơn vị bằng `node -e` ngay từ Task 2 trước khi chạm vào tầng HTTP route ở Task 3, đồng thời giữ `src/routes/tasks.js` gọn đúng quy ước chỉ xuất hàm `handle...`. |
| Độ phủ lệnh kiểm các tiêu chí biên của spec: tự viết đạt 17/20, agent đạt 20/20 | Plan tự viết: `Task 2` và `Task 3`; Plan của agent: `Task 3: Gắn bộ lọc vào handleListTasks và cập nhật docs/api.md` và `Task 4: Thêm bộ test tự động cho trường hợp biên và đầu vào sai` | Plan của agent tốt hơn vì liệt kê đầy đủ lệnh `try-request.js` cho cả các ca biên lẻ như chỉ truyền `due_from`, chỉ truyền `due_to`, `q=Binh` và `assignee_id=99`, giúp người thực thi không bỏ sót trường hợp nào. |
| Độ ngắn gọn của tài liệu: tự viết 92 dòng, agent 144 dòng | Plan tự viết: `Task 1` đến `Task 3`; Plan của agent: `Task 1` đến `Task 4` | Plan tự viết ngắn gọn hơn (92 dòng so với 144 dòng) nên đọc lướt nhanh hơn, nhưng đổi lại bỏ bớt 3 lệnh kiểm riêng lẻ của spec. |

## 3. Kết luận

Từ 3 đến 5 câu, mỗi câu một gạch đầu dòng và dẫn ít nhất một con số trong bảng mục 1. Có một câu nói lần sau mình tự viết plan sẽ làm khác điều gì.

- Cả hai bản plan đều đạt 0 task kiểm mơ hồ và 0 tham chiếu ngược thứ tự phụ thuộc trên tổng số 3 task (plan tự viết) và 4 task (plan của agent).
- Plan của agent chia thành 4 task (144 dòng) thay vì 3 task (92 dòng) nhờ tách riêng bước xây dựng mô-đun lọc và bước tích hợp vào HTTP route.
- Về độ phủ kiểm tra, plan của agent bao phủ trọn 20/20 tiêu chí truy vấn của spec, cao hơn mức 17/20 của plan tự viết.
- Lần sau khi tự viết plan, mình sẽ tách riêng tầng xử lý dữ liệu thuần khỏi hàm route (tăng từ 3 lên 4 task) và rà soát từng dòng tiêu chí của spec để độ phủ lệnh kiểm đạt đủ 20/20 trước khi bắt tay vào code.
