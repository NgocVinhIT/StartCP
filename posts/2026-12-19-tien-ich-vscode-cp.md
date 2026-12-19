# Những tiện ích VS Code để luyện lập trình thi đấu (CP / HSG Tin)

Khi ôn thi lập trình thi đấu trên Windows với VS Code / VS Code Insiders, chọn đúng bộ extension sẽ giúp bạn tiết kiệm rất nhiều thời gian test case, soi lỗi và giữ hiệu năng máy mượt mà.

## 1. Bắt buộc nên có
- **C/C++ (`ms-vscode.cpptools`)**: Nền tảng cho IntelliSense, gợi ý code và debug bằng GDB (`cppdbg`) — khớp trực tiếp với cấu hình toàn cục trong `settings.template.json`.
- **Competitive Programming Helper (CPH)**: Chạy và chấm test case mẫu nhanh ngay bên cạnh file `.cpp`, hỗ trợ bắt đề từ nhiều OJ (tùy chọn dùng kèm khi luyện tập).

## 2. Hỗ trợ debug & đọc code
- **Error Lens**: Hiển thị cảnh báo/lỗi compiler ngay cuối dòng code để bắt lỗi cú pháp hoặc `-Wall -Wextra` nhanh hơn.
- **CodeLLDB** *(tùy chọn)*: Nếu sau này bạn thử thêm toolchain khác ngoài GDB trên môi trường hỗ trợ.

## 3. Tiện ích phụ trợ (dùng có chừng mực)
- **GitLens** hoặc **Git Graph**: Dễ xem lịch sử commit khi quản lý repo bài tập/template.
- **Bookmarks**: Đánh dấu nhanh các đoạn template (DSU, Segment Tree, I/O) trong file ghi chú.

## Lưu ý tối ưu máy
- Tránh cài quá nhiều theme nặng hoặc extension chạy nền liên tục nếu máy bạn có SSD dung lượng vừa phải.
- Nếu dùng cấu hình toàn cục trong `settings.json`, hãy ưu tiên giữ bộ extension gọn để `F5` (GDB) khởi động nhanh và ổn định.
