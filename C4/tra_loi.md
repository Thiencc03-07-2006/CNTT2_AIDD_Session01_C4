# Bài C4 - Lesson 04

## 1. Mục tiêu

Bảo toàn dòng code in thời điểm cập nhật do Nam tự thêm trong `src/app.js`, loại bỏ toàn bộ phần thay đổi gây lỗi do AI agent sửa ở `src/tasks.js` và `test/filters.test.js`, khôi phục ứng dụng về trạng thái chạy đúng `4/4` test, và lưu thay đổi của Nam thành một commit mới với thông điệp `In thời điểm cập nhật`.

## 2. Các lệnh đã thực hiện

| STT | Lệnh | Mục đích | Kết quả thực tế | Giải thích |
|---|---|---|---|---|
| 1 | `node tao_repo.js` (tại `C4\C4\starter`) | Dựng repo luyện tập `todo-c4` | `Đã dựng repo todo-c4: 96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)` cùng 3 tệp ` M src/app.js`, ` M src/tasks.js`, ` M test/filters.test.js` | Tạo repo gốc có 1 commit nền và mô phỏng trạng thái 3 tệp bị sửa trong working tree |
| 2 | `git status --short` | Kiểm tra các tệp đang thay đổi và trạng thái stage | ` M src/app.js`, ` M src/tasks.js`, ` M test/filters.test.js` | Cả 3 tệp đều đã được Git theo dõi (tracked), bị sửa trong working tree nhưng chưa stage |
| 3 | `git log --oneline` | Xem lịch sử commit nền | `96ea9bb (HEAD -> main) Thêm hàm đánh dấu việc đã xong (4/4 test)` | Xác nhận repo chỉ có 1 commit gốc (4/4 test); dòng của Nam chưa được commit |
| 4 | `git --no-pager diff` | Xem chi tiết từng dòng thay đổi ở cả 3 tệp | `src/app.js` thêm 1 dòng `console.log`; `src/tasks.js` đổi `due` thành `dueDate`; `test/filters.test.js` đổi `'T1'` thành `''` | Tách bạch chính xác phần của Nam (`src/app.js`) và phần hỏng của agent (`src/tasks.js`, `test/filters.test.js`) |
| 5 | `git restore src/tasks.js test/filters.test.js` | Khôi phục có kiểm soát chỉ 2 tệp do agent sửa | Lệnh hoàn tất không báo lỗi | Đưa `src/tasks.js` và `test/filters.test.js` về đúng bản của commit `96ea9bb`, giữ nguyên `src/app.js` |
| 6 | `git status --short` | Xác nhận lại các tệp còn thay đổi sau restore | ` M src/app.js` | Chỉ còn duy nhất `src/app.js` có thay đổi chưa stage |
| 7 | `git --no-pager diff` | Xác nhận nội dung thay đổi còn lại | Chỉ còn `+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` ở `src/app.js` | Chắc chắn phần agent sửa đã sạch và dòng của Nam còn nguyên vẹn |
| 8 | `npm test` | Kiểm tra chức năng ứng dụng sau khi khôi phục | `tests 4`, `pass 4`, `fail 0` | Ứng dụng hoạt động đúng hoàn toàn trở lại |
| 9 | `git add src/app.js` | Đưa thay đổi của Nam vào staging area | Hoàn tất không báo lỗi | Chỉ stage đúng `src/app.js` để chuẩn bị commit |
| 10 | `git status --short` | Kiểm tra trạng thái sau khi stage | `M  src/app.js` | Ký hiệu `M ` ở cột 1 xác nhận `src/app.js` đã nằm trong staging area |
| 11 | `git commit -m "In thời điểm cập nhật"` | Ghi nhận thay đổi của Nam thành commit mới | `[main b4c8598] In thời điểm cập nhật` (`1 file changed, 1 insertion(+)`) | Tạo commit thứ 2 lưu riêng phần code của Nam |
| 12 | `git log --oneline` | Kiểm tra lịch sử commit sau khi commit | `b4c8598 (HEAD -> main) In thời điểm cập nhật` và `96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)` | Có đúng 2 commit, commit mới nhất mang đúng thông điệp yêu cầu |
| 13 | `git status --short` | Kiểm tra working tree sau khi commit | (không in ra gì) | Working tree sạch hoàn toàn |

## 3. Phân tích Git diff

- **Thay đổi của Nam:** Trong `src/app.js`, Nam thêm duy nhất một dòng:
  `+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));`
- **Thay đổi của agent:**
  - Trong `src/tasks.js`: đổi tên trường `due` thành `dueDate` ở cả 3 công việc (`T1`, `T2`, `T3`), khiến logic lọc quá hạn không đọc được `due`.
  - Trong `test/filters.test.js`: sửa kỳ vọng test `'09:00 ngày 07/12: chỉ T1 quá hạn'` từ `'T1'` thành `''` để che lấp kết quả sai.
- **Các file bị ảnh hưởng:** 3 tệp gồm `src/app.js` (của Nam), `src/tasks.js` và `test/filters.test.js` (của agent).
- **Vì sao cần restore có kiểm soát:** Vì dòng code của Nam chưa được commit và đang nằm chung trong working tree. Đọc `git diff` giúp xác định chính xác tệp nào cần khôi phục và tệp nào phải giữ lại trước khi chạy `git restore`.

## 4. Cách xử lý

- **Tại sao không dùng `git restore .`?** Vì `git restore .` sẽ khôi phục toàn bộ các tệp đang sửa trong thư mục hiện tại về commit nền `96ea9bb`, làm mất luôn dòng `console.log` mà Nam chưa commit trong `src/app.js`.
- **Dùng `git restore` như thế nào để bảo toàn dòng của Nam?** Chỉ truyền đích danh các tệp do agent làm hỏng là `git restore src/tasks.js test/filters.test.js`, không chạm tới `src/app.js`.
- **Vì sao cần stage và commit?** `git add src/app.js` chọn lọc chính xác thay đổi cần lưu vào staging area, sau đó `git commit -m "In thời điểm cập nhật"` đóng gói thay đổi đó thành một mốc lịch sử cố định và đưa working tree về trạng thái sạch.
- **Commit giúp ích gì trong công việc với AI agent?** Nếu commit phần code của mình trước khi giao việc cho agent, mọi chỉnh sửa sau đó của agent đều được tách biệt hoàn toàn với công việc đã lưu; khi agent làm hỏng, ta có thể quay về commit gần nhất một cách an toàn mà không sợ mất code của bản thân.

## 5. Kết quả cuối cùng

- `git log --oneline`:
  ```text
  b4c8598 (HEAD -> main) In thời điểm cập nhật
  96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
  ```
- `git status --short`:
  ```text
  (trống - working tree clean)
  ```
- `npm test`:
  ```text
  tests 4
  pass 4
  fail 0
  ```

## 6. Bài học rút ra

- Kiểm tra trạng thái (`git status`) trước khi giao việc cho agent và sau khi agent hoàn thành.
- Luôn xem `git diff` để đọc kỹ nội dung thay đổi trước khi khôi phục bất kỳ tệp nào.
- Bảo vệ thay đổi cá nhân bằng cách chỉ `git restore` đúng phạm vi tệp bị hỏng, không dùng `git restore .` một cách mù quáng.
- Luôn commit phần việc ổn định của mình trước khi giao nhiệm vụ mới cho AI agent để tạo mốc quay lui an toàn.
- Kiểm chứng kết quả làm việc của agent bằng cả kiểm thử tự động (`npm test`) lẫn đối chiếu Git (`git status`, `git diff`).
