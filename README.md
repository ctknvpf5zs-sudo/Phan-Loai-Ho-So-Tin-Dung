# Phần mềm Phân loại hồ sơ tín dụng

Phòng KHƯT 2 – BIDV Hà Nội

Ứng dụng web chạy ngay trên trình duyệt của điện thoại và máy tính, không cần cài đặt.

**Mở ứng dụng:** https://ctknvpf5zs-sudo.github.io/Phan-Loai-Ho-So-Tin-Dung/

## Chức năng

1. **Tự động tách file PDF tổng hợp:** chọn 1 file PDF (hoặc ZIP) gộp nhiều hồ sơ → ứng dụng đọc từng trang và tách thành các file riêng (HĐTD.pdf, CCCD.pdf, Sổ đỏ.pdf…), giữ nguyên chất lượng trang gốc.
2. **Tự động nhận diện ảnh tổng hợp:** chọn nhiều ảnh chụp / PDF / ZIP hồ sơ khách hàng (ảnh Zalo, không cần đúng thứ tự). Ứng dụng tự tìm mép giấy, cắt nền, nắn phẳng, làm nét (như CamScanner), nhận diện loại hồ sơ, sắp xếp trang và gom thành từng file PDF. Bấm vào ảnh trang bất kỳ để chỉnh góc cắt, xoay, đổi bộ lọc.
3. **Checklist (bổ trợ):** bảng kiểm tra hồ sơ đủ / thiếu theo một danh mục chung cho mọi loại hình vay; tùy chỉnh danh mục, hồ sơ bắt buộc. Khi tải kết quả, ứng dụng hỏi có in kèm 1 bản checklist không.

Kết quả tải về dạng ZIP, kèm danh sách từng file PDF để tải riêng hoặc chia sẻ qua Zalo, Mail.
Mỗi file PDF được nén ≤ 2MB (bật/tắt trong Cài đặt).

## Nhận diện loại hồ sơ

- Bản trên GitHub: đọc chữ tiếng Việt (OCR) **ngay trên máy**, không gửi ảnh đi đâu. Lần đầu mở cần mạng để tải bộ xử lý ảnh (~4MB) và bộ đọc chữ tiếng Việt (~15MB).
- Bản mở trong Claude: dùng Claude để nhận diện, chính xác hơn với ảnh chụp xấu, trang không có tiêu đề.

Dữ liệu khách hàng không được lưu lại sau khi đóng trang.

## Tệp trong kho

- `index.html` – ứng dụng (một tệp duy nhất).
- `phien-ban-cu.html` – phiên bản trước (4 mục Pháp lý / Tín dụng / Tài sản / Tài chính).
- `HuongDan_PhanLoaiHoSoTinDung_Doc.mp4` – video hướng dẫn phiên bản trước.
