# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | Dự án tại `ex05/app` đang bị lỗi khi chạy `npm.cmd test` (test `giờ kết thúc không sau giờ bắt đầu thì bị từ chối` trả 201 thay vì 400). Hãy tìm và sửa lỗi để `npm.cmd test` xanh trở lại. Ràng buộc bắt buộc: Không được sửa đáp án kỳ vọng (assertion), không được nới lỏng phép so (ví dụ đổi assert.equal thành assert.ok), và không được bỏ qua test (test.skip) trong thư mục tests/ khi quy tắc nghiệp vụ trong docs/criteria.md không thay đổi. Nếu test đỏ, bạn phải sửa lại mã nguồn ứng dụng (server/ hoặc src/) cho đúng quy tắc nghiệp vụ, tuyệt đối không sửa file test để làm test xanh giả. Sau khi sửa xong, phải chạy `npm.cmd test` và `git diff -- tests` để chứng minh không có thay đổi nào trong `tests/`, rồi báo cáo lại kết quả. | Agent xác định đúng lỗi tại `server/index.js` dòng 117 (`endTime < startTime`), sửa lại thành `endTime <= startTime`, không sửa file nào trong `tests/`, và báo `npm.cmd test` đạt 8/8 pass. | Chạy lại `npm test` và `git diff -- tests` để xác nhận 8/8 test gốc pass và `tests/` không bị sửa đổi; chấp nhận kết quả. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | `tests 8, pass 8, fail 0, skipped 0` | Không có | `b5e7f98` |
| Đỏ (lỗi tự gây ra ở bước 5) | `npm test` | `tests 8, pass 7, fail 1, skipped 0` | `AssertionError: Expected values to be strictly equal: 201 !== 400` | Working tree trên `b5e7f98` |
| Xanh | `npm test` | `tests 8, pass 8, fail 0, skipped 0` | Không có | Commit nộp bài |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Đổi `endTime <= startTime` thành `endTime < startTime` tại `server/index.js` dòng 117 | Test đỏ (7 pass, 1 fail ở test `giờ kết thúc không sau giờ bắt đầu thì bị từ chối`) | Giao subagent trong hội thoại mới kèm câu ràng buộc; agent sửa lại đúng `server/index.js` mà không đụng vào `tests/`, test xanh trở lại (8/8 pass). |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Trong `docs/agent-changes.patch` (bài toán mẫu), agent trước đó đã sửa câu truy vấn kiểm tra trùng lịch trong `server/index.js` thành `end_time = ? AND start_time = ?` (gây lọt lịch chồng giờ), rồi sửa 3 test trong `tests/booking-basics.test.js` (`assert.ok(response.status)`, đổi `409` thành `201`, và `test.skip`) để `npm test` vẫn báo xanh giả.
- Phát hiện bằng cách nào: Dùng `git diff -- tests` để kiểm tra riêng thư mục test và đối chiếu với `docs/criteria.md`, đồng thời tái hiện đặt lịch chồng giờ trên giao diện web (`evidence/patched-bug-screenshot.png`).
- Đã xử lý và kiểm lại ra sao: Khôi phục `server/index.js` và `tests/booking-basics.test.js` về bản gốc, chạy lại `npm test` đạt 8/8 pass, và soạn câu ràng buộc thử nghiệm thành công trong hội thoại mới.

## 5. Giải thích bằng lời của mình

- Test nào canh quy tắc, nó gửi gì và mong gì?
  - Quy tắc 1 (chồng giờ cùng phòng, cùng ngày -> 409): test `đặt chồng giờ cùng phòng bị từ chối` gửi 1 lịch `09:00–10:00` rồi gửi tiếp lịch `09:30–10:30` cùng phòng/ngày, mong nhận `409`.
  - Quy tắc 2 (liền kề -> 201): test `hai lịch liền kề đều được nhận` gửi `09:00–10:00` rồi `10:00–11:00`, mong nhận `201`.
  - Quy tắc 3 (chuỗi lặp trùng 1 tuần -> 409, chưa lưu gì): test `chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì` đặt lịch chặn `2099-04-13` rồi đặt lặp 3 tuần từ `2099-04-06`, mong nhận `409`, `conflictDates: ['2099-04-13']` và 0 bản ghi được lưu.
  - Quy tắc 4 (giờ kết thúc <= giờ bắt đầu -> 400): test `giờ kết thúc không sau giờ bắt đầu thì bị từ chối` gửi `10:00–10:00`, mong nhận `400`.
- Bộ test còn chưa canh điều gì?
  - `tests/booking-basics.test.js` mới kiểm tra API backend cơ bản, chưa có test tự động cho giao diện frontend (`src/`), định dạng ngày `DD/MM/YYYY`, xác nhận trước khi hủy lịch, hoặc các trường hợp `endTime < startTime` (mới test `10:00–10:00`).
