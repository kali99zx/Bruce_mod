[README_BRUCE_MOD_.md](https://github.com/user-attachments/files/35545764/README_BRUCE_MOD_NAOYA_AI.md)
<div align="center">

# BRUCE MOD · <img width="960" height="1280" alt="1794764262914_350647220014190883_4731588709726134359_59adc3a358c8cbd377d1d5e596fa4a98" src="https://github.com/user-attachments/assets/e8411b00-2746-46c0-a6b1-c096ca986f83" />


### Giao diện tùy biến và bộ công cụ BLE trên nền tảng ESP32

<img src="assets/-boot-screen.jpg" alt="Màn hình khởi động I trên thiết bị ESP32" width="620">

**Tên hiển thị:** NAOYA AI  ·  **Firmware trên ảnh:** BRUCE 1.7.0  ·  **Trạng thái:** Bản thử nghiệm

</div>

---

## 1. Giới thiệu dự án

**BRUCE MOD – NAOYA AI** là dự án tùy biến giao diện và tổ chức lại trải nghiệm sử dụng firmware Bruce trên thiết bị ESP32 có màn hình. Dự án sử dụng tên nhận diện riêng **NAOYA AI**, với màn hình khởi động, biểu tượng kết nối không dây và nhóm menu công cụ BLE.

Mục tiêu của dự án là xây dựng một giao diện gọn, dễ quan sát trên màn hình nhỏ; đồng thời tạo môi trường thực hành về lập trình nhúng, giao tiếp Bluetooth Low Energy (BLE) và thiết kế giao diện thiết bị.

> **Phạm vi tài liệu:** README này mô tả những gì có thể xác nhận từ ảnh thiết bị được cung cấp. Mẫu bo mạch chính xác, sơ đồ chân, cấu hình biên dịch, tệp firmware và trạng thái hoạt động của từng công cụ chưa được cung cấp, vì vậy không được suy đoán hoặc xem là đã kiểm thử.

## 2. Hình ảnh thiết bị

### Màn hình khởi động Bruce_Mod

Màn hình hiển thị dòng phiên bản Bruce, biểu tượng kết nối không dây và nhãn **Naoya AI** ở khu vực trung tâm phía dưới.

<p align="center">
  <i<img width="960" height="1280" alt="1794764261709_350647220014190883_4731588709726134359_1f1c9b97b711072a6ab1d12297d00858" src="https://github.com/user-attachments/assets/d0d066df-e9cf-450f-ba73-795999cf39bc" />
>
</p>

### Menu bộ công cụ BLE

Ảnh thứ hai ghi nhận trang **BỘ CÔNG CỤ BLE** trên màn hình thiết bị. Một số mục trong danh sách bị mờ do góc chụp và độ nét, vì vậy tài liệu chỉ xác nhận sự hiện diện của trang menu, không tự diễn giải tên hoặc công dụng của từng mục chưa đọc rõ.

<p align="center">
  <img src="assets/ble-tools-menu.jpg" alt="Menu bộ công cụ BLE trên thiết bị" width="620">
</p>

## 3. Thông tin nhận diện và nền tảng

| Hạng mục | Thông tin hiện xác nhận được |
|---|---|
| Tên dự án | BRUCE MOD  |
| Nền tảng | Thiết bị sử dụng firmware Bruce trên ESP32 |
| Dòng phiên bản hiển thị | BRUCE 1.7.0 (theo ảnh chụp) |
| Nhãn giao diện  |
| Giao diện quan sát được | Màn hình khởi động và menu BỘ CÔNG CỤ BLE |
| Kết nối được nhắc đến trên giao diện | BLE / Bluetooth Low Energy |
| Model bo mạch | Chưa xác nhận |
| Bộ điều khiển màn hình / độ phân giải | Chưa xác nhận |
| GPIO, sơ đồ dây và ngoại vi | Chưa có dữ liệu xác thực |
| Tệp firmware phát hành | Chưa được cung cấp trong tài liệu này |

## 4. Các phần chức năng

### 4.1. Giao diện 

- Nhãn **bruce mod ** xuất hiện trên màn hình khởi động.
- Bố cục nền tối, khung viền sáng và biểu tượng kết nối không dây.
- Thiết kế hướng đến khả năng quan sát trên màn hình kích thước nhỏ.
- Giữ phần nhận diện dự án riêng, phân biệt với tên firmware nền.

### 4.2. Menu công cụ BLE

Thiết bị có trang menu mang tiêu đề **BỘ CÔNG CỤ BLE**. BLE là viết tắt của *Bluetooth Low Energy*, một công nghệ Bluetooth tiết kiệm năng lượng thường dùng cho thiết bị cảm biến và phụ kiện không dây.

Trong phạm vi dự án này, phần BLE được định hướng cho mục đích học tập và kiểm tra thiết bị mà người dùng sở hữu hoặc được cho phép kiểm tra, chẳng hạn:

- Quan sát trạng thái Bluetooth của thiết bị thử nghiệm.
- Nhận biết thiết bị BLE đang phát quảng bá công khai trong môi trường kiểm thử.
- Ghi nhận thông tin chẩn đoán cần thiết để đánh giá kết nối.
- Kiểm tra giao diện và khả năng phản hồi của menu trên màn hình.

**Lưu ý:** Ảnh hiện có chỉ xác nhận trang menu BLE. Chưa có mã nguồn, video thao tác hoặc kết quả thử nghiệm để kết luận từng chức năng BLE đã hoạt động đầy đủ.

## 5. Phần cứng

Thông tin phần cứng cần được xác nhận trước khi phát hành firmware. Không sử dụng sơ đồ chân hoặc tệp nạp của một bo mạch khác chỉ vì chúng cùng dùng ESP32.

| Thành phần | Trạng thái thông tin |
|---|---|
| Vi điều khiển | ESP32 (dòng chip cụ thể cần xác nhận) |
| Bo mạch phát triển | Chưa xác nhận tên/model |
| Màn hình | Có màn hình tích hợp; loại driver và độ phân giải chưa xác nhận |
| Giao tiếp Bluetooth | BLE được thể hiện trong menu |
| Anten / mạch RF ngoài | Chưa có thông tin |
| Nút nhấn / cảm ứng | Chưa có sơ đồ hoặc mô tả xác nhận |
| Thẻ microSD | Chưa xác nhận có sử dụng |

### Thông tin cần bổ sung cho bản phát hành

- Tên chính xác in trên bo mạch và biến thể ESP32.
- Kích thước, độ phân giải và driver màn hình.
- Loại cảm ứng (nếu có) và chân kết nối.
- Dung lượng Flash / PSRAM.
- Sơ đồ GPIO và ngoại vi đang sử dụng.
- Phiên bản framework, công cụ biên dịch và cấu hình board.

## 6. Cài đặt và nạp firmware

README hiện chưa kèm firmware binary, mã nguồn bản MOD hoặc cấu hình phần cứng đầy đủ. Vì vậy, **chưa có lệnh nạp an toàn và chính xác để công bố**.

Trước khi tạo hướng dẫn nạp, cần xác định:

1. Model bo mạch chính xác.
2. Tệp firmware dành riêng cho model đó.
3. Sơ đồ phân vùng Flash và địa chỉ nạp của từng tệp.
4. Công cụ / phiên bản dùng để nạp.
5. Quy trình sao lưu và khôi phục firmware gốc.

Không nạp firmware dành cho bo mạch khác hoặc tự chọn địa chỉ Flash. Việc chọn sai cấu hình có thể khiến thiết bị không khởi động được.

## 7. Cấu trúc repository đề xuất

```text
bruce-mod-naoya-ai/
├── README.md
├── assets/
│   ├── naoya-ai-boot-screen.jpg
│   └── ble-tools-menu.jpg
├── firmware/
│   └── README.md          # Thêm hướng dẫn và bản phát hành sau khi xác minh
├── source/                # Mã nguồn tùy biến, nếu được công bố
├── docs/
│   ├── HARDWARE.md        # Model bo mạch và sơ đồ chân
│   ├── BUILD.md            # Môi trường và quy trình biên dịch
│   └── TESTING.md          # Kết quả kiểm thử thực tế
└── LICENSE                # Giấy phép phù hợp với mã nguồn được phân phối
```

## 8. Kiểm thử và trạng thái phát triển

| Hạng mục | Bằng chứng hiện có | Trạng thái tài liệu |
|---|---|---|
| Màn hình khởi động | Ảnh có dòng Bruce và nhãn Naoya AI | Đã ghi nhận qua ảnh |
| Trang công cụ BLE | Ảnh có tiêu đề BỘ CÔNG CỤ BLE | Đã ghi nhận qua ảnh |
| Quét / nhận dạng thiết bị BLE | Chưa có kết quả kiểm thử | Chưa xác minh |
| Kết nối BLE với thiết bị thử nghiệm | Chưa có video hoặc log | Chưa xác minh |
| Độ ổn định khi chạy lâu | Chưa có số liệu | Chưa kiểm thử |
| Quy trình build và nạp | Chưa có cấu hình dự án | Chưa tài liệu hóa |

## 9. An toàn và quyền riêng tư

- Chỉ kiểm tra thiết bị của chính mình hoặc thiết bị đã được chủ sở hữu cho phép.
- Không sử dụng công cụ để làm gián đoạn, giả mạo hoặc truy cập trái phép thiết bị và mạng của người khác.
- Không thu thập, lưu trữ hoặc chia sẻ dữ liệu nhận dạng cá nhân khi chưa có sự đồng ý.
- Khi chia sẻ log kiểm thử, hãy xóa địa chỉ thiết bị và dữ liệu riêng tư không cần thiết.
- BLE có thể phát thông tin nhận dạng; hãy cân nhắc quyền riêng tư khi thử nghiệm ở nơi công cộng.

## 10. Giấy phép và ghi công

Bruce là dự án firmware ESP32 độc lập. Repository chính thức hiện công bố giấy phép **GNU Affero General Public License v3.0 (AGPL-3.0)**. Nếu BRUCE MOD được tạo từ mã nguồn Bruce và được phân phối, cần đọc kỹ giấy phép gốc, giữ thông báo bản quyền/giấy phép phù hợp và đáp ứng nghĩa vụ cung cấp mã nguồn tương ứng theo điều khoản áp dụng.

- Dự án gốc: [BruceDevices/firmware](https://github.com/BruceDevices/firmware)
- Giấy phép dự án gốc: [AGPL-3.0](https://github.com/BruceDevices/firmware/blob/main/LICENSE)

Tên **BRUCE** và các thành phần thuộc dự án gốc vẫn thuộc về chủ sở hữu tương ứng. **NAOYA AI** là tên nhận diện của phần tùy biến trong dự án này, không phải tuyên bố đây là bản phát hành chính thức của Bruce.

## 11. Lộ trình phát triển

- [ ] Xác nhận model bo mạch và thông số màn hình.
- [ ] Ghi lại phiên bản firmware nền và nguồn mã được sử dụng.
- [ ] Hoàn thiện logo / màn hình khởi động NAOYA AI.
- [ ] Tài liệu hóa menu BLE theo đúng tên hiển thị trong firmware.
- [ ] Kiểm tra các chức năng BLE cơ bản với thiết bị thử nghiệm được cho phép.
- [ ] Bổ sung sơ đồ GPIO và cấu hình phần cứng.
- [ ] Xây dựng quy trình biên dịch và nạp dành riêng cho bo mạch.
- [ ] Phát hành firmware kèm mã nguồn và thông tin giấy phép cần thiết.

## 12. Kết luận

**BRUCE MOD – NAOYA AI** là dự án tùy biến firmware ESP32 với nhận diện giao diện riêng và nhóm menu công cụ BLE. Hình ảnh thiết bị cho thấy hướng thiết kế nền tối, khung viền sáng và tên Naoya AI trên màn hình khởi động.

Các thông số phần cứng, tính năng BLE chi tiết và quy trình nạp sẽ được cập nhật sau khi có mã nguồn và kết quả kiểm thử tương ứng. Tài liệu ưu tiên tính chính xác, khả năng tái lập và sử dụng có trách nhiệm.

---

<div align="center">

**BRUCE MOD · NAOYA AI**  
*ESP32 · Custom UI · BLE Diagnostics · Embedded Development*

</div>
