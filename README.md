# Phần mềm Phân loại hồ sơ tín dụng

Phòng KHƯT 2 – BIDV Hà Nội

Ứng dụng web chạy ngay trên trình duyệt của điện thoại và máy tính, không cần cài đặt. Người dùng tải lên ảnh chụp hoặc bản scan hồ sơ khách hàng gửi qua Zalo, không cần sắp xếp trước. Ứng dụng tự động:

- cắt nền, nắn thẳng, xoay đúng chiều, làm sáng ảnh (giữ màu dấu đỏ, chữ ký xanh);
- đọc chữ (OCR tiếng Việt) để nhận diện loại giấy tờ và số trang ở cuối trang;
- sắp xếp đúng thứ tự, cảnh báo trang thiếu hoặc trùng;
- xuất PDF khổ A4, đặt tên theo mẫu `TenHoSo_TenKhachHang_SoCIF.pdf`, nén mỗi mục dưới 2 MB.

Hồ sơ được chia thành 4 mục: Pháp lý, Tín dụng, Tài sản, Tài chính.

**Bảo mật:** toàn bộ ảnh được xử lý ngay trên thiết bị của người dùng, không tải lên máy chủ nào. Đóng trang là xóa toàn bộ dữ liệu.

## Tệp trong kho

- `index.html` – ứng dụng (một tệp duy nhất).
- `HuongDan_PhanLoaiHoSoTinDung_Doc.mp4` – video hướng dẫn sử dụng 1 phút, khổ dọc.

Lần đầu mở ứng dụng cần có mạng để tải bộ đọc chữ tiếng Việt và bộ xử lý ảnh.
