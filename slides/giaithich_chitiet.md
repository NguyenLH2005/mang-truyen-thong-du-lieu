# Giải thích và Lời giải chi tiết — Ôn thi Cuối kỳ Mạng Truyền Thông Dữ Liệu

Tài liệu tổng hợp **toàn bộ câu hỏi trắc nghiệm (Quiz)** và **bài tập thực hành giữa bài (Practice/Lab)** từ **38 file slide PDF** (Day 1 → Day 33, Day 55 → Day 58).

- **Tổng số câu hỏi:** **192 câu** (đánh số liên tục `Câu 1` → `Câu 192` khớp 1-1 với file [`cauhoi_ontap.txt`](cauhoi_ontap.txt)).
- **Tương thích công cụ luyện thi:** Định dạng của `cauhoi_ontap.txt` tuân thủ `dinhdangcauhoi.txt` và mở trực tiếp được trên [`index.html`](index.html) (đã hỗ trợ tối đa 7 lựa chọn `A–G`).

### Thống kê nguồn câu hỏi
- Chưa có đáp án trong slide (đã giải): **85 câu**
- Có đáp án trong slide: **31 câu**
- Chuyển đổi từ bài tập có đáp án trong slide: **31 câu**
- Bài tập thực hành giữa slide (có đáp án): **10 câu**
- Có giải thích trong slide: **5 câu**
- Chuyển đổi từ Quiz cuối bài (đáp án ở Day 15): **5 câu**
- Chuyển đổi từ bài tập thực hành có đáp án trong slide: **3 câu**
- Chuyển đổi từ sơ đồ bài tập có đáp án trong slide: **3 câu**
- Có đáp án đánh dấu trong slide: **2 câu**
- Bài tập VLSM trong slide (có đáp án): **2 câu**
- Chuyển đổi từ bảng bài tập có đáp án trong slide: **2 câu**
- Có đáp án trong slide (kèm hình minh họa Auto-MDIX): **1 câu**
- Có gợi ý giải thích trong slide: **1 câu**
- Có hình minh họa CLI trong slide: **1 câu**
- Chưa có đáp án trong slide (đã giải, kèm hình header): **1 câu**
- Chuyển đổi từ bài tập điền bảng có đáp án trong slide: **1 câu**
- Chuyển đổi từ Quiz cuối bài (đáp án ở Day 14): **1 câu**
- Chuyển đổi từ bài tập CLI có đáp án trong slide: **1 câu**
- Có slide hướng dẫn giải ngay sau câu hỏi: **1 câu**
- Chuyển đổi từ bài tập sắp xếp có đáp án trong slide: **1 câu**
- Có công thức gợi ý trong slide: **1 câu**
- Có gợi ý công thức tính trong slide: **1 câu**
- Chưa có đáp án trong slide (chuyển mô tả phần tô màu sang văn bản): **1 câu**
- Chuyển đổi từ bài tập ghép hình có đáp án trong slide: **1 câu**

## Mục lục theo từng bài

- [Day 1 - Thiết bị mạng (Network Devices)](#day-1---thiết-bị-mạng-network-devices) (Câu 1–5, 5 câu)
- [Day 2 - Giao diện mạng và Cáp kết nối (Interfaces and Cables)](#day-2---giao-diện-mạng-và-cáp-kết-nối-interfaces-and-cables) (Câu 6–10, 5 câu)
- [Day 3 - Mô hình OSI & Bộ giao thức TCP/IP (OSI Model & TCP/IP Suite)](#day-3---mô-hình-osi-bộ-giao-thức-tcpip-osi-model-tcpip-suite) (Câu 11–15, 5 câu)
- [Day 4 - Làm quen giao diện dòng lệnh Cisco IOS CLI (Intro to the CLI)](#day-4---làm-quen-giao-diện-dòng-lệnh-cisco-ios-cli-intro-to-the-cli) (Câu 16–20, 5 câu)
- [Day 5 - Chuyển mạch Ethernet LAN (Phần 1)](#day-5---chuyển-mạch-ethernet-lan-phần-1) (Câu 21–25, 5 câu)
- [Day 6 - Chuyển mạch Ethernet LAN (Phần 2)](#day-6---chuyển-mạch-ethernet-lan-phần-2) (Câu 26–30, 5 câu)
- [Day 7 - Địa chỉ IPv4 (Phần 1: Đổi hệ Nhị phân ↔ Thập phân)](#day-7---địa-chỉ-ipv4-phần-1-đổi-hệ-nhị-phân-thập-phân) (Câu 31–40, 10 câu)
- [Day 8 - Địa chỉ IPv4 (Phần 2: Lớp mạng, Broadcast, Host khả dụng)](#day-8---địa-chỉ-ipv4-phần-2-lớp-mạng-broadcast-host-khả-dụng) (Câu 41–45, 5 câu)
- [Day 9 - Cổng giao tiếp Switch (Switch Interfaces)](#day-9---cổng-giao-tiếp-switch-switch-interfaces) (Câu 46–50, 5 câu)
- [Day 10 - Phần đầu gói tin IPv4 (IPv4 Header)](#day-10---phần-đầu-gói-tin-ipv4-ipv4-header) (Câu 51–55, 5 câu)
- [Day 11 (Phần 1) - Nguyên lý định tuyến (Routing Fundamentals)](#day-11-phần-1---nguyên-lý-định-tuyến-routing-fundamentals) (Câu 56–65, 10 câu)
- [Day 11 (Phần 2) - Định tuyến tĩnh (Static Routing)](#day-11-phần-2---định-tuyến-tĩnh-static-routing) (Câu 66–70, 5 câu)
- [Day 12 - Hành trình của một gói tin (The Life of a Packet)](#day-12---hành-trình-của-một-gói-tin-the-life-of-a-packet) (Câu 71–75, 5 câu)
- [Day 13 - Chia mạng con Subnetting (Phần 1 & CIDR)](#day-13---chia-mạng-con-subnetting-phần-1-cidr) (Câu 76–79, 4 câu)
- [Day 14 - Chia mạng con Subnetting (Phần 2: Lớp C & Lớp B)](#day-14---chia-mạng-con-subnetting-phần-2-lớp-c-lớp-b) (Câu 80–87, 8 câu)
- [Day 15 - Chia mạng con Lớp A & VLSM (Subnetting Part 3)](#day-15---chia-mạng-con-lớp-a-vlsm-subnetting-part-3) (Câu 88–91, 4 câu)
- [Day 16 - Mạng LAN ảo VLAN (Phần 1)](#day-16---mạng-lan-ảo-vlan-phần-1) (Câu 92–96, 5 câu)
- [Day 17 - Mạng LAN ảo VLAN (Phần 2: Trunking & 802.1Q)](#day-17---mạng-lan-ảo-vlan-phần-2-trunking-8021q) (Câu 97–101, 5 câu)
- [Day 18 - Mạng LAN ảo VLAN (Phần 3: ROAS & Switch Layer 3 / SVI)](#day-18---mạng-lan-ảo-vlan-phần-3-roas-switch-layer-3-svi) (Câu 102–104, 3 câu)
- [Day 19 - Giao thức DTP & VTP (DTP & VTP)](#day-19---giao-thức-dtp-vtp-dtp-vtp) (Câu 105–107, 3 câu)
- [Day 20 - Giao thức Spanning Tree STP (Phần 1)](#day-20---giao-thức-spanning-tree-stp-phần-1) (Câu 108–113, 6 câu)
- [Day 21 - Giao thức Spanning Tree STP (Phần 2: Cấu hình & STP Toolkit)](#day-21---giao-thức-spanning-tree-stp-phần-2-cấu-hình-stp-toolkit) (Câu 114–117, 4 câu)
- [Day 22 - Giao thức Rapid STP (IEEE 802.1w)](#day-22---giao-thức-rapid-stp-ieee-8021w) (Câu 118–121, 4 câu)
- [Day 23 - Gộp kênh EtherChannel (Link Aggregation)](#day-23---gộp-kênh-etherchannel-link-aggregation) (Câu 122–124, 3 câu)
- [Day 24 - Định tuyến động (Dynamic Routing)](#day-24---định-tuyến-động-dynamic-routing) (Câu 125–127, 3 câu)
- [Day 25 - Giao thức RIP & EIGRP (RIP & EIGRP)](#day-25---giao-thức-rip-eigrp-rip-eigrp) (Câu 128–130, 3 câu)
- [Day 26 - Giao thức OSPF (Phần 1: Khái niệm vùng & Cấu hình cơ bản)](#day-26---giao-thức-ospf-phần-1-khái-niệm-vùng-cấu-hình-cơ-bản) (Câu 131–135, 5 câu)
- [Day 27 - Giao thức OSPF (Phần 2: Trạng thái láng giềng & Cost)](#day-27---giao-thức-ospf-phần-2-trạng-thái-láng-giềng-cost) (Câu 136–140, 5 câu)
- [Day 28 - Giao thức OSPF (Phần 3: Network Types, DR/BDR & LSA)](#day-28---giao-thức-ospf-phần-3-network-types-drbdr-lsa) (Câu 141–145, 5 câu)
- [Day 29 - Giao thức dự phòng Gateway FHRP (First Hop Redundancy Protocols)](#day-29---giao-thức-dự-phòng-gateway-fhrp-first-hop-redundancy-protocols) (Câu 146–150, 5 câu)
- [Day 30 - Tầng Giao vận: TCP & UDP](#day-30---tầng-giao-vận-tcp-udp) (Câu 151–155, 5 câu)
- [Day 31 - Giao thức IPv6 (Phần 1: Cấu trúc, Rút gọn & Xác định Prefix)](#day-31---giao-thức-ipv6-phần-1-cấu-trúc-rút-gọn-xác-định-prefix) (Câu 156–162, 7 câu)
- [Day 32 - Giao thức IPv6 (Phần 2: EUI-64, ULA, Link-Local & Địa chỉ đặc biệt)](#day-32---giao-thức-ipv6-phần-2-eui-64-ula-link-local-địa-chỉ-đặc-biệt) (Câu 163–167, 5 câu)
- [Day 33 - Giao thức IPv6 (Phần 3: NDP, SLAAC & Định tuyến tĩnh IPv6)](#day-33---giao-thức-ipv6-phần-3-ndp-slaac-định-tuyến-tĩnh-ipv6) (Câu 168–172, 5 câu)
- [Day 55 - Kiến thức nền tảng mạng không dây (Wireless Fundamentals)](#day-55---kiến-thức-nền-tảng-mạng-không-dây-wireless-fundamentals) (Câu 173–177, 5 câu)
- [Day 56 - Kiến trúc mạng không dây & Triển khai WLC (Wireless Architectures)](#day-56---kiến-trúc-mạng-không-dây-triển-khai-wlc-wireless-architectures) (Câu 178–182, 5 câu)
- [Day 57 - Bảo mật mạng không dây (Wireless Security)](#day-57---bảo-mật-mạng-không-dây-wireless-security) (Câu 183–187, 5 câu)
- [Day 58 - Cấu hình mạng không dây với Cisco WLC (Wireless Configuration)](#day-58---cấu-hình-mạng-không-dây-với-cisco-wlc-wireless-configuration) (Câu 188–192, 5 câu)

---

## Day 1 - Thiết bị mạng (Network Devices)
> **Slide nguồn:** [Day+1+Slides+-+Network+Devices.pdf](Day+1+Slides+-+Network+Devices.pdf)

### Câu 1 (Quiz Question 1) — *Có đáp án trong slide*

Công ty của bạn muốn mua một thiết bị phần cứng mạng để cắm kết nối 30 máy tính (PC) trong phòng ban. Loại thiết bị mạng nào là phù hợp nhất?

- **A.** Router (Bộ định tuyến)
- **B.** Firewall (Tường lửa)
- **C.** Switch (Bộ chuyển mạch) ✅
- **D.** Server (Máy chủ)

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Switch)**. Switch (như dòng Cisco Catalyst 9200) được thiết kế để kết nối nhiều thiết bị đầu cuối (end host) trong cùng một mạng LAN với nhau và thường có rất nhiều cổng mạng (24, 48 cổng...).
- **Tại sao các đáp án khác sai:**
  - **A (Router):** Dùng để chuyển tiếp lưu lượng giữa các mạng khác nhau, thường chỉ có ít cổng mạng, không phù hợp để cắm trực tiếp 30 PC.
  - **B (Firewall):** Dùng để lọc và kiểm soát lưu lượng ra/vào mạng, thường không có đủ số lượng cổng cho nhiều thiết bị đầu cuối.
  - **D (Server):** Bản thân server là một thiết bị đầu cuối (end host), không phải thiết bị hạ tầng mạng để kết nối các PC khác.

### Câu 2 (Quiz Question 2) — *Có đáp án trong slide*

Bạn nhận được một tệp video từ iPhone của người bạn thông qua AirDrop. Trong giao dịch đó, chiếc iPhone của người bạn đóng vai trò gì?

- **A.** Server (Máy chủ) ✅
- **B.** Client (Máy khách)
- **C.** Mạng cục bộ (Local Area Network - LAN)

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Server)**. Theo định nghĩa trong bài, server là thiết bị cung cấp chức năng hoặc dịch vụ (ở đây là cung cấp tệp video) cho client.
- **Tại sao các đáp án khác sai:**
  - **B (Client):** Trong tình huống này, iPhone của *bạn* (bên nhận/truy cập dịch vụ) mới là client, còn iPhone của người bạn (bên gửi/cung cấp tệp) là server.
  - **C (LAN):** Một thiết bị đầu cuối như iPhone không thể tự đóng vai trò là một mạng LAN, mà chỉ là một phần nằm trong mạng LAN.

### Câu 3 (Quiz Question 3) — *Có đáp án trong slide*

Máy tính hoặc điện thoại thông minh của bạn đóng vai trò gì khi bạn đang xem video bài giảng (ví dụ trên YouTube)?

- **A.** Server (Máy chủ)
- **B.** Thiết bị đầu cuối (End host)
- **C.** Client (Máy khách) ✅

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Client)**. Thiết bị của bạn đang yêu cầu và nhận dịch vụ phát video từ các máy chủ của YouTube, nên nó đang hoạt động với vai trò **client**.
- **Tại sao các đáp án khác sai:**
  - **A (Server):** Thiết bị của bạn đang nhận dịch vụ chứ không phải cung cấp dịch vụ.
  - **B (End host):** Dù thiết bị của bạn đúng là một end host, thuật ngữ này chỉ là tên gọi chung (cả server và client đều là end host), không mô tả *chức năng/vai trò* cụ thể trong giao dịch.

### Câu 4 (Quiz Question 4) — *Có đáp án trong slide*

Công ty của bạn muốn mua thiết bị phần cứng mạng để kết nối các mạng riêng biệt của công ty lại với nhau. Loại thiết bị mạng nào là phù hợp nhất?

- **A.** Firewall (Tường lửa)
- **B.** Host (Máy trạm/nút mạng)
- **C.** LAN (Mạng cục bộ)
- **D.** Router (Bộ định tuyến) ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (Router)**. Router được thiết kế chuyên biệt để kết nối nhiều mạng khác nhau và định tuyến/chuyển tiếp lưu lượng giữa các mạng đó.
- **Tại sao các đáp án khác sai:**
  - **A (Firewall):** Dù firewall có thể nối nhiều mạng, mục đích chính của nó là giám sát và kiểm soát/lọc lưu lượng ra vào mạng.
  - **B (Host):** Thuật ngữ `host` dùng để chỉ bất kỳ nút mạng nào.
  - **C (LAN):** LAN là viết tắt của Local Area Network (mạng cục bộ), không phải là một thiết bị mạng.

### Câu 5 (Quiz Question 5) — *Có đáp án trong slide*

Công ty của bạn muốn nâng cấp tường lửa mạng cũ đã sử dụng nhiều năm lên một thiết bị cung cấp các tính năng lọc nâng cao hơn. Họ nên mua loại tường lửa nào?

- **A.** Host-based firewall (Tường lửa trên máy trạm)
- **B.** Next-level firewall
- **C.** Next-generation firewall (Tường lửa thế hệ mới - NGFW) ✅
- **D.** Top-layer firewall

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Next-generation firewall - NGFW)**. Tường lửa thế hệ mới kết hợp các tính năng của tường lửa truyền thống với những khả năng lọc và bảo mật nâng cao (như kiểm tra gói sâu, IPS, nhận diện ứng dụng...).
- **Tại sao các đáp án khác sai:**
  - **A (Host-based firewall):** Là phần mềm chạy trực tiếp trên từng thiết bị đầu cuối (như Windows Firewall trên PC), không phải thiết bị tường lửa mạng.
  - **B, D:** Đây không phải các loại tường lửa có thật.

---

## Day 2 - Giao diện mạng và Cáp kết nối (Interfaces and Cables)
> **Slide nguồn:** [Day+2+Slides+-+Interfaces+and+Cables.pdf](Day+2+Slides+-+Interfaces+and+Cables.pdf)

### Câu 6 (Quiz Question 1) — *Có đáp án trong slide*

Bạn nối hai router đời cũ với nhau bằng một sợi cáp UTP, nhưng dữ liệu không thể gửi và nhận thành công giữa chúng. Nguyên nhân có thể là gì?

- **A.** Chúng được nối bằng cáp thẳng (straight-through cable). ✅
- **B.** Chúng được nối bằng cáp chéo (crossover cable).
- **C.** Chúng đang hoạt động ở chế độ Auto MDI-X.

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**. Hai thiết bị cùng loại (như router–router) đều truyền dữ liệu trên chân (pin) `1, 2` và nhận trên chân `3, 6`. Trên các thiết bị đời cũ **không có tính năng Auto MDI-X**, nếu dùng cáp thẳng (straight-through) thì chân truyền nối vào chân truyền -> không giao tiếp được; bắt buộc phải dùng cáp chéo (crossover).
- **Tại sao các đáp án khác sai:**
  - **B:** Cáp chéo sẽ nối chân `1, 2` bên này sang chân `3, 6` bên kia nên giúp giải quyết vấn đề chứ không phải nguyên nhân lỗi.
  - **C:** Chế độ Auto MDI-X tự động nhận diện và đảo chân thu/phát nếu cần nên cũng giúp hai thiết bị giao tiếp bình thường.

### Câu 7 (Quiz Question 2) — *Có đáp án trong slide*

Công ty bạn muốn kết nối các switch đặt ở hai tòa nhà riêng biệt cách nhau khoảng 150 mét và muốn tối ưu chi phí thấp nhất có thể. Nên dùng loại cáp nào?

- **A.** Cáp xoắn đôi không bọc chống nhiễu (UTP)
- **B.** Cáp quang đơn mode (Single-mode fiber)
- **C.** Cáp quang đa mode (Multimode fiber) ✅

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Multimode fiber)**. Cáp quang đa mode hỗ trợ khoảng cách xa hơn 150 m (thường 300–550 m tùy chuẩn) và chi phí (cả cáp lẫn module quang SFP) rẻ hơn cáp quang đơn mode.
- **Tại sao các đáp án khác sai:**
  - **A (UTP):** Dù rẻ nhưng cáp đồng UTP chỉ hỗ trợ tối đa **100 mét**.
  - **B (Single-mode fiber):** Hỗ trợ khoảng cách rất xa (hàng km đến hàng chục km) nhưng chi phí đắt hơn multimode.

### Câu 8 (Quiz Question 3) — *Có đáp án trong slide*

Công ty bạn muốn kết nối hai văn phòng cách nhau khoảng 3 km và muốn tiết kiệm chi phí hết mức có thể. Nên dùng loại cáp nào?

- **A.** Cáp đồng UTP
- **B.** Cáp quang đơn mode (Single-mode fiber) ✅
- **C.** Cáp quang đa mode (Multimode fiber)

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Single-mode fiber)**. Khoảng cách 3 km vượt quá giới hạn của cả UTP (100 m) lẫn multimode fiber (thường tối đa khoảng vài trăm mét tới dưới 1–2 km tùy chuẩn cũ/mới). Do đó bắt buộc phải dùng cáp quang đơn mode dù giá cao hơn.
- **Tại sao A, C sai:** UTP và Multimode fiber không đáp ứng được cự ly 3 km.

### Câu 9 (Quiz Question 4) — *Có đáp án trong slide (kèm hình minh họa Auto-MDIX)*

Một switch có nhãn ghi phía trên các cổng mạng như sau:
"10/100/1000Base-T Ports (1 - 24) - Ports are Auto-MDIX"
Điều gì sẽ xảy ra nếu bạn nối switch này với một switch giống hệt nó bằng cáp thẳng (straight-through cable)?

![Hình minh họa Câu 9](images/day02_q4_automdix.png)

- **A.** Chúng sẽ hoạt động bình thường. ✅
- **B.** Chúng sẽ hoạt động với tốc độ bị giảm.
- **C.** Chúng sẽ không thể giao tiếp với nhau.

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**. Vì nhãn thiết bị cho biết các cổng đều hỗ trợ **Auto-MDIX**, hai switch sẽ tự động điều chỉnh cấu hình chân thu/phát cho khớp với đầu dây bên kia, nên hoạt động bình thường bất kể dùng cáp thẳng hay cáp chéo.
- **Tại sao B, C sai:** Khi không có Auto-MDIX và nối sai loại cáp thì kết nối sẽ không hoạt động chứ không phải chạy chậm đi; ở đây đã có Auto-MDIX nên hoạt động hoàn toàn bình thường.

### Câu 10 (Quiz Question 5) — *Có đáp án trong slide*

Công ty cần kết nối nhiều thiết bị đầu cuối (PC) tới một switch đặt trong tủ đấu dây trên cùng tầng văn phòng. Nên sử dụng loại cáp nào?

- **A.** Cáp đồng UTP ✅
- **B.** Cáp quang đơn mode (Single-mode fiber)
- **C.** Cáp quang đa mode (Multimode fiber)

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (UTP)**. Cáp đồng UTP chuẩn RJ45 là tiêu chuẩn phổ biến để nối các end host (PC, máy in...) tới switch trong cùng tầng (cự ly ngắn dưới 100 m). Card mạng (NIC) của PC thường chỉ có cổng RJ45 và switch cũng có rất nhiều cổng RJ45.
- **Tại sao B, C sai:** Đa số thiết bị đầu cuối không có cổng quang (SFP) và switch thường không có đủ cổng SFP cho nhiều máy trạm.

---

## Day 3 - Mô hình OSI & Bộ giao thức TCP/IP (OSI Model & TCP/IP Suite)
> **Slide nguồn:** [Day+3+Slides+-+OSI+Model+&+TCP-IP+Suite.pdf](Day+3+Slides+-+OSI+Model+&+TCP-IP+Suite.pdf)

### Câu 11 (Quiz Question 1) — *Có đáp án trong slide*

Dữ liệu HTTP được gửi từ máy chủ web YouTube và hiển thị trên trình duyệt web của bạn. Đây là ví dụ của khái niệm nào?

- **A.** Tương tác tầng liền kề (Adjacent-layer interaction)
- **B.** Tương tác đồng tầng (Same-layer interaction) ✅
- **C.** Đóng gói dữ liệu (Encapsulation)
- **D.** Giải đóng gói (De-encapsulation)

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Same-layer interaction)**. Cả máy chủ web YouTube và trình duyệt web trên máy bạn đều đang giao tiếp ở **cùng tầng 7 (Application Layer)** bằng giao thức HTTP. Đây là tương tác giữa cùng một tầng trên hai thiết bị khác nhau.
- **Tại sao các đáp án khác sai:**
  - **A (Adjacent-layer interaction):** Là sự tương tác giữa các tầng liền kề trên *cùng một thiết bị* (ví dụ tầng 7 chuyển dữ liệu xuống tầng 4/3/2).
  - **C, D (Encapsulation / De-encapsulation):** Là quá trình thêm/bóc các header và trailer khi đi qua các tầng, không phải tên gọi của mối tương tác trực tiếp giữa ứng dụng trên hai máy.

### Câu 12 (Quiz Question 2) — *Có đáp án trong slide*

Dữ liệu HTTP đã được đóng gói thêm 3 header riêng biệt và 1 trailer. Tên gọi phù hợp cho đơn vị dữ liệu (PDU) này là gì?

- **A.** Packet
- **B.** Segment
- **C.** Frame ✅
- **D.** Data

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Frame)**. Theo quá trình đóng gói:
  - Tầng 7–5: `Data` (chưa có header/trailer).
  - Tầng 4 (Transport): thêm 1 header (L4 header) -> `Segment`.
  - Tầng 3 (Network): thêm 1 header nữa (L3 header, tổng 2 header) -> `Packet`.
  - Tầng 2 (Data Link): thêm L2 header và **L2 trailer (FCS)** -> tổng cộng **3 header và 1 trailer** -> gọi là **Frame**.

### Câu 13 (Quiz Question 3) — *Có đáp án trong slide*

Những tầng nào của mô hình OSI liên quan trực tiếp và nhiều nhất tới công việc của một kỹ sư mạng (network engineer)?

- **A.** Transport – Network – Data Link – Physical ✅
- **B.** Transport – Network – Data Link
- **C.** Chỉ tầng Network
- **D.** Application – Presentation – Session

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**. Bốn tầng thấp (**Physical, Data Link, Network, Transport** — tầng 1 đến 4) đều liên quan trực tiếp đến hạ tầng mạng (cáp, switch, VLAN, STP, định tuyến IP, TCP/UDP ports, firewall...).
- **Tại sao B, C, D sai:** B thiếu tầng Physical (cáp, tín hiệu); C thiếu các tầng khác; D là 3 tầng trên chủ yếu liên quan đến lập trình viên phát triển ứng dụng.

### Câu 14 (Quiz Question 4) — *Có đáp án trong slide*

Tầng Link (Liên kết) trong mô hình TCP/IP tương đương với tầng hoặc các tầng nào của mô hình OSI?

- **A.** Transport – Network
- **B.** Network – Data Link
- **C.** Data Link
- **D.** Data Link – Physical ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (Data Link – Physical)**. Trong mô hình TCP/IP 4 tầng (Application, Transport, Internet, Link), tầng **Link** gộp chức năng của cả hai tầng **Data Link (tầng 2)** và **Physical (tầng 1)** trong mô hình OSI.
- **Ghi nhớ tương ứng:** OSI (Application + Presentation + Session) = TCP/IP Application; OSI Transport = TCP/IP Transport; OSI Network = TCP/IP Internet; OSI (Data Link + Physical) = TCP/IP Link.

### Câu 15 (Quiz Question 5) — *Có đáp án trong slide*

Tầng nào trong mô hình OSI cung cấp giao tiếp đầu-cuối giữa máy chủ với máy chủ (host-to-host communications)?

- **A.** Application
- **B.** Network
- **C.** Transport ✅
- **D.** Data Link

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Transport)**. Trong tài liệu môn học (theo giáo trình Cisco/OSI): tầng **Transport** cung cấp giao tiếp end-to-end (host-to-host) với độ tin cậy, phân mảnh/ghép đoạn; tầng Application cung cấp giao tiếp tiến trình-tới-tiến trình (process-to-process); tầng Network và Data Link thực hiện chuyển tiếp theo từng chặng/mạng con.

---

## Day 4 - Làm quen giao diện dòng lệnh Cisco IOS CLI (Intro to the CLI)
> **Slide nguồn:** [Day+4+Slides+-+Intro+to+the+CLI.pdf](Day+4+Slides+-+Intro+to+the+CLI.pdf)

### Câu 16 (Quiz Question 1) — *Có đáp án trong slide*

Loại cáp nào được sử dụng để kết nối tới thiết bị Cisco thông qua cổng console RJ45?

- **A.** Cáp đảo (Rollover cable) ✅
- **B.** Cáp chéo (Crossover cable)
- **C.** Cáp USB (USB cable)

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Rollover cable)**. Cáp rollover (cáp console truyền thống của Cisco, thường có đầu nối DB-9 hoặc USB-to-RJ45) dùng để kết nối vào cổng **RJ45 console**.
- **Tại sao B, C sai:** Cáp chéo dùng cho kết nối Ethernet truyền dữ liệu chứ không dùng cho console; cổng USB console (mini/micro-USB) là một cổng riêng biệt tách rời cổng RJ45 console.

### Câu 17 (Quiz Question 2) — *Có đáp án trong slide*

Bạn gõ lệnh `enable` để vào chế độ Privileged EXEC trên router Cisco, nhưng mật khẩu bạn nhập không được chấp nhận. Nguyên nhân có thể là gì?

- **A.** Lệnh `service password-encryption` đang được bật.
- **B.** Lệnh `service password-encryption` đang bị tắt.
- **C.** Phím Caps Lock đang bật. ✅

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Caps Lock is on)**. Mật khẩu trong Cisco IOS có **phân biệt chữ hoa và chữ thường (case-sensitive)**, nên nếu Caps Lock vô tình bật, mật khẩu nhập vào sẽ bị sai.
- **Tại sao A, B sai:** `service password-encryption` chỉ làm thay đổi cách mật khẩu *hiển thị* trong file cấu hình (`running-config`/`startup-config`) để tránh nhìn trộm trực tiếp, hoàn toàn không thay đổi mật khẩu bạn cần gõ khi đăng nhập.

### Câu 18 (Quiz Question 3) — *Có đáp án trong slide*

Phương pháp nào bảo mật nhất để bảo vệ quyền truy cập vào chế độ Privileged EXEC?

- **A.** Sử dụng lệnh `enable secret` ✅
- **B.** Sử dụng lệnh `enable password`
- **C.** Sử dụng lệnh `enable password` kết hợp với `service password-encryption`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`enable secret`)**. Lệnh `enable secret` tự động băm mật khẩu (sử dụng MD5 — mã hóa type 5, bảo mật hơn nhiều).
- **Tại sao B, C sai:** `enable password` lưu mật khẩu dạng văn bản thuần (clear text); ngay cả khi bật `service password-encryption` thì thuật toán mã hóa type 7 cũng rất yếu và dễ bị giải mã ngược tức thì.

### Câu 19 (Quiz Question 4) — *Chưa có đáp án trong slide (đã giải)*

Nếu cả hai lệnh `enable password` và `enable secret` đều được cấu hình trên thiết bị, điều gì sẽ xảy ra khi bạn dùng lệnh `enable` để vào chế độ Privileged EXEC?

- **A.** Bạn phải nhập mật khẩu `enable password`, rồi nhập tiếp `enable secret`.
- **B.** Bạn chỉ cần nhập mật khẩu của `enable password`.
- **C.** Bạn chỉ cần nhập mật khẩu của `enable secret`. ✅

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C**. Khi cả `enable secret` và `enable password` cùng được cấu hình, Cisco IOS luôn ưu tiên và **chỉ sử dụng `enable secret`** (vì an toàn hơn); `enable password` sẽ bị bỏ qua.

### Câu 20 (Quiz Question 5) — *Chưa có đáp án trong slide (đã giải)*

Bạn nhập lệnh viết tắt `conf t` để vào chế độ cấu hình toàn cục (Global Configuration mode). Dạng đầy đủ của lệnh này là gì?

- **A.** `configuration time`
- **B.** `configure terminal` ✅
- **C.** `configuration terminal`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`configure terminal`)**. Trong Cisco IOS CLI (tại chế độ Privileged EXEC `#`), `conf t` là viết tắt của lệnh `configure terminal` dùng để chuyển từ dấu nhắc `Router#` sang `Router(config)#`.

---

## Day 5 - Chuyển mạch Ethernet LAN (Phần 1)
> **Slide nguồn:** [Day+5+Slides+-+Ethernet+LAN+Switching+(Part+1).pdf](Day+5+Slides+-+Ethernet+LAN+Switching+(Part+1).pdf)

### Câu 21 (Quiz Question 1) — *Có đáp án trong slide*

Trường nào trong khung Ethernet (Ethernet frame) giúp đồng bộ hóa xung nhịp đồng hồ (clock synchronization) cho thiết bị nhận?

- **A.** Preamble ✅
- **B.** SFD (Start Frame Delimiter)
- **C.** Type
- **D.** FCS (Frame Check Sequence)

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Preamble)**. Preamble dài 7 byte gồm chuỗi bit xen kẽ `10101010`, giúp card mạng bên nhận đồng bộ xung nhịp đồng hồ trước khi đọc nội dung frame.
- **Tại sao các đáp án khác sai:**
  - **B (SFD):** 1 byte (`10101011`) đánh dấu kết thúc Preamble và bắt đầu phần địa chỉ MAC đích.
  - **C (Type):** Chỉ ra loại giao thức tầng trên được đóng gói bên trong (ví dụ IPv4 `0x0800`, IPv6 `0x86DD`).
  - **D (FCS):** Dài 4 byte ở cuối frame, dùng thuật toán CRC để phát hiện lỗi truyền dẫn.

### Câu 22 (Quiz Question 2) — *Chưa có đáp án trong slide (đã giải)*

Địa chỉ vật lý (địa chỉ MAC) của một thiết bị mạng có độ dài bao nhiêu?

- **A.** 32 byte
- **B.** 32 bit
- **C.** 48 byte
- **D.** 48 bit ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (48 bit)**. Một địa chỉ MAC dài **48 bit (tức 6 byte)**, thường được viết dưới dạng 12 ký tự hệ thập lục phân (hex), ví dụ `E8BA.7011.2874`. (Lưu ý: 32 bit là độ dài của địa chỉ IPv4, dễ gây nhầm lẫn).

### Câu 23 (Quiz Question 3) — *Có gợi ý giải thích trong slide*

Phần OUI (Organizationally Unique Identifier) của địa chỉ MAC `E8BA.7011.2874` là gì?

- **A.** `E8BA`
- **B.** `E8BA.70` ✅
- **C.** `7011`
- **D.** `E8BA.7011`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`E8BA.70`)**. OUI là **nửa đầu (24 bit = 3 byte = 6 ký tự hex đầu tiên)** của địa chỉ MAC, dùng để định danh nhà sản xuất thiết bị. Trong `E8BA.7011.2874`, 6 ký tự hex đầu tiên là `E8BA.70` (tương ứng 3 byte `E8`, `BA`, `70`). Nửa sau `11.2874` là số định danh riêng do hãng cấp.

### Câu 24 (Quiz Question 4) — *Có đáp án trong slide*

Switch sử dụng trường nào trong khung Ethernet để học và điền vào bảng địa chỉ MAC (MAC address table)?

- **A.** Preamble
- **B.** Length
- **C.** Source MAC Address (Địa chỉ MAC nguồn) ✅
- **D.** Destination MAC Address (Địa chỉ MAC đích)

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Source MAC Address)**. Khi nhận một frame trên một cổng, switch đọc **địa chỉ MAC nguồn** của frame đó rồi ghi nhận ánh xạ `MAC nguồn <-> Cổng vừa nhận` vào bảng MAC.
- **Tại sao các đáp án khác sai:** Destination MAC được dùng để tra cứu xem cần chuyển tiếp frame ra cổng nào, còn Preamble và Length không dùng để học địa chỉ MAC.

### Câu 25 (Quiz Question 5) — *Có đáp án trong slide*

Loại frame nào sẽ bị switch đẩy tràn (flood) ra tất cả các cổng ngoại trừ cổng đã nhận vào?

- **A.** Unknown unicast (Unicast chưa biết đích) ✅
- **B.** Known unicast (Unicast đã biết đích)
- **C.** Allcast

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Unknown unicast)**. Khi frame gửi đến một máy đích cụ thể (unicast) nhưng switch chưa có mục địa chỉ MAC đích đó trong bảng MAC, switch buộc phải flood frame ra tất cả các cổng khác (cùng VLAN) trừ cổng nhận vào.
- **Tại sao B, C sai:** Known unicast đã có sẵn đường ra trong bảng MAC nên chỉ gửi ra đúng 1 cổng; `Allcast` không tồn tại.

---

## Day 6 - Chuyển mạch Ethernet LAN (Phần 2)
> **Slide nguồn:** [Day+6+Slides+-+Ethernet+LAN+Switching+(Part+2).pdf](Day+6+Slides+-+Ethernet+LAN+Switching+(Part+2).pdf)

### Câu 26 (Quiz Question 1) — *Có giải thích trong slide*

Bạn gửi một gói tin `ping` kích thước 36 byte tới một máy tính khác và bắt gói tin (packet capture) để phân tích. Bạn thấy một chuỗi dài các byte `00000000` ở cuối phần payload của khung Ethernet. Làm thế nào giải thích các byte số 0 này?

- **A.** Các gói tin ping bản chất là một chuỗi số 0.
- **B.** Chúng là các byte đệm (padding bytes). ✅
- **C.** Chúng là trường Ethernet FCS.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Padding bytes)**. Kích thước phần tải (payload/data) tối thiểu của một khung Ethernet là **46 byte** (tổng khung tối thiểu 64 byte tính cả 14 byte header + 4 byte FCS, chưa tính Preamble/SFD). Vì gói ping chỉ có 36 byte, Ethernet phải chèn thêm 10 byte đệm (`0x00`) vào cuối payload cho đủ tối thiểu 46 byte.

### Câu 27 (Quiz Question 2) — *Có đáp án trong slide*

Thông điệp nào dưới đây được gửi quảng bá (broadcast) tới tất cả các máy trạm (host) trong mạng cục bộ?

- **A.** ARP request (Yêu cầu ARP) ✅
- **B.** ARP reply (Phản hồi ARP)
- **C.** ICMP echo request
- **D.** ICMP echo reply

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (ARP request)**. ARP Request được dùng để hỏi địa chỉ MAC tương ứng với một địa chỉ IP; vì chưa biết MAC đích nên phải gửi **broadcast** (`FFFF.FFFF.FFFF`) tới toàn bộ mạng cục bộ.
- **Tại sao B, C, D sai:** ARP Reply, ICMP Echo Request và ICMP Echo Reply đều là thông điệp **unicast** gửi tới một địa chỉ đích cụ thể.

### Câu 28 (Quiz Question 3) — *Có đáp án trong slide*

Những cột/trường nào xuất hiện trong kết quả lệnh `show mac address-table` trên switch Cisco?

- **A.** MAC Address, Ports
- **B.** VLAN, MAC Address, Ports
- **C.** VLAN, MAC Address, Type, Ports ✅
- **D.** Internet Address, Physical Address, Type

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (VLAN, MAC Address, Type, Ports)**. Đây là 4 cột chuẩn trong đầu ra của lệnh `show mac address-table` trên switch Cisco IOS (ví dụ `1`, `0050.7966.6800`, `DYNAMIC`, `Gi0/1`). Còn `Internet Address, Physical Address, Type` là các cột của lệnh `arp -a` trên Windows.

### Câu 29 (Quiz Question 4) — *Có đáp án trong slide*

Switch sẽ đẩy tràn (flood) những loại khung (frame) nào ra tất cả các cổng ngoại trừ cổng đã nhận frame đó?

- **A.** Broadcast, unknown unicast ✅
- **B.** Broadcast, known unicast
- **C.** Known unicast, unknown unicast
- **D.** Broadcast, unknown unicast, known unicast

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Broadcast, unknown unicast)**. Frame **Broadcast** (MAC đích `FFFF.FFFF.FFFF`) luôn phải gửi tới mọi thiết bị trong LAN, còn frame **Unknown unicast** chưa có trong bảng MAC nên switch cũng phải flood ra tất cả các cổng khác.
- **Tại sao B, C, D sai:** Frame **Known unicast** đã có mục tương ứng trong bảng MAC nên switch chỉ chuyển tiếp ra đúng 1 cổng duy nhất.

### Câu 30 (Quiz Question 5) — *Có hình minh họa CLI trong slide*

Lệnh nào được dùng trên switch Cisco để xóa tất cả các địa chỉ MAC động (dynamic) trên một cổng cụ thể khỏi bảng địa chỉ MAC?

- **A.** `clear mac address-table interface interface-id`
- **B.** `clear mac-address-table dynamic interface interface-id`
- **C.** `clear mac-address table dynamic interface interface-id`
- **D.** `clear mac address-table dynamic interface interface-id` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`clear mac address-table dynamic interface interface-id`)**. Ảnh chụp màn hình CLI ngay dưới câu hỏi trong slide cho thấy rõ cú pháp chính xác là `SW1#clear mac address-table dynamic interface Gi0/0` (chú ý giữa `mac` và `address-table` là **dấu cách**, không có dấu gạch nối như ở phương án B/C, và phải có từ khóa `dynamic`).

---

## Day 7 - Địa chỉ IPv4 (Phần 1: Đổi hệ Nhị phân ↔ Thập phân)
> **Slide nguồn:** [Day+7+Slides+-+IPv4+Addressing+(Part+1).pdf](Day+7+Slides+-+IPv4+Addressing+(Part+1).pdf)

### Câu 31 (Quiz Question 1) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng nhị phân sau sang dạng thập phân chấm (dotted decimal):
`00111111 00111000 11100111 00010011`

- **A.** `63.56.231.19` ✅
- **B.** `63.52.227.19`
- **C.** `61.56.231.21`
- **D.** `127.56.231.19`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`63.56.231.19`)**
- **Chi tiết từng octet** (theo trọng số `128, 64, 32, 16, 8, 4, 2, 1`):
  - Octet 1: `00111111` = `32 + 16 + 8 + 4 + 2 + 1` = **63**
  - Octet 2: `00111000` = `32 + 16 + 8` = **56**
  - Octet 3: `11100111` = `128 + 64 + 32 + 4 + 2 + 1` = **231**
  - Octet 4: `00010011` = `16 + 2 + 1` = **19**

### Câu 32 (Quiz Question 2) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng nhị phân sau sang dạng thập phân chấm (dotted decimal):
`11110011 01111111 01100010 00000001`

- **A.** `241.127.98.1`
- **B.** `243.127.98.1` ✅
- **C.** `243.126.96.1`
- **D.** `243.127.102.2`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`243.127.98.1`)**
- **Chi tiết từng octet:**
  - `11110011` = `128 + 64 + 32 + 16 + 2 + 1` = **243**
  - `01111111` = `64 + 32 + 16 + 8 + 4 + 2 + 1` = **127**
  - `01100010` = `64 + 32 + 2` = **98**
  - `00000001` = **1**

### Câu 33 (Quiz Question 3) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng nhị phân sau sang dạng thập phân chấm (dotted decimal):
`01101111 00000110 01011001 11000111`

- **A.** `111.6.91.199`
- **B.** `107.6.89.199`
- **C.** `111.6.89.199` ✅
- **D.** `111.12.89.195`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`111.6.89.199`)**
- **Chi tiết từng octet:**
  - `01101111` = `64 + 32 + 8 + 4 + 2 + 1` = **111**
  - `00000110` = `4 + 2` = **6**
  - `01011001` = `64 + 16 + 8 + 1` = **89**
  - `11000111` = `128 + 64 + 4 + 2 + 1` = **199**

### Câu 34 (Quiz Question 4) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng nhị phân sau sang dạng thập phân chấm (dotted decimal):
`11001111 11000110 00101111 01001100`

- **A.** `207.196.47.76`
- **B.** `207.198.45.76`
- **C.** `205.198.47.74`
- **D.** `207.198.47.76` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`207.198.47.76`)**
- **Chi tiết từng octet:**
  - `11001111` = `128 + 64 + 8 + 4 + 2 + 1` = **207**
  - `11000110` = `128 + 64 + 4 + 2` = **198**
  - `00101111` = `32 + 8 + 4 + 2 + 1` = **47**
  - `01001100` = `64 + 8 + 4` = **76**

### Câu 35 (Quiz Question 5) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng nhị phân sau sang dạng thập phân chấm (dotted decimal):
`01100100 11001001 00100001 11111101`

- **A.** `100.201.33.253` ✅
- **B.** `100.201.35.253`
- **C.** `100.197.33.251`
- **D.** `104.201.33.253`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`100.201.33.253`)**
- **Chi tiết từng octet:**
  - `01100100` = `64 + 32 + 4` = **100**
  - `11001001` = `128 + 64 + 8 + 1` = **201**
  - `00100001` = `32 + 1` = **33**
  - `11111101` = `255 - 2` = **253**

### Câu 36 (Quiz Question 6) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng thập phân sau sang dạng nhị phân:
`88.46.90.91`

- **A.** `01011000 00101110 01011010 01011011` ✅
- **B.** `01011000 00101100 01011010 01011011`
- **C.** `01010100 00101110 01011110 01011011`
- **D.** `01011000 00101110 01011011 01011010`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`01011000 00101110 01011010 01011011`)**
- **Chi tiết từng octet:**
  - `88` = `64 + 16 + 8` = `01011000`
  - `46` = `32 + 8 + 4 + 2` = `00101110`
  - `90` = `64 + 16 + 8 + 2` = `01011010`
  - `91` = `64 + 16 + 8 + 2 + 1` = `01011011`

### Câu 37 (Quiz Question 7) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng thập phân sau sang dạng nhị phân:
`221.234.246.163`

- **A.** `11011101 11101000 11110110 10100011`
- **B.** `11011101 11101010 11110110 10100011` ✅
- **C.** `11011011 11101010 11110110 10100011`
- **D.** `11011101 11101010 11110100 10100111`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`11011101 11101010 11110110 10100011`)**
- **Chi tiết từng octet:**
  - `221` = `128 + 64 + 16 + 8 + 4 + 1` = `11011101`
  - `234` = `128 + 64 + 32 + 8 + 2` = `11101010`
  - `246` = `128 + 64 + 32 + 16 + 4 + 2` = `11110110`
  - `163` = `128 + 32 + 2 + 1` = `10100011`

### Câu 38 (Quiz Question 8) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng thập phân sau sang dạng nhị phân:
`3.41.143.222`

- **A.** `00000011 00101011 10001111 11011110`
- **B.** `00000011 00101001 10001111 11011100`
- **C.** `00000011 00101001 10001111 11011110` ✅
- **D.** `00000011 00101001 10011111 11011110`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`00000011 00101001 10001111 11011110`)**
- **Chi tiết từng octet:**
  - `3` = `2 + 1` = `00000011`
  - `41` = `32 + 8 + 1` = `00101001`
  - `143` = `128 + 8 + 4 + 2 + 1` = `10001111`
  - `222` = `128 + 64 + 16 + 8 + 4 + 2` = `11011110`

### Câu 39 (Quiz Question 9) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng thập phân sau sang dạng nhị phân:
`10.200.231.91`

- **A.** `00001010 11001000 11100111 01011001`
- **B.** `00001010 11001000 11100101 01011011`
- **C.** `00001010 11000100 11100111 01011011`
- **D.** `00001010 11001000 11100111 01011011` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`00001010 11001000 11100111 01011011`)**
- **Chi tiết từng octet:**
  - `10` = `8 + 2` = `00001010`
  - `200` = `128 + 64 + 8` = `11001000`
  - `231` = `128 + 64 + 32 + 4 + 2 + 1` = `11100111`
  - `91` = `64 + 16 + 8 + 2 + 1` = `01011011`

### Câu 40 (Quiz Question 10) — *Chuyển đổi từ bài tập có đáp án trong slide*

Chuyển đổi địa chỉ IPv4 dạng thập phân sau sang dạng nhị phân:
`248.87.255.152`

- **A.** `11111000 01010111 11111111 10011000` ✅
- **B.** `11111000 01010101 11111111 10011000`
- **C.** `11110000 01010111 11111111 10011000`
- **D.** `11111000 01010111 11111111 10010100`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`11111000 01010111 11111111 10011000`)**
- **Chi tiết từng octet:**
  - `248` = `128 + 64 + 32 + 16 + 8` = `11111000`
  - `87` = `64 + 16 + 4 + 2 + 1` = `01010111`
  - `255` = `11111111`
  - `152` = `128 + 16 + 8` = `10011000`

---

## Day 8 - Địa chỉ IPv4 (Phần 2: Lớp mạng, Broadcast, Host khả dụng)
> **Slide nguồn:** [Day+8+Slides+-+IPv4+Addressing+(Part+2).pdf](Day+8+Slides+-+IPv4+Addressing+(Part+2).pdf)

### Câu 41 (Quiz Question 1) — *Chuyển đổi từ bài tập có đáp án trong slide*

PC1 có địa chỉ IP là `43.109.23.12/8`. Hãy xác định: Địa chỉ mạng, số host tối đa, địa chỉ broadcast, địa chỉ khả dụng đầu tiên và cuối cùng của mạng này.

- **A.** Mạng: `43.0.0.0` | Host tối đa: `16,777,216` | Broadcast: `43.255.255.255` | Đầu: `43.0.0.1` | Cuối: `43.255.255.254`
- **B.** Mạng: `43.0.0.0` | Host tối đa: `16,777,214` | Broadcast: `43.255.255.255` | Đầu: `43.0.0.1` | Cuối: `43.255.255.254` ✅
- **C.** Mạng: `43.109.0.0` | Host tối đa: `65,534` | Broadcast: `43.109.255.255` | Đầu: `43.109.0.1` | Cuối: `43.109.255.254`
- **D.** Mạng: `43.0.0.0` | Host tối đa: `16,777,214` | Broadcast: `43.255.255.254` | Đầu: `43.0.0.1` | Cuối: `43.255.255.253`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B**
- Prefix `/8` (lớp A): giữ nguyên 8 bit đầu (`43`), 24 bit sau là phần host.
  - **Địa chỉ mạng** (24 bit host = 0): `43.0.0.0`
  - **Số host khả dụng tối đa:** $2^{24} - 2 = 16,777,216 - 2 = 16,777,214$
  - **Địa chỉ broadcast** (24 bit host = 1): `43.255.255.255`
  - **Địa chỉ khả dụng đầu tiên:** `43.0.0.1`
  - **Địa chỉ khả dụng cuối cùng:** `43.255.255.254`

### Câu 42 (Quiz Question 2) — *Chuyển đổi từ bài tập có đáp án trong slide*

PC4 có địa chỉ IP là `129.221.23.13/16`. Hãy xác định: Địa chỉ mạng, số host tối đa, địa chỉ broadcast, địa chỉ khả dụng đầu tiên và cuối cùng của mạng này.

- **A.** Mạng: `129.221.0.0` | Host tối đa: `65,534` | Broadcast: `129.221.255.255` | Đầu: `129.221.0.1` | Cuối: `129.221.255.254` ✅
- **B.** Mạng: `129.221.0.0` | Host tối đa: `65,536` | Broadcast: `129.221.255.255` | Đầu: `129.221.0.1` | Cuối: `129.221.255.254`
- **C.** Mạng: `129.221.23.0` | Host tối đa: `254` | Broadcast: `129.221.23.255` | Đầu: `129.221.23.1` | Cuối: `129.221.23.254`
- **D.** Mạng: `129.0.0.0` | Host tối đa: `16,777,214` | Broadcast: `129.255.255.255` | Đầu: `129.0.0.1` | Cuối: `129.255.255.254`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**
- Prefix `/16` (lớp B): giữ nguyên 16 bit đầu (`129.221`), 16 bit sau là phần host.
  - **Địa chỉ mạng:** `129.221.0.0`
  - **Số host khả dụng tối đa:** $2^{16} - 2 = 65,536 - 2 = 65,534$
  - **Địa chỉ broadcast:** `129.221.255.255`
  - **Đầu / Cuối:** `129.221.0.1` / `129.221.255.254`

### Câu 43 (Quiz Question 3) — *Chuyển đổi từ bài tập có đáp án trong slide*

PC8 có địa chỉ IP là `209.211.3.22/24`. Hãy xác định: Địa chỉ mạng, số host tối đa, địa chỉ broadcast, địa chỉ khả dụng đầu tiên và cuối cùng của mạng này.

- **A.** Mạng: `209.211.3.0` | Host tối đa: `256` | Broadcast: `209.211.3.255` | Đầu: `209.211.3.1` | Cuối: `209.211.3.254`
- **B.** Mạng: `209.211.0.0` | Host tối đa: `65,534` | Broadcast: `209.211.255.255` | Đầu: `209.211.0.1` | Cuối: `209.211.255.254`
- **C.** Mạng: `209.211.3.0` | Host tối đa: `254` | Broadcast: `209.211.3.255` | Đầu: `209.211.3.1` | Cuối: `209.211.3.254` ✅
- **D.** Mạng: `209.211.3.0` | Host tối đa: `254` | Broadcast: `209.211.3.255` | Đầu: `209.211.3.0` | Cuối: `209.211.3.255`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C**
- Prefix `/24` (lớp C): 24 bit đầu là phần mạng (`209.211.3`), 8 bit cuối là phần host.
  - **Địa chỉ mạng:** `209.211.3.0`
  - **Số host khả dụng tối đa:** $2^{8} - 2 = 254$
  - **Địa chỉ broadcast:** `209.211.3.255`
  - **Đầu / Cuối:** `209.211.3.1` / `209.211.3.254`

### Câu 44 (Quiz Question 4) — *Chuyển đổi từ bài tập có đáp án trong slide*

PC5 có địa chỉ IP là `2.71.209.233/8`. Hãy xác định: Địa chỉ mạng, số host tối đa, địa chỉ broadcast, địa chỉ khả dụng đầu tiên và cuối cùng của mạng này.

- **A.** Mạng: `2.71.0.0` | Host tối đa: `65,534` | Broadcast: `2.71.255.255` | Đầu: `2.71.0.1` | Cuối: `2.71.255.254`
- **B.** Mạng: `2.0.0.0` | Host tối đa: `16,777,214` | Broadcast: `2.255.255.255` | Đầu: `2.0.0.0` | Cuối: `2.255.255.255`
- **C.** Mạng: `2.0.0.0` | Host tối đa: `16,777,216` | Broadcast: `2.255.255.255` | Đầu: `2.0.0.1` | Cuối: `2.255.255.254`
- **D.** Mạng: `2.0.0.0` | Host tối đa: `16,777,214` | Broadcast: `2.255.255.255` | Đầu: `2.0.0.1` | Cuối: `2.255.255.254` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D**
- Prefix `/8` (lớp A): giữ nguyên 8 bit đầu (`2`), 24 bit sau là phần host.
  - **Địa chỉ mạng:** `2.0.0.0`
  - **Số host khả dụng tối đa:** $2^{24} - 2 = 16,777,214$
  - **Địa chỉ broadcast:** `2.255.255.255`
  - **Đầu / Cuối:** `2.0.0.1` / `2.255.255.254`

### Câu 45 (Quiz Question 5) — *Chuyển đổi từ bài tập có đáp án trong slide*

PC6 có địa chỉ IP là `155.200.201.141/16`. Hãy xác định: Địa chỉ mạng, số host tối đa, địa chỉ broadcast, địa chỉ khả dụng đầu tiên và cuối cùng của mạng này.

- **A.** Mạng: `155.200.201.0` | Host tối đa: `254` | Broadcast: `155.200.201.255` | Đầu: `155.200.201.1` | Cuối: `155.200.201.254`
- **B.** Mạng: `155.200.0.0` | Host tối đa: `65,534` | Broadcast: `155.200.255.255` | Đầu: `155.200.0.1` | Cuối: `155.200.255.254` ✅
- **C.** Mạng: `155.200.0.0` | Host tối đa: `65,532` | Broadcast: `155.200.255.255` | Đầu: `155.200.0.2` | Cuối: `155.200.255.254`
- **D.** Mạng: `155.200.0.0` | Host tối đa: `65,534` | Broadcast: `155.200.255.254` | Đầu: `155.200.0.1` | Cuối: `155.200.255.253`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B**
- Prefix `/16` (lớp B): giữ nguyên 16 bit đầu (`155.200`), 16 bit sau là phần host.
  - **Địa chỉ mạng:** `155.200.0.0`
  - **Số host khả dụng tối đa:** $2^{16} - 2 = 65,534$
  - **Địa chỉ broadcast:** `155.200.255.255`
  - **Đầu / Cuối:** `155.200.0.1` / `155.200.255.254`

---

## Day 9 - Cổng giao tiếp Switch (Switch Interfaces)
> **Slide nguồn:** [Day+9+Slides+-+Switch+Interfaces.pdf](Day+9+Slides+-+Switch+Interfaces.pdf)

### Câu 46 (Quiz Question 1) — *Chưa có đáp án trong slide (đã giải)*

Có sự không khớp chế độ song công (duplex mismatch) giữa cổng `F0/1` của SW1 và cổng `F0/1` của SW2 nối với nhau, và tính năng tự động đàm phán (autonegotiation) bị tắt. Kết quả sẽ là gì?

- **A.** Hiệu năng mạng được cải thiện
- **B.** Sẽ xảy ra xung đột (collisions) ✅
- **C.** SW1 sẽ cảm nhận thiết lập duplex của SW2 và tự chỉnh cho khớp

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Collisions will occur)**. Khi một đầu chạy **Full-Duplex** (vừa truyền vừa nhận đồng thời, không nghe đường truyền trước) còn đầu kia chạy **Half-Duplex** (chỉ truyền hoặc nhận tại một thời điểm, dùng CSMA/CD), phía Half-Duplex sẽ liên tục phát hiện xung đột (collisions / late collisions) và làm suy giảm nghiêm trọng hiệu năng mạng.

### Câu 47 (Quiz Question 2) — *Chưa có đáp án trong slide (đã giải)*

Cơ chế nào được sử dụng trên các cổng bán song công (half-duplex) để phát hiện và tránh xung đột?

- **A.** CSMA/CD ✅
- **B.** CSMA/CA
- **C.** Autonegotiation
- **D.** Duplex Auto

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (CSMA/CD)**. Ethernet bán song công dùng **CSMA/CD** (*Carrier Sense Multiple Access with Collision Detection* — lắng nghe đường truyền, phát hiện xung đột, gửi tín hiệu jam và chờ ngẫu nhiên trước khi gửi lại).
- **Lưu ý phân biệt:** **CSMA/CA** (*Collision Avoidance*) dùng trong mạng Wi-Fi (802.11), không phải Ethernet có dây.

### Câu 48 (Quiz Question 3) — *Có đáp án trong slide*

Lệnh nào hiển thị các bộ đếm lỗi (errors counters) khác nhau được phát hiện trên một cổng giao tiếp?

- **A.** `show interfaces` ✅
- **B.** `show ip interface brief`
- **C.** `show interfaces status`
- **D.** `show interfaces errors`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`show interfaces`)**. Lệnh `show interfaces` (hoặc `show interfaces <tên cổng>`) hiển thị thống kê chi tiết về lưu lượng và các bộ đếm lỗi như `runts`, `giants`, `CRC`, `input errors`, `collisions`...
- **Tại sao B, C, D sai:** `show ip interface brief` chỉ tóm tắt IP và trạng thái Up/Down; `show interfaces status` tóm tắt VLAN, duplex, speed, type; `show interfaces errors` không phải là lệnh hợp lệ trong bài học.

### Câu 49 (Quiz Question 4) — *Chưa có đáp án trong slide (đã giải)*

Những mục nào sau đây là ví dụ về các lỗi có thể xảy ra và được thống kê trên một cổng mạng?

- **A.** Runts, Giants, Broadcasts
- **B.** Shorts, Longs, Oversizes
- **C.** Packets, Bytes, Inputs, Outputs
- **D.** Runts, Giants, CRC ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (Runts, Giants, CRC)**.
  - **Runts:** Frame có kích thước nhỏ hơn mức tối thiểu 64 byte.
  - **Giants:** Frame vượt quá kích thước tối đa cho phép (thường > 1518 byte với Ethernet chuẩn).
  - **CRC:** Frame bị hỏng dữ liệu trong quá trình truyền (lỗi kiểm tra FCS/CRC).
- **Tại sao A, B, C sai:** `Broadcasts`, `Packets`, `Bytes`, `Inputs`, `Outputs` là bộ đếm lưu lượng bình thường chứ không phải lỗi; `Shorts`, `Longs` không phải tên bộ đếm chuẩn Cisco.

### Câu 50 (Quiz Question 5) — *Chưa có đáp án trong slide (đã giải)*

SW1 đang cố tự động đàm phán (autonegotiate) tốc độ cổng với SW2, nhưng autonegotiation trên cổng của SW2 đã bị tắt. Cổng của SW2 được cấu hình cứng là tốc độ 100 Mbps và Full Duplex. Giả sử SW1 cảm nhận được tốc độ, SW1 sẽ sử dụng thiết lập tốc độ và duplex nào?

- **A.** Speed: 100 Mbps, Duplex: Full
- **B.** Speed: 100 Mbps, Duplex: Half ✅
- **C.** Speed: 10 Mbps, Duplex: Full
- **D.** Speed: 10 Mbps, Duplex: Half

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Speed: 100 Mbps, Duplex: Half)**. Theo quy tắc dự phòng (fallback) của chuẩn Ethernet/Cisco khi bên kia tắt autonegotiation:
  - **Tốc độ (Speed):** SW1 cảm nhận được tín hiệu 100 Mbps nên đặt là **100 Mbps** (nếu không cảm nhận được thì rơi về tốc độ chậm nhất là 10 Mbps).
  - **Song công (Duplex):** Nếu tốc độ là **10 hoặc 100 Mbps**, thiết bị chạy autonegotiation mặc định chọn **Half Duplex** (chỉ khi ≥ 1000 Mbps mới chọn Full Duplex). Điều này gây ra **duplex mismatch** vì SW2 đang cấu hình cứng Full Duplex!

---

## Day 10 - Phần đầu gói tin IPv4 (IPv4 Header)
> **Slide nguồn:** [Day+10+Slides+-+IPv4+Header.pdf](Day+10+Slides+-+IPv4+Header.pdf)

### Câu 51 (Quiz Question 1) — *Chưa có đáp án trong slide (đã giải, kèm hình header)*

Giá trị nhị phân cố định của trường đầu tiên (trường Version, dài 4 bit) trong IPv4 header là bao nhiêu?

![Hình minh họa Câu 51](images/day10_q1_ipv4_header.png)

- **A.** `0010`
- **B.** `0110`
- **C.** `0001`
- **D.** `0100` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`0100`)**. Trường đầu tiên của IPv4 header là trường **Version** (4 bit), mang giá trị thập phân là **4**, đổi sang nhị phân 4 bit là `0100`. (Ghi chú: `0110` = 6 là giá trị cho IPv6).

### Câu 52 (Quiz Question 2) — *Có giải thích trong slide*

Trường nào trong IPv4 header sẽ khiến gói tin bị hủy bỏ (dropped) nếu có giá trị bằng 0?

- **A.** TTL (Time To Live) ✅
- **B.** DSCP
- **C.** IHL
- **D.** ECN

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (TTL)**. Trường TTL (8 bit) giảm đi 1 đơn vị mỗi khi gói tin đi qua một router. Nếu TTL giảm xuống bằng **0**, router sẽ hủy bỏ gói tin để ngăn chặn vòng lặp định tuyến vô hạn (routing loops).

### Câu 53 (Quiz Question 3) — *Có giải thích trong slide*

Lỗi trong phần dữ liệu được đóng gói (encapsulated data / payload) của gói tin IPv4 được phát hiện bằng cách nào?

- **A.** Trường IPv4 Header Checksum kiểm tra lỗi cho cả phần dữ liệu.
- **B.** Giao thức được đóng gói bên trong (như TCP, UDP) tự kiểm tra lỗi. ✅
- **C.** Không thể phát hiện lỗi trong dữ liệu được đóng gói.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B**. Trường **IPv4 Header Checksum** chỉ kiểm tra lỗi cho riêng phần **IPv4 header**, không kiểm tra phần dữ liệu payload. Các giao thức tầng 4 (Transport Layer) như **TCP hoặc UDP** có trường checksum riêng để kiểm tra lỗi cho dữ liệu được đóng gói.

### Câu 54 (Quiz Question 4) — *Có giải thích trong slide*

Trường nào trong phần đầu IPv4 (IPv4 header) có độ dài thay đổi (variable length)?

- **A.** Options ✅
- **B.** Header Checksum
- **C.** Total Length
- **D.** IHL

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Options)**. Trường `Options` có thể dài từ **0 bit đến 320 bit** (0 đến 40 byte), làm kích thước IPv4 header dao động từ 20 đến 60 byte.
- **Lưu ý bẫy:** `IHL` (4 bit) và `Total Length` (16 bit) tuy dùng để *biểu diễn* độ dài biến thiên của header/packet, nhưng bản thân kích thước hai trường này là **cố định**.

### Câu 55 (Quiz Question 5) — *Có giải thích trong slide*

Bit nào sẽ được đặt bằng `1` trên tất cả các mảnh (fragments) của gói tin IPv4 ngoại trừ mảnh cuối cùng?

- **A.** Bit Fragment Offset
- **B.** Bit More Fragments (MF) ✅
- **C.** Bit Don't Fragment (DF)
- **D.** Bit Packet Fragment

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (More Fragments bit - MF)**. Bit MF nằm trong trường `Flags` (3 bit) của IPv4 header. Giá trị `1` báo hiệu phía sau vẫn còn các mảnh tiếp theo; riêng mảnh **cuối cùng** sẽ đặt bit `MF = 0`.

---

## Day 11 (Phần 1) - Nguyên lý định tuyến (Routing Fundamentals)
> **Slide nguồn:** [Day+11+(part+1)+Slides+-+Routing+Fundamentals.pdf](Day+11+(part+1)+Slides+-+Routing+Fundamentals.pdf)

### Câu 56 (Route Selection Practice (1)) — *Bài tập thực hành giữa slide (có đáp án)*

Bảng định tuyến của R1 gồm:
- C `192.168.1.0/24`, G0/2 | L `192.168.1.1/32`, G0/2
- C `192.168.12.0/24`, G0/1 | L `192.168.12.1/32`, G0/1
- C `192.168.13.0/24`, G0/0 | L `192.168.13.1/32`, G0/0
R1 nhận PACKET 1 có IP đích `192.168.1.1`. R1 sẽ xử lý thế nào?

![Hình minh họa Câu 56](images/day11p1_route_practice.png)

- **A.** Chuyển tiếp gói tin ra cổng G0/2
- **B.** Nhận gói tin cho chính nó (Receive for myself) ✅
- **C.** Chuyển tiếp gói tin ra cổng G0/0
- **D.** Hủy bỏ gói tin (Drop)

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B**. Có 2 tuyến khớp với `192.168.1.1` là `192.168.1.0/24` (Connected) và `192.168.1.1/32` (Local). Theo nguyên tắc chọn prefix dài nhất (longest prefix match), `/32` cụ thể hơn `/24` -> tuyến Local khớp nhất -> R1 nhận gói tin cho chính mình.

### Câu 57 (Route Selection Practice (2)) — *Bài tập thực hành giữa slide (có đáp án)*

Dựa vào cùng bảng định tuyến của R1 ở câu trước (`G0/2: 192.168.1.0/24`, `G0/1: 192.168.12.0/24`, `G0/0: 192.168.13.0/24`), R1 nhận PACKET 2 có IP đích `192.168.13.3`. R1 sẽ làm gì?

- **A.** Gửi tới đích qua cổng G0/0 ✅
- **B.** Gửi tới đích qua cổng G0/1
- **C.** Nhận gói tin cho chính nó
- **D.** Hủy bỏ gói tin (Drop)

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**. Địa chỉ `192.168.13.3` nằm trong mạng `192.168.13.0/24` (khớp tuyến Connected `C 192.168.13.0/24 is directly connected, GigabitEthernet0/0`), nên R1 gửi gói tin ra cổng **G0/0**.

### Câu 58 (Route Selection Practice (3)) — *Bài tập thực hành giữa slide (có đáp án)*

Với cùng bảng định tuyến của R1 (`G0/2: 192.168.1.0/24`, `G0/1: 192.168.12.0/24`, `G0/0: 192.168.13.0/24`), R1 nhận PACKET 3 có IP đích `192.168.1.244`. R1 sẽ làm gì?

- **A.** Gửi tới đích qua cổng G0/0
- **B.** Gửi tới đích qua cổng G0/1
- **C.** Gửi tới đích qua cổng G0/2 ✅
- **D.** Hủy bỏ gói tin (Drop)

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C**. Địa chỉ `192.168.1.244` khớp với tuyến `C 192.168.1.0/24 is directly connected, GigabitEthernet0/2` (và không khớp Local `192.168.1.1/32`), nên R1 chuyển gói tin ra cổng **G0/2**.

### Câu 59 (Route Selection Practice (4)) — *Bài tập thực hành giữa slide (có đáp án)*

Với cùng bảng định tuyến của R1 (`G0/2: 192.168.1.0/24`, `G0/1: 192.168.12.0/24`, `G0/0: 192.168.13.0/24`), R1 nhận PACKET 4 có IP đích `192.168.12.1`. R1 sẽ làm gì?

- **A.** Gửi tới đích qua cổng G0/1
- **B.** Hủy bỏ gói tin (Drop)
- **C.** Gửi tới đích qua cổng G0/2
- **D.** Nhận gói tin cho chính nó (Receive for myself) ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D**. Địa chỉ `192.168.12.1` khớp với tuyến Local `L 192.168.12.1/32` trên cổng `G0/1` (cụ thể hơn tuyến Connected `/24`), nên đây chính là IP của R1 -> nhận cho chính nó.

### Câu 60 (Route Selection Practice (5)) — *Bài tập thực hành giữa slide (có đáp án)*

Với cùng bảng định tuyến của R1 (`G0/2: 192.168.1.0/24`, `G0/1: 192.168.12.0/24`, `G0/0: 192.168.13.0/24`, không có default route), R1 nhận PACKET 5 có IP đích `192.168.4.10`. R1 sẽ làm gì?

- **A.** Flood gói tin ra tất cả các cổng G0/0, G0/1, G0/2
- **B.** Gửi ra cổng G0/0 để nhờ router khác tìm đường
- **C.** Hủy bỏ gói tin (Drop vì không có route phù hợp) ✅
- **D.** Nhận gói tin cho chính nó

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C**. Không có tuyến nào trong bảng định tuyến của R1 khớp với `192.168.4.10` (và cũng không có default route `0.0.0.0/0`), nên router **hủy bỏ (drop)** gói tin.

### Câu 61 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Địa chỉ IP chính xác được cấu hình trên một cổng giao tiếp của router (ví dụ mục `L 192.168.1.1/32` trong bảng định tuyến) sẽ xuất hiện trong bảng định tuyến dưới dạng loại tuyến (route) nào?

- **A.** Static
- **B.** Connected
- **C.** Local ✅
- **D.** Dynamic

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Local)**. Khi gán IP lên cổng router, hai tuyến được tạo: tuyến `Connected (C)` đại diện cho cả **mạng con** kết nối với cổng đó (vd `192.168.1.0/24`), còn tuyến `Local (L)` với mặt nạ `/32` đại diện cho **chính xác địa chỉ IP được cấu hình trên cổng đó** (`192.168.1.1/32`).

### Câu 62 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Quan sát bảng định tuyến của R1:
- C `192.168.1.0/24`, G0/0 | L `192.168.1.1/32`, G0/0
- C `192.168.2.0/24`, G0/1 | L `192.168.2.1/32`, G0/1
- C `192.168.3.0/24`, G0/2 | L `192.168.3.25/32`, G0/2
R1 sẽ làm gì khi nhận một gói tin có đích là `192.168.3.25`?

![Hình minh họa Câu 62](images/day11p1_q2_routing_table.png)

- **A.** Nó sẽ hủy bỏ gói tin.
- **B.** Nó sẽ nhận gói tin cho chính nó. ✅
- **C.** Nó sẽ chuyển tiếp gói tin ra cổng G0/0.
- **D.** Nó sẽ chuyển tiếp gói tin ra cổng G0/2.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B**. Trong bảng định tuyến có tuyến Local `L 192.168.3.25/32` trên cổng `G0/2`. Vì `/32` cụ thể hơn `C 192.168.3.0/24`, tuyến Local được chọn — nghĩa là `192.168.3.25` là IP của chính R1 nên R1 sẽ nhận gói tin cho chính mình.

### Câu 63 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Những phát biểu nào sau đây về hành vi của router và switch là ĐÚNG? (Chọn 2 đáp án)

- **A.** Router đẩy tràn (flood) các gói tin có đích chưa biết.
- **B.** Switch đẩy tràn (flood) các khung tin (frame) có đích chưa biết. ✅
- **C.** Router hủy bỏ (drop) các gói tin có đích chưa biết. ✅
- **D.** Switch hủy bỏ (drop) các khung tin có đích chưa biết.

**Đáp án đúng: `B, C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B, C**.
  - **Switch** hoạt động ở tầng 2: khi gặp frame có MAC đích chưa nằm trong bảng MAC (unknown unicast), switch sẽ **flood** ra tất cả các cổng cùng VLAN (trừ cổng nhận).
  - **Router** hoạt động ở tầng 3: khi gặp packet có IP đích không khớp tuyến nào trong bảng định tuyến, router sẽ **drop** gói tin.

### Câu 64 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Hai loại tuyến (route) nào được tự động thêm vào bảng định tuyến khi bạn cấu hình địa chỉ IP lên một cổng router và bật cổng đó lên (`no shutdown`)?

- **A.** C, L ✅
- **B.** C, S
- **C.** L, S
- **D.** L, D

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (C, L)**. Đó là tuyến **Connected (C)** cho mạng con chứa IP đó và tuyến **Local (L)** (`/32`) cho chính địa chỉ IP trên cổng. (`S` là Static route, `D` là EIGRP route).

### Câu 65 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

Quan sát bảng định tuyến của R1:
- C `10.0.0.0/24`, G0/0 | L `10.0.0.1/32`, G0/0
- C `10.0.2.0/24`, G0/1 | L `10.0.2.23/32`, G0/1
- C `10.0.1.0/24`, G0/2 | L `10.0.1.23/32`, G0/2
Nếu R1 nhận gói tin có đích là `10.0.1.23`, có bao nhiêu tuyến khớp với đích đó và tuyến nào cụ thể nhất?

![Hình minh họa Câu 65](images/day11p1_q5_routing_table.png)

- **A.** 1 tuyến khớp: `10.0.1.0/24`
- **B.** 1 tuyến khớp: `10.0.1.23/32`
- **C.** 2 tuyến khớp: `10.0.1.0/24` và `10.0.1.23/32`. Cụ thể nhất: `10.0.1.23/32`. ✅
- **D.** 2 tuyến khớp: `10.0.1.0/24` và `10.0.1.23/32`. Cụ thể nhất: `10.0.1.0/24`.

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C**. Địa chỉ `10.0.1.23` vừa thuộc mạng `10.0.1.0/24` (`10.0.1.0`–`10.0.1.255`), vừa khớp chính xác `10.0.1.23/32`. Tuyến có prefix length dài hơn (`/32` > `/24`) là tuyến cụ thể nhất (most specific) và sẽ được chọn.

---

## Day 11 (Phần 2) - Định tuyến tĩnh (Static Routing)
> **Slide nguồn:** [Day+11+(part+2)+Slides+-+Static+Routing.pdf](Day+11+(part+2)+Slides+-+Static+Routing.pdf)

### Câu 66 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Lệnh nào sau đây cấu hình tuyến đường mặc định (default route) trên router Cisco?

- **A.** `R1(config)# ip route 0.0.0.0 0.0.0.0 10.1.1.255` ✅
- **B.** `R1(config)# ip route 0.0.0.0/0 10.1.1.254`
- **C.** `R1(config)# ip route 0.0.0.0 255.255.255.255 10.1.1.255`
- **D.** `R1(config)# ip route 0.0.0.0/32 10.1.1.255`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`R1(config)# ip route 0.0.0.0 0.0.0.0 10.1.1.255`)**.
- **Giải thích:** Lệnh `ip route` của Cisco IOS bắt buộc nhập subnet mask dạng thập phân chấm (`0.0.0.0` cho default route), không hỗ trợ cú pháp CIDR `/0` hay `/32` như ở B, D. Ngoài ra mặt nạ `255.255.255.255` ở C là host route cho riêng IP `0.0.0.0`, không phải default route. (Ghi chú: `10.1.1.255` là một IP host hợp lệ nếu dùng mặt nạ như `/16` hoặc `/8`).

### Câu 67 (Quiz 2) — *Có đáp án đánh dấu trong slide*

Quan sát bảng định tuyến của R1:
- `S* 0.0.0.0/0 [1/0] via 203.0.113.2`
- `S 10.0.0.0/8 [1/0] via 192.168.12.2`
- `S 172.16.0.0/16 [1/0] via 192.168.13.3`
- `C 192.168.12.0/24 is directly connected, GigabitEthernet0/1`
- `C 192.168.13.0/24 is directly connected, GigabitEthernet0/0`
- `C 203.0.113.0/24 is directly connected, GigabitEthernet0/2`
R1 sẽ dùng cổng giao tiếp nào để chuyển tiếp các gói tin có đích `8.8.8.8`?

![Hình minh họa Câu 67](images/day11p2_q2_routing_table.png)

- **A.** `GigabitEthernet0/0`
- **B.** `GigabitEthernet0/1`
- **C.** `GigabitEthernet0/2` ✅
- **D.** Nó sẽ hủy bỏ gói tin.

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`GigabitEthernet0/2`)**.
- Không có tuyến cụ thể nào cho `8.8.8.8` trong bảng định tuyến, nên R1 sử dụng **default route** `S* 0.0.0.0/0 via 203.0.113.2`.
- Tiếp theo R1 thực hiện **tra cứu đệ quy (recursive lookup)** cho next-hop `203.0.113.2` -> khớp với tuyến `C 203.0.113.0/24 is directly connected, GigabitEthernet0/2` -> chuyển gói tin ra cổng **GigabitEthernet0/2**.

### Câu 68 (Quiz 3) — *Chuyển đổi từ bài tập điền bảng có đáp án trong slide*

Cho sơ đồ mạng: `PC1 (.10)` — [192.168.1.0/24] — `(G0/2 .1) R1`. Từ R1 có 2 nhánh:
- Nhánh trên: `R1 (G0/0 .1)` — [192.168.13.0/24] — `(.3 G0/0) R3 (G0/1 .3)` — [192.168.34.0/24] — `(.4 G0/1) R4`
- Nhánh dưới: `R1 (G0/1 .1)` — [192.168.12.0/24] — `(.2 G0/0) R2 (G0/1 .2)` — [192.168.24.0/24] — `(.4 G0/0) R4`
- Đầu cuối bên phải: `R4 (G0/2 .4)` — [192.168.4.0/24] — `PC4 (.10)`.
Để PC1 và PC4 giao tiếp hai chiều qua tuyến nhánh dưới (`R1 ↔ R2 ↔ R4`), bảng định tuyến tĩnh còn thiếu trên R1, R2 và R4 cần điền như thế nào?

![Hình minh họa Câu 68](images/day11p2_q3_static_topology.png)

- **A.** R1: đích `192.168.4.0/24` via `192.168.12.2` | R2: đích `192.168.1.0/24` via `192.168.12.1` và `192.168.4.0/24` via `192.168.24.4` | R4: đích `192.168.1.0/24` via `192.168.24.2` ✅
- **B.** R1: đích `192.168.4.0/24` via `192.168.12.1` | R2: đích `192.168.1.0/24` via `192.168.12.2` và `192.168.4.0/24` via `192.168.24.2` | R4: đích `192.168.1.0/24` via `192.168.24.4`
- **C.** R1: đích `192.168.4.0/24` via `192.168.24.4` | R2: đích `192.168.1.0/24` via `192.168.1.1` và `192.168.4.0/24` via `192.168.4.4` | R4: đích `192.168.1.0/24` via `192.168.12.1`
- **D.** R1: đích `192.168.1.0/24` via `192.168.12.2` | R2: đích `192.168.1.0/24` via `192.168.24.4` và `192.168.4.0/24` via `192.168.12.1` | R4: đích `192.168.4.0/24` via `192.168.24.2`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**
- Để định tuyến tĩnh, mỗi router cần biết **mạng đích từ xa** và **IP cổng kế tiếp (next-hop) trên router láng giềng kết nối trực tiếp**:
  - **Trên R1:** Đã có `192.168.1.0/24` (Connected). Cần thêm tuyến tới `192.168.4.0/24` qua next-hop R2 là `192.168.12.2`.
  - **Trên R2:** Cần cả hai tuyến: tới `192.168.1.0/24` qua R1 (`192.168.12.1`) và tới `192.168.4.0/24` qua R4 (`192.168.24.4`).
  - **Trên R4:** Đã có `192.168.4.0/24` (Connected). Cần thêm tuyến về `192.168.1.0/24` qua next-hop R2 là `192.168.24.2`.

### Câu 69 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Quan sát mục định tuyến tĩnh sau trong bảng định tuyến của R1:
`S 172.20.0.0/16 is directly connected, GigabitEthernet0/1`
Lệnh nào đã được dùng để cấu hình tuyến này?

- **A.** `R1(config)# ip route 172.20.0.0 255.255.255.0 g0/1`
- **B.** `R1(config)# interface g0/1` rồi `ip address 172.20.0.0 255.255.0.0`
- **C.** `R1(config)# ip route 172.20.0.0 255.255.255.0 g0/1 172.20.0.1`
- **D.** `R1(config)# ip route 172.20.0.0 255.255.0.0 g0/1` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`R1(config)# ip route 172.20.0.0 255.255.0.0 g0/1`)**.
- Prefix `/16` tương ứng subnet mask `255.255.0.0` (loại A và C vì dùng `/24`).
- Dòng bảng định tuyến ghi `is directly connected, GigabitEthernet0/1` chứng tỏ tuyến tĩnh được cấu hình theo dạng **exit-interface** (chỉ định cổng ra `g0/1`, không có next-hop IP).

### Câu 70 (Quiz 5) — *Có đáp án đánh dấu trong slide*

Quan sát sơ đồ mạng gồm 6 mạng con (`192.168.1.0/24`, `192.168.4.0/24`, `192.168.12.0/24`, `192.168.13.0/24`, `192.168.24.0/24`, `192.168.34.0/24`), trong đó R3 kết nối trực tiếp với hai mạng `192.168.13.0/24` và `192.168.34.0/24`. Bạn cần cấu hình bao nhiêu tuyến tĩnh (static routes) trên R3 để nó biết tất cả các mạng đích còn lại trên sơ đồ?

![Hình minh họa Câu 70](images/day11p2_q5_r3_topology.png)

- **A.** 1 tuyến
- **B.** 2 tuyến
- **C.** 3 tuyến
- **D.** 4 tuyến ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (4 tuyến)**.
- R3 đã tự biết 2 mạng nối trực tiếp với nó (`192.168.13.0/24` và `192.168.34.0/24`).
- Còn lại **4 mạng từ xa** mà R3 chưa biết cần cấu hình static route: `192.168.1.0/24`, `192.168.4.0/24`, `192.168.12.0/24` và `192.168.24.0/24`.

---

## Day 12 - Hành trình của một gói tin (The Life of a Packet)
> **Slide nguồn:** [Day+12+Slides+-+The+Life+of+a+Packet_slides.pdf](Day+12+Slides+-+The+Life+of+a+Packet_slides.pdf)

### Câu 71 (Quiz Question 1) — *Chuyển đổi từ bài tập có đáp án trong slide*

Cho sơ đồ mạng (tuyến đi qua `PC1 ↔ SW1 ↔ R1 ↔ R2 ↔ R4 ↔ SW4 ↔ PC4`):
- `PC1` (IP `192.168.1.1`, MAC `1111`) nối `SW1` nối `R1 Gi0/2` (IP `192.168.1.254`, MAC `aaaa`)
- `R1 Gi0/0` (IP `192.168.12.1`, MAC `bbbb`) nối `R2 Gi0/0` (IP `192.168.12.2`, MAC `cccc`)
- `R2 Gi0/1` (IP `192.168.24.2`, MAC `dddd`) nối `R4 Gi0/1` (IP `192.168.24.4`, MAC `eeee`)
- `R4 Gi0/2` (IP `192.168.4.254`, MAC `fffe`) nối `SW4` nối `PC4` (IP `192.168.4.1`, MAC `4444`)
PC4 gửi một gói tin tới PC1. Địa chỉ **MAC đích (destination MAC)** khi khung tin rời khỏi card mạng của PC4 là gì?

![Hình minh họa Câu 71](images/day12_life_of_packet.png)

- **A.** `1111`
- **B.** `4444`
- **C.** `fffe` ✅
- **D.** `eeee`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`fffe`)**.
- PC4 (`192.168.4.1/24`) nhận thấy PC1 (`192.168.1.1/24`) nằm ở mạng khác nên phải gửi gói tin tới **Default Gateway** của mình là `R4 Gi0/2` (`192.168.4.254`). Do đó MAC đích của chặng Layer 2 đầu tiên là MAC của `R4 Gi0/2`, tức **`fffe`**.

### Câu 72 (Quiz Question 2) — *Chuyển đổi từ bài tập có đáp án trong slide*

Trong cùng sơ đồ mạng ở câu trên (`PC4 [4444] ↔ SW4 ↔ [fffe] R4 [eeee] ↔ [dddd] R2 [cccc] ↔ [bbbb] R1 [aaaa] ↔ SW1 ↔ PC1 [1111]`), PC4 gửi gói tin tới PC1. Địa chỉ **MAC nguồn (source MAC)** khi gói tin được nhận trên cổng `Gi0/0` của R1 là gì?

- **A.** `4444`
- **B.** `cccc` ✅
- **C.** `bbbb`
- **D.** `dddd`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`cccc`)**.
- Gói tin đi theo đường `PC4 -> SW4 -> R4 -> R2 -> R1`. Ở mỗi chặng đi qua router, router giải đóng gói frame cũ và tạo frame Ethernet mới cho chặng tiếp theo.
- Khi R2 chuyển tiếp gói tin từ cổng `R2 Gi0/0` sang `R1 Gi0/0`, địa chỉ MAC nguồn của frame mới chính là MAC của cổng gửi **`R2 Gi0/0`**, tức **`cccc`**.

### Câu 73 (Quiz Question 3) — *Chuyển đổi từ bài tập có đáp án trong slide*

Trong cùng sơ đồ mạng (`PC4 [4444] ↔ SW4 ↔ [fffe] R4 [eeee] ↔ [dddd] R2 [cccc] ↔ [bbbb] R1 [aaaa] ↔ SW1 (Gi0/0↔R1, Gi0/1↔PC1) ↔ PC1 [1111]`), PC4 gửi gói tin tới PC1. Địa chỉ **MAC nguồn (source MAC)** khi khung tin được gửi ra từ cổng `Gi0/1` của SW1 là gì?

- **A.** `aaaa` ✅
- **B.** `4444`
- **C.** `1111`
- **D.** `bbbb`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`aaaa`)**.
- Trong chặng cuối từ `R1 Gi0/2` -> `SW1` -> `PC1`, R1 đóng gói frame mới với MAC nguồn là `aaaa` (`R1 Gi0/2`) và MAC đích là `1111` (`PC1`).
- **Switch tầng 2 (SW1) KHÔNG thay đổi địa chỉ MAC nguồn hoặc MAC đích** khi chuyển tiếp frame, nên khi ra khỏi `SW1 Gi0/1`, MAC nguồn vẫn là **`aaaa`**.

### Câu 74 (Quiz Question 4) — *Chuyển đổi từ bài tập có đáp án trong slide*

Trong cùng sơ đồ mạng (`PC4` IP `192.168.4.1` gửi gói tin tới `PC1` IP `192.168.1.1`), địa chỉ **IP đích (destination IP)** khi gói tin được gửi ra từ cổng `Gi0/1` của R4 là gì?

- **A.** `192.168.24.2`
- **B.** `192.168.12.1`
- **C.** `192.168.1.254`
- **D.** `192.168.1.1` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`192.168.1.1`)**.
- Khác với địa chỉ MAC (thay đổi qua từng chặng Layer 2), cặp **IP nguồn và IP đích** (Layer 3) được giữ nguyên từ đầu tới cuối hành trình (trừ trường hợp có NAT). Do đó IP đích luôn là IP của PC1: **`192.168.1.1`**.

### Câu 75 (Quiz Question 5) — *Chuyển đổi từ bài tập có đáp án trong slide*

Trong cùng sơ đồ mạng (`PC4` IP `192.168.4.1` gửi gói tin tới `PC1` IP `192.168.1.1`), địa chỉ **IP nguồn (source IP)** khi gói tin được nhận tại cổng `Gi0/0` của R1 là gì?

- **A.** `192.168.12.2`
- **B.** `192.168.4.254`
- **C.** `192.168.4.1` ✅
- **D.** `192.168.24.4`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`192.168.4.1`)**.
- Địa chỉ IP nguồn không bị thay đổi bởi các router trung gian trên đường đi, nên nó vẫn là địa chỉ IP của máy gửi PC4: **`192.168.4.1`**.

---

## Day 13 - Chia mạng con Subnetting (Phần 1 & CIDR)
> **Slide nguồn:** [Day+13+Slides+-+Subnetting+(Part+1).pdf](Day+13+Slides+-+Subnetting+(Part+1).pdf)

### Câu 76 (CIDR Practice (Part A)) — *Chuyển đổi từ bài tập thực hành có đáp án trong slide*

Trong thực hành CIDR, số lượng địa chỉ IP khả dụng cho host (áp dụng công thức $2^n - 2$) lần lượt cho các mạng `/25`, `/26`, `/27`, `/28` là bao nhiêu?

- **A.** `128, 64, 32, 16`
- **B.** `126, 62, 30, 14` ✅
- **C.** `126, 64, 30, 16`
- **D.** `62, 30, 14, 6`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`126, 62, 30, 14`)**.
- Số bit host $n = 32 - \text{prefix}$:
  - `/25` ($n=7$): $2^7 - 2 = 128 - 2 = 126$
  - `/26` ($n=6$): $2^6 - 2 = 64 - 2 = 62$
  - `/27` ($n=5$): $2^5 - 2 = 32 - 2 = 30$
  - `/28` ($n=4$): $2^4 - 2 = 16 - 2 = 14$

### Câu 77 (CIDR Practice (Part B)) — *Chuyển đổi từ bài tập thực hành có đáp án trong slide*

Theo công thức $2^n - 2$ trong bài giảng CIDR, số địa chỉ khả dụng lần lượt cho `/29`, `/30`, `/31` và `/32` là bao nhiêu?

- **A.** `8, 4, 2, 1`
- **B.** `6, 2, 1, 0`
- **C.** `6, 2, 0, -1 (không khả dụng theo chuẩn thường)` ✅
- **D.** `14, 6, 2, 0`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C**.
- Theo đúng công thức $2^n - 2$ trình bày trên các slide p18–p23:
  - `/29` ($n=3$): $2^3 - 2 = 6$
  - `/30` ($n=2$): $2^2 - 2 = 2$ (thường dùng cho kết nối điểm-điểm giữa hai router)
  - `/31` ($n=1$): $2^1 - 2 = 0$ (tuy theo RFC 3021 ngoài thực tế có thể dùng cho điểm-điểm với 2 IP mà không cần network/broadcast)
  - `/32` ($n=0$): $2^0 - 2 = -1$ (chỉ là một địa chỉ host đơn lẻ, không phải subnet thông thường).

### Câu 78 (Subnetting Practice) — *Chuyển đổi từ bài tập thực hành có đáp án trong slide*

Bạn cần chia mạng `192.168.1.0/24` thành 4 mạng con bằng nhau, mỗi mạng con phải chứa được ít nhất 45 host. Độ dài prefix (subnet mask) nào phù hợp nhất?

![Hình minh họa Câu 78](images/day13_subnetting_4lan.png)

- **A.** `/25` (`255.255.255.128`)
- **B.** `/26` (`255.255.255.192`) ✅
- **C.** `/27` (`255.255.255.224`)
- **D.** `/28` (`255.255.255.240`)

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`/26` — `255.255.255.192`)**.
- Để chứa ít nhất **45 host**: cần $2^n - 2 \ge 45 \Rightarrow n = 6$ bit host ($2^6 - 2 = 62$ địa chỉ khả dụng; nếu $n=5$ chỉ có $30 < 45$).
- Với $n = 6$ bit host, prefix là $32 - 6 = /26$ (mượn 2 bit từ `/24`, tạo được $2^2 = 4$ mạng con).

### Câu 79 (Quiz) — *Chuyển đổi từ Quiz cuối bài (đáp án ở Day 14)*

Khi chia mạng `192.168.1.0/24` thành 4 subnet `/26`, subnet đầu tiên (Subnet 1) là `192.168.1.0/26`. Ba subnet còn lại (Subnet 2, 3, 4) lần lượt là gì?

- **A.** `192.168.1.64/26`, `192.168.1.128/26`, `192.168.1.192/26` ✅
- **B.** `192.168.1.63/26`, `192.168.1.127/26`, `192.168.1.191/26`
- **C.** `192.168.1.32/26`, `192.168.1.64/26`, `192.168.1.96/26`
- **D.** `192.168.1.65/26`, `192.168.1.129/26`, `192.168.1.193/26`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**.
- Bước nhảy (block size) của `/26` ở octet thứ 4 là $256 - 192 = 64$ (mỗi subnet có 64 địa chỉ):
  - Subnet 1: `192.168.1.0/26` (`192.168.1.0` – `192.168.1.63`)
  - Subnet 2: `192.168.1.64/26` (`192.168.1.64` – `192.168.1.127`)
  - Subnet 3: `192.168.1.128/26` (`192.168.1.128` – `192.168.1.191`)
  - Subnet 4: `192.168.1.192/26` (`192.168.1.192` – `192.168.1.255`)

---

## Day 14 - Chia mạng con Subnetting (Phần 2: Lớp C & Lớp B)
> **Slide nguồn:** [Day+14+Slides+-+Subnetting+(Part+2).pdf](Day+14+Slides+-+Subnetting+(Part+2).pdf)

### Câu 80 (Practice: Identify the subnet (1)) — *Bài tập thực hành giữa slide (có đáp án)*

Host có địa chỉ `192.168.5.57/27` thuộc về mạng con (Subnet ID) nào?

- **A.** `192.168.5.0/27`
- **B.** `192.168.5.32/27` ✅
- **C.** `192.168.5.48/27`
- **D.** `192.168.5.64/27`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`192.168.5.32/27`)**.
- Với `/27`, có 5 bit host -> kích thước khối (block size) ở octet 4 là $2^5 = 32$ (các mạng con là `.0, .32, .64, .96...`).
- Số `57` nằm trong khoảng `32`–`63` (hoặc đổi nhị phân `57 = 00111001`, giữ 3 bit đầu -> `00100000 = 32`) -> Subnet ID là **`192.168.5.32/27`**.

### Câu 81 (Practice: Identify the subnet (2)) — *Bài tập thực hành giữa slide (có đáp án)*

Host có địa chỉ `192.168.29.219/29` thuộc về mạng con (Subnet ID) nào?

- **A.** `192.168.29.208/29`
- **B.** `192.168.29.212/29`
- **C.** `192.168.29.216/29` ✅
- **D.** `192.168.29.224/29`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`192.168.29.216/29`)**.
- Với `/29`, có 3 bit host -> bước nhảy ở octet 4 là $2^3 = 8$.
- Bội số của 8 gần nhất không vượt quá `219` là $27 \times 8 = 216$ (mạng chạy từ `.216` đến `.223`) -> Subnet ID là **`192.168.29.216/29`**.

### Câu 82 (Practice: Identify the subnet (3)) — *Bài tập thực hành giữa slide (có đáp án)*

Host có địa chỉ `172.25.217.192/21` thuộc về mạng con (Subnet ID) nào?

- **A.** `172.25.208.0/21`
- **B.** `172.25.216.0/21` ✅
- **C.** `172.25.217.0/21`
- **D.** `172.25.216.192/21`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`172.25.216.0/21`)**.
- `/21` nằm ở octet thứ 3 ($16 + 5 = 21$ bit mạng, nên có $24 - 21 = 3$ bit host trong octet thứ 3 -> bước nhảy ở octet 3 là $2^3 = 8$, còn octet 4 bằng `0`).
- Chia `217` cho `8` được `27` dư `1` -> $27 \times 8 = 216$ -> Subnet ID là **`172.25.216.0/21`**.

### Câu 83 (Quiz Question 1) — *Chuyển đổi từ Quiz cuối bài (đáp án ở Day 15)*

Bạn được cấp mạng `172.30.0.0/16`. Công ty cần ít nhất 100 mạng con với tối thiểu 500 host mỗi mạng con. Bạn nên sử dụng độ dài prefix nào?

- **A.** `/22`
- **B.** `/23` ✅
- **C.** `/24`
- **D.** `/21`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`/23`)**.
- Yêu cầu 1: tối thiểu **100 mạng con** -> cần mượn $s$ bit từ `/16` sao cho $2^s \ge 100 \Rightarrow s \ge 7$ ($2^7 = 128$ mạng con) -> prefix $\ge 16 + 7 = /23$.
- Yêu cầu 2: tối thiểu **500 host** -> cần $h$ bit host sao cho $2^h - 2 \ge 500 \Rightarrow h \ge 9$ ($2^9 - 2 = 510$ host) -> prefix $\le 32 - 9 = /23$.
- Kết hợp cả hai điều kiện: **`/23`** (`255.255.254.0`) cho 128 subnet và 510 host/subnet.

### Câu 84 (Quiz Question 2) — *Chuyển đổi từ Quiz cuối bài (đáp án ở Day 15)*

Host có địa chỉ `172.21.111.201/20` thuộc về mạng con (Subnet ID) nào?

- **A.** `172.21.96.0/20` ✅
- **B.** `172.21.104.0/20`
- **C.** `172.21.110.0/20`
- **D.** `172.21.112.0/20`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`172.21.96.0/20`)**.
- `/20` cắt tại bit thứ 4 của octet 3 -> còn 4 bit host ở octet 3 -> bước nhảy là $2^4 = 16$, octet 4 bằng `0`.
- Các bội số của 16: `0, 16, 32, 48, 64, 80, 96, 112...`. Số `111` nằm trong khoảng `96`–`111` -> Subnet ID là **`172.21.96.0/20`**.

### Câu 85 (Quiz Question 3) — *Chuyển đổi từ Quiz cuối bài (đáp án ở Day 15)*

Địa chỉ broadcast của mạng chứa host `192.168.91.78/26` là gì?

- **A.** `192.168.91.63/26`
- **B.** `192.168.91.95/26`
- **C.** `192.168.91.126/26`
- **D.** `192.168.91.127/26` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`192.168.91.127/26`)**.
- Với `/26`, bước nhảy ở octet 4 là $64$ (`0, 64, 128, 192`).
- `78` nằm trong subnet `192.168.91.64/26` (subnet kế tiếp là `.128`), nên địa chỉ cuối cùng (broadcast) của subnet này là `128 - 1 = 127` -> **`192.168.91.127/26`**.

### Câu 86 (Quiz Question 4) — *Chuyển đổi từ Quiz cuối bài (đáp án ở Day 15)*

Bạn chia mạng `172.16.0.0/16` thành 4 mạng con có kích thước bằng nhau. Địa chỉ mạng (network) và địa chỉ broadcast của mạng con thứ 2 lần lượt là gì?

- **A.** Network: `172.16.32.0/18` | Broadcast: `172.16.63.255`
- **B.** Network: `172.16.64.0/18` | Broadcast: `172.16.127.255` ✅
- **C.** Network: `172.16.128.0/18` | Broadcast: `172.16.191.255`
- **D.** Network: `172.16.64.0/18` | Broadcast: `172.16.128.0`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`172.16.64.0/18` và `172.16.127.255`)**.
- Chia thành 4 subnet -> mượn 2 bit ($2^2 = 4$) từ `/16` thành `/18`.
- Bước nhảy ở octet thứ 3 là $2^{24-18} = 2^6 = 64$:
  - Subnet 1: `172.16.0.0` – `172.16.63.255`
  - **Subnet 2:** **`172.16.64.0/18`** – **`172.16.127.255`**

### Câu 87 (Quiz Question 5) — *Chuyển đổi từ Quiz cuối bài (đáp án ở Day 15)*

Bạn chia mạng `172.30.0.0/16` thành các mạng con có khả năng chứa ít nhất 1000 host mỗi mạng con. Bạn có thể tạo được bao nhiêu mạng con?

- **A.** 32 mạng con (`/21`)
- **B.** 64 mạng con (`/22`) ✅
- **C.** 128 mạng con (`/23`)
- **D.** 16 mạng con (`/20`)

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (64 mạng con, prefix `/22`)**.
- Cần tối thiểu 1000 host -> chọn 10 bit host ($2^{10} - 2 = 1022 \ge 1000$).
- Prefix mới = $32 - 10 = /22$. Số bit mượn từ `/16` là $22 - 16 = 6$ bit -> số mạng con tạo được là $2^6 = 64$.

---

## Day 15 - Chia mạng con Lớp A & VLSM (Subnetting Part 3)
> **Slide nguồn:** [Day+15+Slides+-+Subnetting+(Part+3).pdf](Day+15+Slides+-+Subnetting+(Part+3).pdf)

### Câu 88 (Class A Practice (1)) — *Bài tập thực hành giữa slide (có đáp án)*

Bạn được cấp mạng `10.0.0.0/8` và phải tạo ít nhất 2000 mạng con cho các doanh nghiệp. Độ dài prefix cần dùng và số địa chỉ host khả dụng trên mỗi mạng con là bao nhiêu?

- **A.** Prefix: `/18`, Số host/mạng con: `16,382`
- **B.** Prefix: `/19`, Số host/mạng con: `8,190` ✅
- **C.** Prefix: `/20`, Số host/mạng con: `4,094`
- **D.** Prefix: `/19`, Số host/mạng con: `8,192`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`/19` và `8,190` host)**.
- Cần $\ge 2000$ subnet -> mượn $11$ bit từ `/8` ($2^{11} = 2048 \ge 2000$; nếu mượn 10 bit chỉ có 1024).
- Prefix mới = $8 + 11 = /19$ (`255.255.224.0`).
- Số bit host còn lại = $32 - 19 = 13$ bit -> số host khả dụng = $2^{13} - 2 = 8192 - 2 = 8,190$.

### Câu 89 (Class A Practice (2)) — *Bài tập thực hành giữa slide (có đáp án)*

PC1 có địa chỉ IP `10.217.182.223/11`. Thông tin mạng con chứa PC1 (Network, Broadcast, First usable, Last usable, Số host khả dụng) là gì?

- **A.** Net: `10.192.0.0` | Bcast: `10.223.255.255` | Đầu: `10.192.0.1` | Cuối: `10.223.255.254` | Host: `2,097,150` ✅
- **B.** Net: `10.208.0.0` | Bcast: `10.223.255.255` | Đầu: `10.208.0.1` | Cuối: `10.223.255.254` | Host: `1,048,574`
- **C.** Net: `10.192.0.0` | Bcast: `10.255.255.255` | Đầu: `10.192.0.1` | Cuối: `10.255.255.254` | Host: `4,194,302`
- **D.** Net: `10.192.0.0` | Bcast: `10.223.255.254` | Đầu: `10.192.0.1` | Cuối: `10.223.255.253` | Host: `2,097,150`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**
- `/11` lấy 3 bit đầu của octet 2 (`16 - 11 = 5` bit host trong octet 2) -> bước nhảy ở octet 2 là $2^5 = 32$.
- Bội số của 32 gần `217` nhất không vượt quá là $6 \times 32 = 192$ (`192` đến `223`).
  - **Network:** `10.192.0.0/11`
  - **Broadcast:** `10.223.255.255`
  - **First / Last usable:** `10.192.0.1` / `10.223.255.254`
  - **Số host khả dụng:** $2^{21} - 2 = 2,097,152 - 2 = 2,097,150$.

### Câu 90 (VLSM Practice (1)) — *Bài tập VLSM trong slide (có đáp án)*

Sử dụng kỹ thuật VLSM để chia không gian `192.168.1.0/24` cho 5 phân đoạn mạng có nhu cầu:
- Tokyo LAN A: 110 hosts | Toronto LAN B: 45 hosts | Toronto LAN A: 29 hosts | Tokyo LAN B: 8 hosts | Point-to-point: 2 hosts.
Phương án phân bổ dải mạng con theo đúng thứ tự VLSM là gì?

![Hình minh họa Câu 90](images/day15_vlsm_topology.png)

- **A.** Tokyo A: `192.168.1.0/25` | Toronto B: `192.168.1.128/26` | Toronto A: `192.168.1.192/27` | Tokyo B: `192.168.1.224/28` | P2P: `192.168.1.240/30` ✅
- **B.** Tokyo A: `192.168.1.0/25` | Toronto B: `192.168.1.128/26` | Toronto A: `192.168.1.192/28` | Tokyo B: `192.168.1.208/28` | P2P: `192.168.1.224/30`
- **C.** Tokyo A: `192.168.1.0/26` | Toronto B: `192.168.1.64/26` | Toronto A: `192.168.1.128/27` | Tokyo B: `192.168.1.160/28` | P2P: `192.168.1.176/30`
- **D.** Tokyo A: `192.168.1.0/25` | Toronto B: `192.168.1.128/26` | Toronto A: `192.168.1.192/27` | Tokyo B: `192.168.1.224/29` | P2P: `192.168.1.232/30`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**. Nguyên tắc VLSM: **sắp xếp nhu cầu host từ lớn nhất đến nhỏ nhất** rồi cấp phát tuần tự:
  1. **Tokyo LAN A (110 hosts):** cần 7 bit host ($2^7-2 = 126$) -> **`/25`**: `192.168.1.0` – `192.168.1.127`
  2. **Toronto LAN B (45 hosts):** cần 6 bit host ($2^6-2 = 62$) -> **`/26`**: `192.168.1.128` – `192.168.1.191`
  3. **Toronto LAN A (29 hosts):** cần 5 bit host ($2^5-2 = 30$) -> **`/27`**: `192.168.1.192` – `192.168.1.223`
  4. **Tokyo LAN B (8 hosts):** cần 4 bit host ($2^4-2 = 14$, vì $/29$ chỉ có 6 host) -> **`/28`**: `192.168.1.224` – `192.168.1.239`
  5. **Point-to-point (2 hosts):** cần 2 bit host ($2^2-2 = 2$) -> **`/30`**: `192.168.1.240` – `192.168.1.243`

### Câu 91 (VLSM Practice (2)) — *Bài tập VLSM trong slide (có đáp án)*

Trong bài toán VLSM ở câu trên (`192.168.1.0/24` chia cho 5 vùng mạng), dải địa chỉ khả dụng (first usable – last usable) và broadcast của phân đoạn **Point-to-point connection** là gì?

- **A.** Khả dụng: `192.168.1.241` – `192.168.1.242` | Broadcast: `192.168.1.243` ✅
- **B.** Khả dụng: `192.168.1.233` – `192.168.1.234` | Broadcast: `192.168.1.235`
- **C.** Khả dụng: `192.168.1.240` – `192.168.1.241` | Broadcast: `192.168.1.242`
- **D.** Khả dụng: `192.168.1.249` – `192.168.1.250` | Broadcast: `192.168.1.251`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**.
- Sau Tokyo LAN B (`192.168.1.224/28`, kết thúc ở broadcast `.239`), dải `/30` cho liên kết Point-to-point bắt đầu tại `192.168.1.240/30`.
- Vì `/30` có 4 địa chỉ (`.240` – `.243`), nên:
  - Network: `192.168.1.240/30`
  - First usable: `192.168.1.241`
  - Last usable: `192.168.1.242`
  - Broadcast: `192.168.1.243`

---

## Day 16 - Mạng LAN ảo VLAN (Phần 1)
> **Slide nguồn:** [Day+16+Slides+-+VLANs+(Part+1).pdf](Day+16+Slides+-+VLANs+(Part+1).pdf)

### Câu 92 (Quiz Question 1) — *Chuyển đổi từ bài tập có đáp án trong slide*

Quan sát mô tả sơ đồ mạng (không dùng VLAN, mặc định mọi cổng trên mỗi switch cùng 1 VLAN):
- Có 2 router R1 (trái) và R2 (phải) nối trực tiếp với nhau qua 1 liên kết.
- R1 còn nối với 2 switch ở hai nhánh riêng biệt: nhánh trên có 2 PC, nhánh dưới có 3 PC.
- R2 ngoài liên kết tới R1 còn nối với 3 switch ở 3 nhánh riêng biệt: nhánh trên có 1 PC, nhánh dưới có 1 PC, nhánh phải có 3 PC.
Có bao nhiêu miền quảng bá (broadcast domain) trong sơ đồ mạng này?

![Hình minh họa Câu 92](images/day16_q1_broadcast_domains.png)

- **A.** 5
- **B.** 6 ✅
- **C.** 7
- **D.** 8

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (6 miền quảng bá)**.
- Quy tắc: **Mỗi cổng của router (hoặc mỗi liên kết nối với cổng router khi chưa chia VLAN) chia tách thành một broadcast domain riêng**, còn switch (khi chỉ có 1 VLAN mặc định) không chia cắt broadcast domain.
- Đếm trên sơ đồ:
  - 2 nhánh switch nối vào R1 = **2** broadcast domain.
  - 3 nhánh switch nối vào R2 = **3** broadcast domain.
  - 1 liên kết giữa R1 và R2 = **1** broadcast domain.
  - Tổng cộng: `2 + 3 + 1 = 6` miền quảng bá.

### Câu 93 (Quiz Question 2) — *Chuyển đổi từ bài tập có đáp án trong slide*

Quan sát mô tả sơ đồ mạng có sử dụng VLAN:
- Router bên trái nối với Switch 1 bằng 2 đường (hoặc 1 trunk cho 2 VLAN): Switch 1 có 1 PC thuộc `VLAN10` và 1 PC thuộc `VLAN20`.
- Router bên phải nối với Switch 2: Switch 2 có 2 PC thuộc `VLAN30` và 1 PC thuộc `VLAN40`.
- Hai router nối trực tiếp với nhau qua 1 liên kết điểm-điểm.
Có bao nhiêu miền quảng bá (broadcast domain) trong sơ đồ mạng này?

![Hình minh họa Câu 93](images/day16_q2_vlan_broadcast_domains.png)

- **A.** 3
- **B.** 4
- **C.** 5 ✅
- **D.** 6

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (5 miền quảng bá)**.
- Mỗi **VLAN** là một broadcast domain riêng biệt (`VLAN10`, `VLAN20`, `VLAN30`, `VLAN40` = 4 miền).
- Cộng thêm **1** liên kết giữa hai router = `4 + 1 = 5` miền quảng bá.

### Câu 94 (Quiz Question 3) — *Có đáp án trong slide*

Điều gì xảy ra nếu bạn cố gắng gán một cổng switch (bằng lệnh `switchport access vlan <id>`) vào một VLAN chưa được tạo trên switch?

- **A.** Lệnh sẽ báo lỗi và thất bại.
- **B.** Switch sẽ tự động tạo VLAN đó. ✅
- **C.** Cổng giao tiếp sẽ bị vô hiệu hóa cho đến khi bạn tự tạo VLAN.
- **D.** Tất cả mọi VLAN đều đã tồn tại sẵn theo mặc định.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (The switch will create the VLAN)**.
- Trên Cisco IOS, khi gán cổng vào một VLAN chưa tồn tại (ví dụ `switchport access vlan 10`), switch sẽ báo `% Access VLAN does not exist. Creating vlan 10` và tự động tạo VLAN đó.

### Câu 95 (Quiz Question 4) — *Chuyển đổi từ bài tập có đáp án trong slide*

Cho sơ đồ mạng gồm 1 router R1 nối với 1 switch trung tâm (có 3 liên kết riêng cho VLAN10, VLAN20, VLAN30):
- `VLAN10` (Engineering): có 3 PC (trong đó có PC1) và 1 cổng lên R1.
- `VLAN20` (HR): có **2 PC** (PC3 và 1 PC khác) và 1 cổng lên R1.
- `VLAN30` (Sales): có 3 PC (trong đó có PC2) và 1 cổng lên R1.
Nếu **PC3** gửi một thông điệp quảng bá (broadcast), có bao nhiêu thiết bị sẽ nhận được thông điệp đó (tính cả bản thân switch)?

![Hình minh họa Câu 95](images/day16_q4_vlan_broadcast.png)

- **A.** 2
- **B.** 3 ✅
- **C.** 4
- **D.** 9

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (3 thiết bị)**.
- Broadcast chỉ lan truyền trong phạm vi **cùng một VLAN (`VLAN20`)** và không được chuyển qua các cổng thuộc VLAN10 hay VLAN30.
- Khi PC3 gửi broadcast:
  1. **Switch** nhận frame từ PC3.
  2. Switch chuyển tiếp frame ra **PC còn lại trong VLAN20**.
  3. Switch chuyển tiếp frame lên **Router R1** (cổng thuộc VLAN20), và R1 chặn broadcast tại đây (không định tuyến broadcast sang mạng khác).
- Tổng cộng có **3** thiết bị nhận được: Switch, PC thứ hai trong VLAN20, và R1.

### Câu 96 (Quiz Question 5) — *Có đáp án trong slide*

Bạn tạo thêm các VLAN 10, 20 và 30 trên một switch Cisco mới. Có tổng cộng bao nhiêu VLAN sẽ được hiển thị trong kết quả lệnh `show vlan brief`?

- **A.** 3
- **B.** 5
- **C.** 8 ✅
- **D.** 10

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (8 VLAN)**.
- Một switch Cisco mặc định luôn có sẵn **5 VLAN** không thể xóa: `VLAN 1` (default) và `VLAN 1002, 1003, 1004, 1005` (dành cho FDDI/Token Ring cũ).
- Khi tạo thêm 3 VLAN (`10, 20, 30`), tổng số VLAN hiển thị trong `show vlan brief` là `5 + 3 = 8`.

---

## Day 17 - Mạng LAN ảo VLAN (Phần 2: Trunking & 802.1Q)
> **Slide nguồn:** [Day+17+Slides+-+VLANs+(Part+2).pdf](Day+17+Slides+-+VLANs+(Part+2).pdf)

### Câu 97 (Quiz Question 1) — *Chưa có đáp án trong slide (đã giải)*

Bạn muốn cấu hình SW1 gửi các frame thuộc `VLAN 10` ở dạng không gắn thẻ (untagged) qua cổng trunk `GigabitEthernet0/1`. Lệnh nào phù hợp?

- **A.** `encapsulation dot1q 10`
- **B.** `switchport trunk allowed vlan 10`
- **C.** `switchport trunk allowed vlan add 10`
- **D.** `switchport trunk native vlan 10` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`switchport trunk native vlan 10`)**.
- Trên cổng trunk 802.1Q của switch, các frame thuộc **Native VLAN** (mặc định là VLAN 1) sẽ được gửi ở dạng **untagged**. Để đổi Native VLAN thành VLAN 10, dùng `switchport trunk native vlan 10`.
- **Tại sao A, B, C sai:** `encapsulation dot1q 10` dùng trên subinterface của router (ROAS); `allowed vlan` chỉ quy định các VLAN được phép đi qua trunk.

### Câu 98 (Quiz Question 2) — *Chưa có đáp án trong slide (đã giải)*

Sau khi chỉnh sửa danh sách các VLAN được phép (allowed VLANs) trên một cổng trunk, bạn muốn khôi phục nó về trạng thái mặc định ban đầu (cho phép toàn bộ VLAN 1–4094). Lệnh nào thực hiện việc này?

- **A.** `switchport trunk allowed vlan default`
- **B.** `switchport trunk allowed vlan all` ✅
- **C.** `switchport trunk allowed vlan none`
- **D.** `switchport trunk allowed vlan 1,1002-1005`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`switchport trunk allowed vlan all`)**.
- Mặc định trên cổng trunk Cisco cho phép tất cả các VLAN từ 1 đến 4094 (`1-4094`). Trong CLI của lệnh `switchport trunk allowed vlan ?`, từ khóa **`all`** sẽ đặt lại toàn bộ VLAN được phép như mặc định (từ khóa `default` không tồn tại ở lệnh này, còn `none` chặn mọi VLAN).

### Câu 99 (Quiz Question 3) — *Chưa có đáp án trong slide (đã giải)*

Bạn thử cấu hình một cổng trên switch Cisco làm cổng trunk bằng lệnh `switchport mode trunk`, nhưng lệnh bị từ chối. Lệnh nào sau đây có thể khắc phục vấn đề này?

- **A.** `switch port mode trunk`
- **B.** `switchport trunk encapsulation 802.1q`
- **C.** `switchport trunk encapsulation dot1q` ✅
- **D.** `switchport trunk encapsulation auto`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`switchport trunk encapsulation dot1q`)**.
- Trên các dòng switch có hỗ trợ cả 2 chuẩn đóng gói trunk (ISL và IEEE 802.1Q), chế độ đóng gói mặc định là `negotiate` (`auto`), nên switch không cho phép đặt `switchport mode trunk` tĩnh cho tới khi bạn chỉ định rõ chuẩn đóng gói bằng `switchport trunk encapsulation dot1q` (hoặc `isl`).

### Câu 100 (Quiz Question 4) — *Chưa có đáp án trong slide (đã giải)*

Trường nào trong thẻ (tag) IEEE 802.1Q dùng để xác định VLAN ID của khung Ethernet?

- **A.** TPID
- **B.** VID ✅
- **C.** PCP
- **D.** VLN

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (VID - VLAN Identifier)**.
- Cấu trúc 802.1Q tag (4 byte = 32 bit) gồm:
  - `TPID` (16 bit): Giá trị cố định `0x8100` báo hiệu có thẻ 802.1Q.
  - `PCP` (3 bit): Mức ưu tiên CoS/QoS.
  - `DEI` (1 bit): Cờ ưu tiên loại bỏ khi tắc nghẽn.
  - **`VID` (12 bit):** Định danh VLAN ID (hỗ trợ $2^{12} = 4096$ giá trị, từ 0–4095).

### Câu 101 (Quiz Question 5) — *Chưa có đáp án trong slide (đã giải)*

Bạn đã cấu hình `switchport trunk allowed vlan add 10` trên một cổng trunk, nhưng `VLAN 10` không xuất hiện trong mục `Vlans allowed and active in management domain` của lệnh `show interfaces trunk`. Nguyên nhân có thể là gì?

- **A.** VLAN 10 chưa tồn tại trên switch. ✅
- **B.** Lệnh trên không hợp lệ.
- **C.** Lệnh đúng phải là `switchport trunk allowed vlan 10`.
- **D.** VLAN 10 là VLAN dự phòng nên không thể sử dụng.

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`VLAN10 doesn't exist on the switch`)**.
- Mục `Vlans allowed and active in management domain` chỉ liệt kê những VLAN vừa nằm trong danh sách allowed của cổng trunk, vừa **thực sự tồn tại và đang active** trong cơ sở dữ liệu VLAN của switch.

---

## Day 18 - Mạng LAN ảo VLAN (Phần 3: ROAS & Switch Layer 3 / SVI)
> **Slide nguồn:** [Day+18+Slides+-+VLANs+(Part+3).pdf](Day+18+Slides+-+VLANs+(Part+3).pdf)

### Câu 102 (Quiz Question 1) — *Chưa có đáp án trong slide (đã giải)*

HAI phương án nào sau đây hợp lệ để cấu hình Native VLAN trên router trong mô hình Router-on-a-Stick (ROAS)? (Chọn 2 đáp án, mỗi đáp án là một giải pháp hoàn chỉnh)

- **A.** `R1(config-if)# encapsulation dot1q 112`
  - `R1(config-if)# ip address 192.168.1.1 255.255.255.0`
- **B.** `R1(config-subif)# encapsulation dot1q 112 native` ✅
  - `R1(config-subif)# ip address 192.168.1.1 255.255.255.0`
- **C.** `R1(config-if)# ip address 192.168.1.1 255.255.255.0` ✅
- **D.** `R1(config-subif)# switchport trunk native vlan 112`
  - `R1(config-subif)# ip address 192.168.1.1 255.255.255.0`

**Đáp án đúng: `B, C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B, C**. Có 2 cách cấu hình Native VLAN cho ROAS trên router (theo Day 18 p4):
  1. **(B)** Cấu hình trên **subinterface** (`config-subif`) với từ khóa **`native`**: `encapsulation dot1q 112 native`, sau đó gán IP.
  2. **(C)** Gán trực tiếp địa chỉ IP cho **cổng vật lý** (`config-if`) của router (không cần lệnh `encapsulation dot1q`, vì cổng vật lý xử lý các frame untagged của native VLAN).
- **Tại sao A, D sai:** A gõ `encapsulation dot1q` trên cổng vật lý (`config-if`, sai mode và thiếu `native`); D dùng lệnh `switchport` của switch trên router.

### Câu 103 (Quiz Question 2) — *Chưa có đáp án trong slide (đã giải)*

Bạn tạo một SVI cho `VLAN225` trên SW1, gán địa chỉ IP và bật lên bằng lệnh `no shutdown`, nhưng giao diện vẫn ở trạng thái `down/down`. HAI nguyên nhân nào sau đây có thể gây ra tình trạng này? (Chọn 2 đáp án)

- **A.** VLAN 225 chưa tồn tại trên switch. ✅
- **B.** Bạn chưa nhập lệnh `switchport mode trunk` trên SVI của VLAN 225.
- **C.** Bạn chưa nhập lệnh `switchport access vlan 225` trên SVI của VLAN 225.
- **D.** Không có cổng giao tiếp nào thuộc VLAN 225 đang ở trạng thái `up/up`. ✅

**Đáp án đúng: `A, D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A, D**. Để một SVI (`interface vlan X`) lên trạng thái `up/up`, cần thỏa mãn 4 điều kiện (Day 18 p28):
  1. VLAN đó **phải tồn tại** trên switch (loại trừ trường hợp **A**).
  2. Switch phải có **ít nhất một cổng access thuộc VLAN đó đang `up/up`, HOẶC một cổng trunk cho phép VLAN đó đang `up/up`** (loại trừ trường hợp **D**).
  3. VLAN không bị `shutdown`.
  4. Bản thân SVI không bị `shutdown` (`no shutdown`).
- **Tại sao B, C sai:** SVI là giao diện Layer 3 logic, không cấu hình các lệnh Layer 2 như `switchport mode trunk` hay `switchport access vlan` bên trong SVI.

### Câu 104 (Quiz Question 3) — *Chưa có đáp án trong slide (đã giải)*

Lệnh nào được dùng để chuyển một cổng giao tiếp vật lý trên switch Layer 3 thành cổng định tuyến (routed port)?

- **A.** `no switchport` ✅
- **B.** `ip address ip-address subnet-mask`
- **C.** `ip routing`
- **D.** `switchport mode route`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`no switchport`)**. Mặc định các cổng switch là cổng Layer 2 (switchport). Khi vào mode cấu hình cổng và gõ `no switchport`, cổng đó chuyển thành cổng định tuyến Layer 3 (routed port) để có thể gán trực tiếp địa chỉ IP như cổng router.

---

## Day 19 - Giao thức DTP & VTP (DTP & VTP)
> **Slide nguồn:** [Day+19+Slides+-+DTP+&+VTP.pdf](Day+19+Slides+-+DTP+&+VTP.pdf)

### Câu 105 (Quiz Question 1) — *Chưa có đáp án trong slide (đã giải)*

SW1 và SW2 đều là các switch đời mới đang kết nối với nhau, và hai cổng nối giữa chúng đang hoạt động ở chế độ access. Tuy nhiên nguồn của SW2 bị hỏng nên bạn thay tạm SW2 bằng một switch dự phòng đời cũ. Bạn đã xóa sạch cấu hình (reset) switch cũ trước khi cắm vào SW1, nhưng khi kết nối lại thấy hình thành đường **trunk** giữa hai switch. Nguyên nhân có thể là gì?

- **A.** Các cổng trên switch đời cũ mặc định ở chế độ `switchport mode trunk`.
- **B.** Các cổng trên switch đời cũ mặc định ở chế độ `switchport mode dynamic desirable`. ✅
- **C.** Cổng access là tính năng chỉ có trên các switch đời mới hơn.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B**. Theo Day 19 p15:
  - Trên switch Cisco **đời mới**, chế độ mặc định là **`dynamic auto`** (bị động — hai cổng `dynamic auto` nối nhau sẽ thành **Access**).
  - Trên switch Cisco **đời cũ**, chế độ mặc định là **`dynamic desirable`** (chủ động đàm phán DTP — khi nối với `dynamic auto` của SW1 sẽ tự động thương lượng thành **Trunk**!).

### Câu 106 (Quiz Question 2) — *Chưa có đáp án trong slide (đã giải)*

SW1 nối với SW2, và SW2 nối với SW3. Bạn muốn SW2 chuyển tiếp thông tin cơ sở dữ liệu VLAN của SW1 sang cho SW3, nhưng KHÔNG muốn SW2 đồng bộ hóa cơ sở dữ liệu VLAN của chính nó theo SW1. Bạn nên dùng lệnh nào trên SW2?

- **A.** `vtp mode transparent` ✅
- **B.** `vtp transparent mode`
- **C.** `vlan mode transparent`
- **D.** `vtp mode client`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`vtp mode transparent`)**.
- Switch ở chế độ **VTP Transparent** không tham gia đồng bộ bảng VLAN của VTP domain (tự quản lý VLAN cục bộ trong NVRAM), nhưng vẫn **chuyển tiếp (forward)** các gói tin quảng bá VTP cùng domain đi qua nó sang switch khác (như SW3).

### Câu 107 (Quiz Question 3) — *Chưa có đáp án trong slide (đã giải)*

Hai cách nào sau đây giúp đặt lại (reset) chỉ số VTP revision number của một switch về `0`? (Chọn 2 đáp án, mỗi đáp án là một giải pháp hoàn chỉnh)

- **A.** Đổi tên miền VTP (VTP domain) sang một tên miền chưa được sử dụng. ✅
- **B.** Chuyển switch sang chế độ `VTP server`.
- **C.** Chuyển switch sang chế độ `VTP transparent`. ✅
- **D.** Sử dụng lệnh `vtp reset`.

**Đáp án đúng: `A, C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A, C** (Day 19 p32). Hai cách để reset VTP revision number về 0 trước khi cắm switch vào mạng:
  1. **(A)** Đổi **VTP domain name** sang một tên miền khác (sau đó đổi lại tên miền cũ nếu cần).
  2. **(C)** Chuyển chế độ VTP của switch sang **`VTP transparent`** (sau đó có thể chuyển lại nếu cần).
- **Tại sao B, D sai:** Chuyển sang `VTP server` không reset revision number; lệnh `vtp reset` không tồn tại.

---

## Day 20 - Giao thức Spanning Tree STP (Phần 1)
> **Slide nguồn:** [Day+20+Slides+-+STP+(Part+1).pdf](Day+20+Slides+-+STP+(Part+1).pdf)

### Câu 108 (Spanning Tree Quiz 1) — *Chuyển đổi từ bài tập có đáp án trong slide*

Cho mạng gồm 4 switch kết nối vòng tròn với Bridge ID (Priority + MAC) như sau:
- SW1: Pri `12289`, MAC `014A.38F1.BA81`
- SW2: Pri `32769`, MAC `193D.72DE.36E1`
- SW3: Pri `12289`, MAC `014A.3821.2981`
- SW4: Pri `36865`, MAC `83F1.2846.392F`
Switch nào sẽ được bầu làm **Root Bridge**?

![Hình minh họa Câu 108](images/day20_q1_stp.png)

- **A.** SW1
- **B.** SW2
- **C.** SW3 ✅
- **D.** SW4

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (SW3)**.
- STP bầu Root Bridge dựa trên **Bridge ID nhỏ nhất** (xét Priority trước, nếu bằng nhau xét tiếp địa chỉ MAC nhỏ hơn).
- SW1 và SW3 có cùng Priority nhỏ nhất là `12289`.
- So sánh MAC: SW3 (`014A.3821.2981`) nhỏ hơn SW1 (`014A.38F1.BA81`) ở ký tự hex thứ 7 (`2 < F`) -> **SW3** là Root Bridge.

### Câu 109 (Spanning Tree Quiz 2) — *Chuyển đổi từ bài tập có đáp án trong slide*

Cho mạng gồm 4 switch với thông số:
- SW1: Pri `16385`, MAC `014A.38F1.BA81`
- SW2: Pri `32769`, MAC `193D.72DE.36E1`
- SW3: Pri `12289`, MAC `014A.3821.2981`
- SW4: Pri `4097`, MAC `83F1.2846.392F`
Switch nào sẽ được bầu làm **Root Bridge**?

![Hình minh họa Câu 109](images/day20_q2_stp.png)

- **A.** SW1
- **B.** SW2
- **C.** SW3
- **D.** SW4 ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (SW4)**.
- Mặc dù SW4 có địa chỉ MAC lớn nhất (`83F1...`), nhưng Priority của SW4 là **`4097`** — nhỏ nhất trong 4 switch (`4097 < 12289 < 16385 < 32769`). Bridge ID xét Priority trước nên SW4 thắng ngay.

### Câu 110 (Spanning Tree Quiz 3) — *Chuyển đổi từ bài tập có đáp án trong slide*

Cho mô hình 4 switch nối vòng bằng cáp GigabitEthernet (cost mỗi chặng = 4):
- SW2 là **Root Bridge** (`Pri 12289`, MAC `193D.72DE.36E1`).
- SW1 (`Pri 32769`, MAC `014A.38F1.BA81`), SW3 (`Pri 32769`, MAC `014A.3821.2981`), SW4 (`Pri 32769`, MAC `83F1.2846.392F`).
- Kết nối: `SW2 G0/1 ↔ SW1 G0/0`; `SW1 G0/1 ↔ SW3 G0/0`; `SW3 G0/1 ↔ SW4 G0/0`; `SW4 G0/1 ↔ SW2 G0/0`.
Trên **SW3**, cổng nào sẽ được chọn làm **Root Port**?

![Hình minh họa Câu 110](images/day20_q3_stp.png)

- **A.** `G0/0` (hướng qua SW1), vì tổng root cost thấp hơn.
- **B.** `G0/0` (hướng qua SW1), vì đồng cost (= 8) nhưng SW1 có Bridge ID nhỏ hơn SW4. ✅
- **C.** `G0/1` (hướng qua SW4), vì đồng cost (= 8) nhưng cổng G0/1 nằm gần SW4 hơn.
- **D.** `G0/1` (hướng qua SW4), vì SW4 có địa chỉ MAC lớn hơn.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`G0/0`)**.
- SW3 có 2 đường về Root Bridge SW2:
  - Qua `G0/0 -> SW1 -> SW2`: Root cost = `4 + 4 = 8`.
  - Qua `G0/1 -> SW4 -> SW2`: Root cost = `4 + 4 = 8`.
- Bằng nhau về cost, xét tiêu chí 2 (**Bridge ID của switch láng giềng nhỏ hơn**): SW1 và SW4 đều có Pri `32769`, nhưng MAC của SW1 (`014A.38F1.BA81`) nhỏ hơn SW4 (`83F1.2846.392F`). Do đó SW3 chọn **`G0/0`** làm Root Port.

### Câu 111 (Spanning Tree Quiz 4) — *Chuyển đổi từ bài tập có đáp án trong slide*

Tương tự mạng trên với **SW2 là Root Bridge** (`Pri 12289`), `SW1 G0/0` và `SW4 G0/1` là Root Port (đều có root cost = 4). Giữa SW1 và SW3 có **2 đường nối song song** (cùng GigabitEthernet):
- Liên kết 1: `SW1 G0/1 ↔ SW3 G0/2`
- Liên kết 2: `SW1 G0/2 ↔ SW3 G0/0`
(Ngoài ra `SW3 G0/1 ↔ SW4 G0/0`, và MAC SW1 `014A...` < MAC SW4 `83F1...`).
Trên **SW3**, cổng nào được chọn làm **Root Port**?

![Hình minh họa Câu 111](images/day20_q4_stp.png)

- **A.** `G0/0`, vì số hiệu cổng cục bộ của SW3 (`G0/0`) nhỏ hơn `G0/2`.
- **B.** `G0/2`, vì số hiệu cổng của switch láng giềng (`SW1 G0/1`) nhỏ hơn `SW1 G0/2`. ✅
- **C.** `G0/1`, vì đi qua SW4 ít xung đột hơn.
- **D.** Cả `G0/0` và `G0/2` đều là Root Port.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`G0/2`)**.
- Cả 2 đường qua SW1 đều có tổng root cost = `8` và cùng đi qua láng giềng `SW1` (nên bằng cả Root Cost lẫn Neighbor Bridge ID).
- Xét tiêu chí 3 để phân xử hòa: **Port ID nhỏ nhất của SWITCH LÁNG GIỀNG (neighbor switch's port ID)**, KHÔNG phải Port ID cục bộ!
- Vì cổng của SW1 nối vào `SW3 G0/2` là `SW1 G0/1` (nhỏ hơn `SW1 G0/2` nối vào `SW3 G0/0`), nên **`SW3 G0/2`** trở thành Root Port.

### Câu 112 (Spanning Tree Quiz 5) — *Chuyển đổi từ bài tập có đáp án trong slide*

Cho sơ đồ 4 switch (tất cả đều có Priority `32769`, các cổng đều là GigabitEthernet cost = 4):
- MAC: SW1 `014A.38F1.BA81` | SW2 `193D.72DE.36E1` | SW3 `014A.3821.2981` | SW4 `83F1.2846.392F`.
- Kết nối: `SW1 G0/2 ↔ SW2 G0/1`; `SW1 G0/0 ↔ SW2 G0/2`; `SW1 G0/1 ↔ SW3 G0/0`; `SW3 G0/1 ↔ SW4 G0/0`; `SW2 G0/0 ↔ SW4 G0/1`.
Root Bridge là switch nào và các cổng bị chặn (**Non-Designated / Blocking - N**) gồm những cổng nào?

![Hình minh họa Câu 112](images/day20_q5_stp.png)

- **A.** Root Bridge: **SW3** | Các cổng Non-Designated (N): `SW2 G0/0` và `SW2 G0/1` ✅
- **B.** Root Bridge: **SW1** | Các cổng Non-Designated (N): `SW2 G0/0` và `SW2 G0/2`
- **C.** Root Bridge: **SW3** | Các cổng Non-Designated (N): `SW4 G0/1` và `SW2 G0/2`
- **D.** Root Bridge: **SW3** | Các cổng Non-Designated (N): `SW1 G0/2` và `SW4 G0/0`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Root Bridge: SW3; các cổng N: `SW2 G0/0`, `SW2 G0/1`)**.
- **Bước 1 (Root Bridge):** Cả 4 switch cùng Pri `32769`; SW3 có MAC nhỏ nhất (`014A.3821.2981`) -> **SW3** là Root Bridge (`G0/0`, `G0/1` đều là Designated - D).
- **Bước 2 (Root Port):**
  - SW1: `G0/1` nối trực tiếp SW3 (cost 4) -> **R**.
  - SW4: `G0/0` nối trực tiếp SW3 (cost 4) -> **R**.
  - SW2: có 2 đường qua SW1 (cost 8) và 1 đường qua SW4 (cost 8). Vì Bridge ID SW1 (`014A...`) < SW4 (`83F1...`), SW2 chọn đường qua SW1. Giữa 2 cổng SW1 (`G0/0` và `G0/2`), `SW1 G0/0` nhỏ hơn -> **`SW2 G0/2`** là **R**.
- **Bước 3 (Designated / Non-Designated):**
  - Liên kết `SW1 G0/2 ↔ SW2 G0/1`: SW1 có root cost = 4 < SW2 (8) -> `SW1 G0/2` = **D**, **`SW2 G0/1` = N**.
  - Liên kết `SW4 G0/1 ↔ SW2 G0/0`: SW4 có root cost = 4 < SW2 (8) -> `SW4 G0/1` = **D**, **`SW2 G0/0` = N**.

### Câu 113 (Spanning Tree Quiz 6) — *Chuyển đổi từ bài tập có đáp án trong slide*

Cho sơ đồ 4 switch:
- SW1 (`Pri 32769, MAC 014A.38F1.BA81`), SW2 (`Pri 32769, MAC 014A.3821.2981`), SW3 (`Pri 32769, MAC 193D.72DE.36E1`), SW4 (`Pri 20481, MAC 83F1.2846.392F`).
- Kết nối: `SW1 Fa2/0 ↔ SW2 Fa1/0` (100M, cost 19); `SW1 Fa1/0 ↔ SW2 Fa2/0` (100M, cost 19); `SW1 G0/1 ↔ SW3 G0/0` (1G, cost 4); `SW3 G0/1 ↔ SW4 G0/2` (1G, cost 4); `SW2 G0/0 ↔ SW4 G0/0` (1G, cost 4); `SW2 G0/1 ↔ SW4 G0/1` (1G, cost 4).
Root Bridge là switch nào, Root Port của SW1 là cổng nào, và các cổng bị chặn (**N**) là những cổng nào?

![Hình minh họa Câu 113](images/day20_q6_stp.png)

- **A.** Root Bridge: **SW4** | Root Port của SW1: `Fa2/0` | Các cổng N: `SW1 G0/1`, `SW2 G0/1`
- **B.** Root Bridge: **SW4** | Root Port của SW1: `G0/1` | Các cổng N: `SW1 Fa1/0`, `SW1 Fa2/0`, `SW2 G0/1` ✅
- **C.** Root Bridge: **SW2** | Root Port của SW1: `G0/1` | Các cổng N: `SW1 Fa1/0`, `SW2 G0/0`
- **D.** Root Bridge: **SW4** | Root Port của SW1: `G0/1` | Các cổng N: `SW2 Fa1/0`, `SW2 Fa2/0`, `SW2 G0/0`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B**.
- **Root Bridge:** **SW4** thắng vì có Priority nhỏ nhất (`20481`). Tất cả cổng của SW4 (`G0/0, G0/1, G0/2`) đều là **D**.
- **SW2:** Có 2 đường Gi trực tiếp về SW4 (cost 4). Cổng nối với `SW4 G0/0` nhỏ hơn `SW4 G0/1` nên **`SW2 G0/0` = R**, **`SW2 G0/1` = N**.
- **SW3:** `G0/1` nối trực tiếp SW4 (cost 4) -> **R**.
- **SW1:**
  - Đi qua SW3 (`SW1 G0/1 -> SW3 -> SW4`): root cost = `4 + 4 = 8`.
  - Đi qua SW2 (`SW1 Fa1/0` hoặc `Fa2/0 -> SW2 -> SW4`): root cost = `19 + 4 = 23`.
  - Do đó **`SW1 G0/1` = R** (và `SW3 G0/0` = D).
  - Trên hai đường FastEthernet nối SW1 ↔ SW2: SW2 có root cost = 4 < SW1 (8), nên `SW2 Fa1/0` và `SW2 Fa2/0` đều là **D**, còn **`SW1 Fa1/0` và `SW1 Fa2/0` đều là N**.

---

## Day 21 - Giao thức Spanning Tree STP (Phần 2: Cấu hình & STP Toolkit)
> **Slide nguồn:** [Day+21++-+STP+(Part+2).pdf](Day+21++-+STP+(Part+2).pdf)

### Câu 114 (Spanning Tree Quiz 7) — *Chuyển đổi từ bài tập CLI có đáp án trong slide*

Trong mạng đang chạy 2 VLAN là `10` và `20` (mặc định SW3 đang là Root Bridge cho cả hai VLAN). Hãy cấu hình **SW1** làm primary root cho VLAN 10 và secondary root cho VLAN 20; đồng thời cấu hình **SW2** làm primary root cho VLAN 20 và secondary root cho VLAN 10. Bộ lệnh nào đúng?

![Hình minh họa Câu 114](images/day21_q7_vlan10.png)

![Hình minh họa Câu 114 (2)](images/day21_q7_vlan20.png)

- **A.** SW1: `spanning-tree vlan 10 root primary` & `spanning-tree vlan 20 root secondary` ✅
  - SW2: `spanning-tree vlan 20 root primary` & `spanning-tree vlan 10 root secondary`
- **B.** SW1: `spanning-tree vlan 10 primary root` & `spanning-tree vlan 20 secondary root`
  - SW2: `spanning-tree vlan 20 primary root` & `spanning-tree vlan 10 secondary root`
- **C.** SW1: `spanning-tree vlan 10 priority primary` & `spanning-tree vlan 20 priority secondary`
  - SW2: `spanning-tree vlan 20 priority primary` & `spanning-tree vlan 10 priority secondary`
- **D.** SW1: `spanning-tree root primary vlan 10` & `spanning-tree root secondary vlan 20`
  - SW2: `spanning-tree root primary vlan 20` & `spanning-tree root secondary vlan 10`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**.
- Cú pháp chuẩn của Cisco IOS để tự động gán priority làm Root Bridge chính/phụ theo từng VLAN (PVST+) là:
  - `SW1(config)# spanning-tree vlan 10 root primary`
  - `SW1(config)# spanning-tree vlan 20 root secondary`
  - `SW2(config)# spanning-tree vlan 20 root primary`
  - `SW2(config)# spanning-tree vlan 10 root secondary`
- Việc chia Root Bridge cho từng VLAN giúp cân bằng tải (load-balancing) qua các đường kết nối thay vì dồn toàn bộ lưu lượng đi một đường như STP đơn VLAN (xem thêm `images/day21_q7_vlan20.png`).

### Câu 115 (Spanning Tree Quiz 8) — *Chưa có đáp án trong slide (đã giải)*

Bạn cắm một PC vào cổng switch nhưng phải mất khoảng nửa phút (30 giây) mới có thể kết nối vào mạng. HAI phương án nào có thể khắc phục vấn đề này để truy cập mạng nhanh hơn? (Chọn 2 đáp án, mỗi đáp án là một giải pháp hoàn chỉnh)

- **A.** Bật tính năng **PortFast** trên cổng switch nối tới PC. ✅
- **B.** Giảm bộ đếm thời gian **STP hello timer**.
- **C.** Giảm bộ đếm thời gian **STP forward delay timer**. ✅
- **D.** Giảm bộ đếm thời gian **STP max age timer**.

**Đáp án đúng: `A, C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A, C**.
- Khi cắm thiết bị vào cổng switch chạy STP cổ điển (802.1D), cổng phải đi qua trạng thái **Listening (15 giây)** rồi **Learning (15 giây)** — tổng cộng `2 × Forward Delay = 30 giây` trước khi chuyển sang Forwarding.
- **(A)** Bật **PortFast** giúp cổng bỏ qua ngay lập tức Listening và Learning để vào thẳng Forwarding (0 giây).
- **(C)** Giảm **Forward Delay timer** (mặc định 15 giây) sẽ rút ngắn thời gian ở hai trạng thái Listening và Learning.
- **Tại sao B, D sai:** `Hello timer` (2 giây) và `Max Age timer` (20 giây) dùng cho chu kỳ gửi BPDU và phát hiện mất BPDU, không quyết định thời gian chuyển trạng thái Listening/Learning khi cắm cáp mới.

### Câu 116 (Spanning Tree Quiz 9) — *Chưa có đáp án trong slide (đã giải)*

Bản bắt gói tin cho thấy một cổng switch có **STP Port ID** là `0x8002`. Giá trị **STP port priority** (hệ thập phân) của cổng này là bao nhiêu?

- **A.** `80`
- **B.** `32`
- **C.** `128` ✅
- **D.** `224`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`128`)**.
- STP Port ID dài 16 bit (4 ký tự hex): **byte cao (2 ký tự hex đầu)** biểu diễn **Port Priority**, còn byte thấp biểu diễn số hiệu cổng (Port Number).
- Trong `0x8002`: byte cao là `0x80` = $8 \times 16 + 0 = 128$ (giá trị mặc định của Port Priority trên Cisco), byte thấp `0x02` = cổng số 2.

### Câu 117 (Spanning Tree Quiz 10) — *Chưa có đáp án trong slide (đã giải)*

Bạn muốn đảm bảo sẽ KHÔNG xảy ra vòng lặp Layer 2 nếu người dùng tự ý cắm thêm một switch vào một cổng truy cập (switchport) của switch. Tính năng tùy chọn nào của Spanning Tree giúp đạt được điều này?

- **A.** PortFast
- **B.** Loop Guard
- **C.** Root Guard
- **D.** BPDU Guard ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (BPDU Guard)**.
- **BPDU Guard** (thường bật kèm với PortFast trên các cổng nối end host) sẽ lập tức đưa cổng vào trạng thái lỗi **`err-disabled`** (tắt cổng) nếu nhận được bất kỳ gói BPDU nào trên cổng đó (chứng tỏ có ai đó đã cắm nhầm switch vào).
- **Phân biệt:** `PortFast` chỉ bỏ qua Listening/Learning (nếu không có BPDU Guard, cắm switch vào cổng PortFast có thể gây loop); `Root Guard` chặn switch khác chiếm quyền Root Bridge; `Loop Guard` chống lỗi mất BPDU trên cổng Non-Designated.

---

## Day 22 - Giao thức Rapid STP (IEEE 802.1w)
> **Slide nguồn:** [Day+22+Slides+-+Rapid+STP.pdf](Day+22+Slides+-+Rapid+STP.pdf)

### Câu 118 (RSTP Quiz 1) — *Chuyển đổi từ sơ đồ bài tập có đáp án trong slide*

Cho mạng RSTP gồm 4 switch (tất cả đều có `Pri 32769`):
- SW1 (MAC `a.a.a`) nối `G0/0 ↔ SW2 G0/0` (SW2 MAC `b.b.b`), nối `G0/1 ↔ SW3 G0/2` (SW3 MAC `c.c.c`).
- SW2 nối `G0/1 ↔ SW4 G0/1` (SW4 MAC `d.d.d`).
- Dưới cùng có một **Hub** nối chung 3 cổng: `SW3 G0/0`, `SW3 G0/1` và `SW4 G0/0`.
Trong mạng RSTP này, vai trò (port role) của các cổng **`SW3 G0/0`**, **`SW3 G0/1`** và **`SW4 G0/0`** lần lượt là gì?

![Hình minh họa Câu 118](images/day22_q1_rstp.png)

- **A.** `SW3 G0/0`: Designated | `SW3 G0/1`: Backup | `SW4 G0/0`: Alternate ✅
- **B.** `SW3 G0/0`: Root | `SW3 G0/1`: Alternate | `SW4 G0/0`: Backup
- **C.** `SW3 G0/0`: Backup | `SW3 G0/1`: Designated | `SW4 G0/0`: Alternate
- **D.** `SW3 G0/0`: Designated | `SW3 G0/1`: Alternate | `SW4 G0/0`: Backup

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**.
- **SW1** là Root Bridge (`a.a.a` nhỏ nhất). `SW2 G0/0`, `SW3 G0/2`, `SW4 G0/1` là Root Port (SW4 chọn qua SW2 vì `b.b.b < c.c.c`).
- Trên phân đoạn dùng chung (Hub) nối `SW3 G0/0`, `SW3 G0/1` và `SW4 G0/0`:
  - SW3 có root cost = 4 < SW4 (8), nên SW3 giữ vai trò **Designated (D)** trên phân đoạn đó. Vì cổng `G0/0` có Port ID nhỏ hơn `G0/1`, **`SW3 G0/0` = Designated (D)**.
  - **`SW3 G0/1`** nhận BPDU ưu thế hơn từ *chính switch SW3* (qua Hub) -> vai trò **Backup (B)** (cổng dự phòng cho chính cổng Designated trên cùng switch).
  - **`SW4 G0/0`** nhận BPDU ưu thế hơn từ *switch khác (SW3)* -> vai trò **Alternate (A)** (đường dự phòng tới Root Bridge).

### Câu 119 (RSTP Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Những tính năng tùy chọn nào của chuẩn IEEE 802.1D (Classic STP) đã được tích hợp sẵn vào chuẩn IEEE 802.1w (RSTP) và giúp các cổng chuyển sang trạng thái forwarding một cách nhanh chóng? (Chọn 3 đáp án)

- **A.** Root Guard
- **B.** PortFast ✅
- **C.** BPDU Guard
- **D.** UplinkFast ✅
- **E.** BackboneFast ✅
- **F.** Loop Guard
- **G.** RootFast

**Đáp án đúng: `B, D, E`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B, D, E (PortFast, UplinkFast, BackboneFast)**.
- Chuẩn RSTP (802.1w) tích hợp sẵn 3 cơ chế tăng tốc hội tụ của STP cổ điển:
  - **PortFast** -> trở thành khái niệm **Edge port** trong RSTP.
  - **UplinkFast** -> thay thế bởi **Alternate port** (chuyển dự phòng tức thì khi mất Root Port).
  - **BackboneFast** -> tích hợp cơ chế phát hiện gián tiếp qua việc tất cả các switch chủ động phát BPDU mỗi 2 giây.
- Còn `Root Guard`, `BPDU Guard`, `Loop Guard` vẫn là các tính năng bảo vệ tùy chọn cấu hình thêm (`RootFast` không tồn tại).

### Câu 120 (RSTP Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Bạn muốn cấu hình một cổng edge port trong RSTP (802.1w) trên switch Cisco để các máy trạm nối vào có thể gửi lưu lượng qua mạng ngay lập tức. Bạn nên sử dụng lệnh nào?

- **A.** `SW1(config-if)# spanning-tree link-type edge`
- **B.** `SW1(config-if)# spanning-tree mode edge`
- **C.** `SW1(config-if)# spanning-tree link-type portfast`
- **D.** `SW1(config-if)# spanning-tree portfast` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`SW1(config-if)# spanning-tree portfast`)**.
- Trong Cisco IOS (theo Day 22 p23), mặc dù chuẩn 802.1w gọi là *edge port*, lệnh cấu hình trên cổng của switch Cisco vẫn dùng từ khóa **`spanning-tree portfast`** (chỉ có `link-type point-to-point` và `link-type shared`, không có `link-type edge`).

### Câu 121 (RSTP Quiz 4) — *Chuyển đổi từ sơ đồ bài tập có đáp án trong slide*

Cho sơ đồ mạng RSTP:
- **SW1** (`Pri 4097, MAC 1.1.1`) nối PC tại `G0/0`, nối `SW2 G0/0` tại `G0/0`, nối song song tới SW3 (`SW1 G0/2 ↔ SW3 G0/1` và `SW1 G0/1 ↔ SW3 G0/2`).
- **SW3** (`Pri 8193, MAC 3.3.3`) nối PC tại `G0/3`, nối `SW4 G0/0` tại `G0/0`.
- **SW2** (`Pri 32769, MAC 2.2.2`) nối PC tại `G0/3`, và có 2 cổng `G0/1`, `G0/2` cùng cắm vào một **Hub** nối tới `SW4 G0/1`.
- **SW4** (`Pri 32769, MAC 4.4.4`) nối PC tại `G0/2`.
Nhận định nào sau đây mô tả ĐÚNG Root Bridge, vai trò cổng trên SW2/SW3/SW4 và loại liên kết (link type) của các kết nối?

![Hình minh họa Câu 121](images/day22_q4_rstp.png)

- **A.** Root: **SW1** | `SW3 G0/2`: Root, `SW3 G0/1`: Alternate | `SW2 G0/1`: Designated, `SW2 G0/2`: Backup | `SW4 G0/1`: Alternate | Các cổng nối PC: Edge (`e`); SW-SW trực tiếp: Point-to-point (`p`); qua Hub: Shared (`s`) ✅
- **B.** Root: **SW1** | `SW3 G0/1`: Root, `SW3 G0/2`: Backup | `SW2 G0/1`: Designated, `SW2 G0/2`: Alternate | `SW4 G0/1`: Backup | Tất cả các cổng đều là Point-to-point (`p`)
- **C.** Root: **SW3** | `SW1 G0/1`: Root, `SW3 G0/2`: Designated | `SW2 G0/2`: Backup | `SW4 G0/0`: Alternate | Các cổng nối Hub là Edge (`e`)
- **D.** Root: **SW1** | `SW3 G0/2`: Root, `SW3 G0/1`: Backup | `SW2 G0/2`: Backup | `SW4 G0/1`: Root | Các cổng nối PC là Shared (`s`)

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**.
- **Root Bridge:** **SW1** (`Pri 4097` nhỏ nhất).
- **Vai trò cổng:**
  - `SW3`: 2 đường trực tiếp tới SW1 -> dùng Port ID của láng giềng SW1 (`SW1 G0/1` < `SW1 G0/2`) -> **`SW3 G0/2` = Root (R)**, **`SW3 G0/1` = Alternate (A)**.
  - `SW2`: **`G0/0` = R**. Giữa SW2 và SW4 qua Hub: SW2 cost 4 < SW4 (8), nên **`SW2 G0/1` = Designated (D)**, **`SW2 G0/2` = Backup (B)** (nhận BPDU từ chính SW2 qua Hub), và **`SW4 G0/1` = Alternate (A)** (nhận BPDU từ SW2).
  - `SW4`: **`G0/0` = R** (cost 8 qua SW3, `SW3 8193` < `SW2 32769`).
- **Link type RSTP:**
  - Các cổng nối tới PC (`SW1 G0/0`, `SW2 G0/3`, `SW3 G0/3`, `SW4 G0/2`): **Edge (`e`)**.
  - Kết nối switch–switch full-duplex trực tiếp (`SW1–SW2`, `SW1–SW3`, `SW3–SW4`): **Point-to-point (`p`)**.
  - Các cổng nối qua Hub half-duplex (`SW2 G0/1, G0/2` và `SW4 G0/1`): **Shared (`s`)**.

---

## Day 23 - Gộp kênh EtherChannel (Link Aggregation)
> **Slide nguồn:** [Day+23+Slides+-+EtherChannel.pdf](Day+23+Slides+-+EtherChannel.pdf)

### Câu 122 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Những tổ hợp chế độ `channel-group mode` nào sau đây giữa hai switch sẽ hình thành nên một **EtherChannel hoạt động được**? (Chọn 3 đáp án)

- **A.** `on` - `on` ✅
- **B.** `passive` - `passive`
- **C.** `desirable` - `auto` ✅
- **D.** `auto` - `auto`
- **E.** `active` - `desirable`
- **F.** `on` - `desirable`
- **G.** `active` - `active` ✅

**Đáp án đúng: `A, C, G`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A, C, G**.
  - **(A) `on - on`:** Static EtherChannel (không đàm phán), hai đầu đều ép `on` -> hoạt động.
  - **(C) `desirable - auto`:** Giao thức PAgP (Cisco), `desirable` chủ động đàm phán với `auto` -> hoạt động.
  - **(G) `active - active`:** Giao thức LACP (chuẩn mở 802.3ad), cả hai chủ động -> hoạt động.
- **Tại sao B, D, E, F sai:** `passive - passive` (LACP) và `auto - auto` (PAgP) đều chờ bên kia chủ động nên không gộp được; `active - desirable` khác giao thức (LACP vs PAgP); `on - desirable` (tĩnh vs động) không tạo EtherChannel.

### Câu 123 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Trong kết quả lệnh `show etherchannel summary`, bạn thấy các cổng vật lý trong EtherChannel bạn vừa cấu hình có cờ `(P)` bên cạnh. Ký hiệu `(P)` này có nghĩa là gì?

- **A.** Các cổng đang ở chế độ LACP Passive.
- **B.** Các cổng đã được gộp thành công vào trong port-channel (`bundled in port-channel`). ✅
- **C.** Các cổng đang tạm dừng chờ cấu hình EtherChannel ở switch bên kia.
- **D.** EtherChannel này là Layer 2 EtherChannel.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B**. Trong bảng mã cờ của lệnh `show etherchannel summary`, **`P`** viết tắt của **bundled in port-channel** (cổng vật lý đã gộp vào kênh thành công). (Cờ Layer 2 là `S`, Layer 3 là `R`, hoạt động là `U`).

### Câu 124 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Những thông số nào của các cổng thành viên (member interfaces) phải khớp nhau để tạo thành EtherChannel? (Chọn 2 đáp án)

- **A.** Interface ID (số hiệu cổng)
- **B.** Địa chỉ IP
- **C.** Tốc độ cổng (Interface speed) ✅
- **D.** Chế độ switchport (`access` / `trunk`) ✅

**Đáp án đúng: `C, D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C, D**. Để gộp các cổng vào EtherChannel, các cổng thành viên phải trùng nhau về: **tốc độ (speed)**, **chế độ song công (duplex)**, **chế độ switchport (`access` hoặc `trunk`)**, **cùng access VLAN** (nếu access) hoặc **cùng native/allowed VLAN** (nếu trunk).
- **Tại sao A, B sai:** Số hiệu cổng có thể khác nhau giữa hai switch (vd `G0/0-1` nối với `G0/2-3`), và các cổng thành viên Layer 2 không có địa chỉ IP (nếu Layer 3 EtherChannel thì IP gán trên `Port-channel`, không gán trên từng cổng vật lý).

---

## Day 24 - Định tuyến động (Dynamic Routing)
> **Slide nguồn:** [Day+24+Slides+-+Dynamic+Routing.pdf](Day+24+Slides+-+Dynamic+Routing.pdf)

### Câu 125 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

R1 học được 4 tuyến đường tới cùng mạng đích `192.168.1.0/24` thông qua 4 giao thức định tuyến khác nhau: RIP, EIGRP, OSPF và IS-IS. Tuyến đường nào sẽ được đưa vào bảng định tuyến (routing table)?

- **A.** Chỉ tuyến RIP
- **B.** Chỉ tuyến EIGRP ✅
- **C.** Chỉ tuyến OSPF
- **D.** Chỉ tuyến IS-IS
- **E.** Cả RIP và EIGRP vì đều là giao thức distance vector
- **F.** Cả OSPF và IS-IS vì đều là giao thức link state
- **G.** Cả 4 tuyến đều được đưa vào bảng định tuyến

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Chỉ tuyến EIGRP)**.
- Khi học cùng một prefix đích từ nhiều giao thức định tuyến khác nhau, router chọn giao thức có **Administrative Distance (AD) nhỏ nhất** (đáng tin cậy nhất):
  - **EIGRP:** AD = **90** (nhỏ nhất -> thắng!)
  - **OSPF:** AD = **110**
  - **IS-IS:** AD = **115**
  - **RIP:** AD = **120**

### Câu 126 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Loại giao thức định tuyến nào còn được mệnh danh là "định tuyến theo tin đồn" (`routing by rumor`)?

- **A.** Các giao thức Link state
- **B.** Các giao thức Path vector
- **C.** Các giao thức Distance vector ✅
- **D.** Các giao thức Interior gateway (IGP)

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Distance vector protocols)**. Trong giao thức Distance Vector (như RIP, EIGRP), mỗi router chỉ biết thông tin mạng thông qua những gì router láng giềng gửi sang (không tự xây dựng bản đồ toàn mạng như Link State), do đó được gọi là "routing by rumor".

### Câu 127 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

R1 học được 2 tuyến đường tới mạng `172.16.0.0/16` qua giao thức RIP: một tuyến qua next-hop `10.0.0.1` và tuyến kia qua `10.1.0.1`. Cả hai tuyến đều có metric là 5 hop. Tuyến nào sẽ được đưa vào bảng định tuyến?

- **A.** Cả hai tuyến (Equal-Cost Multi-Path - ECMP) ✅
- **B.** Chỉ tuyến qua `10.0.0.1`
- **C.** Chỉ tuyến qua `10.1.0.1`
- **D.** Không tuyến nào được thêm vì giá trị AD của RIP quá cao

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Both routes)**. Khi cùng một giao thức định tuyến có nhiều đường đi tới cùng đích với **metric bằng nhau** (5 hop), router sẽ cài đặt cả hai vào bảng định tuyến để thực hiện cân bằng tải **ECMP (Equal-Cost Multi-Path)** (mặc định Cisco cho phép tối đa 4 đường ECMP).

---

## Day 25 - Giao thức RIP & EIGRP (RIP & EIGRP)
> **Slide nguồn:** [Day+25+Slides+-+RIP+&+EIGRP.pdf](Day+25+Slides+-+RIP+&+EIGRP.pdf)

### Câu 128 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

R1 và R2 cùng sử dụng giao thức RIP để chia sẻ thông tin định tuyến. R1 có một tuyến mặc định (default route) ra Internet và bạn muốn R1 quảng bá tuyến mặc định này sang cho R2. Bạn nên dùng lệnh nào?

- **A.** `R1(config-router)# default-information originate` ✅
- **B.** `R1(config-router)# network 203.0.113.0`
- **C.** `R2(config)# ip route 0.0.0.0 0.0.0.0 10.0.12.1`
- **D.** `R2(config-router)# default-information originate`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`R1(config-router)# default-information originate`)**.
- Để router có kết nối Internet (R1) quảng bá default route qua RIP (hoặc OSPF) cho các router khác (R2), phải nhập lệnh `default-information originate` trong mode cấu hình router (`router rip`) **trên chính R1**.

### Câu 129 (Quiz 2) — *Có slide hướng dẫn giải ngay sau câu hỏi*

Cổng `G1/0` của R1 có IP `172.20.20.17` và cổng `G2/0` có IP `172.26.20.12`. Lệnh `network` nào dưới đây sẽ kích hoạt EIGRP trên **cả hai** cổng giao tiếp này?

- **A.** `R1(config-router)# network 128.0.0.0 127.255.255.255` ✅
- **B.** `R1(config-router)# network 172.16.0.0 0.0.255.255`
- **C.** `R1(config-router)# network 172.20.0.0 0.0.127.255`
- **D.** `R1(config-router)# network 172.20.0.0 0.3.255.255`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`network 128.0.0.0 127.255.255.255`)**.
- Quy tắc wildcard mask: `0` = bắt buộc khớp, `1` = không cần khớp.
  - **A (`128.0.0.0 127.255.255.255`):** `128 = 10000000`, mask `127 = 01111111` -> chỉ bắt buộc bit đầu tiên bằng `1` (tức dải `128.0.0.0` – `255.255.255.255`). Cả `172.20.20.17` và `172.26.20.12` đều bắt đầu bằng `172` (`10101100`, bit đầu là `1`) -> **khớp cả hai**!
  - **B (`172.16.0.0 0.0.255.255`):** Bắt buộc octet 2 phải là `16` -> không khớp `.20.` hay `.26.`.
  - **C (`172.20.0.0 0.0.127.255`):** Bắt buộc octet 2 phải là `20` -> không khớp `.26.`.
  - **D (`172.20.0.0 0.3.255.255`):** Chỉ khớp octet 2 từ `20` đến `23` -> không khớp `26`.

### Câu 130 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Thứ tự ưu tiên đúng khi xác định **EIGRP Router ID** trên router Cisco là gì?

- **A.** IP cổng loopback cao nhất -> IP cổng vật lý cao nhất -> Cấu hình thủ công
- **B.** IP cổng vật lý cao nhất -> IP cổng loopback cao nhất -> Cấu hình thủ công
- **C.** Cấu hình thủ công -> IP cổng vật lý cao nhất -> IP cổng loopback cao nhất
- **D.** Cấu hình thủ công -> IP cổng loopback cao nhất -> IP cổng vật lý cao nhất ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D**. Thứ tự ưu tiên chọn Router ID trong cả EIGRP và OSPF luôn là:
  1. **Cấu hình thủ công** (`eigrp router-id x.x.x.x`).
  2. **Địa chỉ IP cao nhất của cổng Loopback** đang hoạt động (`up/up`).
  3. **Địa chỉ IP cao nhất của cổng vật lý** đang hoạt động (`up/up`).

---

## Day 26 - Giao thức OSPF (Phần 1: Khái niệm vùng & Cấu hình cơ bản)
> **Slide nguồn:** [Day+26+Slides+-+OSPF+(Part+1).pdf](Day+26+Slides+-+OSPF+(Part+1).pdf)

### Câu 131 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Những phát biểu nào sau đây về OSPF là **KHÔNG ĐÚNG**? (Chọn 2 đáp án)

- **A.** Trong mạng OSPF đa vùng (multi-area), mọi vùng không phải backbone phải có một ABR nối với Area 0.
- **B.** Mạng OSPF đơn vùng (single-area) bắt buộc phải sử dụng Area 0. ✅
- **C.** Hai router OSPF có Process ID khác nhau vẫn có thể trở thành láng giềng OSPF.
- **D.** Số hiệu OSPF area phải được chỉ định trong câu lệnh `network`.
- **E.** Một ASBR kết nối mạng OSPF nội bộ với các mạng bên ngoài miền OSPF.
- **F.** Số hiệu OSPF Process ID phải trùng với số hiệu Area. ✅

**Đáp án đúng: `B, F`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng (các câu SAI): B, F**.
  - **(B) SAI:** Với mạng OSPF đơn vùng (single-area), dù *khuyến nghị* dùng Area 0 nhưng **không bắt buộc** — bạn có thể dùng bất kỳ số area nào (vd Area 1) và mạng vẫn chạy bình thường. Chỉ khi mở rộng sang **multi-area** thì mới bắt buộc có Area 0 làm backbone.
  - **(F) SAI:** OSPF Process ID là số hiệu cục bộ trên từng router, hoàn toàn độc lập và **không cần** trùng với số hiệu Area hay trùng với router láng giềng.
  - Các câu **A, C, D, E** đều ĐÚNG.

### Câu 132 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Bạn muốn kích hoạt OSPF trên cả hai cổng `G0/1` và `G0/2` của R1 chỉ bằng **một câu lệnh duy nhất**:
- `G0/1` IP: `10.0.12.1/28`
- `G0/2` IP: `10.0.13.1/26`
Bạn nên sử dụng lệnh nào dưới đây trên R1?

- **A.** `R1(config-router)# network 10.0.12.0 0.0.0.255 area 0`
- **B.** `R1(config-router)# network 10.0.12.0 0.0.0.254 area 0`
- **C.** `R1(config-router)# network 10.0.12.0 0.0.1.255 area 0` ✅
- **D.** `R1(config-router)# network 10.0.8.0 0.0.3.255 area 0`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`R1(config-router)# network 10.0.12.0 0.0.1.255 area 0`)**.
- Phân tích wildcard mask ở octet thứ 3 (`12` và `13`):
  - `12 = 00001100`, `13 = 00001101` -> khác nhau đúng 1 bit cuối cùng (bit trọng số `1`).
  - Do đó wildcard mask cần đặt là `0.0.1.255` với địa chỉ gốc `10.0.12.0`, khớp dải `10.0.12.0` – `10.0.13.255` (bao gồm cả `10.0.12.1` trên `G0/1` và `10.0.13.1` trên `G0/2`).
- Loại các đáp án còn lại:
  - **A (`10.0.12.0 0.0.0.255`)**: chỉ khớp `10.0.12.0` – `10.0.12.255` (bỏ sót `G0/2`).
  - **B (`10.0.12.0 0.0.0.254`)**: giữ cố định bit chẵn cuối cùng ở octet 4 nên không bao phủ được dải `.13.` ở octet 3.
  - **D (`10.0.8.0 0.0.3.255`)**: `8 = 00001000`, `8 + 3 = 11` nên chỉ khớp `10.0.8.0` – `10.0.11.255`, không chứa `.12.` và `.13.`.

### Câu 133 (Quiz 3) — *Chuyển đổi từ sơ đồ bài tập có đáp án trong slide*

Cho mô hình mạng OSPF đa vùng:
- Area 0 (Backbone): chứa 2 switch nối 1 router biên nối ra đám mây Internet, cùng với 3 router nằm ở ranh giới nối xuống các vùng:
  - Router ranh giới 1 nằm giữa Area 0 và Area 1 (bên dưới Area 1 có thêm 3 router nội vùng).
  - Router ranh giới 2 nằm giữa Area 0 và Area 2 (bên dưới Area 2 có thêm 2 router nội vùng).
  - Router ranh giới 3 nằm giữa Area 0 và Area 3 (bên dưới Area 3 có thêm 3 router nội vùng).
Số lượng Backbone router, ABR và ASBR trong mạng này lần lượt là bao nhiêu?

![Hình minh họa Câu 133](images/day26_q3_ospf_areas.png)

- **A.** Backbone router: 4 | ABR: 3 | ASBR: 1 ✅
- **B.** Backbone router: 1 | ABR: 3 | ASBR: 1
- **C.** Backbone router: 4 | ABR: 4 | ASBR: 0
- **D.** Backbone router: 3 | ABR: 3 | ASBR: 1

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (4 Backbone router, 3 ABR, 1 ASBR)**.
  - **Backbone router:** Mọi router có ít nhất 1 cổng thuộc **Area 0** -> gồm router biên nối Internet + 3 router nối giữa Area 0 với Area 1, 2, 3 = **4 router**.
  - **ABR (Area Border Router):** Router có cổng nằm trong ít nhất 2 area khác nhau (kết nối Area 0 với các non-backbone area) -> có **3 ABR** (nối Area 0 với Area 1, 2, 3).
  - **ASBR (Autonomous System Boundary Router):** Router có kết nối ra ngoài miền OSPF (tới Internet/cloud) -> có **1 ASBR**.

### Câu 134 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Nhóm lệnh nào dưới đây sẽ biến R1 thành một **OSPF ASBR** (Autonomous System Boundary Router)?

- **A.** `R1(config-router)# network 10.0.0.0 0.0.0.255 area 0`
  - `R1(config-router)# network 10.0.1.0 0.0.0.255 area 1`
- **B.** `R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2` ✅
  - `R1(config)# router ospf 1`
  - `R1(config-router)# default-information originate`
- **C.** `R1(config-router)# network 0.0.0.0 255.255.255.255 area 0`
- **D.** `R1(config-router)# default-route originate`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B**.
- Để trở thành **ASBR**, router phải phân phối tuyến từ bên ngoài miền OSPF (ví dụ default route tĩnh hoặc giao thức định tuyến khác) vào OSPF. Cấu hình static default route rồi dùng `default-information originate` trong `router ospf 1` làm R1 trở thành ASBR.
- **Tại sao A, C, D sai:** A làm R1 thành **ABR** (nối Area 0 và Area 1); C chỉ bật OSPF trên tất cả mọi cổng vào Area 0; D sai tên lệnh.

### Câu 135 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

Lệnh nào dùng để cấu hình thủ công **OSPF Router ID** trên router Cisco?

- **A.** `R1(config-router)# router-id 1.1.1.1` ✅
- **B.** `R1(config-router)# ospf router-id 1.1.1.1`
- **C.** `R1(config)# interface loopback0` rồi `ip address 1.1.1.1 255.255.255.255`
- **D.** `R1(config-router)# ospf router id 1.1.1.1`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`R1(config-router)# router-id 1.1.1.1`)**.
- Trong chế độ `router ospf <process-id>`, lệnh cấu hình Router ID thủ công là `router-id <A.B.C.D>` (không có chữ `ospf` phía trước).

---

## Day 27 - Giao thức OSPF (Phần 2: Trạng thái láng giềng & Cost)
> **Slide nguồn:** [Day+27+Slides+-+OSPF+(Part+2).pdf](Day+27+Slides+-+OSPF+(Part+2).pdf)

### Câu 136 (Quiz 1) — *Chuyển đổi từ bài tập sắp xếp có đáp án trong slide*

Thứ tự đúng của **7 trạng thái thiết lập quan hệ láng giềng OSPF** (OSPF neighbor states) từ lúc bắt đầu đến khi hoàn tất đồng bộ LSDB là gì?

- **A.** Down -> Init -> 2-Way -> Exstart -> Exchange -> Loading -> Full ✅
- **B.** Down -> 2-Way -> Init -> Exstart -> Exchange -> Loading -> Full
- **C.** Down -> Init -> 2-Way -> Exchange -> Exstart -> Loading -> Full
- **D.** Init -> Down -> 2-Way -> Exstart -> Loading -> Exchange -> Full

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`Down -> Init -> 2-Way -> Exstart -> Exchange -> Loading -> Full`)**.
  1. **Down:** Chưa nhận Hello nào.
  2. **Init:** Đã nhận Hello từ láng giềng nhưng chưa thấy Router ID của mình trong đó.
  3. **2-Way:** Thấy Router ID của mình trong Hello của láng giềng (hai chiều thông suốt; bầu DR/BDR ở bước này nếu cần).
  4. **Exstart:** Bầu Master/Slave qua gói DBD rỗng để bắt đầu trao đổi LSDB.
  5. **Exchange:** Trao đổi các gói DBD mô tả tóm tắt LSDB.
  6. **Loading:** Gửi LSR / LSU / LSAck để tải các LSA còn thiếu.
  7. **Full:** LSDB giữa hai router đã đồng bộ hoàn toàn.

### Câu 137 (Quiz 2) — *Có công thức gợi ý trong slide*

Phát biểu nào sau đây về giá trị **OSPF default cost** (với băng thông tham chiếu mặc định = 100 Mbps) là **ĐÚNG**?

- **A.** Mọi cổng giao tiếp đều có cùng giá trị cost.
- **B.** Cổng Ethernet (10 Mbps) và FastEthernet (100 Mbps) có cùng giá trị cost.
- **C.** Cổng FastEthernet (100 Mbps), Gigabit Ethernet (1 Gbps) và 10Gig Ethernet (10 Gbps) có cùng giá trị cost. ✅
- **D.** Cổng Ethernet, FastEthernet, Gigabit Ethernet và 10Gig Ethernet đều có cùng giá trị cost.

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C**. Công thức mặc định: $\text{Cost} = \text{Reference Bandwidth (100 Mbps)} / \text{Interface Bandwidth}$ (mọi giá trị `< 1` đều được làm tròn thành **1**):
  - Ethernet (10 Mbps): `100 / 10 = 10`
  - FastEthernet (100 Mbps): `100 / 100 = 1`
  - GigabitEthernet (1000 Mbps): `100 / 1000 = 0.1 -> 1`
  - 10Gig Ethernet (10000 Mbps): `100 / 10000 = 0.01 -> 1`
- Như vậy **FastEthernet, Gigabit Ethernet và 10Gig Ethernet** đều có cùng cost mặc định bằng **1** (đây là lý do cần tăng `auto-cost reference-bandwidth` trong mạng hiện đại).

### Câu 138 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Trong trạng thái láng giềng OSPF nào thì vai trò **Master và Slave** được quyết định?

- **A.** Exstart ✅
- **B.** 2-way
- **C.** Exchange
- **D.** Loading

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Exstart)**. Trong trạng thái **Exstart**, hai router trao đổi các gói DBD đầu tiên để bầu router có **Router ID cao hơn** làm **Master** (điều khiển quá trình đồng bộ số thứ tự DBD với Slave).

### Câu 139 (Quiz 4) — *Có gợi ý công thức tính trong slide*

Lệnh nào dưới đây có thể dùng để khiến một cổng **FastEthernet (100 Mbps)** có giá trị **OSPF cost = 100**?

- **A.** `R1(config-router)# auto-cost reference-bandwidth 100`
- **B.** `R1(config-router)# auto-cost reference-bandwidth 1000`
- **C.** `R1(config-router)# auto-cost reference-bandwidth 10000` ✅
- **D.** `R1(config-router)# auto-cost reference-bandwidth 100000`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`auto-cost reference-bandwidth 10000`)**.
- Lệnh `auto-cost reference-bandwidth` nhận đơn vị **Mbps**.
- Để cổng FastEthernet (100 Mbps) có Cost = 100: $\text{Reference Bandwidth} = \text{Cost} \times \text{Interface Bandwidth} = 100 \times 100 = 10000\text{ Mbps}$ (tức 10 Gbps).

### Câu 140 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

Giá trị mặc định của bộ đếm thời gian **OSPF Hello / Dead timers** trên kết nối Ethernet (mạng Broadcast) là bao nhiêu giây?

- **A.** Hello: 2, Dead: 20
- **B.** Hello: 10, Dead: 40 ✅
- **C.** Hello: 30, Dead: 120
- **D.** Hello: 60, Dead: 180

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Hello: 10 giây, Dead: 40 giây)**.
- Trên mạng Ethernet (Broadcast) và Point-to-Point, Hello mặc định là **10 giây**, và Dead timer mặc định gấp 4 lần Hello là **40 giây**.

---

## Day 28 - Giao thức OSPF (Phần 3: Network Types, DR/BDR & LSA)
> **Slide nguồn:** [Day+28+Slides+-+OSPF+(Part+3).pdf](Day+28+Slides+-+OSPF+(Part+3).pdf)

### Câu 141 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Phương án nào nêu đúng một đặc điểm của kiểu mạng **OSPF Point-to-Point** khác biệt so với kiểu mạng **OSPF Broadcast**?

- **A.** Có tổ chức bầu chọn DR/BDR.
- **B.** Không tổ chức bầu chọn DR/BDR. ✅
- **C.** Các router láng giềng được phát hiện tự động (dynamically discovered).
- **D.** Các router láng giềng không được phát hiện tự động.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Không bầu chọn DR/BDR)**.
- Trên mạng **Point-to-Point** chỉ có đúng 2 thiết bị nên **không cần bầu DR/BDR** (hai router thiết lập thẳng trạng thái `FULL` với nhau); cả hai kiểu Broadcast và Point-to-Point đều tự động phát hiện láng giềng qua multicast `224.0.0.5`.

### Câu 142 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Trong một mạng OSPF Broadcast có **5 router** kết nối cùng nhau, và R1 đang là **DR** trên cổng `G0/0` của nó. R1 có bao nhiêu quan hệ kề **FULL** (FULL OSPF adjacencies) trên cổng đó?

- **A.** 1, chỉ với BDR.
- **B.** 2, với DR và BDR.
- **C.** 4, với tất cả các láng giềng. ✅
- **D.** 5, với tất cả các router kết nối trên phân đoạn.

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (4, với tất cả các láng giềng)**.
- Trong mạng Broadcast, chỉ các **DROther** mới dừng ở `2-WAY` với nhau; còn **DR và BDR** thiết lập quan hệ **`FULL`** với **tất cả** các router khác trên phân đoạn mạng đó. Vì có 5 router (gồm R1 và 4 router còn lại), R1 có **4** quan hệ `FULL`.

### Câu 143 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Những điều kiện nào sau đây là **bắt buộc** để các router có thể trở thành **láng giềng OSPF (OSPF neighbors)**? (Chọn 2 đáp án)

- **A.** Bộ đếm thời gian Hello và Dead phải khớp nhau. ✅
- **B.** Số hiệu OSPF Process ID phải khớp nhau.
- **C.** OSPF Router ID phải khớp nhau.
- **D.** Các cổng giao tiếp phải nằm trong cùng một Area. ✅
- **E.** Các cổng giao tiếp phải nằm ở các Area khác nhau.
- **F.** Các cổng giao tiếp phải nằm ở các Subnet khác nhau.

**Đáp án đúng: `A, D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A, D**.
- Để thiết lập láng giềng OSPF, hai đầu phải khớp: **Area ID (D)**, **Hello/Dead timers (A)**, **Subnet/Mask**, **Authentication**, **MTU** (để đạt Full), và **Router ID phải KHÁC NHAU (duy nhất)** (loại C). Process ID (B) chỉ mang tính cục bộ nên không cần khớp.

### Câu 144 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Loại gói **OSPF LSA** nào chỉ được tạo ra bởi **DR** của một mạng đa truy nhập (multi-access network) như kiểu mạng Broadcast?

- **A.** Type 1 (Router LSA)
- **B.** Type 2 (Network LSA) ✅
- **C.** Type 3 (Summary LSA)
- **D.** Type 5 (AS External LSA)

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Type 2 - Network LSA)**. LSA Type 2 được tạo riêng bởi **DR** trên các mạng multi-access (Broadcast/NBMA) để mô tả các router đang kết nối vào phân đoạn đó. (Type 1 do mọi router OSPF tạo; Type 3 do ABR tạo; Type 5 do ASBR tạo).

### Câu 145 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

R1 đang nối vào một mạng OSPF Broadcast trên cổng `G0/0`. Hiện tại **R4 là DR** và **R3 là BDR**. Mọi router trên phân đoạn đang dùng OSPF priority mặc định (= 1). Bạn nhập lệnh `ip ospf priority 100` trên cổng `G0/0` của R1 để muốn biến R1 thành DR. Hai phát biểu nào sau đây là **ĐÚNG** ngay sau khi bạn thực hiện thay đổi này? (Chọn 2 đáp án)

- **A.** R1 trở thành DR ngay lập tức.
- **B.** R1 trở thành BDR ngay lập tức.
- **C.** R1 vẫn là DROther vì priority 100 chưa đủ cao.
- **D.** Nếu bạn chạy lệnh `clear ip ospf process` trên R4, R1 sẽ trở thành BDR. ✅
- **E.** Nếu bạn chạy lệnh `clear ip ospf process` trên R4, R1 sẽ trở thành DR.
- **F.** Vai trò DR và BDR của mạng hiện không thay đổi. ✅

**Đáp án đúng: `D, F`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D, F**.
  - **(F) ĐÚNG:** Quá trình bầu chọn DR/BDR trong OSPF **không có tính chiếm quyền (non-preemptive)**. Khi mạng đã có DR (R4) và BDR (R3), việc tăng priority của R1 lên 100 sẽ **không làm thay đổi** DR/BDR hiện tại.
  - **(D) ĐÚNG (và E SAI):** Nếu khởi động lại OSPF trên R4 (`clear ip ospf process` trên R4), R4 ngưng làm DR -> theo quy tắc OSPF (Day 28 p13), **BDR hiện tại (R3) tự động được thăng lên làm DR mới**, sau đó một cuộc bầu chọn mới chỉ diễn ra cho vị trí **BDR**! Lúc này R1 có priority 100 (cao nhất trong các router còn lại) nên **R1 sẽ trở thành BDR**, chứ không nhảy lên thẳng làm DR.

---

## Day 29 - Giao thức dự phòng Gateway FHRP (First Hop Redundancy Protocols)
> **Slide nguồn:** [Day+29+-+First+Hop+Redundancy+Protocols.pdf](Day+29+-+First+Hop+Redundancy+Protocols.pdf)

### Câu 146 (Quiz 1) — *Có đáp án trong slide*

Địa chỉ nào dưới đây là địa chỉ MAC ảo (virtual MAC) hợp lệ của giao thức **HSRP phiên bản 1 (v1)**?

- **A.** `0000.0c9f.fa01`
- **B.** `0000.0c07.0101`
- **C.** `0000.0c9f.f001`
- **D.** `0000.0c07.acab` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`0000.0c07.acab`)**.
- Định dạng MAC ảo của **HSRP version 1** là `0000.0c07.acXX` (với `XX` là số HSRP group ở hệ hex, ví dụ `0xAB = 171`).
- Lưu ý phân biệt:
  - **HSRP v2**: `0000.0c9f.fXXX` (`f000`–`ffff`, tức là `0000.0c9f.f001` thuộc **HSRP v2**, không phải v1; `fa01` thuộc vùng IPv6 HSRP v2 hoặc khác v1).
  - **VRRP**: `0000.5e00.01XX`.

### Câu 147 (Quiz 2) — *Có đáp án trong slide*

Địa chỉ nào dưới đây là địa chỉ MAC ảo (virtual MAC) hợp lệ của giao thức **VRRP**?

- **A.** `0000.5e00.010a` ✅
- **B.** `0007.b400.0101`
- **C.** `0000.0c9f.ffff`
- **D.** `0001.5e00.5e01`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`0000.5e00.010a`)**.
- Định dạng MAC ảo của **VRRP** là `0000.5e00.01XX` (với `0x0A = 10`, ứng với VRID group 10).
- Phân biệt với các đáp án khác:
  - `0007.b400.XXYY` (**B**): GLBP.
  - `0000.0c9f.fXXX` (**C**): HSRP v2.

### Câu 148 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Những vai trò (role) nào sau đây là hợp lệ đối với router trong giao thức **VRRP**? (Chọn 2 đáp án)

- **A.** active
- **B.** backup ✅
- **C.** active virtual gateway
- **D.** master ✅
- **E.** standby
- **F.** active virtual forwarder

**Đáp án đúng: `B, D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B, D**.
- Mỗi giao thức FHRP dùng cặp thuật ngữ riêng cho vai trò router:
  - **VRRP**: **Master** (router chính đang chuyển tiếp lưu lượng) và **Backup** (router dự phòng).
  - **HSRP**: **Active** (`A`) và **Standby** (`E`).
  - **GLBP**: **Active Virtual Gateway - AVG** (`C`) và **Active Virtual Forwarder - AVF** (`F`).

### Câu 149 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Khi router dự phòng (**standby router**) trong HSRP tiếp quản để trở thành **active router** mới, nó sẽ gửi loại thông điệp nào để các switch cập nhật bảng MAC? (Chọn đáp án đúng nhất)

- **A.** HSRP Hello
- **B.** Gratuitous ARP ✅
- **C.** ARP Request
- **D.** ARP Reply

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Gratuitous ARP)**.
- Khi router Standby chuyển lên trạng thái Active, nó sử dụng địa chỉ **MAC ảo HSRP** để phát **Gratuitous ARP** (một bản tin ARP không được yêu cầu trước) ra mạng LAN.
- Các switch Layer 2 nhìn thấy frame chứa Source MAC = Virtual MAC đi vào cổng mới trỏ về Active router mới -> cập nhật lại **MAC Address Table** ngay lập tức để lưu lượng của các host đi qua cổng đúng.

### Câu 150 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

Phát biểu nào dưới đây mô tả chính xác về giao thức **HSRP**? (Chọn đáp án đúng nhất)

- **A.** Cho phép cấu hình địa chỉ Default Gateway khác nhau trên từng thiết bị đầu cuối.
- **B.** Cho phép nhiều router cân bằng tải (load-balance) lưu lượng cho các host trong cùng một subnet.
- **C.** Cung cấp địa chỉ Default Gateway dự phòng cho các host trong cùng một subnet. ✅
- **D.** Mỗi router tham gia chọn một địa chỉ IP ảo và MAC ảo riêng biệt.

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C**.
- Mục đích của HSRP (cũng như VRRP) là cung cấp **một Default Gateway ảo dự phòng duy nhất** (dùng chung 1 Virtual IP và 1 Virtual MAC trên cả nhóm router) cho toàn bộ host trong subnet.
- **A sai**: tất cả host trong cùng nhóm cấu hình cùng một địa chỉ Virtual IP làm gateway.
- **B sai**: trong một nhóm HSRP chỉ có 1 router Active chuyển tiếp lưu lượng (muốn cân bằng tải trong một subnet như vậy là chức năng của **GLBP**, hoặc chia nhiều group HSRP khác nhau cho các host trỏ gateway khác nhau — không phải bản chất mặc định của 1 nhóm HSRP).
- **D sai**: các router trong cùng group HSRP **chia sẻ chung** một Virtual IP và Virtual MAC.

---

## Day 30 - Tầng Giao vận: TCP & UDP
> **Slide nguồn:** [Day+30+Slides+-+TCP+&+UDP.pdf](Day+30+Slides+-+TCP+&+UDP.pdf)

### Câu 151 (Quiz 1) — *Có đáp án trong slide*

Số hiệu cổng (port number) nào sau đây thuộc dải **Well-known ports** theo quy định của IANA?

- **A.** `1010` ✅
- **B.** `2001`
- **C.** `4023`
- **D.** `65000`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`1010`)**.
- Phân chia dải số hiệu cổng theo **IANA**:
  - **Well-known ports**: `0 – 1023` -> `1010` nằm trong dải này.
  - **Registered ports**: `1024 – 49151` -> `2001`, `4023` nằm trong dải này.
  - **Ephemeral / Dynamic / Private ports**: `49152 – 65535` -> `65000` nằm trong dải này.

### Câu 152 (Quiz 2) — *Có đáp án trong slide*

Theo đặc tả của IANA, khi một host chọn ngẫu nhiên số hiệu cổng nguồn (source Layer 4 port) để mở kết nối, nó phải chọn từ dải nào?

- **A.** Well-known (`0 – 1023`)
- **B.** Registered (`1024 – 49151`)
- **C.** Ephemeral (`49152 – 65535`) ✅
- **D.** Reserved

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Ephemeral)**.
- Client chọn ngẫu nhiên **Source Port** tạm thời từ dải **Ephemeral / Dynamic ports** (`49152 – 65535`) để gửi tới Destination Port của dịch vụ trên server.

### Câu 153 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Những tính năng nào sau đây là đặc trưng của **TCP** nhưng **không có ở UDP**? (Chọn 3 đáp án)

- **A.** Định địa chỉ tầng 4 (Layer 4 addressing)
- **B.** Khôi phục lỗi / truyền lại gói mất (Error recovery) ✅
- **C.** Ghép kênh phiên làm việc (Session multiplexing)
- **D.** Kiểm soát luồng (Flow control) ✅
- **E.** Đánh số thứ tự phân đoạn (Sequencing) ✅

**Đáp án đúng: `B, D, E`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B, D, E**.
- **TCP** (hướng kết nối, tin cậy) có các cơ chế: thiết lập kết nối 3 bước, đánh số thứ tự **Sequencing** (**E**), xác nhận & truyền lại khi mất gói **Error recovery** (**B**), và kiểm soát tốc độ **Flow control** bằng Window Size (**D**).
- **A & C** (*Layer 4 addressing* dùng port number và *Session multiplexing* phân tách nhiều ứng dụng/phiên đồng thời qua port) đều có ở **cả TCP lẫn UDP**.

### Câu 154 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Những giao thức Tầng Ứng dụng (Application Layer) nào sau đây sử dụng **TCP** để truyền thông tin cậy? (Chọn 3 đáp án)

- **A.** SMTP ✅
- **B.** SNMP
- **C.** HTTPS ✅
- **D.** DHCP
- **E.** Syslog
- **F.** SSH ✅

**Đáp án đúng: `A, C, F`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (SMTP), C (HTTPS), F (SSH)**.
- Tổng hợp cổng & giao thức vận chuyển phổ biến:
  - **Dùng TCP**: HTTP (80), **HTTPS (443)**, **SSH (22)**, Telnet (23), **SMTP (25)**, FTP (20/21), DNS (zone transfer / gói >512B).
  - **Dùng UDP**: **DHCP (67/68)**, TFTP (69), **SNMP (161/162)**, **Syslog (514)**, NTP (123), DNS (truy vấn thông thường, 53).

### Câu 155 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

PC1 và SRV1 đang có một kết nối TCP hoạt động. SRV1 nhận được một TCP segment từ PC1 có giá trị `Sequence number = 27`. Giả sử **TCP Window Size = 1**, khi SRV1 gửi ACK xác nhận segment này, trường **Acknowledgment number** trong TCP header sẽ có giá trị là bao nhiêu?

- **A.** `26`
- **B.** `27`
- **C.** `28` ✅

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`28`)**.
- Trong mô hình đơn giản hóa của giáo trình (đếm theo từng segment, Window Size = 1), cơ chế **Forward Acknowledgment** của TCP đặt giá trị `Acknowledgment number` bằng **số thứ tự tiếp theo mà bên nhận mong đợi** (`Seq + 1 = 27 + 1 = 28`).

---

## Day 31 - Giao thức IPv6 (Phần 1: Cấu trúc, Rút gọn & Xác định Prefix)
> **Slide nguồn:** [Day+31+Slides+-+IPv6+(Part+1).pdf](Day+31+Slides+-+IPv6+(Part+1).pdf)

### Câu 156 (Practice 1 - Mở rộng IPv6) — *Chuyển đổi từ bảng bài tập có đáp án trong slide*

Hãy mở rộng (expand) địa chỉ IPv6 rút gọn `FE80::1010:2FC:0:9` về dạng đầy đủ 8 quartet (mỗi quartet 4 chữ số thập lục phân):

- **A.** `FE80:0000:0000:1010:02FC:0000:0000:0009`
- **B.** `FE80:0000:0000:0000:1010:02FC:0000:0009` ✅
- **C.** `FE80:0000:0000:0000:1010:2FC0:0000:0009`
- **D.** `FE80:0000:0000:0000:0000:1010:02FC:0009`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`FE80:0000:0000:0000:1010:02FC:0000:0009`)**.
- Quy tắc mở rộng địa chỉ IPv6:
  - Thêm các số `0` đứng đầu cho đủ 4 ký tự mỗi nhóm: `2FC -> 02FC`, `0 -> 0000`, `9 -> 0009`.
  - Hiện có 5 quartet được viết (`FE80`, `1010`, `02FC`, `0000`, `0009`), thiếu `8 - 5 = 3` quartet `0000` tại vị trí `::`.
  - Thay `::` bằng `0000:0000:0000` ta được địa chỉ đầy đủ 8 quartet ở **B**.

### Câu 157 (Practice 2 - Tìm IPv6 Prefix (/56)) — *Chuyển đổi từ bài tập có đáp án trong slide*

Xác định **IPv6 Prefix** (dạng rút gọn chuẩn) của địa chỉ host `300D:00F2:0B34:2100:0000:0000:1200:0001/56`:

- **A.** `300D:F2:B34:21::/56`
- **B.** `300D:F2:B34::/56`
- **C.** `300D:F2:B34:2100::/56` ✅
- **D.** `300D:F2:B34:2000::/56`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`300D:F2:B34:2100::/56`)**.
- Mỗi ký tự hex = 4 bit -> `/56` tương ứng với `56 / 4 = 14` ký tự hex đầu tiên.
- 3 quartet đầu = 48 bit (`300D:00F2:0B34`). Lấy thêm `56 - 48 = 8` bit (2 ký tự hex đầu của quartet thứ 4 là `21`), các bit còn lại đặt bằng `0` -> `300D:00F2:0B34:2100:0000:0000:0000:0000/56`.
- Rút gọn đúng chuẩn: **`300D:F2:B34:2100::/56`** (lưu ý bẫy kinh điển ở đáp án **A**: không được bỏ số `0` ở **cuối** quartet, vì `21` tương đương `0021` chứ không phải `2100`!).

### Câu 158 (Practice 3 - Tìm IPv6 Prefix (/93)) — *Chuyển đổi từ bài tập có đáp án trong slide*

Xác định **IPv6 Prefix** (dạng rút gọn chuẩn) của địa chỉ host `2001:0DB8:8B00:0001:FB89:017B:0020:0011/93`:

- **A.** `2001:DB8:8B00:1:FB89:178::/93` ✅
- **B.** `2001:DB8:8B00:1:FB89:170::/93`
- **C.** `2001:DB8:8B00:1:FB89:17B::/93`
- **D.** `2001:DB8:8B00:1:FB89:17A::/93`

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`2001:DB8:8B00:1:FB89:178::/93`)**.
- 5 quartet đầu chiếm `5 × 16 = 80` bit (`2001:0DB8:8B00:0001:FB89`).
- Trong quartet thứ 6 (`017B`), ký tự `0` = bit 81–84, `1` = bit 85–88, `7` = bit 89–92, `B` = bit 93–96.
- Prefix `/93` giữ cố định bit 93 (bit đầu tiên bên trái của ký tự `B`) và đưa bit 94–128 về `0`:
  - `0xB = 1011₂` -> giữ bit đầu `1`, xóa 3 bit cuối về `0` -> `1000₂ = 0x8`.
- Vậy quartet thứ 6 trở thành `0178`, rút gọn thành `2001:DB8:8B00:1:FB89:178::/93`.

### Câu 159 (Practice 4 - Tìm IPv6 Prefix (/62)) — *Chuyển đổi từ bảng bài tập có đáp án trong slide*

Xác định **IPv6 Prefix** (dạng rút gọn chuẩn) của địa chỉ host `2001:0DB8:0000:FEED:0DAD:018F:6001:0DA3/62`:

- **A.** `2001:DB8:0:FEED::/62`
- **B.** `2001:DB8:0:FEE0::/62`
- **C.** `2001:DB8:0:FEEC::/62` ✅
- **D.** `2001:DB8:0:FEE8::/62`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`2001:DB8:0:FEEC::/62`)**.
- 3 quartet đầu chiếm 48 bit (`2001:0DB8:0000`).
- Quartet thứ 4 là `FEED` (bit 49–64); prefix `/62` giữ 14 bit đầu của quartet này và xóa 2 bit cuối (bit 63–64) về `0`:
  - Ký tự cuối `D = 1101₂` -> giữ 2 bit đầu `11`, xóa 2 bit cuối -> `1100₂ = 0xC`.
- Vậy quartet thứ 4 trở thành `FEEC`, và 4 quartet sau bằng `0000` -> `2001:DB8:0:FEEC::/62`.

### Câu 160 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Những địa chỉ nào dưới đây là địa chỉ **IPv6 hợp lệ**? (Chọn 3 đáp án)

- **A.** `2000:AB78:20:1BF:ED89::1` ✅
- **B.** `FE80:0000:0000:0000:0002:0000:0000:FBE8` ✅
- **C.** `AE89:2100:1AC:00G0::20F`
- **D.** `2001:DB8:8B00:1000:2:BC0:D07:99:1`
- **E.** `2001:0DB8::1000` ✅
- **F.** `2001::0002::0099`

**Đáp án đúng: `A, B, E`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A, B, E**.
- Kiểm tra từng phương án:
  - **A**: Hợp lệ (`::` thay cho 2 quartet `0000:0000`, tổng đủ 8 quartet, ký tự hex chuẩn).
  - **B**: Hợp lệ (địa chỉ Link-local dạng đầy đủ 8 quartet).
  - **C sai**: Có ký tự `G` trong `00G0` (hex chỉ gồm `0–9` và `A–F`).
  - **D sai**: Có tới **9 quartet** (tối đa chỉ có 8 quartet = 128 bit).
  - **E**: Hợp lệ (`::` thay cho 5 quartet `0000` ở giữa).
  - **F sai**: Dùng **hai cụm `::`** trong cùng một địa chỉ (gây mơ hồ số lượng quartet 0 ở mỗi vị trí).

### Câu 161 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Phương án nào dưới đây là dạng **rút gọn đúng chuẩn** của địa chỉ IPv6 sau?
`2001:0DB8:0101:0B23:BA89:0020:0AB0:00C1`

- **A.** `2001:0DB8:0101:0B23:BA89:002:0AB:00C1`
- **B.** `2001:DB8:101:B23:BA89:2:0AB:C1`
- **C.** `21:DB8:11:B23:BA89:2:AB:C1`
- **D.** `2001:DB8:101:B23:BA89:20:AB0:C1` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`2001:DB8:101:B23:BA89:20:AB0:C1`)**.
- Quy tắc rút gọn: **chỉ bỏ các chữ số `0` đứng đầu (leading zeros)** trong mỗi quartet, tuyệt đối **không** được bỏ số `0` ở giữa hoặc ở cuối quartet.
- Rút gọn từng quartet:
  - `2001 -> 2001` (sai ở C vì thành `21`), `0DB8 -> DB8`, `0101 -> 101` (sai ở C vì thành `11`), `0B23 -> B23`, `BA89 -> BA89`, `0020 -> 20` (sai ở A, B, C vì bỏ mất số 0 cuối!), `0AB0 -> AB0`, `00C1 -> C1`.

### Câu 162 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Câu lệnh nào phải được sử dụng để cho phép router thực hiện **định tuyến IPv6 (IPv6 routing)**?

- **A.** `R1(config-if)# ipv6 unicast-routing`
- **B.** `R1(config)# ipv6 unicast-routing` ✅
- **C.** `R1(config)# ipv6 routing`
- **D.** `R1(config-if)# ipv6 routing`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`R1(config)# ipv6 unicast-routing`)**.
- Mặc định router Cisco không bật định tuyến IPv6. Cần nhập lệnh `ipv6 unicast-routing` ở chế độ cấu hình toàn cục (**Global Configuration mode**: `(config)#`).

---

## Day 32 - Giao thức IPv6 (Phần 2: EUI-64, ULA, Link-Local & Địa chỉ đặc biệt)
> **Slide nguồn:** [Day+32+Slides+-+IPv6+(Part+2).pdf](Day+32+Slides+-+IPv6+(Part+2).pdf)

### Câu 163 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Cổng `G0/1` của R1 có địa chỉ MAC là `0D2A.4FA3.00B1`. Địa chỉ IPv6 của `G0/1` sẽ là gì sau khi thực hiện câu lệnh:
`R1(config-if)# ipv6 address 2001:db8:0:1::/64 eui-64`

- **A.** `2001:db8:0:1:0B2A:4FFF:FFA3:B1`
- **B.** `2001:db8:0:1:C2A:4FFF:FEA3:B1`
- **C.** `2001:db8:0:1:0F2A:4FFF:FFA3:B1`
- **D.** `2001:db8:0:1:F2A:4FFF:FEA3:B1` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`2001:db8:0:1:F2A:4FFF:FEA3:B1`)**.
- Các bước tạo **Interface ID 64-bit theo chuẩn EUI-64** từ MAC `0D2A.4FA3.00B1`:
  1. **Tách đôi MAC 48-bit và chèn `FFFE` vào giữa**: `0D2A` `4F` **`FFFE`** `A3` `00B1` -> `0D2A:4FFF:FEA3:00B1`.
  2. **Đảo bit thứ 7** (bit U/L, trọng số `2` của byte đầu tiên `0D`): `D = 1101₂` -> đảo bit trọng số 2 thành `1111₂ = F` -> `0F2A:4FFF:FEA3:00B1`.
  3. **Rút gọn số 0 đứng đầu**: `0F2A -> F2A`, `00B1 -> B1`.
  4. **Ghép với prefix `2001:db8:0:1::/64`** -> **`2001:db8:0:1:F2A:4FFF:FEA3:B1`**.

### Câu 164 (Quiz 2) — *Chưa có đáp án trong slide (chuyển mô tả phần tô màu sang văn bản)*

Trong địa chỉ IPv6 Unique Local (ULA) `FD89:3B12:3794:0020:0000:0000:2347:0001/64`, phần nào là **Global ID** (40 bit)?
*(Trong slide gốc, các phương án hiển thị bằng cách tô màu khác nhau trên cùng chuỗi địa chỉ; được mô tả lại bằng cụm ký tự được đánh dấu như bên dưới)*

![Hình minh họa Câu 164](images/day32_q2_ula_highlight.png)

- **A.** Cụm `FD89:3B12:3794` (48 bit đầu)
- **B.** Cụm `89:3B12:3794` (40 bit ngay sau tiền tố `FD`) ✅
- **C.** Cụm `89:3B12:3794:00` (48 bit từ sau `FD` đến hết `00`)
- **D.** Cụm `3B12:3794` (32 bit ở hai quartet thứ 2 và 3)

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`89:3B12:3794`)**.
- Cấu trúc chuẩn của **IPv6 Unique Local Address (ULA - `FD00::/8`)**:
  - **8 bit đầu (`FD`)**: Prefix + L bit (`1111 110` + `1` = `FD`, nghĩa là sinh cục bộ).
  - **40 bit tiếp theo (`89:3B12:3794`)**: **Global ID** (8 bit + 16 bit + 16 bit = 40 bit tạo ngẫu nhiên).
  - **16 bit tiếp theo (`0020`)**: Subnet ID.
  - **64 bit cuối (`0000:0000:2347:0001`)**: Interface ID.

### Câu 165 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

R3 gửi một thông điệp **IPv6 multicast** tới **tất cả các router khác trên cùng subnet cục bộ (local subnet)**. Địa chỉ IPv6 đích của thông điệp này là gì? (Chọn đáp án đúng nhất)

- **A.** `FF01::1`
- **B.** `FF01::2`
- **C.** `FF02::1`
- **D.** `FF02::2` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`FF02::2`)**.
- Giải thích cấu trúc địa chỉ IPv6 Multicast Well-known:
  - Scope `1` (`FF01::`): Interface-local / Node-local (chỉ nội bộ trong chính thiết bị).
  - Scope `2` (`FF02::`): **Link-local** (toàn bộ liên kết / subnet cục bộ).
  - Group `::1`: All Nodes (tất cả thiết bị); Group `::2`: **All Routers** (tất cả router).
- Vậy "tất cả router trên cùng subnet cục bộ" là **`FF02::2`**.

### Câu 166 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Loại địa chỉ IPv6 nào được tự động cấu hình trên cổng giao tiếp khi sử dụng câu lệnh sau? (Chọn đáp án đúng nhất)
`R1(config-if)# ipv6 enable`

- **A.** Unique local
- **B.** Node-local
- **C.** Link-local ✅
- **D.** EUI-64

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Link-local)**.
- Lệnh `ipv6 enable` trên interface tự động tạo một địa chỉ **Link-local (`FE80::/10`)** cho cổng đó bằng phương pháp **EUI-64** (lưu ý câu hỏi hỏi *loại địa chỉ* chứ không phải phương pháp sinh Interface ID; ngay cả khi bạn cấu hình một địa chỉ Global Unicast/ULA cho interface, router cũng tự tạo Link-local).

### Câu 167 (Quiz 5) — *Chuyển đổi từ bài tập ghép hình có đáp án trong slide*

Trong slide minh họa 4 mô hình truyền tin IPv6:
- Hình 1: 1 máy gửi (đỏ) truyền đến **đúng 1 máy gần nhất trong nhóm 3 máy nhận** (xanh lá).
- Hình 2: 1 máy gửi (đỏ) truyền đến **tất cả 6 máy** trong mạng (xanh lá).
- Hình 3: 1 máy gửi (đỏ) truyền đến **duy nhất 1 máy đích** (xanh lá).
- Hình 4: 1 máy gửi (đỏ) truyền đến **cùng lúc một nhóm 3 máy nhận** trong mạng (xanh lá).
Thứ tự ghép đúng cho Hình 1, Hình 2, Hình 3, Hình 4 lần lượt là gì?

![Hình minh họa Câu 167](images/day32_q5_ipv6_msg_types.png)

- **A.** 1 - Anycast, 2 - Broadcast, 3 - Unicast, 4 - Multicast ✅
- **B.** 1 - Multicast, 2 - Broadcast, 3 - Unicast, 4 - Anycast
- **C.** 1 - Anycast, 2 - Multicast, 3 - Unicast, 4 - Broadcast
- **D.** 1 - Unicast, 2 - Broadcast, 3 - Anycast, 4 - Multicast

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`1 - Anycast`, `2 - Broadcast`, `3 - Unicast`, `4 - Multicast`)**.
- Định nghĩa các kiểu truyền tin:
  - **Hình 1 (Anycast)**: Một-tới-gần nhất (*one-to-nearest*) — cùng 1 địa chỉ gán cho nhiều node, gói tin giao cho node gần nhất theo bảng định tuyến.
  - **Hình 2 (Broadcast)**: Một-tới-tất cả (*one-to-all*) — lưu ý **IPv6 không còn dùng Broadcast** (thay bằng Multicast), hình này minh họa để đối chiếu với IPv4.
  - **Hình 3 (Unicast)**: Một-tới-một (*one-to-one*).
  - **Hình 4 (Multicast)**: Một-tới-một nhóm (*one-to-many*).

---

## Day 33 - Giao thức IPv6 (Phần 3: NDP, SLAAC & Định tuyến tĩnh IPv6)
> **Slide nguồn:** [Day+33+Slides+-+IPv6+(Part+3).pdf](Day+33+Slides+-+IPv6+(Part+3).pdf)

### Câu 168 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

R2 gửi một thông điệp cho R1 để báo cho R1 biết địa chỉ MAC trên cổng `G0/0` của R2. R2 đang gửi loại thông điệp NDP nào cho R1?

- **A.** `RA` (Router Advertisement)
- **B.** `NA` (Neighbor Advertisement) ✅
- **C.** `RS` (Router Solicitation)
- **D.** `NS` (Neighbor Solicitation)

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`NA` - Neighbor Advertisement)**.
- Trong IPv6, **NDP (Neighbor Discovery Protocol)** dùng `NS` / `NA` thay thế cho ARP Request / ARP Reply của IPv4:
  - `NS` (Neighbor Solicitation): hỏi "Ai có IPv6 này hãy cho tôi biết MAC?" (tương đương ARP Request).
  - `NA` (Neighbor Advertisement): trả lời thông báo MAC của mình (tương đương ARP Reply / Gratuitous ARP).

### Câu 169 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Bạn vừa cấu hình một địa chỉ IPv6 trên cổng `G0/0` của R1. Cổng này sẽ gửi loại thông điệp nào để thực hiện **DAD (Duplicate Address Detection)**?

- **A.** `RA` (Router Advertisement)
- **B.** `NA` (Neighbor Advertisement)
- **C.** `RS` (Router Solicitation)
- **D.** `NS` (Neighbor Solicitation) ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`NS` - Neighbor Solicitation)**.
- Để kiểm tra xem địa chỉ IPv6 mới cấu hình có bị trùng trên mạng không (**DAD**), thiết bị gửi gói **`NS`** (với Source IP là `::` và Target Address là chính địa chỉ mới tạo) tới địa chỉ solicited-node multicast. Nếu không nhận được `NA` phản hồi -> địa chỉ là duy nhất và có thể sử dụng.

### Câu 170 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

R1 gửi một thông điệp **`RA` (Router Advertisement)** định kỳ tới các thiết bị trên local link để thông báo sự hiện diện của R1, prefix mạng, v.v. R1 gửi thông điệp đó tới địa chỉ IPv6 đích nào?

- **A.** `FF01::1`
- **B.** `FF01::2`
- **C.** `FF02::1` ✅
- **D.** `FF02::2`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`FF02::1`)**.
- Thông điệp **`RA`** do router gửi ra cho **tất cả các node (host + router) trên cùng link** -> dùng địa chỉ multicast Link-local All-Nodes: **`FF02::1`**.
- Ngược lại, thông điệp **`RS`** (Router Solicitation) do host gửi để tìm router sẽ gửi tới **`FF02::2`** (All-Routers).

### Câu 171 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Bạn cấu hình tuyến tĩnh IPv6 sau trên R1:
`R1(config)# ipv6 route 2001:db8:0:1::/64 g0/0 fe80::ef8:22ff:fe36:8502`
Tuyến tĩnh này thuộc những loại nào sau đây? (Chọn 2 đáp án)

- **A.** Fully specified (Chỉ định đầy đủ) ✅
- **B.** Network (Tuyến mạng) ✅
- **C.** Host (Tuyến host)
- **D.** Directly attached (Gắn trực tiếp)
- **E.** Recursive (Đệ quy)
- **F.** Default (Mặc định)

**Đáp án đúng: `A, B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A, B**.
- Theo mục tiêu đích: `2001:db8:0:1::/64` là một subnet/network -> **Network route** (**B**) (khác với Host `/128` hay Default `::/0`).
- Theo tham số chặng kế: câu lệnh chỉ định **cả Exit Interface (`g0/0`) LẪN Next-hop IP (`fe80::ef8:22ff:fe36:8502`)** -> **Fully specified static route** (**A**). Đặc biệt khi next-hop là địa chỉ Link-local (`fe80::...`), Cisco IOS **bắt buộc** phải dùng dạng Fully specified (ghi kèm exit-interface).

### Câu 172 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

Câu lệnh nào dưới đây cấu hình một **tuyến tĩnh host đệ quy (recursive host route)** trong IPv6?

- **A.** `R1(config)# ipv6 route 2001:db8:1:1::/64 s0/0`
- **B.** `R1(config)# ipv6 route 2001:db8:1:1::1/128 g0/1 2001:db8::2`
- **C.** `R1(config)# ipv6 route 2001:db8:1:1::1/128 2001:db8::2` ✅
- **D.** `R1(config)# ipv6 route 2001:db8:1:1::/64 2001:db8::2`

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`ipv6 route 2001:db8:1:1::1/128 2001:db8::2`)**.
- **Host route**: prefix length là **`/128`** -> loại A, D (`/64` là network route).
- **Recursive static route**: chỉ định **duy nhất Next-hop IPv6** (`2001:db8::2`), **không** ghi exit-interface -> loại B (B có cả `g0/1` lẫn next-hop nên là *fully specified host route*).

---

## Day 55 - Kiến thức nền tảng mạng không dây (Wireless Fundamentals)
> **Slide nguồn:** [Day+55+Slides+-+Wireless+Fundamentals.pdf](Day+55+Slides+-+Wireless+Fundamentals.pdf)

### Câu 173 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Khi sử dụng băng tần **2.4 GHz**, nên chọn các kênh (channel) nào khi triển khai nhiều Access Point (AP) cạnh nhau để tránh nhiễu chồng lấn?

![Hình minh họa Câu 173](images/day55_q1_channels.png)

- **A.** 2, 6, 10
- **B.** 1, 6, 11 ✅
- **C.** 11, 12, 13
- **D.** Các kênh 2.4 GHz không chồng lấn lên nhau nên có thể chọn bất kỳ kênh nào.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`1, 6, 11`)**.
- Trong băng tần 2.4 GHz, mỗi kênh chuẩn rộng khoảng 20/22 MHz trong khi khoảng cách tâm giữa các kênh liên tiếp chỉ là 5 MHz -> các kênh lân cận bị chồng lấn (overlapping) rất mạnh.
- Ba kênh duy nhất hoàn toàn **không chồng lấn (non-overlapping)** phổ biến (chuẩn FCC Bắc Mỹ) là **1, 6 và 11**.

### Câu 174 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Nếu hệ thống mạng của một doanh nghiệp chủ yếu là mạng có dây (wired), vai trò chính của một **Access Point (AP)** trong mạng đó là gì?

- **A.** Kết nối các thiết bị không dây vào hệ thống mạng có dây. ✅
- **B.** Quản lý tập trung toàn bộ các thiết bị không dây.
- **C.** Cung cấp thêm lớp bảo mật cho các client không dây.
- **D.** Tạo thêm các VLAN mới trong hệ thống mạng.

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A**.
- AP hoạt động như một cầu nối (Layer 2 bridge giữa chuẩn không dây 802.11 và mạng có dây Ethernet 802.3), giúp đưa lưu lượng từ các thiết bị Wi-Fi hòa nhập vào hạ tầng mạng có dây của doanh nghiệp.
- *(Ghi chú: Slide gốc đánh nhầm hai nhãn `c)` liên tiếp, đã chuẩn hóa thành C và D).*

### Câu 175 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Những dải tần số (band) nào sau đây thường được sử dụng phổ biến cho mạng LAN không dây (WLAN)? (Chọn 2 đáp án)

- **A.** `2.4 GHz` ✅
- **B.** `2.5 GHz`
- **C.** `4.5 GHz`
- **D.** `5 GHz` ✅

**Đáp án đúng: `A, D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`2.4 GHz`), D (`5 GHz`)**.
- Các chuẩn Wi-Fi 802.11 chủ yếu hoạt động trên hai băng tần ISM không cần cấp phép là **2.4 GHz** (tầm phủ xa hơn, ít kênh không chồng lấn) và **5 GHz** (tốc độ cao hơn, nhiều kênh không chồng lấn hơn).

### Câu 176 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Những phát biểu nào sau đây về một **ESS (Extended Service Set)** là **đúng**? (Chọn 2 đáp án)

- **A.** Mỗi BSS sử dụng một SSID duy nhất khác nhau.
- **B.** Mỗi BSS sử dụng một BSSID riêng biệt (duy nhất). ✅
- **C.** Chuyển vùng (Roaming) có thể cung cấp kết nối liền mạch khi di chuyển giữa các AP. ✅
- **D.** Mỗi BSS bắt buộc sử dụng cùng một kênh (channel).

**Đáp án đúng: `B, C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B, C**.
- Trong một **ESS** (gồm nhiều BSS/AP phủ rộng cùng một mạng Wi-Fi):
  - Các BSS dùng **chung một SSID** (tên mạng Wi-Fi giống nhau, nên A sai).
  - Mỗi BSS có một **BSSID riêng biệt** (dựa trên địa chỉ MAC radio của từng AP -> **B đúng**).
  - Các AP kế cận nên dùng **kênh không chồng lấn khác nhau** (như 1, 6, 11) để tránh nhiễu đồng kênh (nên D sai).
  - Client có thể **roaming** liền mạch giữa các AP trong cùng ESS (**C đúng**).

### Câu 177 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

Phát biểu nào sau đây là **KHÔNG đúng** về một AP cung cấp đồng thời **nhiều BSS**?

- **A.** Mỗi BSS có thể sử dụng một SSID riêng biệt.
- **B.** Mỗi BSS dùng chung một BSSID giống nhau. ✅
- **C.** Mỗi BSS được ánh xạ tới một VLAN riêng trên mạng có dây.
- **D.** AP nên được kết nối với switch qua cổng trunk.

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (Phát biểu SAI là "Mỗi BSS dùng chung một BSSID")**.
- Khi một AP vật lý phát nhiều SSID (Multi-BSS), nó tạo ra các **BSSID khác nhau** (thường tăng giá trị byte cuối của MAC radio, ví dụ `...0`, `...1`, `...2`) để tách biệt từng BSS.
- Do mỗi SSID/BSS ánh xạ vào một **VLAN** khác nhau (**C đúng**), liên kết giữa AP và switch phải cấu hình là **Trunk** (**D đúng**).

---

## Day 56 - Kiến trúc mạng không dây & Triển khai WLC (Wireless Architectures)
> **Slide nguồn:** [Day+56+Slides+-+Wireless+Architectures.pdf](Day+56+Slides+-+Wireless+Architectures.pdf)

### Câu 178 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Thông điệp **802.11 Probe Request** thuộc loại frame nào trong chuẩn 802.11?

- **A.** Data
- **B.** Control
- **C.** Management ✅
- **D.** Beacon

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Management)**.
- Chuẩn IEEE 802.11 chia frame thành 3 loại chính: **Management** (Beacon, Probe Request/Response, Authentication, Association...), **Control** (RTS, CTS, ACK) và **Data** (chứa dữ liệu người dùng).

### Câu 179 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Những loại Access Point (AP) nào sau đây được **quản lý tập trung** (centrally managed)? (Chọn 2 đáp án)

- **A.** Autonomous AP
- **B.** WGB (Workgroup Bridge)
- **C.** Lightweight AP ✅
- **D.** Cloud-based AP ✅

**Đáp án đúng: `C, D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Lightweight), D (Cloud-based)**.
- **Autonomous AP** (**A**) hoạt động độc lập, cấu hình riêng lẻ từng con bằng CLI/GUI. **WGB** (**B**) là chế độ AP đóng vai trò client kết nối thiết bị có dây vào Wi-Fi.
- **Lightweight AP** được quản lý tập trung qua WLC; **Cloud-based AP** (như Cisco Meraki) được quản lý tập trung qua Cloud dashboard.

### Câu 180 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Loại Access Point (AP) nào sau đây sử dụng giao thức đường hầm **CAPWAP**?

- **A.** Autonomous AP
- **B.** WGB
- **C.** Lightweight AP ✅
- **D.** Cloud-based AP

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (Lightweight AP)**.
- Kiến trúc Split-MAC sử dụng **CAPWAP** (*Control And Provisioning of Wireless Access Points*) để tạo tunnel điều khiển (UDP 5246) và tunnel dữ liệu (UDP 5247) giữa **Lightweight AP** và **WLC**.
- Lưu ý: Cloud-based AP chỉ gửi lưu lượng quản lý/điều khiển lên Cloud, còn dữ liệu đẩy thẳng ra mạng LAN có dây, không dùng CAPWAP về WLC cục bộ.

### Câu 181 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Những chế độ hoạt động (mode) nào của **Lightweight AP** vẫn phát sóng **BSS phục vụ kết nối cho các client**? (Chọn 2 đáp án)

- **A.** Local ✅
- **B.** Sniffer
- **C.** FlexConnect ✅
- **D.** Rogue Detector

**Đáp án đúng: `A, C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (Local), C (FlexConnect)**.
- **Local** (mặc định): AP phục vụ BSS cho client, đẩy lưu lượng qua CAPWAP về WLC.
- **FlexConnect**: AP dùng cho chi nhánh từ xa, vẫn phát BSS cho client; khi mất kết nối WAN về WLC vẫn chuyển mạch cục bộ được.
- **Sniffer** (**B**) và **Rogue Detector** (**D**) là chế độ chỉ lắng nghe/giám sát phổ hoặc phát hiện thiết bị giả mạo -> **không phát BSS cho client**.

### Câu 182 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

Mô hình triển khai **WLC (Wireless LAN Controller)** nào hỗ trợ số lượng **AP nhiều nhất**?

- **A.** Embedded
- **B.** Cloud-based
- **C.** Mobility Express
- **D.** Unified ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (Unified)**.
- Sức chứa điển hình của 4 mô hình triển khai WLC theo slide:
  - **Unified WLC** (thiết bị phần cứng chuyên dụng trung tâm): lên tới khoảng **6.000 AP**.
  - **Cloud-based WLC** (VM chạy trong private cloud): khoảng **3.000 AP**.
  - **Embedded WLC** (tích hợp trong switch): khoảng **200 AP**.
  - **Mobility Express WLC** (tích hợp ngay trong một AP): khoảng **100 AP**.

---

## Day 57 - Bảo mật mạng không dây (Wireless Security)
> **Slide nguồn:** [Day+57+Slides+-+Wireless+Security.pdf](Day+57+Slides+-+Wireless+Security.pdf)

### Câu 183 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Thuật toán **GMAC** (trong bộ GCMP của WPA3) cung cấp chức năng gì cho kết nối không dây bảo mật?

- **A.** Mã hóa dữ liệu (Encryption)
- **B.** Kiểm tra toàn vẹn thông điệp (MIC - Message Integrity Code) ✅
- **C.** Xác thực người dùng (Authentication)
- **D.** Cấp quyền (Authorization)

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (MIC)**.
- Bộ giao thức **GCMP** (*Galois/Counter Mode Protocol*) dùng trong WPA3 gồm 2 thành phần:
  - **AES counter mode**: dùng để **mã hóa** dữ liệu (Encryption).
  - **GMAC** (*Galois Message Authentication Code*): dùng làm **MIC** để đảm bảo tính **toàn vẹn thông điệp** (chống giả mạo/sửa đổi frame).

### Câu 184 (Quiz 2) — *Có đáp án trong slide*

Những thành phần nào sau đây thuộc kiến trúc xác thực **802.1X**? (Chọn 3 đáp án)

![Hình minh họa Câu 184](images/day57_q2_8021x.png)

- **A.** Supplicant ✅
- **B.** Verifier
- **C.** Authentication host
- **D.** Authenticator ✅
- **E.** Authentication server ✅

**Đáp án đúng: `A, D, E`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A, D, E**.
- Kiến trúc **IEEE 802.1X** gồm đúng 3 vai trò:
  1. **Supplicant**: Thiết bị người dùng/client muốn xin truy cập mạng.
  2. **Authenticator**: Thiết bị kiểm soát cổng/kết nối ở giữa (như Switch, AP hoặc WLC).
  3. **Authentication Server (AS)**: Máy chủ xác thực ở backend (như RADIUS server / Cisco ISE).

### Câu 185 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Phương thức mã hóa và kiểm tra toàn vẹn (encryption/integrity) nào sau đây được đánh giá là **bảo mật nhất**?

- **A.** WEP
- **B.** TKIP
- **C.** GCMP ✅
- **D.** CCMP

**Đáp án đúng: `C`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: C (`GCMP`)**.
- Thứ tự phát triển và độ bảo mật tăng dần qua các thế hệ:
  - **WEP** -> **TKIP** (WPA, vẫn dựa trên RC4, đã lỗi thời).
  - **CCMP** (WPA2, dùng AES + CBC-MAC).
  - **GCMP** (WPA3, dùng AES + GMAC): **bảo mật hơn và hiệu năng/thông lượng cao hơn CCMP**.

### Câu 186 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Phương thức **EAP** nào sử dụng mã hóa AES sau đây **bắt buộc phải có chứng chỉ số (certificate)** cài đặt trên **cả Supplicant lẫn Authentication Server (AS)**?

- **A.** EAP-FAST
- **B.** LEAP
- **C.** PEAP
- **D.** EAP-TLS ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`EAP-TLS`)**.
- So sánh yêu cầu chứng chỉ của các phương thức EAP:
  - **LEAP**: giao thức cũ của Cisco, rất yếu, dùng username/password không cần chứng chỉ.
  - **EAP-FAST**: dùng PAC (*Protected Access Credential*) để thiết lập TLS tunnel thay cho chứng chỉ server, rồi xác thực client bằng mật khẩu.
  - **PEAP**: chỉ yêu cầu chứng chỉ trên **AS** (Server) để dựng TLS tunnel, phía Supplicant thường dùng username/password.
  - **EAP-TLS**: bảo mật nhất vì **xác thực lẫn nhau bằng chứng chỉ (mutual certificate authentication)** trên **cả AS và Supplicant**.

### Câu 187 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

Tính năng bảo mật nào của **WPA3** bảo vệ quá trình **bắt tay 4 bước (four-way handshake)** khi sử dụng chế độ xác thực cá nhân (**Personal mode / PSK**)?

- **A.** SAE (Simultaneous Authentication of Equals) ✅
- **B.** Forward secrecy
- **C.** AES
- **D.** PMF (Protected Management Frames)

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`SAE`)**.
- Các cải tiến chính của WPA3:
  - **SAE** (*Simultaneous Authentication of Equals*): thay thế PSK kiểu cũ ở chế độ Personal, bảo vệ quá trình 4-way handshake chống tấn công dò mật khẩu ngoại tuyến (offline dictionary attack).
  - **Forward secrecy**: ngăn kẻ tấn công bắt gói tin mã hóa hôm nay rồi giải mã sau này nếu lấy được khóa.
  - **PMF**: bảo vệ các frame quản lý (management frames) khỏi bị nghe lén/giả mạo (deauthentication attack).

---

## Day 58 - Cấu hình mạng không dây với Cisco WLC (Wireless Configuration)
> **Slide nguồn:** [Day+58+Slides+-+Wireless+Configuration.pdf](Day+58+Slides+-+Wireless+Configuration.pdf)

### Câu 188 (Quiz 1) — *Chưa có đáp án trong slide (đã giải)*

Cổng vật lý nào trên Cisco **WLC** được sử dụng để kết nối với một WLC khác nhằm tạo cặp **High Availability (HA pair)**?

![Hình minh họa Câu 188](images/day58_q1_wlc_ports.png)

- **A.** Distribution system port
- **B.** Redundancy port ✅
- **C.** High Availability port
- **D.** Service port

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`Redundancy port`)**.
- Phân biệt các cổng vật lý trên Cisco 3504 / 5520 WLC:
  - **Distribution system port**: truyền dữ liệu chuẩn của client, quản lý và CAPWAP về mạng có dây.
  - **Redundancy port (RP)**: nối trực tiếp hai WLC với nhau để đồng bộ cấu hình/trạng thái tạo **HA SSO pair**.
  - **Service port**: dùng để quản trị ngoài băng (out-of-band management) và khôi phục hệ thống.

### Câu 189 (Quiz 2) — *Chưa có đáp án trong slide (đã giải)*

Loại **interface ảo** nào trên Cisco WLC thực hiện **ánh xạ một WLAN tới một VLAN**?

- **A.** Dynamic interface ✅
- **B.** Virtual interface
- **C.** Distribution system interface
- **D.** Service port interface

**Đáp án đúng: `A`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: A (`Dynamic interface`)**.
- Trong WLC:
  - **Dynamic interface**: do quản trị viên tạo thêm (ứng với từng VLAN người dùng), dùng để gán/ánh xạ WLAN sang VLAN và thường đóng vai trò làm DHCP Relay.
  - **Virtual interface**: interface ảo hỗ trợ quản lý chuyển vùng (mobility), DHCP relay và Web Authentication.

### Câu 190 (Quiz 3) — *Chưa có đáp án trong slide (đã giải)*

Phương thức nào dưới đây là một hình thức **xác thực tầng 3 (Layer 3 authentication)**?

- **A.** `802.1X`
- **B.** `WPA/WPA2`
- **C.** `Static WEP`
- **D.** `Web Authentication` ✅

**Đáp án đúng: `D`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: D (`Web Authentication`)**.
- **802.1X**, **WPA/WPA2** và **Static WEP** đều là xác thực ở **Tầng 2 (Layer 2 Security)** thực hiện trước khi cấp quyền truyền dữ liệu IP.
- **Web Authentication** (Captive Portal — thường thấy ở Wi-Fi khách sạn/quán cà phê) yêu cầu client nhận IP trước rồi mới nhập tài khoản/điều khoản trên trình duyệt ở **Tầng 3 (Layer 3 Security)**.

### Câu 191 (Quiz 4) — *Chưa có đáp án trong slide (đã giải)*

Cấu hình **QoS profile** nào trên WLC nên được chọn cho **lưu lượng video (video traffic)**?

- **A.** `Platinum`
- **B.** `Gold` ✅
- **C.** `Silver`
- **D.** `Bronze`

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`Gold`)**.
- Cisco WLC định nghĩa 4 mức QoS profile từ cao xuống thấp:
  - **Platinum**: mức ưu tiên cao nhất -> dành cho **Voice**.
  - **Gold**: mức cao thứ nhì -> dành cho **Video**.
  - **Silver**: mặc định -> dành cho **Best Effort** (lưu lượng thông thường).
  - **Bronze**: ưu tiên thấp nhất -> dành cho **Background** (lưu lượng nền).

### Câu 192 (Quiz 5) — *Chưa có đáp án trong slide (đã giải)*

Loại cổng nào trên Cisco WLC có thể gộp thành **LAG (Link Aggregation Group)** để truyền **lưu lượng dữ liệu chuẩn (standard data traffic)**?

- **A.** LAG port
- **B.** Distribution system port ✅
- **C.** Service port
- **D.** Console port

**Đáp án đúng: `B`**

**Lời giải / Giải thích chi tiết:**
- **Đáp án đúng: B (`Distribution system port`)**.
- Khi bật chế độ **LAG** trên WLC, tất cả các **Distribution system ports** được gộp chung vào một nhóm EtherChannel/LAG duy nhất kết nối tới switch phân phối để tăng băng thông và dự phòng cho lưu lượng dữ liệu & CAPWAP (không có cổng vật lý tên "LAG port").
