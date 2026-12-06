# Khuyến Lab: tải về

Trang tải app Khuyến Lab cho kỹ thuật viên WeatherPlus: **https://weatherplus-jsc.github.io/khuyen-lab-download/**

Repo này chỉ chứa trang tải và các bản phát hành (mục Releases), không chứa mã nguồn.

## Phát hành bản mới (cho người bảo trì)

1. Đóng gói từ repo mã nguồn: Windows `scripts\build_exe.ps1` → `dist\KhuyenLab-Setup.exe` (bộ cài);
   Mac `bash scripts/build_mac.sh` → `dist/KhuyenLab-mac-apple.zip` (chip Apple) và
   `dist/KhuyenLab-mac-intel.zip` (Intel).
2. Tạo Release mới ở repo này, tag `vX.Y.Z`, đính kèm đúng tên file `KhuyenLab-Setup.exe`,
   `KhuyenLab-mac-apple.zip` và `KhuyenLab-mac-intel.zip`, ghi chú dạng danh sách `- ...`:

   ```
   gh release create vX.Y.Z KhuyenLab-Setup.exe --repo weatherplus-jsc/khuyen-lab-download --title "Khuyến Lab X.Y.Z" --notes-file ghi-chu.md
   gh release upload vX.Y.Z KhuyenLab-mac-apple.zip KhuyenLab-mac-intel.zip --repo weatherplus-jsc/khuyen-lab-download
   ```

Nút tải trên trang luôn trỏ tới bản mới nhất (`releases/latest/download/...`), không cần sửa trang.
