# Chú Gác Trạm: tải về

Trang tải app Chú Gác Trạm cho kỹ thuật viên WeatherPlus: **https://weatherplus-jsc.github.io/khuyen-lab-download/**

Repo này chỉ chứa trang tải và các bản phát hành (mục Releases), không chứa mã nguồn.

## Phát hành bản mới (cho người bảo trì)

1. Đóng gói từ repo mã nguồn: Windows `scripts\build_exe.ps1` → `dist\ChuGacTram-Setup.exe` (bộ cài);
   Mac `bash scripts/build_mac.sh` → `dist/ChuGacTram-mac-apple.zip` (chip Apple) và
   `dist/ChuGacTram-mac-intel.zip` (Intel).
2. Tạo Release mới ở repo này, tag `vX.Y.Z`, đính kèm đúng tên file `ChuGacTram-Setup.exe`,
   `ChuGacTram-mac-apple.zip` và `ChuGacTram-mac-intel.zip`, ghi chú dạng danh sách `- ...`:

   ```
   gh release create vX.Y.Z ChuGacTram-Setup.exe --repo weatherplus-jsc/khuyen-lab-download --title "Chú Gác Trạm X.Y.Z" --notes-file ghi-chu.md
   gh release upload vX.Y.Z ChuGacTram-mac-apple.zip ChuGacTram-mac-intel.zip --repo weatherplus-jsc/khuyen-lab-download
   ```

Nút tải trên trang luôn trỏ tới bản mới nhất (`releases/latest/download/...`), không cần sửa trang.

> 09/12/2026: app đổi tên Khuyến Lab → Chú Gác Trạm. Bản 1.0.0 đã thay file Mac / Linux bằng
> `ChuGacTram-*`; Windows tạm giữ `KhuyenLab-Setup.exe` (trang tải trỏ tới file đó) tới khi build
> được `ChuGacTram-Setup.exe` trên máy Windows. Khi có: tải lên bản phát hành, xoá file cũ, đổi
> `WIN.file` và link `dl-main` trong `index.html`, dòng "Chạy …" trong `huong-dan.html`.
