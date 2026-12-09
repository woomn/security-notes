# TryHackMe – Pre Security › Packets & Frames

วันที่ / Date: 9 ธ.ค. 2026
Room ที่ทำ / Room: Packets & Frames (Network Fundamentals)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.
> Related / เกี่ยวข้อง: [OSI Model](2026-12-09-osi-model.md)

---

## Task 1: What are Packets and Frames? / Packet กับ Frame คืออะไร
- **EN:** Data is not sent as one big block. It is broken into small pieces before it's sent, then put back together at the destination.
  **TH:** ข้อมูลไม่ได้ส่งเป็นก้อนเดียว แต่ถูกแบ่งเป็นชิ้นเล็กๆ ก่อนส่ง แล้วไปประกอบกลับที่ปลายทาง
- ➕ **Why / ทำไมต้องแบ่ง — EN:** If one small piece is lost, only that piece is resent, and many devices can share the same link fairly.
  **TH:** ถ้าชิ้นเล็กหาย ก็ส่งใหม่แค่ชิ้นนั้น และหลายเครื่องใช้สายเดียวกันได้อย่างทั่วถึง

| | **Packet** | **Frame** |
|---|---|---|
| OSI layer | Layer 3 – Network | Layer 2 – Data Link |
| Address | **IP address** | ➕ **MAC address** (no IP information of its own) |
| EN | The piece of data that travels between networks | The "envelope" that wraps the packet for the next hop on the local network |
| TH | ชิ้นข้อมูลที่เดินทางข้ามเครือข่าย | ซองที่ห่อ packet ไว้อีกชั้น เพื่อส่งไปยังอุปกรณ์ถัดไปในเครือข่ายเดียวกัน |

- **Encapsulation — EN:** The packet is put inside a frame, like a letter inside an envelope. **TH:** การห่อ packet ไว้ใน frame เหมือนใส่จดหมายในซอง
- ➕ **EN:** At every router the frame is removed and a **new frame** (new MAC addresses) is added, but the packet's IP addresses stay the same.
  **TH:** ทุกครั้งที่ผ่าน router จะแกะ frame เดิมทิ้งแล้วห่อ **frame ใหม่** (MAC ใหม่) แต่ IP ใน packet ยังเหมือนเดิมตลอดทาง

### Important packet (IP) headers / Header สำคัญของ packet
| Header | EN | TH |
|---|---|---|
| **Time To Live (TTL)** | A countdown; each router subtracts 1, and the packet is dropped at 0 so it can't loop forever | ตัวนับถอยหลัง ผ่าน router ทีละตัวลด 1 ถึง 0 แล้วทิ้ง ไม่ให้วนในเครือข่ายไม่รู้จบ |
| **Checksum** | Checks whether the data was damaged on the way | ตรวจว่าข้อมูลเสียหายระหว่างทางหรือไม่ |
| **Source Address** | IP of the sender (so the reply knows where to go) | IP ผู้ส่ง (เพื่อให้รู้ว่าตอบกลับไปที่ไหน) |
| **Destination Address** | IP of the receiver | IP ผู้รับ |

---

## Task 2: TCP/IP and the Three-way Handshake
- **TCP (Transmission Control Protocol) — EN:** **Connection-based**: a connection must be set up before any data is sent. It guarantees the data arrives **complete and in the right order**.
  **TH:** ต้องเชื่อมต่อกันก่อนแล้วค่อยส่งข้อมูล และรับประกันว่าข้อมูล **ไปถึงครบและเรียงลำดับถูก**

### TCP headers / Header ของ TCP
| Header | EN | TH |
|---|---|---|
| **Source Port** | Random port the sender opens (➕ usually above 49152) | port ที่ฝั่งผู้ส่งเปิด (สุ่มมา) |
| **Destination Port** | Port of the service, e.g. 80 for a web server | port ของบริการปลายทาง เช่น 80 |
| **Source / Destination IP** | Sender / receiver IP (➕ these are really in the IP header underneath) | IP ผู้ส่ง / ผู้รับ (จริงๆ อยู่ใน IP header ชั้นล่าง) |
| **Sequence Number** | Number of this piece, so data can be put back in order | เลขลำดับของข้อมูลชิ้นนี้ ใช้เรียงกลับให้ถูก |
| **Acknowledgement Number** | "I got everything up to here, send the next one" | บอกว่า "ได้รับถึงตรงนี้แล้ว ส่งชิ้นถัดไปได้" |
| **Checksum** | Detects damaged data | ตรวจข้อมูลเสียหาย |
| **Data** | The actual content (e.g. part of a file) | ข้อมูลจริง |
| **Flag** | Controls the connection (SYN, ACK, FIN...) | ตัวบอกสถานะการเชื่อมต่อ |

### Three-way handshake
```
Client                     Server
  │ ── SYN ─────────────▶ │   "Can we talk? My first number is x"
  │ ◀──────────── SYN/ACK │   "Yes. Got x. My first number is y"
  │ ── ACK ─────────────▶ │   "Got y." → connection open, data flows
```
- **EN:** SYN → SYN/ACK → ACK. The two sides also agree on starting **sequence numbers**.
  **TH:** SYN → SYN/ACK → ACK และทั้งสองฝั่งตกลงเลข **sequence number** เริ่มต้นกันด้วย
- **Closing / ปิดการเชื่อมต่อ:** **FIN** → ACK (each side sends FIN and gets an ACK) / ฝั่งที่จะปิดส่ง FIN อีกฝั่งตอบ ACK

➕ **TCP flags / ตัว flag ที่ควรรู้**
| Flag | EN | TH |
|---|---|---|
| **SYN** | Start a connection | ขอเริ่มเชื่อมต่อ |
| **ACK** | Acknowledge received data | ยืนยันว่าได้รับแล้ว |
| **FIN** | Finish the connection politely | ขอปิดการเชื่อมต่อแบบปกติ |
| **RST** | Reset: kill the connection at once (e.g. port closed) | ตัดการเชื่อมต่อทันที (เช่น port ปิดอยู่) |
| **PSH** | Push data to the app now | ส่งข้อมูลให้แอปทันที |

| ✅ Pros / ข้อดี | ❌ Cons / ข้อเสีย |
|---|---|
| Reliable; data isn't lost and arrives in order / เชื่อถือได้ ข้อมูลไม่หาย มาตามลำดับ | Slower and uses more resources / ช้ากว่า ใช้ทรัพยากรมากกว่า |
| Can control flow so the receiver isn't flooded / คุมจังหวะการส่งได้ | If one piece is lost, the rest must wait for it / ชิ้นหนึ่งหาย ที่เหลือต้องรอส่งใหม่ |

---

## Task 3: Practical – Handshake
- **EN:** Put the steps of the handshake (and the data exchange) in the correct order to get the flag.
  **TH:** เรียงลำดับขั้นตอน handshake (และการรับส่งข้อมูล) ให้ถูก แล้วจะได้ flag
- ➕ Order to remember / ลำดับที่ต้องจำ: **SYN → SYN/ACK → ACK → DATA → FIN → ACK**

---

## Task 4: UDP/IP
- **UDP (User Datagram Protocol) — EN:** **Stateless**: no handshake, no connection to keep, and it doesn't check whether data arrived.
  **TH:** ไม่มี handshake ไม่ต้องจำสถานะการเชื่อมต่อ และไม่สนว่าข้อมูลไปถึงหรือเปล่า

| ✅ Pros / ข้อดี | ❌ Cons / ข้อเสีย |
|---|---|
| Faster than TCP, less overhead / เร็วกว่า TCP | No guarantee data arrives complete or in order / ไม่รับประกันว่าถึงครบหรือตามลำดับ |
| App decides how fast to send / แอปกำหนดความเร็วส่งเอง | Bad connection = bad experience (lag, glitches) / เน็ตไม่ดีจะกระตุกทันที |

- **Use / ใช้กับ:** video streaming, voice chat, ➕ online games, **DNS**, DHCP — work that can lose a little data / งานที่ทนข้อมูลหายได้นิดหน่อย
- **UDP headers (as in the room):** TTL, Source/Destination Address, Source/Destination Port, Data
- ➕ **Note / หมายเหตุ — EN:** Strictly, TTL and addresses belong to the IP header. The UDP header itself has only 4 fields: **source port, destination port, length, checksum**. That's why UDP is so light.
  **TH:** จริงๆ TTL กับ IP address อยู่ใน IP header ส่วน UDP header มีแค่ 4 ช่อง คือ **source port, destination port, length, checksum** UDP เลยเบามาก

---

## Task 5: Ports 101
- **EN:** A port is like a **harbour**: a boat (data) must dock at the right harbour for the right kind of service.
  **TH:** port เหมือน **ท่าเรือ** ข้อมูลต้องเทียบท่าให้ตรงกับประเภทบริการถึงจะคุยกันได้
- **EN:** Port numbers range from **0 to 65535**. Common/standard ports are in the low range (the room says 0–1024; ➕ officially the "well-known ports" are **0–1023**).
  **TH:** หมายเลข port มี **0–65535** พอร์ตมาตรฐานอยู่ช่วงต้น (Room บอก 0–1024 แต่ตามมาตรฐานคือ **0–1023**)
- ➕ An **IP + port** pair (e.g. `10.10.10.5:80`) is called a **socket**. / IP คู่กับ port เรียกว่า **socket**

| Protocol | Port | EN | TH | ➕ 🔐 Security note |
|---|---|---|---|---|
| **FTP** | 21 | File transfer | รับส่งไฟล์ | Sends passwords in **plain text**; check for anonymous login / รหัสผ่านไม่เข้ารหัส ลองเช็ก anonymous login |
| **SSH** | 22 | Encrypted remote login (command line) | รีโมทเข้าเครื่องแบบเข้ารหัส | Target of password brute force / โดนเดารหัสผ่านบ่อย |
| ➕ **Telnet** | 23 | Old remote login | รีโมทแบบเก่า | No encryption — replaced by SSH / ไม่เข้ารหัส |
| ➕ **SMTP** | 25 | Sending email | ส่งอีเมล | |
| ➕ **DNS** | 53 | Name → IP lookup (mostly UDP) | แปลงชื่อเว็บเป็น IP | |
| **HTTP** | 80 | Web | เว็บ | Traffic readable by anyone on the path / คนดักกลางทางอ่านได้ |
| **HTTPS** | 443 | Encrypted web | เว็บแบบเข้ารหัส | |
| **SMB** | 445 | File/printer sharing (Windows) | แชร์ไฟล์/เครื่องพิมพ์ | **EternalBlue / WannaCry (2017)** spread through SMB |
| **RDP** | 3389 | Remote desktop (GUI) | รีโมทเดสก์ท็อปแบบเห็นหน้าจอ | Common entry point for ransomware / ช่องทางที่ ransomware ใช้บ่อย |

- **Lab:** connect to the port the task gives (e.g. in the browser `http://<IP>:<port>`) to get the flag. / เชื่อมต่อไปที่ port ที่โจทย์บอกเพื่อเอา flag
- ➕ **EN:** Standard ports are a convention, not a rule — a web server can run on 8080. Always scan instead of assuming.
  **TH:** port มาตรฐานเป็นแค่ธรรมเนียม ไม่ใช่กฎ เว็บอาจรันที่ 8080 ก็ได้ ต้องสแกนดูจริง อย่าเดา

---

> 🔐 ➕ Security angle / มุม Security
> - **Nmap SYN scan (`-sS`) — EN:** Sends SYN; a SYN/ACK reply means the port is **open**, RST means **closed**. Nmap then sends RST instead of ACK, so the handshake never finishes ("half-open" scan).
>   **TH:** ส่ง SYN ไป ถ้าได้ SYN/ACK กลับมาแปลว่า port **เปิด** ถ้าได้ RST แปลว่า **ปิด** แล้ว Nmap ตอบ RST แทน ACK ทำให้ handshake ไม่ครบ (เรียก half-open)
> - **SYN flood — EN:** An attacker sends many SYNs and never sends the final ACK, filling the server's memory with half-open connections (DoS).
>   **TH:** ผู้โจมตีส่ง SYN จำนวนมากแต่ไม่ส่ง ACK ปิดท้าย ทำให้ server เต็มไปด้วยการเชื่อมต่อค้างจนล่ม (DoS)
> - **UDP scanning is slow — EN:** Closed and open UDP ports often both stay silent, so scanners must wait for timeouts.
>   **TH:** สแกน UDP ช้า เพราะ port เปิดกับปิดมักเงียบเหมือนกัน ต้องรอ timeout
> - **TTL hints at the OS — EN:** Default TTL is usually **64** on Linux/macOS and **128** on Windows. A reply with TTL 127 probably came from a Windows host one hop away. `traceroute` also works by sending packets with TTL 1, 2, 3...
>   **TH:** ค่า TTL เริ่มต้นของ Linux/macOS มักเป็น **64** ส่วน Windows เป็น **128** ถ้า ping แล้วได้ TTL 127 น่าจะเป็น Windows ที่ห่างไป 1 hop และ `traceroute` ก็ทำงานโดยส่ง packet ที่ TTL = 1, 2, 3...
> - **EN:** In Wireshark, filter `tcp.flags.syn == 1` to see handshakes, or `udp` to see only UDP.
>   **TH:** ใน Wireshark ใช้ filter `tcp.flags.syn == 1` ดู handshake หรือ `udp` ดูเฉพาะ UDP

---

## Key takeaway / สรุป
- **TCP = reliable (เน้นความชัวร์)**, **UDP = fast (เน้นความเร็ว)**
- Packet = L3 + IP, Frame = L2 + MAC
- Handshake: SYN → SYN/ACK → ACK; close: FIN → ACK

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **acknowledgement** | แอค-นอว์-เลจ-เมนท์ | การยืนยันว่าได้รับแล้ว |
| **stateless** | สเตท-เลส | ไม่จำสถานะการเชื่อมต่อ |
| **checksum** | เช็ค-ซัม | ค่าที่ใช้ตรวจว่าข้อมูลเสียหายไหม |
| ➕ **overhead** | โอ-เวอร์-เฮด | ภาระ/ข้อมูลส่วนเกินที่ต้องส่งเพิ่ม |
| ➕ **reliable** | รี-ไล-อะ-เบิล | เชื่อถือได้ |

## Quick self-check / ทบทวนตัวเอง
1. Which flag starts a TCP connection? Which one ends it? / flag ไหนเริ่ม และ flag ไหนปิด → *SYN / FIN*
2. A frame carries which address? / frame มี address อะไร → *MAC*
3. Why does TTL exist? / TTL มีไว้ทำไม → *กัน packet วนไม่รู้จบ*
4. Which port is RDP? SMB? / RDP กับ SMB port อะไร → *3389 / 445*
5. Port scan reply is RST — open or closed? / ได้ RST กลับมา port เปิดหรือปิด → *ปิด (closed)*
