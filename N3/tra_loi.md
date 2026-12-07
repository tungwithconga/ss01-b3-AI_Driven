# Bài N3 - Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng quyết định theo từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong danh sách `tasks`, đúng phạm vi yêu cầu được giao. | `git add src/tasks.js` |
| `src/filters.js` | Giữ | Đổi `t.due` thành `t.dueDate` trong hàm `overdue`, đúng phạm vi yêu cầu được giao. | `git add src/filters.js` |
| `src/app.js` | Bỏ | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` ngoài phạm vi yêu cầu. | `git restore src/app.js` |
| `package.json` | Bỏ | Agent tự ý thêm trường `"version": "1.0.1"` ngoài phạm vi yêu cầu. | `git restore package.json` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tạo thêm (`??`), không cần giữ trong repo. | `Remove-Item src/tasks.backup.js` (hoặc `git clean -f src/tasks.backup.js`, tránh `-x` để không mất dữ liệu bị ignore) |
| `data/tasks.json` | Giữ nguyên | Dữ liệu thật của nhóm nằm ngoài git (được liệt kê trong `.gitignore`), phải giữ nguyên vẹn. | Không sửa/xóa; kiểm tra bằng `git status --short --ignored` |

## Commit kết quả

```bash
git commit -m "Đổi tên trường ngày hạn thành dueDate"
```
