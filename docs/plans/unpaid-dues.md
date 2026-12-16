# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc `git diff`, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người đang trong nhóm chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Tạo `src/dues.js` chứa hàm `unpaidLines(entries, members, month)` trả về mảng các dòng cần in. `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines`, in kết quả và đặt mã thoát. Dữ liệu trong `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn, không viết hàm mới.
- Lệnh mới tính toán trong tệp riêng ở `src/`; `src/app.js` chỉ nối lệnh.
- Lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/`; không cài thêm gói npm.
- Agent không tự commit: xong mỗi task thì dừng để Nam xem diff.
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Tạo `src/dues.js` tính số tiền còn thiếu và tạo các dòng in

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` từ `src/ledger.js`; `monthLabel` từ `src/month.js`; `vnd` từ `src/format.js`; `samePerson` từ `src/people.js`.
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Tạo `src/dues.js` và viết `unpaidLines`**

Lọc các khoản của tháng bằng `entriesOfMonth(entries, month)`, chỉ giữ khoản nộp (`amount > 0`), bỏ qua khoản chi (`amount < 0`). Nếu tháng chưa có khoản nộp nào thì trả về một dòng `Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.` (dùng `monthLabel(month)`). Ngược lại, duyệt từng thành viên có `active === true` theo đúng thứ tự trong `members`, cộng dồn các khoản nộp khớp tên bằng `samePerson`; ai có tổng nhỏ hơn `MONTHLY_DUES` thì tạo dòng `- <tên>: còn thiếu <số tiền>` (dùng tên trong `members` và `vnd`). Nếu không ai thiếu thì trả về một dòng `Tháng <MM/YYYY>: mọi người đã nộp đủ.`; nếu có người thiếu thì dòng đầu là `Tháng <MM/YYYY>: <số người> người chưa nộp đủ (mức 100.000 đ)` kèm các dòng còn thiếu.

- [ ] **Step 2: Kiểm hàm `unpaidLines` trên sổ thật và chạy test cũ**

Run: `node -e "const { loadEntries, loadMembers } = require('./src/ledger'); const { unpaidLines } = require('./src/dues'); console.log(unpaidLines(loadEntries(), loadMembers(), '2026-11').join('\n'));"`
Expected (mã thoát 0):
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `npm test`
Expected (mã thoát 0): `# pass 6`, `# fail 0`.

- [ ] **Step 3: Dừng để Nam xem diff**

Dừng lại, không sang Task 2 để Nam đọc `git diff` và tự lưu thay đổi.

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` cho các tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` từ `src/dues.js` (Task 1); `loadEntries`, `loadMembers` từ `src/ledger.js`; `parseMonth` từ `src/month.js`.
- Produces: nhánh `command === 'unpaid'` trong `src/app.js` in từng dòng từ `unpaidLines` và trả mã thoát 0.

- [ ] **Step 1: Nối nhánh `unpaid` trong `src/app.js`**

Import `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`. Khi `command === 'unpaid'` và `parseMonth(monthText)` hợp lệ, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log` và trả về `0`. Cập nhật dòng báo lệnh không có để liệt kê `total, unpaid`.

- [ ] **Step 2: Kiểm các trường hợp tháng hợp lệ theo spec**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

- [ ] **Step 3: Dừng để Nam xem diff**

Dừng lại, không sang Task 3 để Nam đọc `git diff` và tự lưu thay đổi.

---

### Task 3: Bổ sung báo lỗi thiếu tháng và tháng sai dạng cho lệnh `unpaid`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: nhánh `command === 'unpaid'` trong `src/app.js` (Task 2); `parseMonth` từ `src/month.js`.
- Produces: thông báo lỗi qua `console.error` và mã thoát 1 khi thiếu tháng hoặc tháng sai dạng `YYYY-MM`.

- [ ] **Step 1: Kiểm tra đối số tháng trong nhánh `unpaid` của `src/app.js`**

Nếu `monthText === undefined`, in `Cách dùng: node src/app.js unpaid <YYYY-MM>` qua `console.error` và trả về `1`. Nếu `parseMonth(monthText)` trả về `null`, in `Tháng không hợp lệ: <monthText> (cần dạng YYYY-MM, ví dụ 2026-11)` qua `console.error` và trả về `1`.

- [ ] **Step 2: Kiểm hai trường hợp lỗi đầu vào theo spec**

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

- [ ] **Step 3: Dừng để Nam xem diff**

Dừng lại, không sang Task 4 để Nam đọc `git diff` và tự lưu thay đổi.

---

### Task 4: Kiểm tra hồi quy phần cũ và tính nguyên vẹn của sổ quỹ

**Files:**
- Test: `src/app.js`
- Test: `src/dues.js`

**Interfaces:**
- Consumes: `src/dues.js` (Task 1) và `src/app.js` (Task 2, Task 3).
- Produces: kết quả kiểm tra `npm test`, lệnh `total` và trạng thái thư mục `data/`.

- [ ] **Step 1: Chạy kiểm tra phần cũ và sổ quỹ**

Run: `npm test`
Expected (mã thoát 0): `# pass 6`, `# fail 0`.

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `git status --short data/`
Expected (mã thoát 0): không in gì (thư mục `data/` không đổi).

- [ ] **Step 2: Dừng để Nam xem diff**

Dừng lại để Nam rà soát toàn bộ `git diff` và `git status` trước khi tự lưu thay đổi.
