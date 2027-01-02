Thu muc luu bang chung kiem tra Nguoi 4 (xem nhanh):

1. Chup man hinh console (Win + Shift + S) va luu vao day theo ten goi y:
   A1-dhcp.png        Guest-Client: show ip (IP 192.168.10.100-.150, GW .1, DNS 192.168.40.10)
   A2-dhcp-d.png      Guest-Client: ip dhcp -d (thay Discover/Offer/Request/Ack)
   A3-dns.png         Guest-Client: ping www.conference.net -c 2 (resolved to 203.0.113.100)
   A4-http.png        Guest-Client: ping www.conference.net -3 -p 80 -c 1 (Connect 80@...)
   A5-deny.png        Guest-Client: ping internal.conference.net -3 -p 80 -c 1 (timeout)
   A5b-acl.png        Core/Firewall: iptables -L FORWARD -v -n / nft list ruleset / dmesg | tail
   A6-rec.png         Media-Client: ping recording.conference.net -3 -p 80 -c 1 (Connect)
   A7-int.png         Organizer-Client: ping internal.conference.net -3 -p 80 -c 1 (Connect)
   A8-media-deny.png  Media-Client: ping internal.conference.net -3 -p 80 -c 1 (timeout)
   A9-trace.png       Guest-Client: trace 203.0.113.100
   A10-pcap.png       Guest-Client: set dump file -> test -> set dump off; mo file vpcs*.pcap bang Wireshark
   A11-wireshark.png  Chuot phai link Guest <-> Switch1 -> Start capture; thay DHCP DORA + DNS

2. Anh chup nen gom: ten node, lenh da go, ket qua tren console.
3. File pcap (neu co) copy vao day, dat ten A10-*.pcap.
4. Sau khi luu anh: dien ket qua that vao ../CHECKLIST-KIEM-TRA.md (muc A) va
   BIEN-BAN-BAN-GIAO-NGUOI4.docx (muc 4.1).

Luu y:
- Chi ghi "Dat" sau khi da chay that va thay ket qua dung. Khong dien ket qua chua do.
- Cac bai A1-A11 chi chay duoc sau khi nhom ghep Core (DHCP/ACL), Firewall, DNS/Server.
- Truoc khi ghep: chi co the chup show ip cua Media/Organizer (luu vi du show-ip-media.png,
  show-ip-organizer.png) va ghi chu Guest bao "Can't find dhcp server" la dung du kien.
- Neu bai nao khong dat: ghi hien tuong + cach xu ly vao muc C cua CHECKLIST-KIEM-TRA.md.


------------------------------------------------------------
DA CO KET QUA CHAY THU NGAY 02/01/2027 (project chung chua co Core/Server):
- KET-QUA-CHAY-THU-02-01-2027.md   : doc file nay truoc (tom tat ket qua + trang thai A1-A11)
- Guest-Client-console.txt         : console Guest (show ip, ip dhcp -d, load test-guest.vpc)
- Media-Client-console.txt         : console Media (show ip, load test-media.vpc)
- Organizer-Client-console.txt     : console Organizer (show ip, load test-org.vpc)
- A10-guest.pcap                   : file pcap ghi tu Guest-Client (mo bang Wireshark)

Ket qua: Media/Organizer dung IP tinh + DNS; Guest gui Discover nhung chua co DHCP server;
cac ping/DNS den Server chua chay duoc vi project chung chua ghep Core/Firewall/Server.
