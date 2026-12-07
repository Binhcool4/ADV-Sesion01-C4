# Kết quả bài C4

Thực hiện trong `C4`. Repo luyện tập ở `todo-c4`.

`todo-c4` được giữ là repo Git riêng để kiểm tra lịch sử và trạng thái, đồng thời các tệp của repo này được theo dõi trực tiếp trong repo nộp (không nộp dưới dạng gitlink/submodule) để có thể đọc được trên GitHub.

Không dùng `git restore .` vì cả dòng của Nam trong `src/app.js` lẫn thay đổi của agent đều chưa commit; lệnh đó sẽ bỏ tất cả thay đổi đang có trong working tree, bao gồm cả dòng cần giữ. Thay vào đó, chỉ khôi phục hai tệp do agent sửa:

```text
git restore -- src\tasks.js test\filters.test.js
```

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
