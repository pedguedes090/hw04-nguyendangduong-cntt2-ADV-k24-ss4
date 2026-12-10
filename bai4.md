# Bài 4: Không tin lời "đã xong"

Họ tên: NguyễnDăngDương
Lớp: CNTT2

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

## Phần A. Đối chiếu với hợp đồng

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Lệnh `next` in thêm một dòng ngoài mẫu hợp đồng | `ket_qua_lenh.txt`: `DEBUG open = 2` (em chạy lại trên bản `sau/`, thấy đúng dòng này) | Sửa | Hợp đồng chỉ cho in dòng `Việc tiếp theo: ...`; dòng `DEBUG` là in thừa, phải bỏ. |
| Khi mọi việc đã xong, `next` sập thay vì in thông báo | `ket_qua_lenh.txt`: sau `DEBUG open = 0` là `TypeError: Cannot read properties of undefined (reading 'id')`; chạy lại, lệnh thoát mã 1 | Sửa | Hợp đồng: hết việc phải in `Không còn việc nào chưa xong.` và thoát mã 0. Đây là lỗi chức năng, không phải lỗi nhỏ. |
| Agent tự thêm tệp `README.md` | `bao_cao_agent.txt`: "Thêm tệp `README.md` giải thích..." và tệp `ban_giao/README.md` có thật trong bản giao | Loại bỏ | Khung ghi "Chỉ sửa `todo.js`, không thêm tệp khác"; tệp này ngoài phạm vi. |
| Thêm hàm `listOpen()` nhưng không dùng | `diff.txt`: dòng `+function listOpen() {`; trong `next()` agent tự viết `data.tasks.filter(...)` chứ không gọi `listOpen` | Sửa | Hàm thừa làm rối diff; bỏ hàm, giữ code chạy đúng. |
| Lời "các test đều qua" không có bằng chứng | `bao_cao_agent.txt`: "Chạy thử, các test đều qua." Nhưng `ket_qua_lenh.txt` chỉ có `add`, `done`, `next`, `list`, không có lần chạy test nào | Sửa | Không tin lời báo; yêu cầu agent chạy test thật và dán kết quả vào báo cáo. |
| Nhánh đúng khi còn việc chưa xong | `ket_qua_lenh.txt`: `Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Đúng mẫu `Việc tiếp theo: #<số>: <tên việc>`, số nhỏ nhất, chưa xong. |
| Dòng hướng dẫn cách dùng có thêm `| next` | `diff.txt`: `-fail('Cách dùng: ... done <số>')` thành `+fail('Cách dùng: ... done <số> | next')` | Giữ | Cập nhật hợp lý, không đổi hành vi lệnh cũ. |

## Phần B. Kết luận

Trả lại bản này: còn dòng `DEBUG` in ngoài mẫu, sập khi hết việc, thêm `README.md` ngoài phạm vi và một hàm thừa. Câu em gửi lại agent: "Bỏ dòng `DEBUG ...`; khi không còn việc chưa xong, `node todo.js next` phải in `Không còn việc nào chưa xong.` và thoát mã 0 (làm hết việc rồi chạy `next`, không được sập); xóa `README.md` và hàm `listOpen`; chỉ sửa `todo.js`."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
