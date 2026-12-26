# SmartClean — bộ tài liệu thiết kế tham chiếu

Tên sản phẩm mới: **SmartClean**. Các nguồn bên dưới giữ tên GonClean cũ để truy vết bản thiết kế của ngày 7/12/2026.

## Tệp bàn giao

| Tệp | Nội dung |
|---|---|
| [Prototype tham chiếu mới nhất](prototype/gonclean-design-reference.html) | 7 màn hình tương tác Liquid Glass: khởi động, bộ nhớ, kết quả dọn, thư viện, lọc ảnh, thống kê, cài đặt. |
| [Prototype gốc V1](prototype/gonclean-original.html) | Phiên bản đối chiếu cũ, phụ thuộc được tham chiếu trong prototype mới. |
| [Đặc tả UI iOS](iOS-Storage-Cleaner-UI-Design.md) | Mô tả bố cục, ngôn ngữ thiết kế, hành vi các màn hình (tài liệu lịch sử). |
| [Kế hoạch iOS / macOS](iOS-macOS-Storage-Tool-Plan.md) | Đề xuất luồng, phạm vi triển khai, quyền truy cập Photos và kế hoạch kết nối Mac (tài liệu lịch sử). |

Clone hoặc tải repository rồi mở `prototype/gonclean-design-reference.html` trong thư mục này bằng trình duyệt. Giữ hai file HTML cùng thư mục để link đối chiếu hoạt động. Prototype có dữ liệu demo và ảnh minh họa nhúng, không yêu cầu server.

## Lưu ý trước khi thiết kế lại

- Trọng tâm hiện tại là luồng duyệt ảnh Bỏ / Giữ / Hoàn tác trước xác nhận xóa. Trang tổng quan ưu tiên việc cần dọn thay vì giả định đây là trình dọn toàn bộ hệ điều hành.
- Con số GB, số mục, biểu đồ và trạng thái trong prototype là dữ liệu minh họa, không phải phép đo thật. Tách dung lượng có thể giải phóng (ước tính) và dung lượng còn trống đo được thực tế.
- Không cam kết tự xóa cache ứng dụng khác trên iOS. Chỉ truy cập ảnh/file được cấp quyền, xác nhận xóa và lưu ý iCloud Photos đồng bộ việc xóa.
- Ảnh cũ hay tương tự không mặc nhiên là rác. Bảo vệ ảnh yêu thích, nội dung mới và cho xem lại danh sách trước thao tác thay đổi.
- Phần macOS và truyền dữ liệu iPhone–Mac chưa có thiết kế hoàn chỉnh trong hai prototype; cần thiết kế riêng, xác minh lưu bản gốc và checksum trước khi đề nghị xóa.
- Các khẳng định về API, khả năng App Review hay bản quyền trong tài liệu cũ chưa được kiểm chứng trên thiết bị hoặc bằng đánh giá pháp lý; không coi là cam kết phát hành.
- Các tệp được giữ để nghiên cứu thiết kế, không phải source ứng dụng và chưa cho phép triển khai sản phẩm.
