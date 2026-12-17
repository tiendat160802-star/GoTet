GoTet – gói triển khai GitHub Pages

Upload toàn bộ nội dung trong ZIP này vào repository GitHub Pages hiện tại.
Không upload firebase-functions hoặc firestore.rules lên Pages.

LƯU Ý QUAN TRỌNG:
Trước khi dùng tính năng GPS nhóm, hãy mở Firebase Console > Firestore Database > Rules và publish rules đã cập nhật trong gói FULL-SOURCE (sau khi sao lưu và rà soát rules đang chạy).

GoTet tiếp tục dùng Firebase project tripmate-93041, Anonymous Auth và VAPID public key cũ. Không tạo project mới.

Tính năng mới:
- Tab Hành trình.
- Chia sẻ GPS realtime giữa các thành viên đã bật chia sẻ (cần HTTPS, quyền vị trí và mạng; không đảm bảo chạy nền khi khóa màn hình).
- Thời tiết hiện tại theo tọa độ qua Open-Meteo.
- Tra cứu trạm xăng, sửa xe, bệnh viện, nhà thuốc, nhà nghỉ và quán ăn qua Google Maps.

Chưa có: dự báo toàn tuyến, SOS thực gửi, cảnh báo đường cộng đồng, bản đồ offline và GPS nền native.

Kiểm tra trên hai điện thoại trước khi dùng thật. Đảm bảo đã publish Firestore Rules mới.
