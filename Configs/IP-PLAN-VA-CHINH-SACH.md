# Bảng IP & Ma trận chính sách truy cập 

## 1. Phương án địa chỉ (theo thiết kế chung của nhóm)

| VLAN | Mạng chức năng | Subnet | Gateway (.1) | Thiết bị phía Người 4 | IP cụ thể |
|---|---|---|---|---|---|
| 10 | Guest | 192.168.10.0/24 | 192.168.10.1 | Guest-Client (DHCP) | pool .100–.150 |
| 20 | Media | 192.168.20.0/24 | 192.168.20.1 | Media-Client (tĩnh) | 192.168.20.10 |
| 30 | Organizer | 192.168.30.0/24 | 192.168.30.1 | Organizer-Client (tĩnh) | 192.168.30.10 |
| 40 | Internal Server | 192.168.40.0/24 | 192.168.40.1 | DNS + Internal + Recording (Người 3) | .10 (DNS+internal), .20 (recording) |
| 50 | DMZ | 192.168.50.0/24 | 192.168.50.1 | Web công khai (Người 3) | 192.168.50.10 |
| — | Internet giả lập | 203.0.113.0/24 | — | Web hội nghị "bên ngoài" (Người 3) | 203.0.113.100 |

Tên miền (DNS nội bộ, chạy trên Internal Server 192.168.40.10 — Người 3):

| Tên miền | IP | Ý nghĩa |
|---|---|---|
| `www.conference.net` | 203.0.113.100 | HTTP server bên ngoài (đề test 1) |
| `internal.conference.net` | 192.168.40.10 | Dịch vụ dữ liệu nội bộ (đề test 2) |
| `recording.conference.net` | 192.168.40.20 | Recording Server cho Media (đề test 3) |

## 2. Ma trận chính sách truy cập (đối chiếu 5 bài test bắt buộc trong đề)

| Nguồn | Đích / dịch vụ | Kết quả | Bài test tương ứng |
|---|---|---|---|
| Guest (VLAN 10) | DNS 192.168.40.10:53 | Được phép | Test "Guest sử dụng DNS" |
| Guest (VLAN 10) | www.conference.net:80,443 + ICMP | Được phép | Test 1 "Guest truy cập HTTP server bên ngoài" |
| Guest (VLAN 10) | Mạng nội bộ 192.168.40.0/24 | **Từ chối** (DROP + ghi log) | Test 2 "Guest truy cập dữ liệu nội bộ bị từ chối" |
| Media (VLAN 20) | DNS 192.168.40.10:53 | Được phép | — |
| Media (VLAN 20) | recording.conference.net:80 + ICMP | Được phép | Test 3 "Media truy cập Recording Server" |
| Media (VLAN 20) | Còn lại (kể cả internal, web ngoài) | Từ chối | Chính sách chặt (chỉ đúng những gì đề yêu cầu) |
| Organizer (VLAN 30) | DNS 192.168.40.10:53 | Được phép | — |
| Organizer (VLAN 30) | internal.conference.net:80 + ICMP | Được phép | Test 4 "Organizer truy cập dịch vụ nội bộ" |
| Organizer (VLAN 30) | Còn lại | Từ chối | Chính sách chặt |

> Ma trận này là **yêu cầu cấu hình** gửi Người 1 (Core/ACL) và Người 2 (Firewall).
> Project chung hiện chỉ có 3 Client + Switch1; ACL thực tế do Người 1/2 cấu hình.
> Khi tích hợp, dùng bảng này để đối chiếu kết quả kiểm tra.

## 3. Cổng Switch1 đã đặt sẵn cho 3 Client

| Cổng Switch1 | Nối tới | Kiểu | VLAN |
|---|---|---|---|
| Ethernet0 | Guest-Client Ethernet0 | access | 10 |
| Ethernet1 | Media-Client Ethernet0 | access | 20 |
| Ethernet2 | Organizer-Client Ethernet0 | access | 30 |
| Ethernet3–7 | (để trống, Người 1 dùng cho uplink Core/trunk) | access | 1 (mặc định) |

## 4. Giả định đã dùng (báo nhóm nếu thay đổi)

1. **DNS đặt trên Internal Server 192.168.40.10** (dnsmasq, Người 3). Nếu nhóm chuyển DNS
   lên Core: chỉ cần đổi dòng `ip dns 192.168.40.10` trong `startup.vpc` của Media/Organizer
   và `dhcp-option=option:dns-server` trong DHCP của Người 1.
2. **Guest nhận DHCP, Media/Organizer dùng IP tĩnh** (đề cho phép 2 phương án:
   "Cấu hình IP hoặc kiểm tra khả năng nhận IP qua DHCP").
3. **Dải Internet giả lập**: 203.0.113.0/24 (RFC 5737, không trùng các dải nội bộ).
4. Exhibition chưa triển khai (đề ghi "nếu triển khai") — chưa có client Exhibition.
5. Project chung lấy từ GitHub `https://github.com/VoThanhNam14/ConferenceNet`
   (commit `ec836da`, 28/12/2026), chỉ sửa đúng phần của Người 4.
