# Bảng lệnh VPCS dùng cho kiểm tra

## 1. Lệnh cấu hình IP

| Lệnh | Công dụng | Ví dụ |
|---|---|---|
| `ip dhcp` | Xin IP, subnet mask, gateway và **DNS** qua DHCP | Guest-Client |
| `ip dhcp -d` | Xin DHCP kèm giải mã từng gói tin (Discover/Offer/Request/Ack) | `ip dhcp -d` |
| `ip dhcp -x` | Trả lại IP (release) — dùng khi cần test lại DHCP | — |
| `ip <IP>/<mask> <gateway>` | Đặt IP tĩnh | `ip 192.168.20.10/24 192.168.20.1` |
| `ip dns <IP>` | Đặt DNS server thủ công | `ip dns 192.168.40.10` |
| `show ip` | Xem IP/mask, gateway, DNS, DHCP server, MAC | `show ip` |
| `save` | Lưu cấu hình hiện tại vào `startup.vpc` | Dùng khi sửa tay trong console |
| `load test-guest.vpc` | Chạy bộ script kiểm tra trong thư mục node | Xem `Tests/Scripts/` |
| `set dump file` | Ghi gói tin ra file pcap (mở bằng Wireshark) | Gõ trước khi test |
| `set dump off` | Tắt ghi pcap | Gõ sau khi test xong |

## 2. Lệnh kiểm tra kết nối

| Lệnh | Công dụng | Ví dụ |
|---|---|---|
| `ping <IP> -c <n>` | Ping ICMP n gói | `ping 192.168.10.1 -c 2` |
| `ping <tên miền> -c <n>` | Phân giải DNS rồi ping (hiện `resolved to ...`) | `ping www.conference.net -c 2` |
| `ping <host> -3 -p 80 -c 1` | Bắt tay TCP tới cổng 80 (chứng minh truy cập HTTP) | `ping www.conference.net -3 -p 80 -c 1` |
| `trace <host>` | Traceroute (UDP, TTL tăng dần) | `trace 203.0.113.100` |

Kết quả TCP ping:
- Thành công: `Connect 80@<host>`, `SendData`, `Close`.
- Bị chặn: `timeout` sau mỗi lần thử.

## 3. Lệnh hỗ trợ lấy bằng chứng

| Lệnh | Công dụng |
|---|---|
| `set pcname <tên>` | Đặt tên máy (tối đa **12 ký tự**) |
| `sleep <giây>` | Chờ trước lệnh tiếp theo (đơn vị **giây**) |
| `echo <text>` | In dòng đánh dấu trong console |
| `clear ip` | Xóa IP hiện tại (test lại DHCP từ đầu) |
| `?` | Trợ giúp lệnh |

## 4. Trình tự kiểm tra của từng client

**Guest-Client (VLAN 10):**
```
ip dhcp -d
show ip
ping 192.168.10.1 -c 2
ping www.conference.net -c 2
ping www.conference.net -3 -p 80 -c 1
ping internal.conference.net -3 -p 80 -c 1
trace 203.0.113.100
```

**Media-Client (VLAN 20):**
```
show ip
ping 192.168.20.1 -c 2
ping recording.conference.net -c 2
ping recording.conference.net -3 -p 80 -c 1
ping internal.conference.net -3 -p 80 -c 1
```

**Organizer-Client / Org-Client (VLAN 30):**
```
show ip
ping 192.168.30.1 -c 2
ping internal.conference.net -c 2
ping internal.conference.net -3 -p 80 -c 1
ping recording.conference.net -3 -p 80 -c 1
```

## 5. Lệnh kiểm chứng chính sách (trên Core/Firewall do Người 1/2 phụ trách)

Lệnh cụ thể tùy thiết bị. Với Core dùng iptables:
```
iptables -L FORWARD -v -n     # xem bộ đếm gói, chạy trước và sau bài test bị chặn
dmesg | tail                  # xem log gói bị DROP
cat /tmp/dnsmasq.log          # log DHCP (nếu Core dùng dnsmasq)
```
Với Core/Firewall dùng nftables:
```
nft list ruleset
```
Cách chắc chắn nhất không phụ thuộc cấu hình: bắt gói trên đường nối bằng Wireshark
(thấy SYN gửi đi nhưng không có SYN-ACK trả về) hoặc dùng `tcpdump` trên Core/Server.
