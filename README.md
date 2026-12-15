# Hướng dẫn cài đặt XView trên điện thoại Android

Hướng dẫn này trình bày cách sử dụng **Shizuku** và **UnknownAuto** để cài đặt XView trên điện thoại Android

## 1. Chuẩn bị

### Đối với cách cài đặt bằng google play store
- Hiện tại đang là bản test cho nên cần thêm gmail vào danh sách test, vì vậy cần liên hệ với admin để thêm gmail vào danh sách test
- [Link tải phần mềm qua google play](https://play.google.com/apps/internaltest/4701713531478972884)
- [Liên hệ với admin](https://www.facebook.com/share/1DoNpacedJ/)

### Đối với cách cài đặt bằng file apk
Cài đặt các ứng dụng cần thiết sau trên điện thoại (khuyến nghị sử dụng điện thoại phụ vì cần bật gỡ lỗi không dây để sử dụng **Shizuku**):

- **UnknownAuto**: Tải tệp APK từ [trang phát hành UnknownAuto trên GitHub](https://github.com/GitMag/UnknownAuto/releases), sau đó cài đặt. Dùng cho mục đích đánh dấu app được sử dụng đối với android auto
- **Shizuku**: Cài đặt từ Google Play. Dùng cho mục đích chạy chế độ đa màn hình sử dụng app có sẵn trên điện thoại
- **Đối với điện thoại Xiaomi chạy MIUI**: Nếu thiết bị chỉ có package installer `com.miui.packageinstaller`, cần tải và cài đặt thêm `com.google.android.packageinstaller` phù hợp với phiên bản Android đang sử dụng. Tham khảo [link tải Package Installer](https://www.apkmirror.com/apk/google-inc/package-installer).

Sau khi cài đặt, kiểm tra điện thoại đã có cả Shizuku và UnknownAuto.

## 2. Ghép nối và khởi động Shizuku

Thực hiện lần lượt các bước sau:

| Bước 1. Kiểm tra ứng dụng | Bước 2. Mở Shizuku |
|:---:|:---:|
| Kiểm tra điện thoại đã cài đặt đầy đủ Shizuku và UnknownAuto. | Mở Shizuku và nhấn **Ghép nối**. |
| <img src="images/B1.jpg" width="300"> | <img src="images/B2.jpg" width="300"> |
| **Bước 3. Mở Tùy chọn nhà phát triển** | **Bước 4. Bật Gỡ lỗi không dây** |
| Mở **Tùy chọn nhà phát triển** trên điện thoại. Nếu chưa thấy mục này, hãy bật tùy chọn nhà phát triển theo hướng dẫn của thiết bị. | Trong Tùy chọn nhà phát triển, bật **Gỡ lỗi không dây**. |
| <img src="images/B3.jpg" width="300"> | <img src="images/B4.jpg" width="300"> |
| **Bước 5. Mở cài đặt Gỡ lỗi không dây** | **Bước 6. Chọn ghép đôi bằng mã** |
| Nhấn vào mục **Gỡ lỗi không dây** để mở phần cài đặt chi tiết. | Chọn **Ghép đôi thiết bị bằng mã ghép đôi**. |
| <img src="images/B5.jpg" width="300"> | <img src="images/B6.jpg" width="300"> |
| **Bước 7. Nhập mã ghép nối trong Shizuku** | **Bước 8. Nhập mã ghép nối** |
| Khi Shizuku hiển thị thông báo, nhấn **Nhập mã ghép nối**. | Nhập mã ghép nối đang hiển thị trên màn hình **Gỡ lỗi không dây** của điện thoại. |
| <img src="images/B7.jpg" width="300"> | <img src="images/B8.jpg" width="300"> |
| **Bước 9. Kiểm tra ghép nối** | **Bước 10. Khởi động Shizuku** |
| Sau khi ghép nối thành công, quay lại ứng dụng Shizuku. | Nhấn **Bắt đầu** trong ứng dụng Shizuku để khởi động dịch vụ. |
| <img src="images/B9.jpg" width="300"> | <img src="images/B10.jpg" width="300"> |

## 3. Cài đặt XView bằng UnknownAuto

Sau khi Shizuku đã khởi động thành công, tiến hành cài đặt XView bằng UnknownAuto:

| Bước 11. Chọn tệp APK/XAPK | Bước 12. Tiến hành cài đặt |
|:---:|:---:|
| Mở UnknownAuto và nhấn **Load APK or XAPK...**. Chọn tệp APK hoặc XAPK của XView đã lưu trên điện thoại. | Sau khi chọn tệp, nhấn **Install XView for Android Auto**. |
| <img src="images/B11.jpg" width="300"> | <img src="images/B12.jpg" width="300"> |
| **Bước 13. Xác nhận cài đặt** | **Bước 14. Kiểm tra kết quả** |
| Khi Android hiển thị thông báo xác nhận, nhấn **Cài đặt**. | Chờ đến khi UnknownAuto hiển thị thông báo **"XView installed — Android Auto will accept it"**. Điều này có nghĩa XView đã được cài đặt thành công. |
| <img src="images/B13.jpg" width="300"> | <img src="images/B14.jpg" width="300"> |

## 4. Sử dụng XView

**Bước 15. Khởi chạy XView**

Mở XView vừa cài đặt và kết nối điện thoại với Android Auto để sử dụng ứng dụng trên màn hình xe.

<p align="center">
  <img src="images/B15.jpg" width="300">
</p>

---

## Hoàn tất!

Chế độ sử dụng đa màn hình thì cần phải có app **Shizuku** để kết nối mới sử dụng được tính năng và cần bật tính năng gỡ lỗi wireless (cân nhắc trước khi sử dụng) 
