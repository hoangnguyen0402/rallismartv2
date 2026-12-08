---
layout: page
title: Home
subtitle: Welcome to RalliSmart app
sitemap:
  priority: 0.9
---

# Tải ứng dụng

Ứng dụng Android (Google Play): [https://play.google.com/store/apps/details?id=vn.com.rangdong.rallismartv3dev&hl=vi](https://play.google.com/store/apps/details?id=vn.com.rangdong.rallismartv3dev&hl=vi)

Ứng dụng iOS (App Store): [https://apps.apple.com/vn/app/rallismart/id6473519029](https://apps.apple.com/vn/app/rallismart/id6473519029)

# Sản phẩm thuộc giải pháp

Xem các sản phẩm thuộc giải pháp nhà thông minh Rạng Đông: [https://rangdong.com.vn/nha-thong-minh-rang-dong.html](https://rangdong.com.vn/nha-thong-minh-rang-dong.html)

# Biểu mẫu chính sách

- [Chính sách bảo mật]({{ '/assets/file/chinh-sach-bao-mat.pdf' | prepend: site.baseurl }}){:target="_blank" rel="noopener"}
- [Tiếp nhận và giải quyết phản ánh, yêu cầu, khiếu nại]({{ '/assets/file/tiep-nhan-giai-quyet-khieu-nai.pdf' | prepend: site.baseurl }}){:target="_blank" rel="noopener"}
- [Chính sách giá]({{ '/assets/file/chinh-sach-gia.pdf' | prepend: site.baseurl }}){:target="_blank" rel="noopener"}
- [Chính sách thanh toán]({{ '/assets/file/chinh-sach-thanh-toan.pdf' | prepend: site.baseurl }}){:target="_blank" rel="noopener"}
- [Điều kiện cung cấp dịch vụ]({{ '/assets/file/dieu-kien-cung-cap-dich-vu.pdf' | prepend: site.baseurl }}){:target="_blank" rel="noopener"}
- [Chính sách hoàn tiền]({{ '/assets/file/chinh-sach-hoan-tien.pdf' | prepend: site.baseurl }}){:target="_blank" rel="noopener"}

---

# Hướng dẫn xoá tài khoản

Bạn có thể xoá tài khoản RalliSmart ngay trong ứng dụng theo các bước sau. Khi xoá tài khoản, **toàn bộ dữ liệu cá nhân của bạn sẽ bị xoá vĩnh viễn và không thể hoàn tác**.

1. Mở tab **Cài đặt**, chọn **Cài đặt chung** để vào trang **Tài khoản**.
2. Tại trang **Tài khoản**, chọn **Xoá tài khoản**, sau đó xác nhận bằng nút **Xoá** trong hộp thoại.

<div style="display:flex;flex-wrap:wrap;gap:24px;justify-content:center;margin:24px 0;">
  <figure style="margin:0;max-width:260px;text-align:center;">
    <img src="{{ '/screenshots/profile.png' | prepend: site.baseurl }}" alt="Màn hình Cài đặt tài khoản RalliSmart" style="width:100%;border:1px solid #e5e5e5;border-radius:16px;">
    <figcaption style="margin-top:8px;color:#666;font-size:90%;">Bước 1 — Cài đặt &rsaquo; Cài đặt chung</figcaption>
  </figure>
  <figure style="margin:0;max-width:260px;text-align:center;">
    <img src="{{ '/screenshots/select-delete.png' | prepend: site.baseurl }}" alt="Hộp thoại xác nhận xoá tài khoản RalliSmart" style="width:100%;border:1px solid #e5e5e5;border-radius:16px;">
    <figcaption style="margin-top:8px;color:#666;font-size:90%;">Bước 2 — Xoá tài khoản &rsaquo; xác nhận Xoá</figcaption>
  </figure>
</div>

Nếu cần hỗ trợ, vui lòng liên hệ: [technical@rangdong.com.vn](mailto:technical@rangdong.com.vn) hoặc hotline [1900 2098](tel:19002098).

---

# CHANGELOG

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.6.0 (17): 09/11/2026

**Sửa lỗi:**

- Fix lỗi đơ/crash app trên iOS khi phóng to/thu nhỏ màn hình xem Camera Rạng Đông nhiều lần
- Chỉ hiển thị cảnh báo bật phát sóng Wi-Fi HC khi tìm mạng ở tab Wi-Fi (bỏ cảnh báo khi chuyển từ LAN sang Wi-Fi)

## 1.6.0 (16): 15/10/2026

**Sửa lỗi:**

- Sửa topic khi gửi/nhận bản tin dừng quét thiết bị qua cloud
- Bổ sung thông báo bật wifi HC khi cấu hình wifi HC
- Vô hiệu hoá tài khoản Camera Rạng Đông khi xoá tài khoản Ralli
- Xoá chủ sở hữu camera rạng đông khi xoá nhà

## 1.6.0 (5): 15/10/2026

**Sửa lỗi:**

- Fix lỗi không nhận được bản tin thiết bị mới và dừng quét thiết bị qua cloud
- Fix: Lỗi nhảy bàn phím nhập mật khẩu Wifi cài đặt cho HC trên iOS
- Validate nội dung rule thông báo không được để trống
- Revert lại sao lưu HC cho HC02-HC03-HC04
- Fix lỗi BCKP không xoá liên kết cũ

**RaIO:**

- Bổ sung thời gian đếm ngược khi quét thiết bị RaIO
- Kiểm tra băng tần mạng wifi cấu hình thiết bị RaIO
- Bổ sung trường hợp lí do đăng xuất khi đổi mật khẩu
- Đồng bộ dữ liệu lập lịch khi có thay đổi
- Bổ sung bật/tắt lập lịch

## 1.6.0 (4): 10/10/2026

- Tự động chọn tất cả nút của công tắc khi cài đặt cảnh cho nhóm
- Đổi giao diện chi tiết ổ cắm đơn Tuya từ ảnh sang component

## 1.6.0 (2): 09/10/2026

- Cố định cỡ chữ app khi thay đổi cỡ chữ hệ thống
- Tích hợp SDK RaIO và tính năng thiết bị CTCU, Ổ cắm đơn RaIO (thêm qua HC và WiFi)
- Bổ sung màn hình quản lý thiết bị
- Sửa lỗi:
  - Sửa giao diện cài đặt mạng hc giống thiết kế
  - Giao diện khi nhấn vào Cài đặt mạng: phân biệt HC01 và HC02
  - Sao lưu hc bỏ button các bản sao lưu trước đó
  - Bổ sung note cảnh báo màn hình quét wifi
  - Bổ sung modal cảnh báo khi chuyển từ kết nối lan -> wifi

## 1.6.0 (1): 06/10/2026

- Update FLISDK fix lỗi crash app trên android
- Fix: [Bug] Yêu cầu hiển thị Firmware Name ở màn hình thông tin camera
- Fix: [Bug] Lỗi hiển thị sai dung lượng sử dụng thẻ nhớ tại thẻ chung "Cài đặt lưu trữ" sau khi thực hiện format thẻ nhớ
- Tắt tính năng phát hiện con người đồng thời tắt các tính năng "theo dõi con người", "đóng khung người" (yêu cầu app không gửi lệnh tắt "theo dõi con người", "đóng khung người" để thiết bị có thể đồng bộ lại khi bật)
- Fix: [Bug] App thao tác được khi điện thoại đã khóa màn hình do cấp quyền hoạt động nền (phục vụ tính năng button calling của camera)
- Triển khai các tính năng mới:
  - Tính năng cài đặt, cấu hình wifi cho HC
  - Tính năng Sắp xếp, Yêu thích Kịch bản
  - Tính năng cài đặt đầu ra thông báo cho rule
  - Tính năng quét thiết bị qua cloud

## 1.5.3 (197)

- Cập nhật SDK camera VHome

## 1.5.3 (196)

- Hỗ trợ Camera Ralli tích hợp Cửa cuốn

## 1.5.3 (195)

- Hỗ trợ Camera VHT tích hợp Cửa cuốn
- Hiển thị thông tin thiết bị liên kết với KDKP

## 1.5.3 (194) (Android)

- Khởi tạo Tuya SDK khi mở App

## 1.5.3 (193)

- Tính năng mới:
  - Bổ sung border thẻ thiết bị đã được cài đặt trong tự động hóa, kịch bản
  - Bổ sung trạng thái online, offline của thiết bị wifi ở màn hình trang chủ (Ổ cắm đơn, CTCU)
  - Bổ sung text hiển thị phần trăm trạng thái điều khiển của thiết bị
    - Phần trăm mở: Công tắc rèm BLE
    - Phần trăm đóng: Công tắc cửa cuốn BLE-Wifi, Wifi
  - Hỗ trợ Camera Viettel
- Sửa lỗi:
  - Sửa lỗi sai số thứ tự trong tên thiết bị khi thêm Công tắc 2 chiều không dây
  - Sửa lỗi thao tác khi cuộn danh sách sắp xếp đầu ra tự động hóa, chỉ sắp xếp khi nhấn giữ vào icon sắp xếp trên thẻ
  - Bổ sung đồng bộ thông tin nhà chưa đồng bộ thành công khi Mở App và khi có kết nối lại với Cloud
  - Xoá dữ liệu Rule của thiết bị Tuya lưu trên Cloud Ralli khi nhận được bản tin xoá thiết bị
- Camera Rạng Đông:
  - Khi nhấn vào thẻ tìm kiếm thiết bị qua Bluetooth, app IOS không hiển thị cảnh báo "Bạn chưa bật Bluetooth"
  - Sửa lỗi lấy sai giá trị khoảng cách giữa 2 lần cảnh báo
  - Không hiển thị cảnh báo chưa bật bluetooth trên iOS
  - Sửa text đăng kí cloud -> Đăng kí csh
  - Bỏ quyền PTZ đối với camera Outdoor
  - Hiển thị ip local thay vì ip public

## 1.5.2 (191)

- Android:
  - Sử dụng lại thư viện MQTT V3 cho kết nối MQTT với các HC và Broker
- Data Logger Rạng Đông:
  - Thay đổi format của các giá trị phân tích định kỳ (Hàng ngày/tháng/năm/Tổng): Sản lượng, tiêu dùng, lưới (mua, hoàn), Pin (Sạc, xả)
  - Tính năng mới: Cài đặt lại mạng WiFi cho Logger
- Camera Rạng Đông:
  - Sửa lỗi:
    - Sửa lỗi không phản hồi khi format thẻ nhớ
    - Sửa lỗi không đồng bộ tuần tra giữa các máy và khi thoát màn camera ra và vào lại
    - Sửa đổi luồng multiview: xem stream 2 camera 1 thời điểm
    - Kiểm tra quyền sử dụng camera của tài khoản và hiển thị thông báo nếu tài khoản không có quyền
    - Sửa lỗi hiển thị tên camera trong danh sách có thể quét dù camera không còn phát Bluetooth
    - Sửa lỗi không có popup cảnh báo khi người dùng cài thời gian giữa 2 lần cảnh báo <90 giây
  - Tính năng mới:
    - Bổ sung kiểm tra camera khuyến mại, hiển thị thông báo có gói khuyến mại và đăng kí gói cước cloud khi xác nhận (hiện tại ẩn tính năng này trên Production chờ Cloud release)
    - Bổ sung tính năng cài đặt lập lịch thông báo
    - Bổ sung kiểm tra cờ reset khi thêm camera và hiển thị thông báo chờ camera reset nếu cờ được bật

## 1.5.2 (186): 10/07/2026

- Bổ sung version và gửi lệnh cập nhật firmware cho data logger

## 1.5.2 (185): 10/07/2026

- Restore lại mqttv3
- Camera Rạng Đông:
  - Bổ sung kiểm tra cờ reset khi thêm camera và hiển thị thông báo
  - Chỉnh sửa tối ưu luồng cài đặt lập lịch thông báo

## 1.5.2 (185): 06/07/2026

**Camera Rạng Đông:**

- Fix lỗi:
  - Fix lỗi không phản hồi khi format thẻ nhớ
  - Fix lỗi không đồng bộ tuần tra giữa các máy và khi thoát màn camera ra và vào lại
  - Sửa đổi luồng multiview: xem stream 2 camera 1 thời điểm
  - Fix các lỗi về quyền chia sẻ camera
  - Fix: Lỗi camera không còn phát Bluetooth nhưng app vẫn hiển thị tên camera trong danh sách có thể quét
  - Fix: [Bug] Lỗi chưa có popup cảnh báo khi người dùng cài thời gian giữa 2 lần cảnh báo <90 giây
- Tính năng mới:
  - Bổ sung kiểm tra camera khuyến mại, đăng kí gói cước cloud khi xác nhận
  - Bổ sung tính năng cài đặt lập lịch thông báo

**Data logger:**

- Thay đổi cấu trúc màn hình setting của data logger rd
- Bổ sung cài đặt lại mạng cho data logger rd

## 1.5.2 (184): 03/07/2026

- Thay đổi cấu trúc màn hình setting của data logger rd

## 1.5.2 (Pre-release)

- Thay đổi:
  - Đèn điều hoà phòng tắm: Cập nhật trạng thái đèn tắt khi đèn sưởi có chế độ OFF
- Sửa lỗi:
  - Aptomat WiFi: Sửa lỗi giao diện text "Tổng điện năng tiêu thụ (kWh)" không nhìn thấy ở Light Theme

## 1.5.1 (183): 29/06/2026

**Camera Rạng Đông:**

- Sửa đổi màn hình multiview: Cho phép xem 1 camera 1 lần, những camera còn lại sẽ hiển thị thumbnail
- Chia sẻ Camera (sửa quyền thì vẫn ko cập nhật theo ds quyền mới)
- Tính năng tuần tra: không đồng bộ trạng thái đang tuần tra trong TH sử dụng thiết bị khác và đóng app vào lại; fix lỗi không điều khiển được tuần tra trên android
- Dialog cập nhật góc quay khi nhấn lần thứ 2 không sử dụng được phải thoát app ra vào lại
- Khi bật đàm thoại trên IOS không bật âm thanh livestream
- Tăng giảm âm thanh cuộc gọi khi đàm thoại ảnh hưởng tới âm thanh phát ra từ loa của camera

## 1.5.1 (182): 24/06/2026

**Camera Rạng Đông:**

- Fix lỗi loop khi load moment cloud

## 1.5.1 (181): 24/06/2026

**Camera Rạng Đông:**

- Fix lập lịch tuần tra: bổ sung thời gian kết thúc tuần tra
- Fix momemt cloud: chỉ query moment đến thời điểm thiết bị được tạo
- iOS: Cập nhật mô tả quyền sử dụng microphone
- Android: Loại bỏ dependency không sử dụng

## 1.5.1 (179): 20/06/2026

**Camera Rạng Đông:**

- Sửa text "Theo dõi chuyển động" thành "Theo dõi người"
- Bổ sung switch bật tắt khuôn mặt (theo thiết kế figma)
- Floating detection menu đổi motion detect -> chế độ riêng tư
- Lật hình ảnh tạm thời để 2 chế độ: Bình thường, Lật 180 độ
- Fix rule face
- Bổ sung tính năng: nâng cấp Firmware
- Update android FLISDK Cải thiện P2Talk lúc được lúc ko

## 1.5.1 (178): 18/06/2026

**Camera Rạng Đông:**

- Cải tiến điều khiển PTZ: cho phép nhấn giữ để điều khiển, bổ sung joystick
- Update ios SDK fix lỗi hiển thị sai thông tin đăng nhập

## 1.5.1 (177): 18/06/2026

**Camera Rạng Đông:**

- Loại bỏ cảnh báo "Im lặng" trong cài đặt âm thanh cảnh báo
- Bổ sung switch tắt/bật nhận diện khuôn mặt ở cài đặt "Phát hiện và cảnh báo"
- Bổ sung hiệu ứng chụp ảnh/quay phim ở màn hình livestream
- Sửa giao diện, tăng cường trải nghiệm người dùng

## 1.5.1 (176): 16/06/2026

**Camera Rạng Đông:**

- Sửa đổi giao diện màn hình multiview
- Fix lỗi cài đặt face camera
- Button calling: Fix Lỗi đã tắt đàm thoại vào màn hình cài đặt và quay lại, app tự động bật đàm thoại
- Ẩn nút mua gói cước cloud và các gói cước có sẵn (chỉ hiển thị lịch sử giao dịch)
- Update android/ios FLISDK: Fix lỗi P2Talk lúc được lúc không, fix lỗi p2talk và adjust volumn ảnh hưởng đến audio xuống camera, Validate các quyền được chia sẻ đối với tài khoản được chia sẻ camera
- Ẩn tính năng tuần tra ở màn hình cài đặt đối với camera outdoor
- Bổ sung tính năng điều khiển LED camera

## 1.5.0 (173)

- Đồng bộ tài khoản Tuya: Bổ sung kiểm tra nhà bên Rạng Đông Smart còn tồn tại hay không
- Sửa lỗi:
  - Data logger Rạng Đông:
    - Thay đổi key dailyGridFeedIn, dailyGridPurchased thành dailyFedToGrid, dailyPurchased khi gọi API chart
    - Không có lựa chọn tham số hiển thị % PIN tại biểu đồ
  - Ổ cắm thông minh wifi 4/6: Thay đổi title của dialog cài đặt đèn báo

## 1.5.0 (172)

- Thiết bị mới: Data Logger Rạng Đông
- Thay đổi: Ổ cắm OC09 — thay đổi hiển thị cài đặt nút "Ổ cắm" -> "Trạng thái" tại giao diện cài đặt chi tiết hẹn giờ

## 1.5.0 (171)

- Thay đổi: Cho phép xoá thiết bị WiFi lưu trên RalliSmart ngay cả khi xoá bên Tuya thất bại
- Công tắc cửa cuốn WiFi: Bổ sung tính năng tích hợp Live view Camera
- Ổ cắm WiFi 0C09:
  - Điều chỉnh vị trí nút trên giao diện đúng với vị trí thực tế trên Ổ cắm
  - Thay đổi tên ổ "Nút" -> "Ổ cắm"
- Tính năng mới: Trợ giúp và Phản hồi

## 1.5.0 (170)

- Thay đổi: Phân biệt chính xác Ổ cắm kéo dài và Ổ cắm đơn WiFi khi quét thiết bị
- Thiết bị mới: Công tắc cửa cuốn WiFi

## 1.5.0 (168)

- iOS: Cập nhật Tuya SDK Ver 7.5.0.3
- Thay đổi luồng đồng bộ tài khoản Tuya:
  - Đối với tài khoản Ralli chưa có tài khoản Tuya: Tạo mới tài khoản Tuya với username Ralli và mật khẩu sinh ngẫu nhiên (Tuya mặc định tạo 1 nhà mới); Đồng bộ thông tin nhà mới của Tuya với thông tin nhà của RalliSmart
  - Đối với tài khoản Ralli đã có tài khoản Tuya: Thử đăng nhập tài khoản Tuya theo thứ tự ưu tiên (mật khẩu Tuya mà Cloud RalliSmart lưu → mật khẩu Ralli → mật khẩu do user tự nhập); Tạo mới một nhà Tuya và đồng bộ thông tin nhà với nhà Ralli
- Thiết bị mới: Ổ cắm kéo dài WiFi OC02
- Thay đổi:
  - Điều chỉnh giao diện Switch trên iOS
  - Bổ sung lưu thông tin version firmware thiết bị WiFi sau khi quét thiết bị thành công

## 1.5.0 (167): 10/06/2026

- Bổ sung cài đặt đóng khung người
- Loại bỏ thông báo "lỗi cài đặt thiết bị"
- Cải tiến: Khi lướt thanh timeline tới vị trí không có video, thanh timeline bị back lại vị trí cũ → mong muốn chuyển đến video gần nhất
- Cải tiến: sửa lại giao diện dialog edit góc tuần tra

## 1.5.0 (166)

- Ngừng hỗ trợ Camera VHT:
  - Giao diện **Tất cả thiết bị (trang chủ)** và tab **Camera**: Hiển thị thẻ Camera VHT nhưng khi user chọn sẽ thông báo "Loại thiết bị này không còn được hỗ trợ"
  - Giao diện **Multi-View** và giao diện điều khiển Cửa cuốn: Không hiển thị LiveView
  - Thêm mới Camera: Không hiển thị loại Camera VHT
- Thiết bị mới: Cảm biến khói WiFi

## 1.5.0 (10 - 165): 09/06/2026

- Rule cho khuôn mặt người camera Rạng Đông
- Fix: Xem livestream tại màn hình xoay ngang trên IOS, khi thực hiện thao tác chụp ảnh, App lại bật / tắt báo động
- Update android SDK:
  - Sửa lỗi Siren mất trạng thái off
  - Thêm FaceDetect cho Cloud Motion
  - Cải thiện P2Talk lúc được lúc ko
  - Kiểm tra lại khi P2TALK và adjust volumn thì ảnh hưởng đến audio xuống camera

## 1.5.0 (9): 08/06/2026

- Sửa lỗi thêm sửa xoá khuôn mặt cho tính năng AI thông minh
- Sửa lỗi tính năng tuần tra thủ công
- Bổ sung Moment Cloud phát hiện khuôn mặt
- Tính năng mới: button calling (đàm thoại 2 chiều khi nhấn nút dưới camera)

## 1.5.0 (8): 04/06/2026

- Fix lỗi:
  - Cải thiện chất lượng ảnh và thêm modal xem ảnh khuôn mặt
  - Bổ sung tính năng add và delete face cho camera
  - Xem livestream tại màn hình xoay ngang trên android, bật chức năng PTZ, khối PTZ che kín màn hình xem livestream
  - Update sdk android: Sửa lỗi Push To talk lúc có lúc không, Chuyển output audio Livestream thành Media
- Bổ sung tính năng mới: tuần tra thủ công

## 1.5.0 (7): 30/05/2026

- Fix lỗi:
  - Nhấn ra khoảng trống để đóng bàn phím khi nhập thông tin wifi
  - Lỗi không có âm thanh khi tắt âm thanh livestream trước khi đàm thoại
  - Hiển thị sai text khi bật/tắt âm thanh cảnh báo thành công
  - Lỗi đồng bộ thanh timeline và không phát video cuối cùng khi chuyển ngày xem lại
  - Không tự động chuyển video khi xem lại trên cloud
  - Lỗi cho phép xóa camera đối với tài khoản được chia sẻ
  - Chỉnh sửa lại giao diện chặn khi tài khoản chưa được cấp quyền trên camera
  - Lỗi zoom ở màn hình multi view

## 1.5.0 (6): 28/05/2026

- Update Android SDK:
  - Fix ListenStatus bị timeout
  - Fix BleConfig không ngắt kết nối sau khi Setup wifi
  - Cloud moments: trả về 2200 khi ko có data

## 1.5.0 (5): 27/05/2026

- Chỉnh sửa UI màn hình thanh toán gói cước cloud
- Sửa lỗi bàn phím bị nhấp nháy liên tục ở màn hình điền thông tin wifi
- Bổ sung tính năng sắp xếp ở màn hình multiview trong trường hợp hiển thị 1 cột
- Fix lỗi lắng nghe trạng thái khi thêm camera thành công ngay lập tức
- Chỉnh sửa ổn định khi quét BLE camera: 3s quét 1 lần
- Chỉnh sửa giao diện nút đàm thoại 2 chiều
- Fix tính năng khoanh vùng an ninh đôi khi tự động thoát (văng ra ngoài) hoặc báo lỗi trong quá trình thiết lập
- Chỉnh sửa cơ chế tải sự kiện cloud
- Bổ sung "Thời hạn bảo hành:"
- IOS: Cập nhật SDK fix lỗi không thêm được cam khi cắm LAN
- Android: Cập nhật SDK fix lỗi điều chỉnh âm lượng khi xem cam bị nhận diện nhầm thành "âm lượng cuộc gọi" thay vì âm lượng Media

## 1.5.0 (4): 21/05/2026

- Bổ sung kiểm tra lại giao dịch thanh toán cloud trong trường hợp ứng dụng bị crash hoặc mất kết nối internet
- Tích hợp menu nhận diện và phát hiện khuôn mặt cho camera RangDong
- Sửa thông báo phát hiện chuyển động

## 1.5.0 (3): 19/05/2026

- Fix lỗi giật lag khi back từ màn hình multiview (ios)
- Fix lỗi không tự động điền thông tin wifi khi cấu hình camera
- Ẩn cài đặt camera đối với thành viên không phải chủ nhà và không được chia sẻ camera
- Fix lỗi không thêm được camera nếu cắm LAN
- Sửa đổi tính năng thanh toán gói cước cloud
- Cải thiện tốc độ kết nối livestream iOS
- Fix lỗi crash app khi thêm camera trong trường hợp đăng kí dịch vụ thất bại

## 1.5.0 (2): 13/05/2026

- Bổ sung tính năng mới:
  - Tính năng cài đặt góc quay tuần tra
  - Tính năng cài lịch tuần tra
  - Tính năng chia sẻ camera
  - Tính năng quản lý gói cước cloud và thanh toán gói cước cloud

## 1.4.1 (160)

- Bổ sung luồng xoá dữ liệu chia sẻ khi xoá tài khoản Quản trị viên khỏi nhà

## 1.4.0 (159)

- Sửa lỗi không hiển thị tích chọn Thiết bị trong giao diện phân quyền của thành viên sau khi chủ nhà thêm thiết bị mới vào Phòng được chia sẻ

## 1.4.0 (158)

- Sửa lỗi đồng bộ sai thông tin quyền khi thực hiện thao tác xoá thành viên sau đó đổi chủ nhà

## 1.4.0 (157)

- Sửa lỗi đồng bộ sai thông tin quyền của chủ nhà
- Bổ sung luồng cập nhật thông tin chủ nhà tại giao diện Chi tiết Nhà

## 1.4.0 (156)

- Sửa lỗi chọn phòng khi phân quyền

## 1.4.0 (155)

- Sửa lỗi không load được thông tin sau khi xóa quyền và thêm lại ở TV

## 1.4.0 (154)

- Bổ sung xoá thiết bị ở tài khoản thành viên khi:
  - Tài khoản chủ nhà xoá thiết bị
  - Tài khoản chủ nhà reset cứng thiết bị quét lại

## 1.4.0 (153)

- Sửa lỗi mất phòng khi cập nhật phòng
- Sửa lỗi vẫn hiển thị check all thiết bị khi share
- Sửa lỗi reload danh sách thiết bị, phòng tại màn quản lý
- Cập nhật xóa quyền member
- Sửa chọn tất cả thiết bị trong phòng khi chọn phòng phân quyền

## 1.4.0 (152)

- Mặc định tích chọn tất cả phòng và thiết bị khi chia sẻ quyền lần đầu
- Sửa lỗi đồng bộ mất thiết bị sau khi tài khoản chủ nhà cập nhật thông tin thiết bị
- Sửa lỗi hiển thị danh sách tích chọn quyền cũ sau khi chia sẻ thành công

## 1.4.0 (151)

- Tính năng mới: Phân quyền Phòng/Thiết bị theo tài khoản thành viên

## 1.4.0 (150)

- Bổ sung kiểm tra điều kiện số lượng thiết bị để hiển thị icon sắp xếp
- Bổ sung luồng reload thứ tự sắp xếp

## 1.4.0 (149)

- Tính năng mới: Sắp xếp Phòng/Thiết bị

## 1.4.0 (148)

- Sửa lỗi giao diện danh sách Phòng tại Trang chủ khi xoay ngang trên iPad
- Bổ sung giao diện khi không có Danh sách khuyến nghị khi xoay ngang màn hình
- Bổ sung cảnh báo khi cấu hình thời gian hẹn tắt của công tắc quá 18h

## 1.4.0 (147)

- Cập nhật giao diện khi xoay ngang màn hình: Trang chủ/Màn hình Điều khiển Công tắc cảm ứng

## 1.4.0 (146)

- Tự động tải lại danh sách lịch sử hoạt động của thiết bị mỗi 5s

## 1.4.0 (145)

- Bổ sung tab Thiết bị Smart và Đèn tại Trang chủ
- Tính năng mới: Lịch sử hoạt động của các loại thiết bị:
  - Công tắc cửa cuốn BLE (22018, 22025, 22036)
  - Công tắc cửa cuốn BLE-WiFi (22044, 22045)
  - Công tắc cảm ứng Ralli (22012, 22013, 22014, 22015)
  - Công tắc cảm ứng Ralli vuông (22019, 22020, 22021, 22022)
  - Công tắc cảm ứng Ralli mẫu mới (22026 -> 22033)
  - Công tắc cảm ứng BLE-WiFi (22040, 22041, 22042, 22043)
  - Công tắc cảm ứng BLE-WiFi vuông (22048, 22049, 22050, 22051)

## 1.3.1 (144)

- Sửa lỗi không hiển thị thiết bị khi quét qua Cloud ngay sau khi thêm mới HC (xảy ra khi bật cả Wifi và 5G, quét qua 5G khi tắt Wifi hoặc đổi mạng Wifi khác)

## 1.3.1 (143)

- Tăng Thời gian chờ lưu Hẹn giờ cho Công tắc từ 10s -> 20s
- Thêm Cảnh báo khi cài đặt đếm ngược nhỏ hơn 5s đối với Công tắc trên HC version < 2.0.0
- AiBox:
  - Tách Cấu hình nhận diện Khói và Ngã thành hai tiến trình độc lập
  - Sửa lỗi cập nhật sai danh sách camera xuống aibox sau khi cài đặt tiến trình Khu vực và quay lại giao diện Chi tiết AiBox
- Cập nhật icon cho các Công tắc hình vuông
- Sửa lỗi không quét được thiết bị ghép nối qua Cloud với HC version > 2.0.0

## 1.3.1 (142)

- Cập nhật tên Cảnh mặc định theo thứ tự
- Cập nhật thuộc tính thiết bị cho HC version > 2.0.0:
  - Đèn điều hòa phòng tắm: TIME_OFF, TIME_DRY, PERIOD_DRY, TIME_OFF_FAN
  - Cảm biến chuyển động CB15 V2: LUX_MIN, LUX_MAX, MOTION_DISTANCE_MIN/MAX, MOTION_SENSITIVE, BREATH_DISTANCE_MIN/MAX, BREATH_SENSITIVE
- AIBox:
  - Khôi phục giao diện cài đặt Rule đầu vào khu vực
  - Bổ sung cài đặt Rule đầu vào Cảnh báo Ngã và Khói cháy
  - Thêm màn hình cài đặt Tiến trình Cảnh báo Ngã và Khói cháy cho camera
- Camera Rạng Đông:
  - Fix lỗi bị crash app khi thay đổi ngày xem lại
  - Sửa lỗi không quét cấu hình được camera qua APmode (IOS)
  - Fix lỗi không tải được thông tin chi tiết camera trên android
  - Fix lỗi bị livestream bị treo frame cuối cùng trước khi bật chế độ riêng tư (IOS)
  - Upgrade android FliSDK phiên bản 0.4.5, ios phiên bản v1.3.5.1 (bản vá FliSDK version: 3.0.11): Điều chỉnh thời gian Timeout Connect livestream (Android và iOS); Session cache (Android)

## 1.3.1 (141)

- Thay đổi trạng thái thiết bị khi điều khiển tại thẻ thiết bị trang chủ (Công tắc chuyển mạch, Ổ cắm công tắc, Công tắc núm xoay)
- Sửa lỗi:
  - Sửa lỗi hiển thị sai thời gian sau khi cài đặt Hẹn tắt nút 2 Công tắc âm trần trên HC version > 2.0.0
  - Sửa lỗi không cài đặt được Camera để vẽ Zone AiBox
- Camera Rạng Đông:
  - Sửa lỗi bị đen màn hình khi vào singleview từ multiview
  - Cho phép chỉ chọn 1 camera khi cấu hình qua ble
  - Sửa text "Tắt chế độ ban đêm"
  - Disable icon âm thanh livestream khi đang sử dụng đàm thoại 2 chiều
  - Sửa lỗi ngược điều khiển âm thanh moment cloud android
  - Sửa lỗi thi thoảng bị crash app khi vào màn hình playback
  - Bổ sung đăng kí/gia hạn gói dịch vụ cloud

## 1.3.1 (140)

- Thay đổi số lượng cảnh mặc định khi thêm thiết bị vào phòng từ 6 thành 4 cảnh (Tắt phòng, Mùa hè, Trung tính, Sinh nhật)
- Quét thiết bị: Bổ sung kiểm tra version HC hỗ trợ tính năng quét thiết bị qua Cloud (version ≥ 2.2.3)
- AIBox: Bổ sung cài đặt Cảnh báo Ngã/Khói cháy
- Camera Rạng Đông:
  - Fix lỗi:
    - Fix lỗi đã xem hết video moment cloud cũ, không tự phát video tiếp theo
    - Fix lỗi không trở về trạng thái âm thanh livestream cũ khi bật đàm thoại 2 chiều
    - Fix lỗi đồng bộ thanh danh sách video khi điều hướng sang tab phát lại trên thẻ nhớ
    - Tăng timeout cài đặt camera tránh lỗi quá timeout nhưng vẫn cài đặt thành công
    - Fix lỗi vẫn đen màn hình khi tắt chế độ riêng tư nhanh ở màn hình livestream
    - Fix lỗi không nhấn được ghi hình khi chưa cấp quyền máy ảnh trên IOS
    - Reapply tốc độ phát sự kiện cloud khi chuyển video
    - Fix lỗi crash app khi xoay ngang màn hình trên IOS
  - Tính năng mới:
    - Bổ sung cài đặt tắt bật theo dõi chuyển động, phát hiện khuôn mặt và đóng khung người
    - Bổ sung cài đặt lịch trình chế độ riêng tư
    - Bổ sung cài đặt lịch trình cảnh báo
    - Bổ sung hình ảnh khi cài đặt vùng an ninh

## 1.2.1 (139): 16/04/2026

- Loại bỏ cơ chế preload livestream
- Thêm thông báo "Tính năng cập nhật ở các phiên bản tiếp theo" cho các tính năng AI và Chia sẻ Camera chưa hoàn thiện
- Bổ sung kiểm tra dịch vụ Camera Rạng Đông khi thêm qua ble
- Bổ sung cơ chế tự động làm mới token khi token hết hạn hoặc không hợp lệ
- Fix lỗi crash app trên iphone 6 (ios ver15) khi xoay ngang màn hình
- Bổ sung dialog xoá cứng camera trong trường hợp không xoá được chủ sở hữu ở SDK
- Bổ sung cơ chế lazy loading sự kiện cloud (lấy 100 sự kiện trong 2 tiếng, người dùng kéo hết danh sách sẽ tự động lấy tiếp)

## 1.2.1 (138): 14/04/2026

- Đổi FHD -> 2K
- Fix text "Cấu hình thành công cho loa" khi cấu hình lại wifi
- Mặc định video sự kiện trên cloud phải phát video gần nhất; đảo thứ tự video tại tab sự kiện (video gần nhất lên trên cùng)
- Fix lỗi không lật vùng an ninh khi cài đặt lật ảnh
- Fix: Bổ sung cường độ tín hiệu và prewarm video bằng việc connect trước (theo đề xuất của FPT)
- IOS:
  - Fix: yêu cầu bật bluetooth nếu chưa bật trên ios khi quét ble
  - Fix lỗi không điền thông tin SSID wifi khi thêm camera trên IOS
  - Bổ sung record có âm thanh livestream/playback SD card/moment Cloud
  - Xem livestream và mở audio lần đầu không có tiếng (xảy ra trên ios đời cao và chỉ bị lần đầu vào app)
  - Fix lỗi vẫn thực hiện thao tác quét QR khi app ở màn hình nhập thông tin wifi
  - Sửa lỗi điều khiển ngược chiều PTZ
- Android:
  - Fix lỗi không phát toàn bộ video khi chọn xem lại 1 video trên thẻ nhớ
  - Fix lỗi không snapshot được playback SD card
  - Fix lỗi pause/resume -> Cài đặt độ phân giải không có callback onchangeresolution trả về
  - Fix lỗi không có âm thanh khi play Moment Cloud (trên thiết bị SS20FE)
  - Bổ sung Record Moment Cloud luôn có âm thanh
  - Cải thiện tốc độ Connect LiveStream ở lần đầu tiên

## 1.2.1 (137): 10/04/2026

- Fix hiển thị sai vùng cảnh báo sau khi cài đặt (android)
- Mặc định hiển thị vùng an ninh là toàn màn hình
- Fix lỗi zoom livestream không mượt mà trên (android) (loại bỏ gesture ở JS)
- Fix lỗi xem multiview: zoom stream bị tràn màn hình (android)
- Fix cảnh báo: Nếu bật cảnh báo và tắt từ IOS, không có callback tắt android (không đồng bộ)
- Fix lỗi Không ổn định khi cấu hình qua APmode (IOS)
- Fix lỗi ẩn app (cho app chạy ngầm) khi vào lại không giữ được trạng thái livestream cũ

## 1.2.1 (136): 07/04/2026

- Chỉnh sửa cơ chế tải dữ liệu video từ thẻ nhớ
- Bổ sung thumbnail video xem lại qua thẻ nhớ
- Bổ sung cài đặt khoảng cách giữa 2 lần cảnh báo
- Chỉnh sửa text tại dialog xác nhận kết nối dây LAN khi quét Camera outdoor (sửa theo thiết kế figma)
- Bật tính năng đàm thoại 2 chiều -> Fix Icon Âm thanh live chuyển từ trạng thái tắt sang bật nhưng không có âm thanh live
- Fix lỗi xem fullscreen không giữ setting cũ
- Fix lowercase serial khi thêm camera cloud Rạng Đông
- Update SDK android: Fix Snapshot Cloud playback, Fix OnPlayInfo dừng khi download thumbnail (SD), Fix "Siren vẫn trả về 1 callback onsiren sau callback offsiren", Fix "Khi bật siren và trong thời gian bật đàm thoại 2 chiều, ko có callback tắt siren", Fix record livestream luôn có âm thanh
- Sửa lỗi cài đặt độ nhạy micro mức 4,5 khi tải lại setting hiển thị 3
- Chỉnh sửa nghiệp vụ tính năng AI phát hiện
- Sửa lỗi xoay ngang màn hình nhưng vẫn scale theo chiều dọc do điện thoại không bật tự động xoay
- Bổ sung cơ chế kiểm tra app chạy ngầm (background)

## 1.2.1 (135): 03/04/2026

- Thay đổi luồng onboarding camera rạng đông (apmode, ble)
- Thay đổi UI cấu hình mạng
- Chỉnh sửa giao diện và xử lý dữ liệu xem lại qua thẻ nhớ
- Bổ sung chụp/ghi hình moment cloud
- Chỉnh sửa giao diện màn hình vẽ vùng cảnh báo

## 1.2.1 (134): 01/04/2026

- Bổ sung rule CameraRangDong

## 1.2.1 (133): 31/03/2026

- Fix lỗi không scroll được ở màn hình multiview
- Tự động play moment cloud, phát video moment cloud khi kéo thanh thước
- Fix lỗi xem live camera mở âm thanh, nếu ẩn ứng dụng vào lại thì sẽ mất âm thanh (icon loa vẫn là mở)
- Bổ sung chi tiết sự kiện ảnh moment cloud
- Sửa đường dẫn lưu ảnh và video khi chụp/ghi hình (lưu ở thư viện ảnh)
- Bỏ qua cấu hình wifi nếu cắm LAN
- Bổ sung tắt âm thanh cảnh báo
- Bổ sung tải xuống video moment cloud
- Fix cài đặt mode lưu trữ sd
- Bổ sung rename modal màn hình chi tiết camera
- Phát video sd mới nhất thay vì video đầu tiên
- Hạn chế các tính năng nếu đang ở chế độ riêng tư

## 1.2.1 (132)

- Hot fix không đăng ký được camera (bổ sung cơ chế clear thiết bị cũ)

## 1.2.1 (131)

- Fix lỗi không quét được thiết bị qua BLE (android)
- Bổ sung tính năng cài đặt mạng
- Bổ sung tính năng zoom in/out màn xem lại qua SD/cloud
- Bổ sung dialog bỏ qua cài đặt wifi nếu camera được cắm LAN (đối với cam outdoor)
- Bổ sung khởi động lại thiết bị (reboot)
- Fix giật lag khi kéo thanh tua playback (android)
- Bổ sung cơ chế thử lại thêm camera tại bước thất bại
- Đồng bộ guid camera với cloud

## 1.2.0 (130)

- Bổ sung tính năng zoom in/out livestream
- Tắt báo động
- Format thẻ nhớ
- Chỉnh sửa giao diện luồng onboarding camera (thêm camera qua BLE, apmode)
- Sửa lỗi không quét được nhiều camera (BLE)
- Sửa giao diện xem lại qua thẻ nhớ
- Bổ sung load dữ liệu moment cloud tại tab cloud màn hình livestream

## [1.5.5]
- Sửa lỗi CRM Android
- Sửa lỗi thông báo android 13
- Sửa lỗi giao diện công tắc vuông
- Sửa lỗi camera dauhua stream trên android 10 trở lên
- Sửa lỗi làm mới thông tin tài khoản
- Sửa giao diện chỉnh sửa phần cập nhập app
- Sửa lỗi lặp thiết bị
- Sửa lỗi reconnect minihub

## [1.4.16]
- Sửa lỗi micro camera tuya
  
## [1.4.13] ()
- Ẩn nút huỷ khi thêm thiết bị trong mini hub

## [1.4.12] ()
- Cập nhật file crm

## [1.4.11] ()
- Sửa lỗi rgb
- Sửa lỗi countdown
- Sửa lỗi switch on off

## [1.4.9] (189)
- Sửa lỗi cập nhật thông tin domitory

## [1.4.7] (187)
- Sửa lỗi minihub
- Sửa lỗi camera dahua
- Sửa lỗi tls connect mqtt
  
## [1.4.5] (185) - 07/07/2023

Thêm mới:

- Thêm tính năng Mini Hub
- Tích hợp CRM:
  - Danh sách vấn đề
  - Tạo vấn đề
  - Xem vấn đề
  - Trao đổi vấn đề
  - Xoá vấn đề
- Thêm tính năng nhiều HC
- Thêm camera Dahua: stream

Sửa lỗi:

- Không hiện danh sách nhóm thiết bị khi tạo cảnh có cài trễ
- Lỗi hide/unhide khi đặt/đổi mật khẩu CT cửa cuốn
- Thông báo xóa cảnh
- Không hiện popup lên App khi nhấn nút trên bảng cảnh (m3, M4, AC) khi kết nối local
- Màn hình đếm ngược - CTCMàn hình hẹn giờ (automation)
- Cập nhật sai trạng thái đèn CCT khi xóa đèn RGB khỏi nhóm có cả đèn CCT+RGB
- Cập nhật DIM đèn RGB ở 0 khi tắt bật đèn
- Sửa nút CT liên thông
- Thay thế HC
- Lỗi cập nhật khi sửa tên tài khoản
- Chọn phòng cho thiết bị
- Lỗi đồng bộ rule
- Lỗi Cài đặt ngưỡng cao CT Rèm
- Tính năng record, nói ở Camera Tuya
- Hiển thị sai STT thiết bị khi add lại thiết bị
- Giá trị cảm biến nhiệt ẩm ở màn trang chủ khác với giá trị cảm biến nhiệt ẩm


## [1.3.5] (179) - 28/04/2023

- Sửa lỗi đồng bộ
- Sửa lỗi sai giao diện công tắc cơ

## [1.3.4] (178) - 22/04/2023

- Sửa tiêu đề Smartlight trong giao diện Cài đặt thiết bị
- Không vào được giao diện chỉnh sửa Camera Tuya
- Tính năng record, nói ở Camera Tuya
- Lỗi cập nhật khi sửa tên tài khoản
- Không cập nhật trạng thái cảnh khi điều khiển
- Sai trạng thái thiết bị Wifi ở 2 điện thoại
- Không thêm được 2 IR/thiết bị con IR vào cùng 1 phòng
- Sửa lỗi mất màu DKTX
- Lỗi đồng bộ
- Lỗi cập nhật màu nút nhấn
- Hiển thị sai danh sách thiết bị trong phòng tại mục Quản lý thiết bị
- Cập nhật bản sao lưu
- Lỗi giao diện khi đổi mật khẩu tài khoản
- Lỗi chỉnh sửa mật khẩu - Công tắc cửa cuốn
- Lỗi giao diện Công tắc rèm + cửa cuốn
- Sửa lỗi đồng bộ tên một số thiết bị
- Sửa lỗi  danh sách thiết bị hiển thị toàn bộ các phòng trong quản lí thiết bị

## [1.3.3] (177)

- Ẩn giúp và phản hồi

## [1.3.2] (176)

- Sửa lỗi cảnh với các thiết bị RGB
- Sửa lỗi nhóm
- Sửa lỗi giao diện danh sách thiết bị
- Sửa lỗi HCL, cảm biến chuyển động và ẩn thanh dim trong cảnh
- Sửa lỗi đồng bộ tên 1 số thiết bị
- Sửa lỗi danh sách thiết bị trong cảnh khi tạo phòng
- Sửa lỗi chuyển cảnh

## [1.3.1] (175)

- Sửa lỗi trạng thái ổ cắm wifi
- Sửa lỗi scene

## [1.2.42] (174)

- Sửa lỗi thiết bị mới
- Sửa lỗi thêm nhà
- Sửa lỗi cảnh
- Sửa lỗi group
- Sửa lỗi otp
- Sửa lỗi chọn phòng
- Thêm tính năng trợ giúp và phản hồi

## [1.2.41] (173)

- Sửa lỗi đồng bộ thiết bị

## [1.2.37] (168)

- Sửa lỗi output scene rule
- Sửa lỗi HCL

## [1.2.36] (167)

- Sửa lỗi trạng thái HC
- Sửa lỗi trạng thái thiết bị
- Sửa lỗi đồng bộ
- Thiết bị mới

## [1.2.24] (155)

- Sửa lỗi đồng bộ thiết bị

## [1.2.23] (154)

- Sửa lỗi quên mật khẩu

## [1.2.22] (152)

- Tạo Rule cho bảng cảnh AC
- Bảng cảnh Ralli mất màu nền (RD-SC06)
- Vẫn hiển thị trạng thái cũ khi quét lại thiết bị đã xóa
- Không hiện kết nối local khi bắt wifi nhà

## [1.2.20] (151)

### Fixed

- Thông báo
- Không đóng popup hướng dẫn khi cài wiffi
- Công tắc cơ hiện sai thời gian hoàn thành

## [1.2.19] (149)

- Thêm bản tin Connect to cloud
- Fixbug xoá cảnh
- Fixbug Xoá báo thức/ngủ
- Fixbug xoá nhầm HC

## [1.2.18] (148)

### Fixed

- Sửa lỗi session
- Sửa lỗi build sigr

## [1.2.17] (147)

### Fixed

- Công tắc cơ hiển thị sai số nút
- Công tắc cơ báo lỗi "Thiết bị đang ngoại tuyến"
- Không đồng bộ thiết bị đầu ra Rule
- Cài đặt Rule
- Sửa thông tin tài khoản bị crash

## [1.2.15] (145)

### Fixed

- Lỗi đổi tên thiết bị
- Thêm loading khi điều khiển thiết bị

## [1.2.13] (144)

### Fixed

- Lỗi đổi tên thiết bị

## [1.2.12] (143)

### Fixed

- Fix bug: cập nhật tên người dùng
- Hiển thị công tắc liên thông đã xóa
- Lỗi trường fade in
- Báo thức đi ngủ: sai trường thời gian
- Không sửa được rule
- Lỗi không đăng nhập

## [1.2.11] (142)

### Fixed

- Sửa luồng chia sẻ nhà theo api mới
- Fixbug đổi màu công tắc
- Sửa lỗi ổ cắm wifi
- Sửa lỗi tạo mới nhà
- Sửa lỗi không hiện đủ phòng, hiển thị sai thiết bị đầu ra khi

## [1.2.10] (141)

### Fixed

- Sửa luồng chia sẻ nhà

## [1.2.8] (139)

### Fixed

- Lỗi thêm thiết bị Tuya

## [1.2.8] (138)

### Fixed

- Sửa lỗi tính năng chia sẻ nhà

## [1.2.8] (137)

### Fixed

- Lỗi lặp thiết bị smart home ở trang chủ

## [1.2.8] (136)

### Changed

- Tạm thời bỏ check offline của công tắc

### Fixed

- Sửa lỗi điều khiển công tắc thiếu nút bấm

## [1.2.8] (135)

### Changed

- Sửa các lỗi không bấm được vào thiết bị điều khiển ở trang chủ

## [1.2.7] (132) - iOS Only - 2022-11-28

### Changed

- Sửa lỗi không đăng nhập vào ứng dụng được ở iOS <16 (loại bỏ log thông tin manufacturer)

## [1.2.6](129) - 2022-11-21

### Added

- Bổ sung các log theo dõi hệ thống về lỗi xóa tài khoản để theo dõi
- Bổ sung thông tin thiết bị phục vụ log và kiểm tra lỗi trên Cloud

### Changed

- Sử dụng In-app browser cho Rạng Đông Store

### Fixed

- Nâng cấp thư viện Tuya V4 (tránh lỗi crash trên Android 12)
- Nâng cấp thư viện Tuya V4 iOS
- Sửa lỗi đăng xuất bị trắng màn hình
- Tạm thời gỡ showroom 3D làm nhẹ ứng dụng để tối ưu thêm
- Sửa lỗi hiển thị phiên bản trong trang cập nhật

### Removed

- Tối ưu thao tác vuốt trượt màn hình Home trên Android

## [1.2.4](127) - 2022-11-21

### Added

### Changed

### Fixed

- Hotfix RGB
- Hiển thị tên người dùng

## [1.2.2](125) - 2022-11-19

### Added

- Dormitory Linking for Google and Maika

### Changed

### Fixed

## [1.1.8](96) - 2022-09-12

### Added

- Thêm thiết bị: Công tắc RGB, bảng cảnh RGB, công tắc cơ điện tử, cảm biến chuyển động AC.
- Công tắc liên thông.
- Thêm chức năng HCL
- Thêm chức năng thay thế HC.

### Changed

- Xác thực xoá HC
- Lọc danh sách nhà & phòng theo tên.

### Fixed

- Sửa lỗi cài đặt Rule.
- Sửa lỗi Tap-to-run.
- Sửa cài đặt tên theo nút.
- Sửa lỗi trạng thái HC.

## [1.1.6]() - 2022-08-07

### Added

- Thêm chức năng xóa tài khoản.
- Thêm thông báo khi điều khiển phòng, nhóm thiết bị có tất cả thiết bị offline.
- Thêm chức năng sao lưu, khôi phục HC.
- Thêm cài đặt thông báo cho cảm biến cửa.
- Thêm cài đặt công tắc rèm trong Rule.
- Thêm chức năng TapToRun.

### Changed

- Sửa giao diện đăng nhập qua mạng xã hội.
- Sửa lỗi cài đặt công tắc đèn.
- Chuyển luồng điều khiển Tuya sang C2C.

### Fixed

- Sửa lỗi cài đặt tên nút của công tắc.
- Sửa lỗi phân quyền tài khoản.
- Sửa giao diện điều khiển Tuya.
- Sửa lỗi cài đặt rule cho công tắc ACDC.
- Sửa thông tin ở màn hình danh sách Rule.

## [1.1.5]() - 2022-07-09

### Added

- Thêm loại thiết bị IR hỗ trợ.
- Thêm chức năng cài đặt tên cho nút bấm của công tắc.

### Changed

- Cập nhật thay đổi cài đặt Rule.
- Cập nhật giao diện Switch on-off.
- Cập nhật giao diện thời gian giữ chuyển động cho cảm biến ánh sáng chuyển động.

### Fixed

- Sửa lỗi đăng ký với tài khoản đã đăng ký.
- Sửa lỗi phần quyền chủ nhà thành member.
- Sửa lỗi cập nhật tên nhà thành rỗng.
- Sửa lỗi đồng bộ dữ liệu.

## [1.1.4]() - 2022-06-25

### Added

- Thêm công tắc đèn vào phòng smartlighting.
- Thêm giao diện hiển thị pin cho DKTX M4.
- Xử lý trạng thái on off của thiết bị Wifi.

### Changed

- Thay đổi cài đặt thành 6 cảnh mặc định.
- Cấu hình thời gian kết nối SignalR.
- Ẩn lựa chọn thiết bị Tuya trong Rule.
- Ẩn giao diện HCL.
- Thay đổi luồng gửi RefreshToken cho HC.

### Fixed

- Sửa lỗi HC connect với Cloud.
- Sửa lỗi cài đặt khoảng thời gian khi thiết lập cảnh cho cảm biến ánh sáng chuyển động.
- Sửa lỗi thêm thành viên vào nhà.
- Sửa lỗi đếm số lượng thiết bị trong màn hình quét thiết bị.
- Sửa lỗi xử lý phản hồi thiết bị.
- Sửa lỗi thêm, xóa thiết bị trong phòng.
- Sửa lỗi phần quản lý thiết bị con của IR.
- Sửa lỗi gửi thừa bản tin cài đặt cảm biến bụi mịn khi cài đặt Rule.
- Sửa lỗi điều khiển phòng, nhóm có công tắc đèn.
- Sửa giao diện cài đặt Rule.
- Sửa lỗi dữ liệu khi đăng xuất.
- Sửa lỗi chuyển nhà bị treo app.
- Sửa lỗi gửi sai báo thức, báo ngủ khi xóa phòng.
- Sửa lỗi đồng bộ trạng thái khi điều khiển thiết bị.
- Sửa lỗi countdown thiết bị Tuya.
- Sửa lỗi treo app khi xóa phòng
- Sửa lỗi đồng bộ trạng thái thiết bị.
- Sửa bản tin cài đặt Khác trong automation.
- Sửa lỗi thêm HC vào nhà.
- Sửa phản hồi thiết bị Tuya.
- Sửa icon công tắc rèm và truy cập màn hình chi tiết từ màn hình chính.
- Sửa lỗi xóa nhà.
- Sửa lỗi đồng bộ dữ liệu.

## [1.1.3]() - 2022-05-28

### Added

- Thêm tùy chọn Rule với các điều kiện đầu vào.
- Hỗ trợ thiết bị rèm cửa thông minh.

### Fixed

- Sửa lỗi cuộn màn hình trên giao diện thông tin thiết bị thông minh.
- Sửa lỗi cấp quyền sử dụng vị trí.
- Sửa lỗi đồng bộ Tuya.
- Sửa lỗi hiển thị trạng thái HC.
- Sửa lỗi điều khiển đèn qua cloud.
- Sửa lỗi reconnect signalr.
- Sửa lỗi gửi thiếu bản tin kết nối HC qua Cloud.

## [1.1.2]() - 2022-05-10

### Fixed

- Sửa lỗi cài đặt cảm biến ánh sáng chuyển động cho Rule.
- Sửa lỗi cài đặt cảm biến bụi mịn cho Rule.
- Sửa lỗi xác thực người dùng Tuya.

## [1.1.1]() - 2022-05-06

### Changed

- Thay đổi cách tính DIM của phòng, nhóm thiết bị.
- Thay đổi luồng đồng bộ cảnh.

### Fixed

- Sửa trạng thái kết nối HC.
- Cập nhật luồng đồng bộ trạng thái thiết bị.
- Sửa lỗi chuyển nhà.
- Sửa lỗi tạo cảnh iOS.
- Sửa lỗi thêm mới thiết bị.
- Sửa lỗi mất màu tên nhà.
- Sửa lỗi tạo Rule có nhiều cảnh nối tiếp giống nhau.

## [1.1.0]() - 2022-04-25

### Added

- Thêm các thiết bị Tuya: Ổ cắm thông minh, Điều khiển hồng ngoại IR.
- Thêm tính năng tạo nhóm thủ công.
- Thêm tính năng tạo cảnh thủ công có độ trễ.
- Thêm tính năng tạo cảnh đầu ra nối tiếp trong Rule.

### Changed

- Thay đổi luồng trạng thái on/off thiết bị.

### Fixed

- Sửa lỗi đồng bộ trạng thái thiết bị.

## [1.0.47]() - 2022-04-22

### Added

- Thêm các thiết bị Tuya: Ổ cắm thông minh, Điều khiển hồng ngoại IR.
- Thêm tính năng tạo nhóm thủ công.
- Thêm tính năng tạo cảnh thủ công có độ trễ.
- Thêm tính năng tạo cảnh đầu ra nối tiếp trong Rule.

### Changed

- Thay đổi luồng trạng thái on/off thiết bị.

### Fixed

- Sửa lỗi đồng bộ trạng thái thiết bị.

## [1.0.46]() - 2022-03-14

### Changed

- Sửa lỗi đồng bộ dữ liệu phòng.
- Sửa thông tin trạng thái thiết bị.
- Sửa trạng thái on/off thiết bị.
- Sửa lỗi cảnh mặc định đèn Downlight màu
- Thêm đèn Led dây RGB.

## [1.0.45]() - 2022-02-12

### Changed

- Sửa định dạng thời gian ở bản tin.
- Sửa lỗi đồng bộ dữ liệu.
- Sửa lỗi đồng bộ trạng thái thiết bị.

## [1.0.44]() - 2022-01-27

### Changed

- Sữa lỗi phân quyền chọn ảnh cho cảnh.
- Cập nhật device unicast qua bản tin phản hồi.
- Thêm tính năng Đồng bộ tất cả.
- Sửa lỗi đồng bộ thiết bị
- Sửa lỗi danh sách nhà.
- Sửa lỗi tên của thiết bị mới.

## [1.0.43]() - 2022-01-13

### Changed

- Yêu cầu xóa nếu quét được thiết bị đã tồn tại.

## [1.0.42]() - 2022-01-11

### Changed

- Tối ưu đồng bộ thiết bị.
- Bỏ thời gian chờ sửa cảnh.
- Sửa giao diện ánh sáng chuyển động.
- Sửa thanh kéo cài đặt Tự động.
- Sửa bản tin tạo cảnh, thêm thiết bị vào phòng, cài đặt cảnh cho màn hình.

### Fixed

- Sửa lỗi Bảng cảnh trong cài đặt Tự động.
- Sửa lỗi xóa thành viên khỏi nhà.
- Sửa lỗi cập nhật thông tin người dùng.
- Sửa lỗi đồng bộ trạng thái thiết bị.

## [1.0.41]() - 2021-12-23

### Fixed

- Thay đổi giao diện ánh sáng chuyển động.
- Sửa lỗi đồng bộ ảnh của cảnh.

## [1.0.40]() - 2021-12-19

### Fixed

- Trạng thái lỗi khi lấy danh sách nhà.
- Đổi hiển thị địa chỉ nhà thành tên nhà.
- Cập nhật trạng thái thiết bị, trạng thái HC, icon trạng thái HC.
- Bỏ timeout chọn cảnh, cache image scene.
- Sửa lỗi xóa thiết bị có cài đặt cảnh.

## [1.0.39]() - 2021-12-11

### Added

- Bổ sung bảng cảnh M3.
  = Bô sung hiển thị pin cho công tắc cảnh cầm tay.

### Fixed

- Lỗi kết nối wifi có SSID tiếng việt.

## [1.0.38]() - 2021-12-08

### Changed

- Sửa lỗi giao diện thanh điều khiển DIM.
- Sửa đồng bộ trạng thái cảm biến nhiệt độ, độ ẩm.
- Thêm đăng xuất cho màn hình danh sách nhà.

## [1.0.37]() - 2021-12-04

### Added

- Bổ suing activity log
- Bổ sung phiên bản của thiết bị

### Changed

- Tách cảnh cho cảm biến chuyển động

### Fixed

- Cập nhật thông tin người dùng
- Lỗi đồng bộ HC

## [1.0.34]() - 2021-11-27

### Changed

- Sửa lỗi giao diện danh sách.
- Sửa đồng bộ HC.
- Sửa sửa lỗi công tắc 4 nút.

## [1.0.33]() - 2021-11-26

### Changed

- Thay đổi icon phòng, thiết bị.
- Sửa một số lỗi giao diện.
- Sửa điều khiển nhóm đèn.

## [1.0.32]() - 2021-11-24

### Changed

- Fix một số bug điều khiển.
- Fix một số bug giao diện.
- Xóa scene đã chọn cho bảng cảnh,...

## [1.0.30]() - 2021-11-17

### Changed

- Displayname
- Validate password đăng ký tài khoản
- Update version HC khi scan

## [1.0.29]() - 2021-11-16

### Fixed

- Fix bug đồng bộ rule, v.v...
- Fix một số bug giao diện.
- Fix thêm lại thiết bị lỗi khi tạo scene.

## [1.0.28]() - 2021-11-13

### Changed

- Icon app
- Đổi cảnh mặc định cho scene

### Fixed

- Fix bug đồng bộ trạng thái cảm biến, v.v...
- Fix bug crash khi đổi wifi

## [1.0.27]() - 2021-11-10

### Added

- Mã hoá mật khẩu HC

### Changed

- Đổi tên thiết bị, scene mặc định

### Fixed

- Fix bug sync scene, alarm, sleep, v.v...

## [1.0.23]() - 2021-10-12

### Added

- Add code push.
- Add the feature to config sensor device.

### Fixed

- Fix sync scene, alarm, sleep, v.v...
- Fix something up.

## [1.0.22]() - 2021-10-01

### Added

- Add the feature to signup by facebook.
- Add the feature to config HCL Rule...

### Fixed

- Fix bug notification.
- Fix sync scene, alarm, sleep, v.v...
- Fix something up.

## [1.0.21]() - 2021-09-21

### Fixed

- Fix crash app while create scene.
- Fix bug create scene.
- Fix something up.

## [1.0.19]() - 2021-09-16

### Added

- Add the feature to signup by phone.
- Add the feature to config device with the phone uniqueId...

### Changed

- Update UI Android, IOS...
- Remove unused files.

### Fixed

- Fix scene when selected.
- Fix crash app while controlling the device.
- Fix sync scene, member, dormitory, home controller, attribute value, v.v...
- Fix something up.

## [1.0.16]() - 2021-08-24

### Added

- Add the feature to edit the device name.
- Add the feature to update profile.
- Add switchScreen in AutoScreen.tsx.

### Fixed

- Fix Wi-Fi name encoding.
- Fix navigation when deleting dormitory.
- Fix require pwd when connecting HC.
- Fix sync home controller, dormitory, room, v.v... 
