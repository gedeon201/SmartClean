> **SmartClean — tài liệu tham chiếu lịch sử (GonClean).** Các con số, mô hình API, trạng thái an toàn bản quyền và khả năng phát hành mô tả dưới đây thuộc prototype/đề xuất ban đầu, chưa phải kết quả kiểm thử. Bản thiết kế tham chiếu mới nhất và giới hạn kỹ thuật được nêu trong [README](README.md).

# GonClean — kế hoạch triển khai iPhone trước, macOS sau

## Mục tiêu V1

Giúp người dùng tìm ảnh và video đáng xử lý, duyệt nhanh, xác nhận chính xác từng mục và kiểm tra kết quả. Phân tích media trên thiết bị. iCloud Photos có thể cần tải bản gốc với sự đồng ý của người dùng. Không yêu cầu đăng nhập.

## Điều hướng và hợp đồng dữ liệu

- Hai khu vực chính là Tổng quan và Thư viện. Giỏ chờ là hành động dùng chung, Cài đặt nằm ở đầu màn hình. Lịch sử các lần xử lý nằm ở Tổng quan.
- Hiển thị dung lượng thiết bị và thời điểm đo. Chỉ báo cáo dung lượng trống khi có phép đo. Dung lượng của tài nguyên media và chênh lệch kích thước giữa hai tệp là hai chỉ số riêng.
- Không ước lượng cache từng app. Hướng dẫn dọn cache có thể bổ sung vào Trợ giúp sau này.
- Khi quyền Ảnh bị giới hạn, đếm và mô tả đúng phạm vi. Nếu bị từ chối, giải thích và dẫn đến Cài đặt. Kiểm tra lại quyền và sự tồn tại của asset ngay trước khi gửi yêu cầu thay đổi.
- Cho mở nhóm đã quét xong trong lúc các nhóm khác đang phân tích. Phân biệt đang quét, quét xong không có đề xuất, thiếu quyền và thiếu bản gốc.

## Luồng ảnh

1. Quét theo lô và lưu chỉ mục cục bộ. Dùng ID PhotoKit để liên kết quyết định giữ/bỏ với từng mục. Cập nhật khi thư viện hoặc quyền thay đổi. Chỉ tải thumbnail đúng kích thước hiển thị.
2. Screenshot theo tháng hỗ trợ lưới, vuốt, tiếp tục phiên và hoàn tác. Chia sẻ giỏ giữa các chế độ. Loại quyết định hết hiệu lực khi ảnh biến mất.
3. Tìm ứng viên trùng bằng metadata rồi xác minh nội dung các tài nguyên. So sánh bản chỉnh sửa, Live Photo, metadata cần giữ và quan hệ album trước khi cho phép đề xuất bản dư. Thiếu dữ liệu thì chuyển sang duyệt tay. Cho đổi bản giữ hoặc bỏ qua nhóm.
4. Bảo vệ Favorites, nội dung mới trong 48 giờ và album người dùng loại trừ. Áp dụng cả khi lập đề xuất, chọn hàng loạt và xác nhận. Ảnh tương tự, ảnh tối, clip ngắn chỉ dùng làm bộ lọc duyệt tay.
5. Giỏ là danh sách lựa chọn, chưa sửa thư viện. Hiện ảnh, số mục duy nhất, kích thước ước tính và nút bỏ chọn riêng từng ảnh. Trước giao dịch xóa, giải thích ảnh hưởng của iCloud Photos và nơi khôi phục trong Ảnh.
6. Ghi kết quả theo giao dịch PhotoKit đã hoàn thành. Nếu người dùng hủy, giữ nguyên giỏ. Nếu có lô thất bại, giữ mục chưa xử lý để thử lại. Lịch sử không cộng dung lượng gốc thành dung lượng máy đã trống thêm.

## Video

Xếp video theo kích thước đã xác minh, đánh dấu mục chưa biết. Chọn một video → chọn mức nén → so sánh cùng đoạn gốc và đoạn nén thử → xem ước tính → tạo bản mới → kiểm tra phát lại và lưu thành công → tùy chọn đưa gốc vào giỏ. Ba mức Nhẹ, Cân bằng, Tối đa cần hiệu chỉnh trên máy thật.

Kiểm tra chỗ trống trước và trong khi ghi. Cho hủy, dọn tệp tạm, hỗ trợ tải nguồn iCloud có tiến độ. Kiểm tra thời lượng, chiều xoay, âm thanh, ngày chụp, vị trí và HDR với từng định dạng hỗ trợ. Nếu tệp đầu ra lớn hơn nguồn, báo kết quả và giữ bản gốc. Khi bị hệ thống gián đoạn, hiển thị trạng thái thật khi trở lại.

## Phạm vi và kinh doanh

| Giai đoạn | Bàn giao | Điều kiện chuyển tiếp |
|---|---|---|
| TestFlight đầu | Quyền Photos, screenshot theo tháng, lưới/vuốt, giỏ chung, lịch sử, video lớn và nén một video | Xóa đúng mục, hủy an toàn, phục hồi phiên, xử lý iCloud và thiếu dung lượng trên máy thật |
| V1 phát hành | Trùng chính xác nếu vượt kiểm thử, StoreKit 2 với mua và khôi phục, VoiceOver và Dynamic Type | Kiểm thử trên máy cũ nhất hỗ trợ và thư viện trên 10.000 mục |
| Sau V1 | Nhắc xem lại screenshot sau 30 ngày, ảnh tương tự và so sánh Best Shot, nén hàng loạt, Live Photo sang ảnh tĩnh | Đo nhu cầu và tỷ lệ hoàn thành từng luồng |
| Đánh giá sau | Files qua thư mục được chọn, Contacts có backup VCF, lịch, ghép screenshot, che thông tin, widget | Mỗi nhóm cần nhu cầu rõ và thiết kế quyền riêng |
| macOS | Thử chuyển media qua LAN có resume và xác minh checksum, sau đó mới đề nghị xóa bản iPhone. Khảo sát dọn thư mục được cấp quyền, developer cache và menu bar | Xác minh phạm vi sandbox và khôi phục sau lỗi trước khi mở rộng. Relay Internet và USB là nghiên cứu riêng |

Dọn ảnh miễn phí, cho thử nén một video. Thử nghiệm Pro mua trọn đời với nén hàng loạt khi chức năng sẵn sàng. Trình bày giá từ StoreKit, xử lý đang chờ, hủy mua, giao dịch đã mua và khôi phục. Không thu phí theo GB ước tính.

## Tiến độ và nghiệm thu

- Tuần 1–2: SwiftUI, PhotoKit, quyền giới hạn, mô hình trạng thái và luồng screenshot tới kết quả thực. Kiểm thử cấp/thu hồi quyền và xóa từ app Ảnh trong lúc duyệt.
- Tuần 3–4: AVFoundation, nén một video, preview, hủy giữa chừng; đánh giá thời gian, nhiệt, bộ nhớ trên thiết bị thật. Thử xác minh ảnh trùng trên tập ảnh có chỉnh sửa.
- Tuần 5–6: kiểm thử thư viện lớn, chữ lớn, tương phản, VoiceOver, mất mạng và máy gần đầy. Mốc sáu tuần là mục tiêu TestFlight.
- Dùng Swift Package cho logic nhận diện, quyết định bảo vệ và giỏ. Cô lập adapter PhotoKit, AVFoundation và StoreKit để mô phỏng lỗi. Dùng Vision cho ảnh tương tự khi triển khai giai đoạn sau.
- Chỉ số đánh giá bản thử: thời gian đến đề xuất đầu tiên, tỷ lệ hoàn tất phiên, số mục bỏ chọn ở bước cuối, tỷ lệ lưu video thành công và lỗi theo loại nguồn. Thu thập phản hồi tự nguyện, không gửi ảnh hoặc tên tệp.

## Prototype tương tác

Mở [prototype/gonclean-design-reference.html](prototype/gonclean-design-reference.html). Phạm vi quyền, lỗi lưu, nguồn iCloud ngoại tuyến, lỗi từng phần và mua Pro đều được mô phỏng. Ảnh minh họa và khung hình so sánh nằm trong HTML. Trạng thái demo được lưu trong trình duyệt khi localStorage khả dụng. Bảng đối chiếu thiết kế cũ được giữ tại prototype/gonclean-design-reference.html.
