# Bruce_mod
🦈 Bruce Mod

Bruce là một firmware ESP32 đa năng được tích hợp nhiều công cụ bảo mật tấn công, được thiết kế để giúp các hoạt động của nhóm tấn công (Red Team) diễn ra nhanh chóng và dễ dàng.

Nó cũng hỗ trợ các sản phẩm M5Stack , LILYGO , RockBase IoT và Elecrow , và hoạt động rất tốt với Cardputer, Sticks, M5Cores, T-Decks và T-Embeds.

⚡ Tải xuống Bộ công cụ phát triển chính thức của chúng tôi!
RF REAPER
RF REAPER là bộ kit phát triển mạch in (PCB) tùy chỉnh của chúng tôi, được thiết kế riêng cho Bruce!

Mọi tính năng chính đều hoạt động trơn tru ngay từ khi xuất xưởng. Sub-GHz, NFC/RFID, IR, 2.4GHz (NRF), hỗ trợ GPS và khe cắm microSD, tất cả đều được điều khiển bởi chip ESP32-S3 mạnh mẽ (16MB Flash / 8MB PSRAM). Hàng loạt chân GPIO thông qua bộ mở rộng AW9523 cùng khả năng tương thích với Flipper Zero & iButton cho phép bạn tùy chỉnh, sửa đổi và phát triển không giới hạn. Bạn muốn một chức năng cụ thể? Hãy báo cáo sự cố, chúng tôi sẽ kiểm tra.

👉 Mua RF REAPER và ván trượt chính hãng

Hãy xem thêm các phần cứng mã nguồn mở hoàn toàn của chúng tôi tại đây: https://bruce.computer/boards

Sắp tới sẽ có thêm nhiều bo mạch phát triển tùy chỉnh! Hãy theo dõi cộng đồng của chúng tôi!

🏗️ Hướng dẫn cài đặt
Cách dễ nhất để cài đặt Bruce là sử dụng Web Flasher chính thức của chúng tôi!
Hãy xem: https://bruce.computer/flasher
Ngoài ra, bạn cũng có thể tải xuống bản nhị phân mới nhất từ ​​mục releases hoặc actions và nạp cục bộ bằng esptool.py.

esptool.py --port /dev/ttyACM0 write_flash 0x00000 Bruce-<device>.bin
Dành cho các thiết bị m5stack

Nếu bạn đã sử dụng M5Launcher để quản lý thiết bị m5stack của mình, bạn có thể cài đặt nó qua OTA.

Hoặc bạn có thể ghi trực tiếp từ công cụ m5burner , chỉ cần tìm kiếm 'Bruce' (Các bản dựng chính thức của tôi sẽ được tải lên bởi "chủ sở hữu" và có ảnh.) trong danh mục thiết bị bạn muốn và nhấp vào ghi.

⌨️ Máy chủ Discord
Hãy liên hệ với chúng tôi trên máy chủ Discord !

📑 Wiki
Để biết thêm thông tin về từng chức năng được Bruce hỗ trợ, hãy đọc wiki của chúng tôi tại đây . Ngoài ra, hãy đọc phần Câu hỏi thường gặp (FAQ) của chúng tôi.

💻 Danh sách các tính năng
WiFi
BLE
Tần số vô tuyến
RFID
IR
FM
NRF24
Kịch bản
Người khác
Dụng cụ dây
Cái đồng hồ
Kết nối (ESPNOW)
Cấu hình
Các chức năng cụ thể tùy thuộc vào thiết bị, những chức năng không được đề cập ở đây đều có sẵn cho tất cả các thiết bị.
Thiết bị	CC1101	NRF24	Đài FM	PN532	Mic	BadUSB	Đèn LED RGB	Người phát ngôn	Đồng hồ đo nhiên liệu	PHIÊN BẢN NHẸ

² CYD có phiên bản LITE_VERSION để tương thích với Launcher										
¹ Core, CYD và StickCs Bad-USB: tại đây										
PHIÊN BẢN LITE : TelNet, SSH, WireGuard, ScanHosts, RawSniffer, Brucegotchi, BLEBacon, BLEScan và Interpreter KHÔNG khả dụng cho khả năng tương thích với M5Launcher.

✨ Tại sao và nó trông như thế nào?
Ý tưởng của Bruce xuất phát từ một quan sát sắc bén trong cộng đồng tập trung vào các thiết bị như Flipper Zero. Mặc dù những thiết bị này đã hé mở phần nào về thế giới bảo mật tấn công, nhưng vẫn có cảm giác rõ rệt rằng có thể đạt được nhiều hơn thế mà không cần phải trả giá quá cao, đặc biệt là với hệ sinh thái phần cứng mạnh mẽ và có tính mô-đun được cung cấp bởi các thiết bị ESP32, Lilygo và sản phẩm M5Stack.

Thực đơn chính của Bruce Bruce trên M5Core Bruce trên que Bruce trên CYD Bruce trên CYD với NM-RF-HAT

Bạn có thể tìm thấy các nội dung đa phương tiện khác tại đây .

👏 Lời cảm ơn
@bmorcelli cho nhân lõi mới và một loạt tính năng mới, cũng như việc chuyển đổi sang nhiều thiết bị!
@IncursioHack cảm ơn vì đã bổ sung các tính năng mô-đun RF và RFID.
@Luidiblu hỗ trợ thiết kế logo và giao diện người dùng.
Cảm ơn @eadmaster đã bổ sung rất nhiều tính năng.
Cảm ơn @rennancockles rất nhiều về mã RFID, việc tái cấu trúc và các tính năng khác.
@7h30th3r0n3 đang thực hiện tái cấu trúc và hỗ trợ rất nhiều trong việc xử lý các cuộc tấn công WiFi.
@Tawank tái cấu trúc trình thông dịch trong số nhiều thứ khác
@geo-tp đóng góp rất nhiều PR và mã nguồn cho Wire Tools.
@pablonymous Các hàm RF để đọc dữ liệu thô
Smoochiee thiết kế mạch in cho Bruce.
TH3_KR4K3N dùng cho thiết kế mạch mở rộng Stick cplus.
Xin cảm ơn tất cả mọi người đã đóng góp bằng bất cứ cách nào cho dự án này ❤️
Bruce cũng dựa trên nền tảng của các dự án phần mềm mã nguồn mở tuyệt vời khác, những dự án đã truyền cảm hứng cho các tính năng và mã nguồn trong toàn bộ dự án:

ESP32Marauder của @justcallmekoko — Bộ công cụ tấn công WiFi/Bluetooth.
Launcher của @bmorcelli — trình khởi chạy/bootloader đa ứng dụng dành cho thiết bị.
Evil-M5Project của @7h30th3r0n3 — Bộ công cụ tấn công WiFi dành cho M5Stack.
M5Stick-Nemo của @n0xa — phần mềm đa năng dành cho thiết bị M5Stick.
Bruce được xây dựng dựa trên nhiều thư viện phần mềm miễn phí, và một số phần của các mô-đun RF và NFC/RFID được phát triển từ các dự án khác. Xem THIRD_PARTY.md để biết chi tiết về ghi nhận nguồn gốc bên thứ ba và tuân thủ bản quyền.

🚧 Tuyên bố miễn trừ trách nhiệm
Bruce là một công cụ dành cho các hoạt động tấn công mạng và tấn công giả lập (red team), được phân phối theo các điều khoản của Giấy phép Công cộng Affero (AGPL). Phần mềm này chỉ dành cho mục đích kiểm thử bảo mật hợp pháp và được ủy quyền. Nghiêm cấm mọi hoạt động độc hại hoặc trái phép sử dụng phần mềm này. Bằng cách tải xuống, cài đặt hoặc sử dụng Bruce, bạn đồng ý tuân thủ tất cả các luật và quy định hiện hành. Phần mềm này được cung cấp miễn phí và chúng tôi không chấp nhận thanh toán cho các bản sao hoặc bản sửa đổi. Các nhà phát triển của Bruce không chịu trách nhiệm pháp lý đối với bất kỳ việc sử dụng sai mục đích nào của phần mềm. Sử dụng phần mềm với rủi ro của riêng bạn.
