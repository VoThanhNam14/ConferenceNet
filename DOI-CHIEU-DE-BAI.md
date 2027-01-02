# Đối chiếu với đề bài
## 1. Nhiệm vụ phân công 

| Nhiệm vụ | Thực hiện | Ở đâu |
|---|---|---|
| Triển khai Guest Client | Đổi tên PC1 → Guest-Client, nối Switch1 E0 (VLAN 10), startup.vpc xin DHCP | `GNS3_Project_Chung/GNS3_Project_BTL2.gns3`, `project-files/vpcs/db65bcd7.../startup.vpc` |
| Triển khai Media Client | PC2 → Media-Client, nối Switch1 E1 (VLAN 20), IP tĩnh 192.168.20.10 | `.../45eaa63e.../startup.vpc` |
| Triển khai Organizer Client | PC3 → Organizer-Client, nối Switch1 E2 (VLAN 30), IP tĩnh 192.168.30.10 | `.../19df84f3.../startup.vpc` |
| Cấu hình IP / kiểm tra DHCP | Guest xin DHCP (pool .100–.150, GW .1, DNS .40.10 do Core cấp); Media/Organizer IP tĩnh | startup.vpc + `Configs/IP-PLAN-VA-CHINH-SACH.md` |
| Kiểm tra DNS | Bộ lệnh `ping <tên miền>` cho 3 tên miền conference.net | `Tests/CHECKLIST-KIEM-TRA.md`, `Tests/Scripts/` |
| Kiểm tra truy cập Server | Bộ lệnh TCP ping cổng 80 tới Web ngoài, Internal, Recording | `Tests/CHECKLIST-KIEM-TRA.md`, `Tests/Scripts/` |
| Kiểm tra chính sách truy cập | Ma trận chính sách + bài test được phép/bị chặn + cách lấy bằng chứng | `Configs/IP-PLAN-VA-CHINH-SACH.md`, checklist mục A |

## 2. 5 bài kiểm thử bắt buộc trong đề (mục 3, Task 3)

| Bài kiểm thử của đề | Kết quả mong đợi | Lệnh | Mã checklist |
|---|---|---|---|
| Máy Guest truy cập HTTP server bên ngoài | Kết nối thành công | `ping www.conference.net -3 -p 80 -c 1` | A4 |
| Máy Guest truy cập dịch vụ dữ liệu nội bộ | Kết nối bị từ chối | `ping internal.conference.net -3 -p 80 -c 1` + bằng chứng rule | A5, A5b |
| Máy Media truy cập Recording Server | Kết nối thành công | `ping recording.conference.net -3 -p 80 -c 1` | A6 |
| Máy Organizer truy cập dịch vụ nội bộ | Kết nối thành công | `ping internal.conference.net -3 -p 80 -c 1` | A7 |
| Máy Guest sử dụng DNS | Tên miền được phân giải thành công | `ping www.conference.net -c 2` | A3 |

Lưu ý: các kết quả này phụ thuộc Core/DHCP/ACL (Người 1), Firewall (Người 2),
DNS/Server (Người 3) và việc tích hợp (Người 5). Project chung tại thời điểm bàn giao
chưa có các thành phần đó, nên checklist ghi rõ "chưa đo" và hướng dẫn chạy sau tích hợp.
