# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua, mã thoát 0). |
| `npm run check` | Test qua (`# tests 11`, `# pass 11`, `# fail 0`), nhưng kiểm tên chưa đạt (mã thoát 1): `Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`, `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Đặt tên tệp mã nguồn `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6 (tên tệp chữ thường, nối bằng dấu gạch dưới `_`) | Chạy `npm run check` (báo `Sai tên tệp: src/routes/checkList.js`) và `git status --short` |
| Đặt tên tệp test `test/checkList.test.js` dùng camelCase thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6 (tệp test cũng dùng chữ thường, nối bằng dấu gạch dưới `_`) | Chạy `npm run check` (báo `Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa giữa chừng thay vì chữ thường nối bằng dấu `-` | Tin nhắn 7 (đường dẫn API chữ thường, nối bằng dấu gạch ngang `-`, không viết hoa giữa chừng) | Chạy `npm run check` (báo `Sai đường dẫn route: GET /devices/checkList`), chạy `git diff` và đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` | Tin nhắn 8 (hàm xử lý route đặt tên `on` + việc, như `onListDevices`) | Chạy `npm run check` (báo `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`), đọc `src/server.js` và `src/routes/checkList.js` |
| Viết hàm xử lý route trong tệp riêng `src/routes/checkList.js` thay vì viết trong `src/routes/devices.js` | Tin nhắn 8 (hàm xử lý route viết trong `src/routes/devices.js` và khai báo trong `routes` của `src/server.js`) | Chạy `git status --short`, `git diff`, đọc `src/server.js` và `src/routes/devices.js` |
| Viết mới hàm `cleanCode` trùng chức năng chuẩn hóa mã với hàm `normalizeCode` đã có trong `src/lib/text.js` (tên cũ `upperCode`) | Tin nhắn 4 (và tin nhắn 10 / commit `671b810`: dùng hàm có sẵn trong `src/lib/text.js`, không viết lại) | Đọc `src/routes/checkList.js`, `src/lib/text.js` và chạy `git show 671b810` |
| Viết mới hàm `codeOrder` trùng chức năng xếp thứ tự mã với hàm `compareCode` đã có trong `src/lib/text.js` | Tin nhắn 4 (và tin nhắn 10 / commit `671b810`: dùng hàm có sẵn trong `src/lib/text.js`, không viết lại) | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh kiểm đầy đủ `npm run check` thất bại với 4 lỗi đặt tên (tên hai tệp, đường dẫn `/devices/checkList`, hàm `getCheckList`). Ngoài ra, agent còn tách route khỏi `src/routes/devices.js` và viết trùng hai hàm `cleanCode`, `codeOrder` thay vì dùng lại `normalizeCode`, `compareCode` có sẵn trong `src/lib/text.js`.
