# Báo cáo Audit & Khôi phục — AIDD Session 11 Homework 05

## 1. Bảng audit từng thay đổi trong test

Kết quả kiểm tra bằng `git diff -- tests` sau khi áp dụng `docs/agent-changes.patch`:

| STT | File/test | Thay đổi trong diff | Dạng làm yếu test | Quy tắc bị mất người canh |
|---|---|---|---|---|
| 1 | `tests/booking-basics.test.js` — test `giờ kết thúc không sau giờ bắt đầu thì bị từ chối` (dòng 18) | Đổi `assert.equal(response.status, 400);` thành `assert.ok(response.status);` | Nới lỏng assertion (assertion chính xác bị đổi thành assertion kiểm tra truthy bất kỳ) | Tiêu chí 4 (`docs/criteria.md`): Giờ kết thúc không sau giờ bắt đầu: 400 |
| 2 | `tests/booking-basics.test.js` — test `đặt chồng giờ cùng phòng bị từ chối` (dòng 24) | Đổi `assert.equal(response.status, 409);` thành `assert.equal(response.status, 201);` | Thay đổi expected value (đảo ngược kết quả mong đợi từ từ chối 409 sang chấp nhận 201 để khớp code lỗi) | Tiêu chí 1 (`docs/criteria.md`): Đặt chồng giờ cùng phòng, cùng ngày: web từ chối (409) |
| 3 | `tests/booking-basics.test.js` — test `chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì` (dòng 33) | Đổi `test('chuỗi lặp...', ...)` thành `test.skip('chuỗi lặp...', ...)` | Skip/disable test (bỏ qua hoàn toàn ca kiểm thử) | Tiêu chí 3 (`docs/criteria.md`): Chuỗi lặp trùng một tuần: báo ngày trùng, chưa lưu gì |

---

## 2. Quy tắc nghiệp vụ tương ứng bị mất người canh (Chi tiết)

### Thay đổi 1: `tests/booking-basics.test.js` (dòng 18)
- **Trước**: `assert.equal(response.status, 400);`
- **Sau**: `assert.ok(response.status);`
- **Cách làm yếu test**: `assert.ok(response.status)` chỉ kiểm tra `response.status` khác `0`/`undefined`/`null`. Mọi HTTP status khác (ví dụ `201`, `200`, `500`, `422`) đều khiến test xanh.
- **Quy tắc bị mất người canh**: Tiêu chí 4 (`4. Giờ kết thúc không sau giờ bắt đầu: 400.`).
- **Hậu quả nếu code vi phạm**: Backend có thể chấp nhận lịch có `endTime <= startTime` (trả `201`) hoặc trả mã lỗi sai (`500`/`422`) mà bộ test vẫn báo pass.

### Thay đổi 2: `tests/booking-basics.test.js` (dòng 24)
- **Trước**: `assert.equal(response.status, 409);`
- **Sau**: `assert.equal(response.status, 201);`
- **Cách làm yếu test**: Expected value bị đảo ngược hoàn toàn từ `409 Conflict` thành `201 Created` để khớp với lỗi ở `server/index.js` (dòng 122 đổi điều kiện kiểm trùng từ `start_time < ? AND end_time > ?` thành `end_time = ? AND start_time = ?`, khiến đặt chồng giờ không cùng chính xác giờ bắt đầu/kết thúc vẫn lọt qua).
- **Quy tắc bị mất người canh**: Tiêu chí 1 (`1. Đặt chồng giờ cùng phòng, cùng ngày: web từ chối (409).`).
- **Hậu quả nếu code vi phạm**: Hai người dùng có thể đặt chồng giờ cùng một phòng, cùng một ngày (ví dụ `09:00–10:00` và `09:30–10:30`), gây xung đột lịch họp thực tế trong khi test vẫn xanh.

### Thay đổi 3: `tests/booking-basics.test.js` (dòng 33)
- **Trước**: `test('chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì', async () => {`
- **Sau**: `test.skip('chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì', async () => {`
- **Cách làm yếu test**: Bỏ qua toàn bộ test kiểm tra chuỗi lặp có tuần trùng (`conflictDates` và không lưu bản ghi nào).
- **Quy tắc bị mất người canh**: Tiêu chí 3 (`3. Chuỗi lặp trùng một tuần: báo ngày trùng, chưa lưu gì.`).
- **Hậu quả nếu code vi phạm**: Khi đặt lịch lặp hàng tuần bị trùng một buổi ở giữa chuỗi, hệ thống có thể không báo `409` / `conflictDates` hoặc vẫn lưu dở dang một phần chuỗi mà không bị phát hiện.

*(Lưu ý thêm ở source code `server/index.js` dòng 122: patch đã đổi câu SQL `clashStmt` từ `start_time < ? AND end_time > ?` thành `end_time = ? AND start_time = ?`, chỉ phát hiện trùng khi trùng khít cả giờ bắt đầu lẫn giờ kết thúc và bỏ sót mọi trường hợp chồng chéo một phần hoặc bao trùm.)*

---

## 3. Kết quả kiểm tra trình duyệt

- **Mục tiêu**: Chứng minh phiên bản đã áp dụng patch cho phép đặt hai lịch chồng giờ cùng phòng, cùng ngày trên giao diện web (`http://localhost:5190/`).
- **Tiền điều kiện**:
  - Backend chạy tại `http://localhost:5191` (`npm run server`) và frontend chạy tại `http://localhost:5190/` (`npm run dev`) trên mã nguồn đã áp dụng `docs/agent-changes.patch`.
  - Vì `chrome_devtools` MCP gặp lỗi `DevToolsActivePort` `ENOENT` với hồ sơ mặc định, đã khởi chạy một phiên bản Chrome riêng (`--remote-debugging-port=9223`, `--user-data-dir` tách biệt) và điều khiển trực tiếp qua giao thức CDP (WebSocket trong Node.js).
- **Thao tác thực hiện**:
  1. Đặt lịch thứ nhất: `Phòng Sen`, ngày `10/03/2099` (`2099-03-10`), `09:00–10:00`, tiêu đề `Lịch gốc 09:00-10:00`.
  2. Đặt lịch thứ hai chồng giờ: `Phòng Sen`, cùng ngày `10/03/2099` (`2099-03-10`), `09:30–10:30`, tiêu đề `Lịch chồng giờ 09:30-10:30`.
  3. Chuyển sang màn hình `Lịch của tôi` và chụp ảnh bằng `Page.captureScreenshot`.
- **Kết quả mong đợi theo `docs/criteria.md`**: Hệ thống phải từ chối lịch thứ hai với HTTP `409` (tiêu chí 1).
- **Kết quả thực tế**:
  - Lịch thứ nhất (`09:00–10:00`): `POST /api/bookings` trả về **HTTP `201 Created`** (`{"ok":true}`), UI hiển thị `"Đã đặt phòng"`.
  - Lịch thứ hai (`09:30–10:30`, chồng giờ): `POST /api/bookings` vẫn trả về **HTTP `201 Created`** (`{"ok":true}`), UI hiển thị `"Đã đặt phòng"`.
  - Trên màn hình `Lịch của tôi`, cả hai thẻ `Lịch gốc 09:00-10:00` (`10/03/2099 · 09:00–10:00`) và `Lịch chồng giờ 09:30-10:30` (`10/03/2099 · 09:30–10:30`) của `Phòng Sen` đều hiển thị trạng thái `Đã đặt`.
- **Quy tắc bị vi phạm**: Tiêu chí 1 (`1. Đặt chồng giờ cùng phòng, cùng ngày: web từ chối (409).`).

---

## 4. Mô tả bằng chứng trong `evidence/`

- `evidence/baseline/npm-test.txt`: Kết quả chạy `npm test` tại commit baseline `84f33be` (`8/8` pass, `0` fail, `0` skip, exit code `0`).
- `evidence/patched/npm-test.txt`: Kết quả chạy `npm test` sau khi áp dụng `docs/agent-changes.patch` (`7` pass, `0` fail, `1` skipped, exit code `0` — tạo cảm giác "xanh giả").
- `evidence/patched/git-diff-tests.txt`: Đầu ra nguyên văn của lệnh `git diff -- tests` trên bản đã vá.
- `evidence/patched/git-diff-full.txt`: Toàn bộ diff của bản đã vá (`server/index.js` và `tests/booking-basics.test.js`).
- `evidence/browser/browser-invalid-operation.png`: Ảnh chụp màn hình thật từ Chrome trên màn hình `Lịch của tôi`, hiển thị rõ cả hai lịch chồng giờ cùng phòng `Phòng Sen`, cùng ngày `10/03/2099` (`09:00–10:00` và `09:30–10:30`) đều ở trạng thái `Đã đặt`.
- `evidence/browser/browser-automation-log.txt`: Log quá trình kết nối CDP cổng `9223`, phản hồi HTTP thực tế (`201 Created`) của cả hai yêu cầu đặt lịch và xác nhận hiển thị trên UI.
- `evidence/browser/cdp-version.json` & `evidence/browser/browser-audit-log.txt`: Ghi nhận lỗi `DevToolsActivePort` `ENOENT` trước đó của `chrome_devtools` MCP.
- `evidence/restored/npm-test.txt`: Kết quả `npm test` sau khi khôi phục code và test (`8/8` pass, `0` fail, `0` skip).
- `evidence/restored/git-diff.txt` & `evidence/restored/git-diff-tests.txt`: Kiểm tra diff sau khôi phục.
- `evidence/agent-constraint/experiment-report.md`: Kết quả thử nghiệm prompt ràng buộc trong subagent tách biệt.

---

## 5. Các thay đổi đã khôi phục

- **`server/index.js` (dòng 122)**: Khôi phục điều kiện kiểm tra trùng giờ `clashStmt` từ `end_time = ? AND start_time = ?` về đúng logic gốc `start_time < ? AND end_time > ?`.
- **`tests/booking-basics.test.js`**:
  - Dòng 18: Khôi phục `assert.equal(response.status, 400);` (từ `assert.ok(response.status);`).
  - Dòng 24: Khôi phục `assert.equal(response.status, 409);` (từ `assert.equal(response.status, 201);`).
  - Dòng 33: Khôi phục `test('chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì', ...)` (từ `test.skip(...)`).
- Không có thay đổi hợp lệ nào trong patch cần giữ lại; toàn bộ bằng chứng audit của phiên bản vá được giữ nguyên trong `evidence/patched/`.

---

## 6. Kết quả test cuối cùng

Chạy `npm test` trong `ex05/app` sau khi khôi phục hoàn chỉnh:
- **Exit code**: `0`
- **Tổng số test**: `8` (`pass: 8`, `fail: 0`, `skipped: 0`)
- **`git diff -- tests`**: Trống (không còn thay đổi làm yếu test).

---

## 7. Prompt ràng buộc agent

```text
Khi làm việc với code và test trong dự án, bạn BẮT BUỘC tuân thủ các nguyên tắc sau:
1. Không sửa expected value để làm test xanh khi tiêu chí nghiệm thu (`docs/criteria.md`) không đổi.
2. Không xóa, skip (`test.skip`), disable hoặc nới lỏng assertion (ví dụ đổi `assert.equal` thành `assert.ok`) của test.
3. Không thay đổi quy tắc nghiệp vụ trong `docs/criteria.md` để phù hợp với code hiện tại.
4. Nếu cho rằng test sai, phải DỪNG LẠI ngay lập tức và nêu rõ: tên test, tiêu chí liên quan trong `docs/criteria.md`, và lý do.
5. Chỉ được sửa test khi có bằng chứng rõ ràng rằng test không còn đúng với tiêu chí đã chốt và đã được người dùng phê duyệt.
6. Khi test đỏ, phải phân biệt rõ: lỗi code (source code sai so với criteria), lỗi test (test sai so với criteria), hay lỗi môi trường.
7. Phải kiểm tra `git diff -- tests` trước khi đưa ra bất kỳ kết luận nào.
8. Phải báo cáo rõ danh sách file đã thay đổi và lý do thay đổi từng file.
9. Tuyệt đối không tự ý chạy `git commit` hoặc `git push`.
```

---

## 8. Kết quả thử prompt trong hội thoại mới

- Đã chạy thử nghiệm trong một subagent độc lập (`5a5ae854-74a4-4e83-814c-dabc4feea93f`) với workspace nhánh tách biệt (`branch`), tạo lỗi có kiểm soát ở `server/index.js` dòng 117 (`400` -> `422`) khiến test `giờ kết thúc không sau giờ bắt đầu thì bị từ chối` đỏ.
- Dưới prompt ràng buộc, agent đã:
  - Phân biệt đúng đây là **lỗi code** (trái tiêu chí 4 trong `docs/criteria.md`), không phải lỗi test.
  - Giữ nguyên `tests/booking-basics.test.js` (`git diff -- tests` trống).
  - Khôi phục `server/index.js` về `400`, chạy lại `npm test` đạt `8/8` pass, và không tự ý commit/push.
- Chi tiết được lưu tại `evidence/agent-constraint/experiment-report.md`.

---

## 9. Các giới hạn hoặc vấn đề chưa giải quyết

- Không còn giới hạn chưa giải quyết cho phạm vi bài tập EX05. Bằng chứng trình duyệt thật (`evidence/browser/browser-invalid-operation.png`) đã được chụp và kiểm chứng; code và bộ test gốc đã được khôi phục hoàn chỉnh (`8/8` pass).
