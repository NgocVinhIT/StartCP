# Cấu hình Debug C++ toàn cục trên VS Code (Windows) cho CP & HSG Tin

Bộ cấu hình `settings.json` giúp bạn **mở bất kỳ file `.cpp` nào ở bất kỳ thư mục nào** trên Windows cũng có thể bấm **`F5`** để biên dịch và **debug soi biến bằng GDB** ngay lập tức — không cần copy thư mục `.vscode` cho từng dự án.

> **License:** MIT

## Yêu cầu chuẩn bị
1. **VS Code** hoặc **VS Code Insiders**.
2. Bộ biên dịch **TDM-GCC** hoặc **MinGW / MSYS2** đã thêm thư mục `bin` vào biến môi trường **`PATH`** của Windows.
   - Kiểm tra bằng cách mở Terminal/CMD và gõ:
     ```bash
     g++ --version
     gdb --version
     ```
     Nếu cả hai lệnh đều hiển thị số phiên bản là đạt.
3. Cài 2 extension trong VS Code:
   - **C/C++** (Microsoft) — hỗ trợ IntelliSense và debug bằng GDB (`cppdbg`).
   - **Competitive Programming Helper (CPH)** *(tùy chọn)* — để chạy và chấm test case tự động.

## Cách cài đặt
1. Trong VS Code / VS Code Insiders, bấm **`Ctrl + Shift + P`**.
2. Gõ và chọn **`Preferences: Open User Settings (JSON)`**.
3. Copy nội dung từ file [`settings.template.json`](./settings.template.json):
   - **Nếu `settings.json` của bạn đang trống (`{}`):** xóa `{}` rồi dán toàn bộ nội dung file mẫu vào.
   - **Nếu `settings.json` đã có sẵn cài đặt khác:** *không ghi đè toàn bộ* — chỉ copy các mục `"tasks"`, `"launch"`, và `"C_Cpp.default.*"` rồi dán vào bên trong cặp ngoặc `{ ... }` (nhớ thêm dấu phẩy `,` ngăn cách giữa các mục).
4. Bấm **`Ctrl + S`** để lưu lại.

## Cách kiểm tra nhanh
Tạo một file `test_debug.cpp` ở bất kỳ thư mục nào:

```cpp
#include <iostream>
#include <vector>
#include <map>
using namespace std;

int main() {
#ifdef LOCAL
    cout << "[LOCAL mode ON]\n";
#endif
    vector<int> a = {3, 1, 4, 1, 5};
    int dp[6] = {0};
    map<int, int> cnt;

    int sum = 0;
    for (int i = 0; i < (int)a.size(); i++) {
        sum += a[i];
        dp[i + 1] = sum;
        cnt[a[i]]++;
    }

    cout << "sum = " << sum << '\n';
    return 0;
}
```

1. Click vào lề trái dòng `sum += a[i];` để đặt **Breakpoint** (chấm đỏ).
2. Bấm **`F5`** (nếu lần đầu hỏi cấu hình, chọn **`CP Debug (Global GDB)`**).
3. Kiểm tra:
   - Terminal in `[LOCAL mode ON]` (cờ `-DLOCAL` đã bật).
   - Cột **Variables** hiển thị và mở rộng được `a`, `dp`, `cnt`, `i`, `sum`.
   - Có thể thêm `*(int(*)[6])dp` vào mục **Watch** để soi toàn bộ mảng tĩnh.

## Phím tắt debug hay dùng
| Phím tắt | Tác dụng |
| --- | --- |
| `F5` | Bắt đầu debug / Chạy tiếp tới Breakpoint tiếp theo (**Continue**) |
| `F10` | Chạy từng dòng một (**Step Over**) |
| `F11` | Chui vào bên trong hàm (**Step Into**) |
| `Shift + F5` | Dừng phiên debug (**Stop**) |

*Mẹo:* Với vòng lặp lớn, chuột phải vào chấm đỏ Breakpoint → chọn **Edit Breakpoint...** → nhập điều kiện (ví dụ `i == 50`) để chương trình dừng đúng lúc cần soi.

## Ghi chú cho phiên bản GCC khác nhau
- Cấu hình mặc định dùng chuẩn **`-std=c++17`** (ổn định cho **TDM-GCC 10.3.0**).
- Nếu bạn dùng **MSYS2 / MinGW bản mới** (GCC 13/14+), có thể đổi `"-std=c++17"` thành `"-std=c++20"` và `"cppStandard": "c++20"`.
