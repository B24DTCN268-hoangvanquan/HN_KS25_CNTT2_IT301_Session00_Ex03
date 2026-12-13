# Phân tích lỗi: hoàn tác, làm lại trong trình soạn mô tả

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | parts | undo_stack | redo_stack |
|---|---|---|---|
| `write("Tai nghe")` | `['Tai nghe']` | `['Tai nghe']` | `[]` |
| `write("không dây")` | `['Tai nghe', 'không dây']` | `['Tai nghe', 'không dây']` | `[]` |
| `write("chống ồn")` | `['Tai nghe', 'không dây', 'chống ồn']` | `['Tai nghe', 'không dây', 'chống ồn']` | `[]` |
| `undo()` | `['Tai nghe', 'không dây']` | `['Tai nghe', 'không dây']` | `['chống ồn']` |
| `redo()` | `['Tai nghe', 'không dây', 'chống ồn']` | `['Tai nghe', 'không dây']` | `[]` |
| `undo()` (lỗi) | `['Tai nghe', 'không dây']` | `['Tai nghe']` -> `[]` (rỗng, gây `IndexError`) | `['chống ồn']` |


## 2. Sửa redo; kiểm tra lại

Trong `redo()`, sau khi `part = self.redo_stack.pop()` và `self.parts.append(part)`, cần thêm `self.undo_stack.append(part)`.

Kiểm tra chuỗi `viết A, B; hoàn tác; làm lại; hoàn tác`:
- `write("A"), write("B")` -> `parts: ['A', 'B']`, `undo: ['A', 'B']`, `redo: []`
- `undo()` -> `parts: ['A']`, `undo: ['A']`, `redo: ['B']`
- `redo()` -> `parts: ['A', 'B']`, `undo: ['A', 'B']`, `redo: []`
- `undo()` -> `parts: ['A']`, `undo: ['A']`, `redo: ['B']` -> mô tả còn `'A'`.

## 3. Viết mới rồi làm lại; sửa write

Với chuỗi `viết A, B; hoàn tác; viết X; làm lại` (khi chưa xóa `redo_stack`):
- Sau `write("A"), write("B")`: `parts: ['A', 'B']`, `undo: ['A', 'B']`, `redo: []`
- Sau `undo()`: `parts: ['A']`, `undo: ['A']`, `redo: ['B']`
- Sau `write("X")`: `parts: ['A', 'X']`, `undo: ['A', 'X']`, `redo: ['B']` (lẽ ra phải rỗng)
- Sau `redo()`: `parts: ['A', 'X', 'B']` -> sai vì cụm `'B'` cũ đã bị hủy nhánh lại hiện lên sau `'X'`.

Cách sửa `write`: thêm `self.redo_stack.clear()` khi có cụm từ mới.

## 4. Sửa undo; vì sao không bao try/except

Trong `undo()`, kiểm tra `if not self.undo_stack: return` ở đầu hàm.

Không nên dùng `try/except` bao quanh toàn bộ hàm vì điều đó che giấu các lỗi lập trình khác không mong muốn; kiểm tra điều kiện rỗng trực tiếp rõ ràng, nhanh và đúng bản chất logic hơn.

## 5. Big-O

Với $n$ là số cụm từ:
- `write(part)`: $O(1)$ (append cuối list và clear redo).
- `undo()`: $O(1)$ (pop và append cuối list).
- `redo()`: $O(1)$ (pop và append cuối list).
- `text()`: $O(n)$ (duyệt và nối $n$ cụm từ bằng `" ".join(...)`).

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hoàn tác khi chưa viết (`ed = DescriptionEditor(); ed.undo()`) | `""` (không lỗi) | Khớp (`""`) |
| Làm lại khi chưa hoàn tác (`write("A"); ed.redo()`) | `"A"` (không lỗi) | Khớp (`"A"`) |
| Hoàn tác hết rồi làm lại hết (`write("A", "B"); undo() x2; redo() x2`) | `""` sau khi hoàn tác hết; `"A B"` sau khi làm lại hết | Khớp |
| Viết mới xen giữa (`write("A", "B"); undo(); write("X"); redo()`) | `"A X"` (`'B'` không quay lại) | Khớp (`"A X"`) |