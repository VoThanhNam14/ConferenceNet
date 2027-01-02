# Kết quả chạy thử — 02/01/2027 (project chung hiện tại)

**Cách chạy:** mở project `GNS3_Project_Chung/GNS3_Project_BTL2.gns3` bằng engine GNS3 2.2.64 (local server), Start Switch1 + 3 Client, gõ `show ip` và chạy lần lượt `load test-guest.vpc`, `load test-media.vpc`, `load test-org.vpc` trong console từng Client.

**Điều kiện quan trọng:** project chung hiện chỉ có 3 Client + Switch1. **Chưa có Core (DHCP/gateway/ACL), Firewall, DNS/Server** của nhóm. Vì vậy các lệnh đi ra khỏi VLAN của Client sẽ không tới được đâu. Kết quả dưới đây là **kết quả chạy thật trên project chung hiện tại** — dùng để xác nhận 3 Client cấu hình đúng và bộ script hoạt động; **chưa phải kết quả cuối cùng A1–A11** để nộp sau khi ghép nhóm.

## 1. Kết quả từng Client

| Client | Lệnh | Kết quả chạy thật | Đánh giá |
|---|---|---|---|
| Media-Client | `show ip` | IP `192.168.20.10/24`, GW `192.168.20.1`, DNS `192.168.40.10` | **Đạt** (startup.vpc chạy đúng) |
| Organizer-Client | `show ip` | NAME `Org-Client`, IP `192.168.30.10/24`, GW `192.168.30.1`, DNS `192.168.40.10` | **Đạt** (startup.vpc chạy đúng) |
| Guest-Client | `ip dhcp -d` | Gửi 3 gói Discover (option 53 = Discover, hostname `Guest-Client1`); không có Offer; báo `Can't find dhcp server`; `show ip` = `0.0.0.0/0` | **Đúng dự kiến** (client gửi Discover đúng; thiếu DHCP server) |
| Guest-Client | `load test-guest.vpc` | Chạy hết 6 bước; ping gateway `192.168.10.1` → `host not reachable`; DNS `Cannot resolve www.conference.net`; trace `host not reachable` | Script chạy đúng; các bước mạng chờ Core/DNS/Server |
| Media-Client | `load test-media.vpc` | Chạy hết 5 bước; ping gateway `192.168.20.1` → `host not reachable`; `Cannot resolve recording.conference.net` | Script chạy đúng; chờ Core/Recording Server |
| Organizer-Client | `load test-org.vpc` | Chạy hết 5 bước; ping gateway `192.168.30.1` → `host not reachable`; `Cannot resolve internal.conference.net` | Script chạy đúng; chờ Core/Internal Server |
| Guest-Client | `set dump file` → test → `set dump off` | Tạo được file pcap `vpcs1_20270102203017.pcap` (1.224 byte) | **Đạt** (đã lưu thành `A10-guest.pcap`) |

## 2. Đối chiếu 5 bài bắt buộc của đề (A1–A11)

| Mã | Nội dung | Trạng thái hiện tại | Lý do |
|---|---|---|---|
| A1, A2 | Guest nhận IP qua DHCP (DORA) | **Chưa đạt — chờ Core** | Client gửi Discover đúng nhưng không có DHCP server trong project chung |
| A3 | Guest dùng DNS | **Chưa chạy được — chờ DNS Server** | `Cannot resolve www.conference.net` vì chưa có Server DNS 192.168.40.10 |
| A4 | Guest truy cập HTTP ngoài | **Chưa chạy được — chờ Core/Firewall/Web** | Chưa có gateway 192.168.10.1 và Web server 203.0.113.100 |
| A5 | Guest bị chặn dịch vụ nội bộ | **Chưa đủ điều kiện** | Hiện timeout chỉ vì chưa có mạng; chưa có rule ACL để chứng minh chính sách |
| A6 | Media truy cập Recording Server | **Chưa chạy được — chờ Core/Server** | Chưa có gateway 192.168.20.1 và Recording Server |
| A7 | Organizer truy cập dịch vụ nội bộ | **Chưa chạy được — chờ Core/Server** | Chưa có gateway 192.168.30.1 và Internal Server |
| A8 | Media bị chặn nội bộ | **Chưa đủ điều kiện** | Chưa có ACL/firewall |
| A9 | Traceroute | **Chưa chạy được — chờ Core/Firewall** | Chưa có gateway |
| A10 | Bằng chứng pcap từ Client | **Đạt** | Đã tạo và lưu `A10-guest.pcap`; mở được bằng Wireshark |
| A11 | Bắt gói trên link bằng Wireshark | Chưa thực hiện trong lần chạy này | Cần bật Start capture trên GNS3 GUI khi demo |

## 3. Việc cần làm sau khi nhóm ghép Core/Firewall/Server

1. Mở project chung đã tích hợp; Start Switch1, Core, Firewall, Server, rồi 3 Client.
2. Chạy lại 3 lệnh `load test-*.vpc` và chạy `ip dhcp -d` trên Guest.
3. Chụp ảnh theo tên A1–A11 trong `Tests/CHECKLIST-KIEM-TRA.md`; lưu vào thư mục này.
4. Điền kết quả thật vào checklist và bảng 4.1 của `BIEN-BAN-BAN-GIAO-NGUOI4.docx`.

## 4. File bằng chứng trong thư mục này

| File | Nội dung |
|---|---|
| `Guest-Client-console.txt` | Toàn bộ console Guest-Client: `show ip`, `ip dhcp -d` (DORA Discover), `load test-guest.vpc` |
| `Media-Client-console.txt` | Toàn bộ console Media-Client: `show ip`, `load test-media.vpc` |
| `Organizer-Client-console.txt` | Toàn bộ console Organizer-Client: `show ip`, `load test-org.vpc` |
| `A10-guest.pcap` | File pcap ghi từ Guest-Client bằng `set dump file` |
