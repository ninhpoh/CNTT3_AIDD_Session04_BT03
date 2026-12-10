# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: ...
- Lớp: ...
- Chế độ đã dùng trong Antigravity (Fast hay Planning): ...
- Cài đặt hỏi trước đã bật: ...
- Ngày làm: 2026-12-10
- Hình thức thực hiện: Có sử dụng Antigravity (agent tự thực hiện toàn bộ chỉnh sửa trong `todo.js`, không phải tự sửa code bằng tay).

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list` > `../ban_luu.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` (mã thoát 0) |
| Kiểm tra diff | `git status` & `git diff --stat` | `todo.js \| 17 +++++++++++++++--` (chỉ sửa `todo.js`; `YEU_CAU.md` là tệp đề bài có sẵn) |
| Chạy thật: mở lại việc #1 | `node todo.js undone 1` | `Đã mở lại #1: Đặt phòng họp` |
| Chạy thật: xem danh sách | `node todo.js list` | `#1 [ ] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| Chạy thật: thiếu ID | `node todo.js undone` | `Thiếu số việc.` (mã thoát 1) |
| Chạy thật: ID không hợp lệ | `node todo.js undone abc` | `Số việc không hợp lệ: "abc".` (mã thoát 1) |
| Chạy thật: ID không tồn tại | `node todo.js undone 999999` | `Không có việc #999999.` (mã thoát 1) |
| Chạy thật: việc chưa xong | `node todo.js undone 2` | `Việc #2 chưa hoàn thành.` (mã thoát 1) |
| Khôi phục dữ liệu ban đầu | `node todo.js done 1` | `Đã xong #1: Đặt phòng họp` |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay khi agent báo xong | Đạt `8/8` tình huống (lệnh cũ `add`/`list`/`done`, `undone` thành công, `list` hiện `[ ]`, không ảnh hưởng việc khác, và 4 trường hợp lỗi). |
| Diff (tệp nào bị đổi) | Chạy `git status` và `git diff --stat` / `git diff` | Agent chỉ sửa duy nhất `todo.js` (`+15/-2` dòng: thêm hàm `undone(args)`, thêm `undone` vào `commands` và chuỗi `Cách dùng`). `HOP_DONG.md`, `kiem_tra.js`, `NHAT_KY.md` không bị đụng tới. (`YEU_CAU.md` đã được sửa trước đó khi nhận đề). |
| Tự chạy app | Chạy lần lượt `undone 1`, `list`, `undone`, `undone abc`, `undone 999999`, `undone 2`, rồi `done 1` | `undone 1` in đúng `Đã mở lại #1: Đặt phòng họp` và đổi `#1` thành `[ ]`; 4 ca lỗi đều in đúng 1 dòng lý do, trả về mã thoát `1` và không làm đổi `todos.json`. |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone(args)` và đăng ký trong `commands` ở `todo.js` | Giữ | Đáp ứng đúng `HOP_DONG.md` và `YEU_CAU.md`, xử lý đủ 4 ca lỗi, không đổi hành vi `add`/`list`/`done`. |
| Cập nhật dòng thông báo `Cách dùng` thêm `\| undone <số>` | Giữ | Nhất quán với các lệnh hiện có khi người dùng nhập sai tên lệnh. |
| Không có tệp dư thừa hay thay đổi ngoài phạm vi | Giữ | Agent tuân thủ đúng ràng buộc chỉ sửa `todo.js`. |

## 4. Số liệu

- Số lượt em gửi cho agent: 1 (một lượt giao yêu cầu, không cần lượt sửa lỗi)
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (ở lượt thực hiện lệnh `undone`, agent chỉ sửa `todo.js`)
- Có sử dụng Antigravity hay phải tự sửa code: Có sử dụng Antigravity hoàn toàn, không phải tự sửa code bằng tay.
