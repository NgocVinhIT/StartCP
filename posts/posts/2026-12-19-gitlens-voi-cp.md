# Cách dùng GitLens với CP / HSG Tin (và xử lý màn Sign In)

GitLens giúp bạn nhìn lịch sử thay đổi code trực quan hơn trong VS Code / VS Code Insiders — khá hữu ích khi quản lý kho template thuật toán, file stress-test hoặc repo chia sẻ cấu hình. Tuy nhiên, nếu mục tiêu chính của bạn là luyện thuật toán nhanh và gọn, bạn không nhất thiết phải bật hết các tính năng tài khoản của nó.

## 1. Khi nào nên dùng GitLens khi ôn CP?
- **So sánh các bản template / lời giải:** Xem nhanh dòng nào vừa sửa giữa hai lần commit (ví dụ đổi cách cài đặt DSU hoặc chỉnh cận mảng).
- **Truy vết bug cũ:** Biết đoạn code xử lý `MOD` hay `long long` từng bị đổi ở commit nào mà không cần gõ nhiều lệnh Git.
- **Cộng tác nhóm nhỏ:** Dễ đọc log khi làm chung repo tài liệu hoặc bộ test với bạn bè.

## 2. Xử lý hộp thoại Sign In / GitKraken
Nếu mở GitLens mà thấy hộp thoại yêu cầu đăng nhập hoặc mã xác thực:
- **Không cần dùng tính năng Cloud/Pro:** Bấm `Esc` (hoặc đóng cửa sổ) và tiếp tục dùng **Source Control** mặc định của VS Code hoặc `git` trên Terminal.
- **Có dùng tài khoản:** Hoàn tất xác thực trên trình duyệt, dán mã vào ô yêu cầu (nếu không tự chuyển hướng) rồi bấm `Enter`.

## 3. Mẹo giữ máy mượt khi debug C++
- Ưu tiên dùng **Commit Graph** / xem diff lúc cần, tránh để quá nhiều luồng kiểm tra tài khoản hoặc giao diện nền mở cùng lúc khi đang bấm `F5` (GDB).
- Nếu máy có SSD dung lượng hạn chế hoặc đang cần tối đa tốc độ phản hồi, dùng `git status`, `git diff`, `git log --oneline` trực tiếp trên Terminal vẫn là lựa chọn nhẹ nhất.
