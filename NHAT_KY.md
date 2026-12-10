# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: Nguyễn Quang Huy
- Lớp: CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Không áp dụng — môi trường hiện tại là Codex, không phải Antigravity.
- Cài đặt hỏi trước đã bật: Không áp dụng. Mọi lệnh và thay đổi tệp được ghi lại trong phiên làm việc này.
- Ngày làm: 10/12/2026
- Ghi chú: Không có phiên Antigravity khả dụng trong môi trường hiện tại, nên em tự thêm hàm `undone` theo mẫu hàm `done`, đúng phương án dự phòng của đề, rồi thực hiện đủ các bước kiểm chứng.

## 1. Các lệnh đã chạy, kết quả đọc được

| Bước | Lệnh | Kết quả |
|---|---|---|
| Kiểm tra môi trường | `node kiem_moi_truong.js` | Node 24.22.1, Git, `user.name` và `user.email` đều `ĐẠT`; máy sẵn sàng. |
| Tạo điểm xuất phát | `git init`, `git add .`, `git commit -m "Điểm xuất phát"` | Tạo commit `c13367d Điểm xuất phát`. |
| Commit khung yêu cầu | `git add YEU_CAU.md`, `git commit -m "Yêu cầu: lệnh undone"` | Tạo commit `0f23827 Yêu cầu: lệnh undone` trước khi sửa app. |
| Tạo dữ liệu mẫu | `node todo.js add "Đặt phòng họp"`; `node todo.js add "Gửi lịch demo"`; `node todo.js done 1` | Tạo hai việc; #1 đã xong, #2 chưa xong. |
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | Bản lưu có `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`. |
| Trước khi thêm `undone` | `node kiem_tra.js` | `5/8 tình huống đạt`, đúng trạng thái ban đầu được đề mô tả. |
| Sau khi thêm `undone`: bộ kiểm tra | `node kiem_tra.js` | Cả 8 dòng đều `ĐẠT`; tổng `8/8 tình huống đạt`. |
| Kiểm tra phạm vi tệp | `git status --short` | Chỉ hiện `M todo.js` trước khi điền nhật ký. |
| Xem thống kê thay đổi | `git diff --stat` | `todo.js | 17 +++++++++++++++--`; 1 tệp đổi, 15 dòng thêm, 2 dòng sửa. |
| Chạy thật thành công | `node todo.js undone 1` | In `Đã mở lại #1: Đặt phòng họp`. |
| Xem sau khi mở lại | `node todo.js list` | Hiện `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`; #2 giữ nguyên. |
| Chạy thật trường hợp lỗi | `node todo.js undone 2` | In đúng một dòng `Việc #2 chưa xong.` và trả mã thoát 1. |
| Đưa dữ liệu về trạng thái cũ | `node todo.js done 1` | In `Đã xong #1: Đặt phòng họp`. |
| Sau khi kiểm tra: bản sau | `node todo.js list > ../ban_sau.txt` | Tạo bản sau khi đã đưa dữ liệu về đúng trạng thái bước lưu trước. |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì và trả mã 0: hai bản giống nhau. |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay sau khi thêm `undone`. | 8/8 tình huống đạt, gồm lệnh cũ, mở lại thành công, chỉ đổi đúng việc và bốn trường hợp lỗi không làm đổi dữ liệu. |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` trước khi điền nhật ký. | Chỉ `todo.js` bị sửa; không có tệp ngoài phạm vi bị agent tạo hoặc thay đổi. |
| Tự chạy app | Chạy `undone 1`, `list`, rồi thử lỗi `undone 2`; sau đó phục hồi #1 và so hai bản lưu. | #1 đổi từ `[x]` về `[ ]`, #2 giữ nguyên; lỗi in một dòng và mã 1; bản trước và bản sau giống hệt. |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` kiểm tra thiếu số, số sai, việc không tồn tại và việc chưa xong trước khi gọi `save` | Giữ | Các nhánh lỗi đều in một dòng, mã 1 và không thay đổi dữ liệu; bộ kiểm tra đạt. |
| Hàm `undone` chỉ gán `task.done = false` cho việc tìm được | Giữ | Chạy thật và test đều xác nhận chỉ việc được chỉ định thay đổi. |
| Thêm `undone` vào bảng `commands` và dòng hướng dẫn sử dụng | Giữ | Cần để gọi được lệnh mới; ba lệnh cũ vẫn đạt kiểm tra hồi quy. |
| Không có thay đổi nào ngoài `todo.js` trước khi ghi nhật ký | Giữ | Phù hợp ràng buộc của `YEU_CAU.md`; không có tệp thừa cần loại bỏ. |

## 4. Số liệu

- Số lượt em gửi cho agent: 1 lượt giao yêu cầu; không cần lượt sửa.
- Bộ kiểm tra ngay khi agent báo xong: 8/8.
- Bộ kiểm tra sau khi em xử lý: 8/8.
- Agent có sửa tệp nào ngoài `todo.js` không: Không.

## 5. Git log

Kết quả trước commit cuối (commit `Thêm lệnh undone` được tạo ngay sau khi hoàn tất nhật ký này):

```text
0f23827 Yêu cầu: lệnh undone
c13367d Điểm xuất phát
```
