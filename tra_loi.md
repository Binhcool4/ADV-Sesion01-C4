# Kết quả bài C4

Thực hiện trong `C4`. Repo luyện tập ở `todo-c4`.

| Lệnh | Kết quả |
|---|---|
| `cd starter; node tao_repo.js` | Dựng repo với commit gốc `96ea9bb`. |
| `cd ..\todo-c4; git status --short` | ` M src/app.js`, ` M src/tasks.js`, ` M test/filters.test.js`. |
| `git diff --stat` | 3 tệp thay đổi: `src/app.js` (1 dòng thêm), `src/tasks.js` (đổi `due` thành `dueDate`), `test/filters.test.js` (đổi kết quả mong đợi). |
| `git restore -- src\tasks.js test\filters.test.js` | Bỏ thay đổi của agent; giữ thay đổi trong `src/app.js`. |
| `npm test` | `# tests 4`, `# pass 4`, `# fail 0`. |
| `git add -- src\app.js; git commit -m "In thời điểm cập nhật"` | Tạo commit `3c71d59 In thời điểm cập nhật`, chỉ thay đổi `src/app.js`. |
| `git log --oneline` | `3c71d59 In thời điểm cập nhật`<br>`96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)` |
| `git status --short` | Không in gì; working tree sạch. |
| `npm test` | `# tests 4`, `# pass 4`, `# fail 0`. |
| `node kiem_tra.js` | Đạt 9/9 mục. |
