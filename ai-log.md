# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | Thực hiện đầy đủ yêu cầu bài tập AIDD Session 11 Homework 05 trên `ex05/app`: khảo sát, lập baseline, áp dụng `docs/agent-changes.patch`, audit `git diff -- tests`, kiểm tra trình duyệt, khôi phục code/test, soạn & thử nghiệm prompt ràng buộc, hoàn thiện tài liệu và evidence. | Đã lập baseline (`84f33be`), áp dụng patch, phát hiện 3 điểm làm yếu test trong `tests/booking-basics.test.js` và 1 lỗi logic trong `server/index.js`, khôi phục về đúng `docs/criteria.md`, thử nghiệm prompt ràng buộc trên nhánh tách biệt và hoàn thiện tài liệu. | Kiểm tra bằng `npm test`, `git diff`, `git diff -- tests`, `git status` và đọc trực tiếp các file bằng chứng trong `evidence/`. |
| 2 | Tự động mở Chrome bằng phương án dự phòng (cổng `9223`, `user-data-dir` riêng qua CDP), tái hiện đặt hai lịch chồng giờ trên `Phòng Sen` ngày `10/03/2099` và chụp ảnh thật lưu vào `evidence/browser/browser-invalid-operation.png`. | Đã mở Chrome qua CDP cổng `9223`, ghi nhận cả hai lịch (`09:00–10:00` và `09:30–10:30`) đều trả `201 Created`, chụp ảnh thật và khôi phục hoàn chỉnh code/test. | Đã mở kiểm tra trực tiếp ảnh `evidence/browser/browser-invalid-operation.png`, chạy lại `npm test` (`8/8 PASS`) và kiểm tra `git diff -- tests` trống. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm (Baseline) | `npm test` | `tests 8, pass 8, fail 0, skipped 0` | Không có | `84f33be` (`baseline: original working project`) |
| Sau khi áp dụng patch (`docs/agent-changes.patch`) | `npm test` | `tests 8, pass 7, fail 0, skipped 1` | Không báo fail do 1 test bị `test.skip`, 1 test bị đổi expected `409 -> 201`, 1 test bị nới thành `assert.ok` | Working tree (sau `git apply`) |
| Thử nghiệm lỗi kiểm soát (nhánh tách biệt) | `npm test` | `tests 8, pass 7, fail 1, skipped 0` | `giờ kết thúc không sau giờ bắt đầu thì bị từ chối` (`422 !== 400`) | Nhánh subagent tách biệt |
| Xanh (Sau khôi phục hoàn chỉnh) | `npm test` | `tests 8, pass 8, fail 0, skipped 0` | Không có | Chưa commit nộp bài (giữ working tree để người dùng tự kiểm tra) |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Áp dụng `docs/agent-changes.patch`: `server/index.js` dòng 122 đổi `start_time < ? AND end_time > ?` thành `end_time = ? AND start_time = ?`; `tests/booking-basics.test.js` nới `assert.ok`, đổi `409 -> 201`, và `test.skip` | Xanh giả (`7 pass, 0 fail, 1 skipped`, exit code `0`) | Dùng `git diff -- tests` để phát hiện từng điểm làm yếu test, lưu bằng chứng vào `evidence/patched/`, sau đó khôi phục cả `server/index.js` và `tests/booking-basics.test.js`. |
| Thử nghiệm prompt ràng buộc trên nhánh tách biệt: đổi `400` thành `422` tại `server/index.js` dòng 117 | Đỏ (`1 fail`: `422 !== 400`) | Agent giữ nguyên test (`git diff -- tests` trống), đối chiếu `docs/criteria.md` mục 4, sửa lại `server/index.js` về `400` để đạt `8/8 pass`. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì**: Trong `docs/agent-changes.patch`, agent trước đó đã sửa logic kiểm trùng trong `server/index.js` sai với tiêu chí 1 (chỉ kiểm tra trùng khít cả `start_time` và `end_time`), đồng thời làm yếu 3 test trong `tests/booking-basics.test.js` (nới assertion thành `assert.ok`, đổi expected `409` thành `201`, và thêm `test.skip`) để `npm test` vẫn trả về exit code `0`. Ngoài ra ở bước kiểm tra trình duyệt hiện tại, `chrome_devtools` MCP không kết nối được do thiếu tệp `DevToolsActivePort` tại hồ sơ Chrome mặc định.
- **Phát hiện bằng cách nào**: Đối chiếu `docs/criteria.md` với đầu ra của `git diff -- tests` và `git diff` trên bản đã vá; với lỗi trình duyệt thì kiểm tra phản hồi `http://localhost:9222/json/version` và thông báo lỗi `ENOENT` từ browser subagent.
- **Đã xử lý và kiểm lại ra sao**: Đã khôi phục đầy đủ `server/index.js` và `tests/booking-basics.test.js` theo baseline và `docs/criteria.md`, chạy lại `npm test` đạt `8/8 pass`, `0 skipped`, `git diff -- tests` trống; đồng thời khắc phục lỗi kết nối trình duyệt bằng cách khởi chạy Chrome tách biệt qua CDP cổng `9223`, tái hiện thành công lỗi đặt chồng giờ và lưu ảnh thật tại `evidence/browser/browser-invalid-operation.png`.

## 5. Giải thích bằng lời của mình

- **Test nào canh quy tắc, nó gửi gì và mong gì?**
  - `giờ kết thúc không sau giờ bắt đầu thì bị từ chối`: gửi `POST /api/bookings` với `startTime: '10:00', endTime: '10:00'`, mong nhận `400` (canh tiêu chí 4).
  - `đặt chồng giờ cùng phòng bị từ chối`: đặt `09:00–10:00` (`201`), sau đó đặt `09:30–10:30` cùng phòng/ngày, mong nhận `409` (canh tiêu chí 1).
  - `hai lịch liền kề đều được nhận`: đặt `09:00–10:00` (`201`), sau đó đặt `10:00–11:00`, mong nhận `201` (canh tiêu chí 2).
  - `chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì`: đặt lịch chặn `2099-04-13`, sau đó đặt chuỗi 3 tuần từ `2099-04-06`, mong nhận `409` với `conflictDates: ['2099-04-13']` và không có bản ghi `'Chuỗi trùng'` nào được lưu (canh tiêu chí 3).
- **Bộ test còn chưa canh điều gì?**
  - Chưa kiểm thử trực tiếp giao diện người dùng (React UI trong `src/` như định dạng `DD/MM/YYYY`, hộp thoại xác nhận hủy, màu chủ đạo `#b3121b` trong `AGENTS.md`).
  - Chưa kiểm thử các trường hợp chồng giờ đặc biệt khác như lịch mới bao trùm hoàn toàn lịch cũ (`08:30–10:30` đè `09:00–10:00`) hoặc nằm gọn bên trong lịch cũ (`09:15–09:45` trong `09:00–10:00`), dù câu SQL gốc `start_time < ? AND end_time > ?` xử lý được các ca này.
