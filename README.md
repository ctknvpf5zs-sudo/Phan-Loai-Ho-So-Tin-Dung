# Phần mềm Phân loại hồ sơ tín dụng

Phòng KHƯT 2 – BIDV Hà Nội

Ứng dụng web chạy ngay trên trình duyệt của điện thoại và máy tính, không cần cài đặt.

**Mở ứng dụng:** https://ctknvpf5zs-sudo.github.io/Phan-Loai-Ho-So-Tin-Dung/

## Chức năng

1. **Tự nhận diện:** chọn nhiều ảnh chụp / PDF hồ sơ khách hàng (ảnh Zalo, không cần đúng thứ tự). Ứng dụng tự:
   - tìm mép giấy, cắt bỏ nền, nắn phẳng ảnh chụp nghiêng về khổ A4 (như CamScanner);
   - làm nét: nền trắng, chữ đen đậm, giữ màu dấu đỏ và chữ ký xanh (có các chế độ Tăng cường / Đen trắng / Xám / Màu / Gốc);
   - nhận diện loại hồ sơ, sắp xếp đúng thứ tự trang, gom thành từng file PDF.
   Bấm vào ảnh trang bất kỳ để kéo lại 4 góc cắt, xoay, đổi bộ lọc.
2. **Danh mục:** hồ sơ theo từng loại hình vay (thấu chi, vay món…), đánh dấu bắt buộc, thêm ảnh thủ công.
3. **Checklist:** bảng kiểm tra hồ sơ đủ / thiếu, xuất kèm file ZIP.
4. **Tách PDF:** chọn 1 file PDF gộp nhiều hồ sơ → ứng dụng đọc từng trang và tách thành các file riêng (HĐTD.pdf, CCCD.pdf, Sổ đỏ.pdf…), giữ nguyên chất lượng trang gốc.

Mỗi file PDF được nén ≤ 2MB (bật/tắt trong Cài đặt).

## Nhận diện loại hồ sơ

- Bản trên GitHub: đọc chữ tiếng Việt (OCR) **ngay trên máy**, không gửi ảnh đi đâu. Lần đầu mở cần mạng để tải bộ xử lý ảnh (~4MB) và bộ đọc chữ tiếng Việt (~15MB).
- Bản mở trong Claude: dùng Claude để nhận diện, chính xác hơn với ảnh chụp xấu, trang không có tiêu đề.

Dữ liệu khách hàng không được lưu lại sau khi đóng trang.

## Tệp trong kho

- `index.html` – ứng dụng (một tệp duy nhất).
- `phien-ban-cu.html` – phiên bản trước (4 mục Pháp lý / Tín dụng / Tài sản / Tài chính).
- `HuongDan_PhanLoaiHoSoTinDung_Doc.mp4` – video hướng dẫn phiên bản trước.
