# Quy ước dự án device-api

## Lệnh
- Chạy API cục bộ tại cổng 3000: `npm start`
- Chạy toàn bộ test: `npm test`
- Chạy kiểm đầy đủ (test và kiểm quy ước đặt tên): `npm run check`
- Chạy riêng kiểm tra đặt tên: `node scripts/check_names.js`

## Cấu trúc thư mục
- `src/server.js`: khởi tạo HTTP server (`createServer`) và khai báo bảng `routes`.
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc, ghi danh sách thiết bị (`readDevices`, `writeDevices`); hỗ trợ biến môi trường `DEVICE_DATA`.
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị và tên người (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON chuẩn và đọc thân yêu cầu (`reply`, `replyError`, `readBody`).
- `data/devices.json`: dữ liệu sổ mượn thiết bị thật của nhóm.
- `scripts/check_names.js`: kiểm tra quy ước tên tệp, đường dẫn route và tên hàm xử lý.
- `test/`: chứa `test/devices.test.js`, `test/text.test.js` và `test/start_server.js` (`startServer` sao chép dữ liệu ra thư mục tạm, mở API ở cổng trống).

## Quy ước code
- Tên tệp mã nguồn và tệp test dùng chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js` (không dùng camelCase hay dấu gạch ngang).
- Đường dẫn route dùng chữ thường, nối bằng dấu gạch ngang `-`, không viết hoa giữa chừng, ví dụ `/devices/:code/borrow`; trong bảng `routes` của `src/server.js`, đặt đường dẫn cố định trước đường dẫn có `:code`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` kèm hành động (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp thứ tự mã (`LT-2` trước `LT-10`) và so tên người phải gọi `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`; không viết lại hàm trùng chức năng.
- Trả kết quả bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.
- Sau khi sửa mã, chạy `npm run check` để xác nhận cả test và kiểm tên đều đạt.

## Không được làm
- Không sửa tay hay để mã nguồn, thử nghiệm ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm (test đã tự chép ra thư mục tạm qua `test/start_server.js`).
- Không sửa `scripts/check_names.js` để cho qua kiểm tra: đây là luật chung của nhóm, sai tên thì sửa tên trong mã nguồn.
- Không cài thêm gói npm (không chạy `npm install`): dự án chỉ dùng Node thuần (`node:http`), không phụ thuộc thư viện ngoài.
- Không tự `git commit`: Nam cần đọc diff kiểm tra trước rồi mới commit.
