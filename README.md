# firstproject — rblxlauncher (Windows x64)

Repo này **chỉ phát hành bản dựng sẵn** của `rblxlauncher r9` (bản chưa có tính năng thay texture theo asset-ID). Mã nguồn không được công khai trong repo này.

## Tải về

- **Bản mới nhất:** [GitHub Releases](https://github.com/vinh01234/firstproject/releases/latest)
- **File trực tiếp:** [`rblxlauncher-win-x64-r9.zip`](https://github.com/vinh01234/firstproject/releases/download/v0.751-r9/rblxlauncher-win-x64-r9.zip) (~63.5 MB)
- **SHA-256:** `291098deab992a2bd756e3e5f2bbca0102b650b311b8dd9038221c8a28326708`

## Nội dung zip

- `rblxlauncher.exe` — GUI Avalonia (self-contained, không cần cài .NET), đã vá subsystem GUI
- `tools/rblxinject.exe` — memory toolkit cho `audit` / `watch` / `lookup` / `list`
- `tools/` — preset ULTRA (8 nhóm, 270 flag), `flags-live.txt`, `flags-full.txt`, preset phụ
- `assets/profiles/` — profile ship kèm (`balanced`, `competitive`, `lowend`, `vanilla`, `user.example`)
- `README.md` — hướng dẫn sử dụng đầy đủ (tiếng Việt)

## Cách dùng

1. Giải nén `rblxlauncher-win-x64-r9.zip`.
2. Chạy `rblxlauncher.exe` (giữ nguyên `assets/` và `tools/` cạnh exe).
3. Chọn profile → `Apply profile`, hoặc `Play` (mặc định không tự apply; tick `Apply profile before Play` nếu muốn).
4. Các nút `Textures` (Optimize/Restore 4×4 cho mọi build Player, giữ nguyên file cursor/mouse), `Flat parts`, `Delete old versions`, `Versions`, `Customize…`, `Live flags`, `Audit flags`, `Catalog` hoạt động như mô tả trong README bên trong zip.

## Điểm chính của bản r9

- Quản lý profile FFlag, ghi `ClientAppSettings.json` atomic, backup/revert; CLI `rblxctl` đầy đủ (`status`, `versions`, `profiles`, `flags`, `apply`, `ensure`, `revert`, `launch`, `watch`).
- Chịu được Roblox update mà không cần cấu hình lại: tự chọn build mới (ưu tiên process đang chạy → PE FileVersion → mtime), `Ensure` ghi lại settings sang build mới, textures áp cho mọi build Player chưa tối ưu, cleaner xoá build cũ, `rblxinject` resolve flag theo tên trong memory mỗi lần attach.
- Play không tự apply profile nếu không tick `Apply profile before Play`.
- File con trỏ/chuột (`cursor`/`mouse`) luôn được bảo vệ khi Optimize/Restore textures.
- Kiểm tra: test suite nội bộ **158 passed, 0 failed** (gồm test mô phỏng Roblox update).

## Yêu cầu

- Windows x64.
- Không cần cài .NET; không cần quyền admin cho các tính năng thường (một số thao tác memory có thể cần chạy cùng mức quyền với client).
