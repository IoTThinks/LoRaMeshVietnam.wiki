Các thiết bị sau được hỗ trợ và bạn có thể mua tại bất cứ shop nào gần bạn ở Việt Nam hoặc từ hãng ở nước ngoài.
* Danh sách các board được hỗ trợ [tại đây](https://meshcore.io/flasher) và thêm board MKE S3 của Hshop.vn
* Board dùng NRF52 sẽ tiết kiệm pin nhưng mắc hơn. 
* Board dùng ESP32S3 vẫn tiết kiệm pin nếu dùng [PowerSaving firmware](https://github.com/IoTThinks/EasySkyMesh/releases) và rẻ hơn.
* Nhận hỗ trợ tại [Cộng đồng Easy LoRa](https://www.facebook.com/groups/iotthinks).

**LƯU Ý: CHỌN BOARD VÀ ANTEN DÙNG TẦN SỐ 920-923MHZ hay AS923**

### 1. Hồ Chí Minh
* Proe.vn - Tiện nhất: [Heltec V3 923Mhz](https://www.proe.vn/wifi-lora-32-v3) và [Heltec V4 923Mhz](https://www.proe.vn/wifi-lora-32-v4-esp32s3-sx1262-lora-node). Đắt hơn nhưng nhiều chân GPIOs hơn và đa dụng hơn.
* Hshop.vn - Hàng số lượng vô hạn: [MKE S3](https://hshop.vn/mach-phat-trien-mke-k01-esp32-s3-dev-kit) và [Ra02sh SX1262](https://hshop.vn/mach-mke-m24-ra-01sh-lora-module). [Hướng dẫn nối chân pin cho MeshCore](https://github.com/IoTThinks/MeshCore/blob/PowerSaving-v17/variants/mke_s3/platformio.ini#L12)
* Hshop.vn - Rẻ nhất: [Xiao C3 - Rẻ nhất](https://hshop.vn/mach-seeed-studio-xiao-esp32c3-risc-v-with-wi-fi-bluetooth5-0-battery-charge-supported), [Xiao S3](https://hshop.vn/mach-seeed-studio-xiao-esp32s3) và [Xiao NRF52 - Tiết kiệm pin nhất và có đo pin](https://hshop.vn/mach-seeed-studio-xiao-nrf52840-supports-arduino-circuitpython-bluetooth-5-0-with-onboard-antenna) . Sau đó, mua ở TQ shield [Wio SX1262](https://www.seeedstudio.com/Wio-SX1262-for-XIAO-p-6379.html). Rẻ nhất nhưng ít chân, tiện dùng cho repeater và companion.

### 2. Hà Nội
* Shopee Robocentury: [Lilygo T3S3](https://shopee.vn/Lilygo-Kit-ph%C3%A1t-tri%E1%BB%83n-T3-S3-Epaper-SX1262-915mhz-i.882588972.28642775062)

### 3. Nước ngoài
Mua số lượng ít thông quan bình thường. Ship tới Hà Nội, xong ship đi các nơi khác bằng VNPost hay các hãng shipper Việt Nam.
* [SeeedStudio](https://www.seeedstudio.com/Meshtastic-Device-c-2463.html): Ship 5 USD, 10 ngày tới Việt Nam. Hay dùng nhất là [Xiao WIO S3](https://www.seeedstudio.com/Wio-SX1262-with-XIAO-ESP32S3-p-5982.html), [Xiao NRF52](https://www.seeedstudio.com/XIAO-nRF52840-Wio-SX1262-Kit-for-Meshtastic-p-6400.html), [L1 Pro](https://www.seeedstudio.com/Wio-Tracker-L1-Pro-for-Meshcore-p-6717.html) và [T1000e](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-Meshtastic-p-5913.html).
* [Heltec](https://heltec.org/product-category/lora/meshtastic/): Ship 5 USD, 20 ngày tới Việt Nam. Hay dùng nhất là [Heltec v3](https://heltec.org/project/wifi-lora-32-v3/) và [Heltec v4.3](https://heltec.org/project/wifi-lora-32-v4/).
* [RAK Wireless](https://store.rakwireless.com/collections/meshtastic?ref=IOTTHINKS): Ship 20 USD, 10 ngày tới Việt Nam. Hay dùng nhất là [RAK4631](https://store.rakwireless.com/products/wisblock-meshtastic-starter-kit?variant=43884034654406) và [RAK3401-1W](https://store.rakwireless.com/products/meshtastic-1w-lora-booster-kit-rak3401?variant=46639158689990).

### 4. Anten LoRa 923Mhz
Anten đúng tần số là việc rất quan trọng để truyền tin đi xa. Các anten sau đã được test đúng tần số và có mức giá hợp lý.
* (Ngon-bổ-rẻ) HShop.vn: [Anten LoRa 923Mhz 3.5dBi](https://hshop.vn/ang-ten-lora-915mhz-3-5dbi-195mm-sma-j-tx915-jks-20-glue-rod-antenna-ziisor). Đủ xa 5km không vật cản. Thường dùng với repeater nhỏ gọn.
* (Truyền xa) HShop.vn: [Anten Fiberglass 923Mhz 9dBi](https://hshop.vn/anten-lora-915mhz-9dbi-85cm-n-j-connector-tx915-blg-85-fiberglass-antenna-ziisor). Đủ xa 10km không vật cản. Trơ với nắng mưa. Lưu ý: Nên đổi sang dây nối ngắn hơn.
* (Truyền rộng) Proe.vn: [Anten Dragino Fiberglass 923Mhz 3dbi NGOÀI TRỜI](https://www.proe.vn/blg-an-040-r-glass-fiber-outdoor-antenna). Đủ xa 5km không vật cản. Trơ với nắng mưa. Lưu ý: Anten này dùng chân RP-SMA, phải dùng [dây nối chuyển đổi](https://hshop.vn/cap-ipex-sma-duc).
* HShop.vn: [Anten LoRa 923Mhz dán](https://hshop.vn/anten-lora-915mhz-3-5dbi-70-20mm-ipex-tx915-jks-20-fpc-antenna-ziisor). Đủ xa 1km không vật cản. Phù hợp cho node đeo lên người. 

**Lưu ý chọn anten dùng chuẩn SMA.**

### Hãy mua thiết bị và gia nhập mạng cộng đồng LoRa Mesh Vietnam.