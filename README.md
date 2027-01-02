# BTLMMT2 — Hướng dẫn nhanh phần Người 4 (Minh Tuấn — Client & DHCP/DNS)



## 1. Đã làm gì và trạng thái hiện tại

- Đổi tên PC1 / PC2 / PC3 thành **Guest-Client / Media-Client / Organizer-Client** (giữ nguyên node_id).
- Nối 3 Client vào **Switch1**: Ethernet0 = VLAN 10, Ethernet1 = VLAN 20, Ethernet2 = VLAN 30.
- Viết `startup.vpc`: Guest xin DHCP; Media IP tĩnh `192.168.20.10/24`; Organizer IP tĩnh `192.168.30.10/24`; cả 3 dùng DNS `192.168.40.10`.
- Thêm 3 script kiểm tra `test-guest.vpc`, `test-media.vpc`, `test-org.vpc`.
- **Đã mở thử bằng GNS3 2.2.64**: project mở được, đủ 4 node + 3 link, Switch1 nạp đúng VLAN 10/20/30. Start 3 Client: Media/Organizer hiện đúng IP tĩnh + DNS; Guest báo `Can't find dhcp server` — đúng vì project chung chưa có Core/DHCP.
- **Đã sửa lỗi**: file `.gns3` để `revision` 10 làm GNS3 2.2.64 từ chối mở → đặt lại `revision` 9.
- **Chưa có kết quả kiểm tra truy cập thật (DHCP/DNS/HTTP/ACL)**: chỉ chạy được sau khi nhóm ghép Core (Người 1), Firewall (Người 2), DNS/Server (Người 3). Checklist ghi rõ “Chưa đo”, không điền khống.

## 2. Chạy thử nhanh (3 Client — khoảng 10 phút)

### 2.1. Mở project
1. .
2. Mở **GNS3** → **File → Open Project…**.
3. Chọn `...\GNS3_Project_Chung\GNS3_Project_BTL2.gns3` → **Open**.
4. Không tách file `.gns3` khỏi thư mục `project-files` (mất toàn bộ `startup.vpc`).
5. Kiểm tra sơ đồ có **4 node**: Guest-Client, Media-Client, Organizer-Client, Switch1; có **3 đường nối** tới Switch1.

### 2.2. Start và kiểm tra `startup.vpc`
1. Chuột phải **Switch1** → **Start**.
2. Chuột phải từng Client → **Start** (Media, Organizer, Guest).
3. Chuột phải từng Client → **Console**; gõ `show ip` rồi Enter.

| Client | Kết quả phải thấy | Ghi chú |
|---|---|---|
| Media-Client | IP `192.168.20.10/24`, GW `192.168.20.1`, DNS `192.168.40.10` | Đúng |
| Organizer-Client | NAME `Org-Client`, IP `192.168.30.10/24`, GW `192.168.30.1`, DNS `192.168.40.10` | Tên node trên sơ đồ vẫn là Organizer-Client |
| Guest-Client | `Can't find dhcp server`, IP `0.0.0.0/0` | **Đúng dự kiến** vì chưa có Core/DHCP; không phải lỗi cấu hình |

4. Chụp màn hình (**Win + Shift + S**), lưu vào `Tests/Results/` (ví dụ `show-ip-media.png`, `show-ip-organizer.png`).
5. Test xong: chuột phải từng node → **Stop**; **File → Close Project**.

> **Chưa chạy `load test-*.vpc` ở bước này** — chưa có Core/DNS/Server thì các ping sẽ timeout. Chỉ chạy sau khi nhóm ghép xong (mục 3).

## 3. Chạy kiểm tra sau khi nhóm ghép Core/Firewall/Server

### 3.1. Chuẩn bị
1. Lấy project chung mới nhất từ Người 5 (hoặc `git pull` repo nhóm).
2. Mở project trong GNS3.
3. Start **Switch1 → Core → Firewall → Server** theo hướng dẫn Người 1/2/3; chờ console báo hoàn tất.
4. Start 3 Client; trên Guest-Client gõ `show ip`. Nếu chưa có IP, gõ `ip dhcp` (hoặc `clear ip` rồi `ip dhcp`).

### 3.2. Chạy nhanh bằng 1 lệnh
```
load test-guest.vpc      # trong console Guest-Client
load test-media.vpc      # trong console Media-Client
load test-org.vpc        # trong console Organizer-Client
```
Nếu báo không tìm thấy file: copy `Tests/Scripts/test-*.vpc` vào `project-files/vpcs/<mã node>/` của bản project đang mở rồi gõ lại.

### 3.3. Bảng lệnh và kết quả mong đợi

| Mã | Client | Lệnh chính | Kết quả đúng | Ảnh lưu |
|---|---|---|---|---|
| A1 | Guest-Client | `show ip` | IP `192.168.10.100–.150/24`, GW `192.168.10.1`, DNS `192.168.40.10` | `A1-dhcp.png` |
| A2 | Guest-Client | `ip dhcp -d` | Thấy Discover/Offer/Request/Ack + Router, DNS | `A2-dhcp-d.png` |
| A3 | Guest-Client | `ping www.conference.net -c 2` | `resolved to 203.0.113.100` rồi ping được | `A3-dns.png` |
| A4 | Guest-Client | `ping www.conference.net -3 -p 80 -c 1` | `Connect 80@www.conference.net` | `A4-http.png` |
| A5 | Guest-Client | `ping internal.conference.net -3 -p 80 -c 1` | `timeout` (không Connect) | `A5-deny.png` |
| A5b | Core/Firewall | `iptables -L FORWARD -v -n; dmesg \| tail` hoặc `nft list ruleset` | Bộ đếm rule DROP tăng; có log gói bị chặn | `A5b-acl.png` |
| A6 | Media-Client | `ping recording.conference.net -3 -p 80 -c 1` | `Connect 80@recording.conference.net` | `A6-rec.png` |
| A7 | Organizer-Client | `ping internal.conference.net -3 -p 80 -c 1` | `Connect 80@internal.conference.net` | `A7-int.png` |
| A8 | Media-Client | `ping internal.conference.net -3 -p 80 -c 1` | `timeout` + rule bắt gói | `A8-media-deny.png` |
| A9 | Guest-Client | `trace 203.0.113.100` | Qua gateway `192.168.10.1` tới đích | `A9-trace.png` |
| A10 | Guest-Client | `set dump file` → test → `set dump off` | File `vpcs*.pcap` mở bằng Wireshark | `A10-pcap.png` |
| A11 | Link Guest ↔ Switch1 | Chuột phải link → **Start capture** | Wireshark thấy DHCP DORA + DNS query/response | `A11-wireshark.png` |

**Chứng minh bị chặn (A5b):** xem bộ đếm rule trên Core/Firewall **trước và sau** khi ping `internal.conference.net`; cột gói của rule DROP phải tăng. Cách khác: bắt gói trên link, thấy SYN gửi đi nhưng không có SYN-ACK. Chỉ timeout mà không có bằng chứng rule thì chưa tính.

**Sau khi chạy:** lưu ảnh/pcap vào `Tests/Results/`, điền kết quả thật vào `Tests/CHECKLIST-KIEM-TRA.md` 

## 4. Cấu trúc thư mục

| Đường dẫn | Nội dung |
|---|---|
| `GNS3_Project_Chung/GNS3_Project_BTL2.gns3` | Project chung đã cập nhật 3 Client — mở file này trong GNS3 |
| `GNS3_Project_Chung/project-files/vpcs/<mã node>/` | `startup.vpc` + `test-*.vpc` của từng Client |
| `Configs/IP-PLAN-VA-CHINH-SACH.md` | Bảng IP, 3 tên miền, ma trận chính sách, cổng Switch1 |
| `Configs/BANG-LENH-VPCS.md` | Bảng lệnh VPCS thường dùng |
| `Configs/startup-*.vpc` | Bản tham chiếu nội dung 3 `startup.vpc` |
| `Tests/CHECKLIST-KIEM-TRA.md` | Checklist A1–A11 và nơi ghi kết quả thật |
| `Tests/Scripts/test-*.vpc` | Bản tham chiếu 3 script kiểm tra |
| `Tests/Results/` | Nơi lưu ảnh chụp và file pcap |
| `Hinh-ve/topology-project-chung.png` | Sơ đồ kiến trúc chung |
| `DOI-CHIEU-DE-BAI.md` | Đối chiếu đề bài với sản phẩm |

## 5. Bảng IP và chính sách tóm tắt

| Client | VLAN | IP | Gateway | DNS | Cách nhận IP |
|---|---|---|---|---|---|
| Guest-Client | 10 | `192.168.10.100–.150` | `192.168.10.1` | `192.168.40.10` | DHCP từ Core |
| Media-Client | 20 | `192.168.20.10/24` | `192.168.20.1` | `192.168.40.10` | Tĩnh |
| Organizer-Client | 30 | `192.168.30.10/24` | `192.168.30.1` | `192.168.40.10` | Tĩnh |

| Tên miền | IP | Dùng cho |
|---|---|---|
| `www.conference.net` | `203.0.113.100` | Guest DNS + HTTP ngoài |
| `internal.conference.net` | `192.168.40.10` | Guest bị chặn; Organizer được vào |
| `recording.conference.net` | `192.168.40.20` | Media được vào |

| Nguồn | Được phép | Bị từ chối |
|---|---|---|
| Guest (VLAN 10) | DNS, `www.conference.net` (80/443 + ICMP) | Mạng nội bộ `192.168.40.0/24` |
| Media (VLAN 20) | DNS, Recording `192.168.40.20` | Còn lại |
| Organizer (VLAN 30) | DNS, Internal `192.168.40.10` | Còn lại |



## 6. Lưu ý

- **VPCS giới hạn hostname 12 ký tự**: máy Organizer dùng tên `Org-Client`, tên node trên sơ đồ vẫn là `Organizer-Client`.
- Không sửa file `.gns3` bằng tay khi GNS3 đang mở; nên dừng node trước khi sửa `startup.vpc` bằng VS Code.
- Nếu nhóm đổi IP/DNS: sửa 3 file `startup.vpc` bằng VS Code, báo Người 1 (DHCP/ACL) và Người 3 (DNS), rồi cập nhật lại zip.
- Không ghi “đạt” cho bài kiểm tra chưa chạy thật.
