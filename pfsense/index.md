# Hướng dẫn cài đặt và cấu hình pfSense cho mạng lab

## Giới thiệu

pfSense là một hệ thống tường lửa mã nguồn mở dựa trên FreeBSD, được sử dụng để bảo mật và quản lý mạng. Trong tài liệu này, chúng tôi sẽ hướng dẫn cấu hình interface mạng cho lab sau khi cài đặt pfSense, và thiết kế hệ thống mạng cơ bản.

## Bước 1: Cấu hình interface mạng

Sau khi cài đặt, pfSense sẽ tự động phát hiện các interface. Mặc định, interface đầu tiên là WAN, thứ hai là LAN.

![Ảnh sau cài đặt pfSense](pfsense-install.jpg)

Như trong ảnh, bạn sẽ thấy:
- WAN: Kết nối internet (có thể cùng subnet với LAN ban đầu).
- LAN: Mạng nội bộ.

**Vấn đề:** Địa chỉ mạng của WAN và LAN thường cùng phân lớp mạng (ví dụ: cả hai đều là 192.168.1.0/24), và LAN có thể cùng địa chỉ IP với mạng VNPT của bạn (ví dụ: 192.168.1.1). Điều này gây xung đột.

### Bước 1: Chọn menu thiết lập IP

Tại dòng "Enter an option:", bạn nhấn phím 2 rồi nhấn Enter (tương ứng với mục Set interface(s) IP address).

### Bước 2: Chọn giao diện LAN

Hệ thống sẽ liệt kê các giao diện. Bạn sẽ thấy danh sách như:

```
WAN (Eth0)
LAN (Eth1)
```

Hãy nhấn phím 2 (chọn LAN) rồi nhấn Enter.

### Bước 3: Cấu hình địa chỉ IP mới

Tiếp theo, hệ thống sẽ hỏi các thông số cụ thể, bạn nhập như sau:

- **Enter the new LAN IPv4 address:** Nhập `192.168.200.1` rồi nhấn Enter.
- **Enter the new LAN IPv4 subnet bit count:** Nhập `24` rồi nhấn Enter (tương ứng với subnet mask 255.255.255.0).
- **For a WAN, enter the new LAN IPv4 upstream gateway address:** Nhấn Enter để bỏ qua (vì đây là LAN, không cần gateway ngược lên).
- **Enter the new LAN IPv6 address:** Nhấn Enter để bỏ qua (trừ khi bạn muốn dùng IPv6).

### Bước 4: Cấu hình DHCP Server (Quan trọng)

Đây là phần để bạn thiết lập dải IP (range) như mong muốn:

- **Do you want to enable the DHCP server on LAN? (y/n):** Nhấn `y` rồi nhấn Enter.
- **Enter the start address of the IPv4 client address range:** Nhập `192.168.200.50` rồi nhấn Enter.
- **Enter the end address of the IPv4 client address range:** Nhập `192.168.200.245` rồi nhấn Enter.

### Bước 5: Hoàn tất

- **Do you want to revert to HTTP as the webConfigurator protocol? (y/n):** Nhấn `n` (nên để HTTPS cho bảo mật) hoặc `y` tùy ý bạn. Thường chọn `n`.

Hệ thống sẽ chạy một lát để lưu cấu hình.

**Lưu ý sau khi cài đặt:**
- Sau khi cấu hình, LAN sẽ có địa chỉ 192.168.200.1/24, phù hợp cho mạng lab mà không xung đột với VNPT.
- Bây giờ, để truy cập vào giao diện Web quản lý, bạn phải dùng địa chỉ mới: `https://192.168.200.1`.
- Máy tính bạn đang dùng để cấu hình có thể cần rút dây mạng ra cắm lại (hoặc restart card mạng) để nhận IP mới trong dải 200.x.

## Bước 2: Truy cập giao diện web và chạy Setup Wizard

Sau khi cấu hình LAN:

1. Từ máy tính trong mạng LAN (kết nối vào card mạng LAN của pfSense), mở trình duyệt và truy cập `http://192.168.200.1`.
2. Đăng nhập với tài khoản mặc định: `admin/pfsense`.

![Truy cập web interface](pfsense-login.png)

Sau khi đăng nhập thành công, bạn sẽ vào giao diện quản trị web của pfSense. Đây là nơi bạn thực hiện các cấu hình ban đầu thông qua Setup Wizard – công cụ hướng dẫn thiết lập cơ bản.

### Các bước chạy Setup Wizard

1. **Bước khởi đầu:** Chọn **System > Setup Wizard** từ menu, sau đó nhấn **Next**.
   ![Setup Wizard Step 0](pfsense-setup-wizard-step0.png)

2. **Bước 1:** Tiếp tục nhấn **Next** để bắt đầu.
   ![Setup Wizard Step 1](pfsense-setup-wizard-step1.png)

3. **Bước 2: Cấu hình General Information**
   - Giữ nguyên hostname "pfsense" hoặc đặt tên mới tùy bạn.
   - **Primary DNS Server:** Nhập `8.8.8.8` (Google DNS).
   - **Secondary DNS Server:** Nhập `8.8.4.4` (Google DNS phụ).
   - Nhấn **Next** sau khi điền xong.
   ![Setup Wizard Step 2](pfsense-setup-wizard-step2.png)

4. **Bước 3: Cấu hình Time Zone**
   - Đổi Timezone thành **Asia/Ho_Chi_Minh** để phù hợp với múi giờ Việt Nam.
   - Nhấn **Next**.
   ![Setup Wizard Step 3](pfsense-setup-wizard-step3.png)

5. **Bước 4: Cấu hình WAN Interface**
   - **Selected Type:** Chọn **Static** (địa chỉ IP cố định).
   - **IP Address:** Nhập `192.168.1.40` (Lưu ý: IP WAN phải cùng phân lớp mạng với modem mạng của bạn, ví dụ 192.168.1.x/24).
   - **Subnet Mask:** Nhập `24`.
   - **Upstream Gateway:** Nhập `192.168.1.1` (Đây phải là default gateway trong mạng của bạn; nếu sai, sẽ không truy cập được internet).
   - Nhấn **Next**.
   ![Setup Wizard Step 4](pfsense-setup-wizard-step4.png)

6. **Bước 5: Cấu hình LAN Interface**
   - **LAN IP Address:** Nhập `192.168.200.1` (Lưu ý: IP LAN phải khác phân lớp mạng với WAN và các mạng khác trong modem để tránh xung đột IP).
   - **Subnet Mask:** Nhập `24`.
   - Nhấn **Next**.
   ![Setup Wizard Step 5](pfsense-setup-wizard-step5.png)

7. **Bước 6: Thiết lập mật khẩu mới**
   - Đặt mật khẩu mới cho tài khoản admin web của pfSense (không nên dùng mật khẩu mặc định).
   - Nhấn **Next**.
   ![Setup Wizard Step 6](pfsense-setup-wizard-step6.png)

8. **Bước 7: Reload cấu hình**
   - Nhấn **Reload** để áp dụng các thay đổi.
   ![Setup Wizard Step 7](pfsense-setup-wizard-step7.png)

9. **Bước 8: Chờ cập nhật**
   - Hệ thống sẽ tự động reload và cập nhật cấu hình. Chờ quá trình hoàn tất.
   ![Setup Wizard Step 8](pfsense-setup-wizard-step8.png)

10. **Bước cuối: Hoàn thành**
    - Xem thông tin tóm tắt setup wizard thành công.
    - Nhấn **Finish** để kết thúc.
    ![Setup Wizard Step 9](pfsense-setup-wizard-step9.png)

Sau khi hoàn thành, bạn sẽ thấy giao diện Dashboard hiển thị 2 interface WAN và LAN đã được setup thành công.

![Dashboard sau Setup Wizard](pfsense-dashboard-after-setup-wizard.png)

Bây giờ, pfSense đã sẵn sàng với cấu hình cơ bản. Bạn có thể tiến hành các bước tiếp theo như thiết kế mạng lab.