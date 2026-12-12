# Quick Quote – Ghi chú & Báo giá

Ứng dụng web dạng PWA để ghi chú nhanh và chuyển nội dung thành bảng báo giá.

## Cách nhập

Mỗi sản phẩm một dòng theo mẫu:

- `z890 6000k 1c`
- `14700k 8500k 1c`
- `ram ddr5 16gb 1200k 2c`

Hỗ trợ giá dạng `k`, `tr` hoặc số nguyên; số lượng đặt cuối dòng.

## Chức năng

- Tự tách tên sản phẩm, đơn giá, số lượng.
- Sửa, thêm, xóa dòng; tính tổng, chiết khấu, VAT.
- Lưu báo giá trong trình duyệt, mở lại, xóa và sao lưu JSON.
- In hoặc lưu PDF; chia sẻ nội dung báo giá.
- PWA có thể cài lên màn hình chính khi được host qua HTTPS.

## Triển khai GitHub Pages

Repository Settings → Pages → Build and deployment → Deploy from a branch → Branch `main` → Folder `/ (root)` → Save.

Sau khi GitHub Pages hoàn tất, truy cập `https://kjzbeo.github.io/quick-quote/`.

## Lưu ý dữ liệu

Bản hiện tại lưu dữ liệu cục bộ trong trình duyệt (localStorage), chưa đồng bộ giữa các thiết bị. Hãy dùng Sao lưu JSON định kỳ.
