# Checklist kiểm tra — Người 4 (Client & DHCP/DNS)

> Trạng thái: 3 Client đã cấu hình trong project chung. Các bài kiểm tra mạng bên dưới
> **chưa thể chạy** cho đến khi Core (DHCP + ACL của Người 1), Firewall (Người 2) và
> Server DNS/Web/Recording (Người 3) được tích hợp vào project chung.
> Chỉ điền cột **Kết quả thực tế** sau khi chạy thật trên GNS3. Không điền kết quả chưa đo.
> Mẹo chạy nhanh: mỗi client gõ `load test-guest.vpc` / `test-media.vpc` / `test-org.vpc`.
> Mỗi dòng lưu 1 ảnh chụp console vào `Tests/Results/` theo tên ở cột cuối.

## A. Kiểm tra sau khi tích hợp project chung

| # | Bài test | Client | Lệnh chính | Kết quả mong đợi | Kết quả thực tế | Ảnh chụp |
|---|---|---|---|---|---|---|
| 1 | Guest nhận IP qua DHCP | Guest-Client | `show ip` | IP 192.168.10.100–.150/24, GW .1, DNS 192.168.40.10 | Chưa đo (chờ Core) | A1-dhcp.png |
| 2 | Chi tiết DHCP (DORA) | Guest-Client | `ip dhcp -d` | Discover/Offer/Request/Ack + option 3 (Router), 6 (DNS) | Chưa đo (chờ Core) | A2-dhcp-d.png |
| 3 | Guest dùng DNS | Guest-Client | `ping www.conference.net -c 2` | `resolved to 203.0.113.100` + ping thành công | Chưa đo (chờ DNS) | A3-dns.png |
| 4 | Guest truy cập HTTP ngoài | Guest-Client | `ping www.conference.net -3 -p 80 -c 1` | `Connect 80@www.conference.net` | Chưa đo (chờ Core/Firewall/Web) | A4-http.png |
| 5 | Guest BỊ CHẶN truy cập nội bộ | Guest-Client | `ping internal.conference.net -3 -p 80 -c 1` | `timeout` (không Connect) | Chưa đo (chờ ACL) | A5-deny.png |
| 5b | Chứng minh rule chặn có hiệu lực | Core/Firewall | `iptables -L FORWARD -v -n` hoặc `nft list ruleset` + `dmesg | tail` | Bộ đếm rule DROP tăng; có log gói bị chặn | Chưa đo (chờ ACL) | A5b-acl.png |
| 6 | Media truy cập Recording Server | Media-Client | `ping recording.conference.net -3 -p 80 -c 1` | `Connect 80@recording.conference.net` | Chưa đo (chờ Core/Recording) | A6-rec.png |
| 7 | Organizer truy cập dịch vụ nội bộ | Organizer-Client | `ping internal.conference.net -3 -p 80 -c 1` | `Connect 80@internal.conference.net` | Chưa đo (chờ Core/Internal) | A7-int.png |
| 8 | Media bị chặn nội bộ (so sánh) | Media-Client | `ping internal.conference.net -3 -p 80 -c 1` | `timeout` + rule DROP bắt gói | Chưa đo (chờ ACL) | A8-media-deny.png |
| 9 | Traceroute đúng đường đi | Guest-Client | `trace 203.0.113.100` | Hops qua gateway 192.168.10.1 → đích | Chưa đo (chờ Core/Firewall) | A9-trace.png |
| 10 | Bằng chứng pcap từ client | Guest-Client | `set dump file` → test → `set dump off` | File `vpcs*.pcap` trong thư mục node, mở được bằng Wireshark | Chưa đo | A10-pcap.png |
| 11 | Bắt gói DHCP/DNS bằng Wireshark | Link Guest ↔ Switch1 | Chuột phải link → Start capture | Thấy DHCP DORA + DNS query/response | Chưa đo | A11-wireshark.png |

## B. Kiểm tra tĩnh đã làm được ngay (không cần hạ tầng)

| # | Nội dung | Kết quả |
|---|---|---|
| S1 | Project chung mở được, có 4 node: Guest-Client, Media-Client, Organizer-Client, Switch1 | Đã kiểm tra file .gns3 hợp lệ |
| S2 | 3 link Client Ethernet0 ↔ Switch1 Ethernet0/E1/E2 | Có trong file .gns3 |
| S3 | Switch1 E0/E1/E2 = access VLAN 10/20/30 | Có trong file .gns3 |
| S4 | startup.vpc Guest: DHCP; Media: 192.168.20.10/24; Organizer: 192.168.30.10/24; cả 3 DNS 192.168.40.10 | Có trong project-files |
| S5 | Mở console và `show ip` thấy IP tĩnh Media/Organizer đúng | Đạt (mở thử GNS3 2.2.64: Media 192.168.20.10, Organizer 192.168.30.10, DNS 192.168.40.10) |
| S6 | Start Switch1 + 3 Client, startup.vpc tự chạy | Đạt: Media/Organizer cấu hình đúng; Guest báo `Can't find dhcp server` (đúng vì chưa có Core/DHCP) |
| S7 | Mở project bằng GNS3 2.2.64 không bị từ chối do revision | Đạt sau khi hạ `revision` từ 10 về 9 |
| S8 | Chạy thử 3 script test trên project chung hiện tại (02/01/2027) | Đã lưu console + pcap + báo cáo tại `Tests/Results/KET-QUA-CHAY-THU-02-01-2027.md`; A1–A11 chờ Core/Firewall/Server |

## C. Vấn đề đã gặp và cách xử lý (ghi lại khi chạy thật)

| Ngày | Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|---|
|  |  |  |  |

Ghi chú đã biết:
- VPCS từ chối `set pcname` dài quá 12 ký tự → Organizer dùng hostname `Org-Client` (tên node trên sơ đồ vẫn là Organizer-Client).
- VPCS `sleep` tính bằng **giây** (dù help ghi ms) → startup dùng `sleep 3`.
- Guest start trước Core thì `ip dhcp` báo "Can't find dhcp server" → đợi Core xong rồi gõ lại `ip dhcp`.
- Nếu Core/Server dùng script tự chạy, chờ console hiện dòng hoàn tất trước khi test client.
