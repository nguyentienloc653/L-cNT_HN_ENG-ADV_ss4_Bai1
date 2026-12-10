# Yêu cầu cho lệnh `rename`

Họ tên: Nguyễn Tiến Lộc
Lớp: HN_ENG-ADV

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo để đổi tên một việc đã có.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chạy chính là `todo.js` nằm ở thư mục gốc dự án, hiện đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` nằm cùng thư mục với `todo.js`. Mỗi việc khi in bằng `list` có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, chỉ dùng mô-đun có sẵn của Node. Không đổi cách lưu hay cấu trúc của `todos.json`. Giữ nguyên số của việc, trạng thái xong/chưa xong và các việc khác. Tên mới hỗ trợ nhiều từ kể cả khi gõ không có dấu nháy. Ba lệnh cũ `add`, `list`, `done` chạy y như trước. Khi không làm được thì in một dòng nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp": `node todo.js rename 1 Đặt phòng họp lớn` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn`, thoát mã 0, và `list` sau đó hiện `#1 [ ] Đặt phòng họp lớn`.
- Có việc #1 [x] "A" và #2 [ ] "B": `node todo.js rename 1 Gửi lịch demo` đổi tên #1 thành `Gửi lịch demo` (nhận đủ nhiều từ không cần dấu nháy), giữ nguyên `[x]` và việc #2 không đổi khi chạy `list`.
- Số không hợp lệ: `node todo.js rename abc X` in đúng một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Số không có trong danh sách: `node todo.js rename 99 X` in đúng một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Thiếu tên mới: `node todo.js rename 1` in đúng một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Tên mới rỗng: `node todo.js rename 1 "   "` in đúng một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ: `node todo.js add "A"`, `node todo.js done 1`, `node todo.js list` chạy và in kết quả y như trước.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
