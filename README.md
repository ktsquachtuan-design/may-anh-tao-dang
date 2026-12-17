# Máy ảnh tạo dáng

Ứng dụng web máy ảnh: lưới căn góc, khung tạo dáng, 16 bộ màu phim. Mở bằng Safari trên iPhone, có thể Thêm vào Màn hình chính. Ảnh chỉ xử lý trong máy.

Tự nhận dáng người dùng MediaPipe Pose Landmarker (Google, giấy phép Apache 2.0) trong thư mục `mp/`, chạy ngay trong trình duyệt; ảnh không gửi đi đâu.

## Chỉnh ảnh điện ảnh (`chinh-anh/`)

Trang chỉnh ảnh: tự cân trắng, phơi sáng, tương phản, màu; 11 tông điện ảnh (có tông Giờ xanh Phú Sĩ học từ ảnh mẫu), học tông từ ảnh mẫu bất kỳ, làm nét, khử nhiễu, hạt phim, tối góc, loé sáng; lưu ảnh cỡ gốc. Xử lý bằng WebGL ngay trong máy.

Thẻ Người & nền: tách người bằng mặt nạ của MediaPipe (`../mp/`), xoá phông với mức mờ chỉnh được, chỉnh sáng và nhiệt màu riêng người và nền, giữ màu da, mềm da tránh vùng mắt. Thẻ Hiệu ứng có thêm vệt nắng cầu vồng và vệt sáng loang.

Quay video theo tông: nút Quay video mở camera, phủ đúng tông của ảnh đang chỉnh (hoặc một tông có sẵn, hoặc tông học từ ảnh mẫu) lên khung ngắm và lên file video có tiếng. Tông được gói thành bảng màu 3D từ chính bộ chỉnh ảnh, chạy bằng WebGL; video quay bằng MediaRecorder (MP4 trên Safari), lưu qua bảng Chia sẻ. Không gửi đi đâu.

## Màn chụp

Nút Đo sáng mặt (chỉnh độ sáng theo khuôn mặt, làm bằng phần mềm; thử điểm đo phần cứng nếu trình duyệt hỗ trợ), Gợi ý sáng (thuận, chéo, bên, ngược sáng, nhắc xoay 45°) và Giờ vàng (tính giờ mặt trời từ vị trí ngay trên máy, không lưu, không gửi đi).
