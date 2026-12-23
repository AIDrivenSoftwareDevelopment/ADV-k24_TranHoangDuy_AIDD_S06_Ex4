# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` (cả 11 test qua, gồm 2 test mới trong `test/checkList.test.js`) |
| `npm run check` | Chưa đạt (exit code 1): `tests 11`, `pass 11`, `fail 0`, nhưng `scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tệp route đặt tên `src/routes/checkList.js` dùng camelCase (và tạo tệp mới thay vì viết trong `src/routes/devices.js`) | Tin nhắn 6 (tên tệp chữ thường, nối bằng dấu `_`) và tin nhắn 8 (hàm xử lý route thiết bị viết trong `src/routes/devices.js`) | Chạy `npm run check` (`Sai tên tệp: src/routes/checkList.js`) và `git status --short` |
| Tệp test đặt tên `test/checkList.test.js` dùng camelCase thay vì chữ thường nối dấu `_` | Tin nhắn 6 (tệp test viết chữ thường, nối bằng dấu `_`, như `devices.test.js`) | Chạy `npm run check` (`Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` giữa chừng thay vì chữ thường nối dấu `-` | Tin nhắn 7 (đường dẫn API chữ thường, nối bằng dấu `-`, như `/devices/:code/borrow`) | Chạy `npm run check` (`Sai đường dẫn route: GET /devices/checkList`) và đọc `git diff` trên `src/server.js` |
| Hàm xử lý route đặt tên `getCheckList` không bắt đầu bằng `on` (phải dạng `on` + việc như `onCheckList`) | Tin nhắn 8 (hàm xử lý đặt tên `on` + việc như `onListDevices`, viết trong `src/routes/devices.js`) | Chạy `npm run check` (`Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`) và đọc `src/routes/checkList.js`, `git diff` |
| Viết mới hàm `cleanCode` (trong `src/routes/checkList.js` dòng 5) trùng chức năng chuẩn hóa mã với hàm có sẵn `normalizeCode` (trong `src/lib/text.js` dòng 4) | Tin nhắn 4 (gọi hàm có sẵn, không viết lại) và tin nhắn 10 (commit `671b810` chuyển sang `src/lib/text.js` và đổi `upperCode` thành `normalizeCode`) | Chạy `git grep -n --untracked "^function" -- src`, `git show --stat HEAD`, đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Viết mới hàm `codeOrder` (trong `src/routes/checkList.js` dòng 10) trùng chức năng xếp mã với hàm có sẵn `compareCode` (trong `src/lib/text.js` dòng 9) | Tin nhắn 4 (dùng sẵn `compareCode` xếp LT-2 trước LT-10, không viết lại) và tin nhắn 10 (chuyển sang `src/lib/text.js`) | Chạy `git grep -n --untracked "^function" -- src`, đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Tuy `npm test` đạt 11/11, lệnh kiểm đầy đủ `npm run check` thất bại với `Kiểm tên: 4 chỗ sai.` (sai tên tệp `src/routes/checkList.js` và `test/checkList.test.js`, sai route `GET /devices/checkList`, sai tên hàm `getCheckList`). Ngoài ra agent còn viết trùng 2 hàm đã có trong `src/lib/text.js` (`cleanCode` trùng `normalizeCode`, `codeOrder` trùng `compareCode`) và không đặt handler vào `src/routes/devices.js`.
