# Analyzing a DNS Lookup and TCP 3-Way Handshake with Wireshark

**Date:** 2026-12-20 · **Lab:** Kali Linux on VirtualBox (NAT) · **Tool:** Wireshark

## Goal
See what happens on the network when I open a website:
first the DNS lookup, then the TCP connection, then the connection close.

## Step 1 – Capture
I captured on `eth0` while running `dig example.com` and `curl http://example.com`,
then used the display filter `dns or tcp.port == 80`.

## Step 2 – DNS lookup
![DNS query](images/dns-query.png)

- Frame 7: my VM (10.0.2.15) asked the DNS server 1.1.1.1 for the **A record** of example.com.
- It uses **UDP**, source port 57502 → destination port **53**.
- Transaction ID: **0x42e7**. Recursion desired = 1 (please resolve the full name for me).
- The client also sent an AAAA (IPv6) query at the same time (frame 6, ID 0x44d0).

![DNS response](images/dns-response.png)

- Frame 9: the response has the **same Transaction ID (0x42e7)**, so the client knows it answers frame 7.
- Flags 0x8180: it is a response, recursion is available, reply code = No error.
- Answers: 104.20.23.154 and 172.66.147.243. Response time: about 67 ms.
- Observation: DNS returned both IPv4 (A) and IPv6 (AAAA) addresses, and curl
  connected over **IPv6** (2606:4700:10::6814:179a), the first AAAA answer.

## Step 3 – TCP 3-way handshake and connection close
![Flow graph](images/flow-graph.jpg)

| Frame | Direction | Flags | Seq | Ack |
|---|---|---|---|---|
| 10 | Client :50550 → Server :80 | SYN | 0 | – |
| 11 | Server → Client | SYN, ACK | 0 | 1 |
| 12 | Client → Server | ACK | 1 | 1 |

(Wireshark shows relative sequence numbers.)

After the handshake, the client sent `GET /` (75 bytes, Seq 1 → 76) and received
`HTTP/1.1 200 OK` (936 bytes). Then both sides closed the connection with
FIN/ACK (frames 17–20).

Key point: SYN and FIN each use **one sequence number**, even with no data.
That is why the client's Seq goes 0 → 1 after SYN and 76 → 77 after FIN.

## Why this matters for security
- An Nmap SYN scan (`-sS`) sends only the SYN and never completes the handshake.
- DNS can be abused (spoofing, data exfiltration through DNS queries),
  so defenders monitor DNS traffic.
- Plain HTTP on port 80 is not encrypted: anyone on the path can read the GET request.

## What I learned
- DNS uses UDP because a DNS query is short and needs only one request, so speed matters most. Websites use TCP because they send a lot of data that must arrive complete and in the correct order.
- Before this lab, I thought the Transaction ID was just a counter, but it is actually a random number that links each DNS response to its query. Because it is random, it is harder for an attacker to send a fake (spoofed) response.

## Key terms / คำศัพท์สำคัญ
| Term | English | ภาษาไทย |
|---|---|---|
| UDP | Sends data without setting up a connection first. Fast, but no delivery guarantee. | ส่งเลยไม่ต้องตั้งสายก่อน เร็ว แต่ไม่รับประกันว่าถึง |
| TCP | Sets up a connection first, then makes sure data arrives complete and in order. | ตั้งสายก่อนแล้วค่อยส่ง รับประกันว่าข้อมูลถึงครบและเรียงลำดับถูก |
| A / AAAA record | DNS record that maps a name to an IPv4 / IPv6 address. | ข้อมูลใน DNS ที่บอกว่าชื่อนี้คือ IPv4 (A) หรือ IPv6 (AAAA) อะไร |
| Transaction ID | Random number that links a DNS response to its query. | เลขสุ่มที่ใช้จับคู่คำตอบกับคำถาม |
| Seq (sequence number) | "The data I am sending starts at this number." | "ข้อมูลที่ฉันส่งตอนนี้เริ่มที่เลขนี้" |
| Ack (acknowledgment number) | "I received everything up to here. Send this number next." | "ได้รับครบแล้ว ส่งเลขถัดไปนี้มาได้เลย" |
| SYN / FIN | Flags to open / close a TCP connection. Each uses one sequence number. | ธงขอเปิด / ปิดการเชื่อมต่อ แต่ละตัวนับเลข Seq เพิ่ม 1 |
| RST | Flag that cuts a connection immediately. | ธงตัดการเชื่อมต่อทันที |

## อธิบายแบบเข้าใจง่าย (ภาษาไทย)

### ภาพรวม: พิมพ์ `curl http://example.com` แล้วเกิดอะไรขึ้น
คอมพิวเตอร์รู้จักแต่ IP ไม่รู้จักชื่อเว็บ จึงต้องทำ 3 ขั้น
1. **DNS** ถามว่า example.com คือ IP อะไร (เหมือนเปิดสมุดโทรศัพท์)
2. **TCP handshake** โทรไปขอเชื่อมต่อกับ IP นั้น
3. **ส่งข้อมูลแล้วปิด** ขอหน้าเว็บ รับหน้าเว็บ แล้ววางสาย

### ขั้น 1: DNS (frame 6–9)
- VM (10.0.2.15) ถาม 1.1.1.1 ผ่าน **UDP port 53** ว่า example.com มี IP อะไร
- ถามพร้อมกัน 2 แบบ: **A** = ขอ IPv4 (frame 7), **AAAA** = ขอ IPv6 (frame 6)
- แต่ละคำถามมี **Transaction ID** เป็นเลขสุ่ม (0x42e7, 0x44d0) ไม่ได้เรียงกัน
- คำตอบที่มี ID ตรงกัน (frame 9 = 0x42e7) คือคำตอบของคำถามนั้น เหมือนเรียกเลขคิวตรงกับบัตรที่ถือ
- **ทำไมต้องสุ่ม:** ถ้าเดาเลขได้ คนร้ายจะส่งคำตอบปลอมมาก่อน แล้วพาเราไปเว็บปลอม (DNS spoofing)
- **Recursion desired = 1** = "ช่วยไปหาคำตอบสุดท้ายมาให้เลย" 1.1.1.1 ไปไล่ถาม server อื่นต่อให้เอง
- คำตอบ: 104.20.23.154 และ 172.66.147.243 (เว็บใหญ่มีหลาย server) ใช้เวลา 67 ms
- **ข้อสังเกต:** ได้ทั้ง IPv4 และ IPv6 แต่ curl เลือก IPv6 เพราะระบบส่วนใหญ่ลอง IPv6 ก่อนถ้าใช้ได้

### ทำไม DNS ใช้ UDP แต่เว็บใช้ TCP
- DNS เป็นคำถามสั้นครั้งเดียว ถ้าหายก็ถามใหม่ ไม่ต้องเสียเวลาตั้งสาย จึงใช้ UDP
- หน้าเว็บมีข้อมูลเยอะ (ในแลปนี้ 936 byte) ต้องถึงครบและเรียงลำดับถูก ไม่งั้นหน้าเว็บพัง จึงใช้ TCP

### ขั้น 2: TCP 3-way handshake (frame 10–12)
| Frame | เทียบกับการโทร | Flag |
|---|---|---|
| 10 | client: "ฮัลโหล ได้ยินไหม ฉันเริ่มนับที่ 0" | SYN, Seq=0 |
| 11 | server: "ได้ยิน รอเลข 1 จากนาย ส่วนฉันเริ่มที่ 0" | SYN+ACK, Seq=0, Ack=1 |
| 12 | client: "โอเค รอเลข 1 จากนายเหมือนกัน" | ACK, Seq=1, Ack=1 |

- Port **80** = เว็บ HTTP, Port **50550** = เลขที่เครื่องเราสุ่มมาใช้ชั่วคราวสำหรับการเชื่อมต่อครั้งนี้

### ขั้น 3: ส่งข้อมูลแล้วปิด (frame 13–20)
- frame 13: client ส่ง `GET /` ยาว 75 byte เริ่มที่ Seq=1 → ใช้เลข 1–75
- frame 14: server ตอบ Ack=76 = "ได้ครบ 75 byte แล้ว ส่งเลข 76 ต่อได้"
- frame 15: server ส่งหน้าเว็บ 936 byte (HTTP 200 OK) → client ตอบ Ack=937 (1 + 936)
- frame 17–20: ต่างฝ่ายต่างส่ง **FIN** ("ฉันไม่มีอะไรส่งแล้ว") แล้วอีกฝั่งตอบ ACK = บอกลาก่อนวางสาย
- **สูตรจำ:** Ack = Seq + จำนวน byte ที่ได้รับ เช่น ส่ง 100 byte เริ่มที่ Seq=1 → Ack=101
- **SYN และ FIN นับเพิ่ม 1** ทั้งที่ไม่มีข้อมูล เพื่อให้อีกฝั่ง ACK ยืนยันได้ว่าคำขอเปิด/ปิดไปถึงจริง (Seq ของ client: 0 → 1 หลัง SYN, 76 → 77 หลัง FIN)

### SYN scan ต่างจาก handshake ปกติอย่างไร
| | Handshake ปกติ | Nmap SYN scan (`-sS`) |
|---|---|---|
| 1 | ส่ง SYN | ส่ง SYN |
| 2 | ได้ SYN+ACK | ได้ SYN+ACK = port เปิด / ได้ RST = port ปิด |
| 3 | ส่ง ACK แล้วคุยต่อ | ไม่ส่ง ACK แต่ส่ง RST ตัดสายทันที |

- เหมือนโทรไป พอปลายสายรับว่า "ฮัลโหล" ก็วางทันที แค่อยากรู้ว่ามีคนรับไหม
- **ฝั่งโจมตี:** เร็ว และบางระบบไม่บันทึก log เพราะ connection ไม่สมบูรณ์
- **ฝั่งป้องกัน:** ถ้าเห็น SYN จาก IP เดียวยิงหลาย port ติดกันโดยไม่มี ACK ตาม = กำลังโดนสแกน

### ทำไมเรื่องนี้สำคัญกับ Security
- **DNS spoofing:** ปลอมคำตอบ DNS เพื่อพาเหยื่อไปเว็บปลอม
- **DNS exfiltration:** มัลแวร์แอบส่งข้อมูลออกโดยซ่อนไว้ใน DNS query ทีม Blue Team จึงต้องเฝ้าดู DNS
- **HTTP ไม่เข้ารหัส:** ใครดักอยู่กลางทางเห็น `GET /` ได้เหมือนที่เห็นใน Wireshark ถ้าเป็น HTTPS จะเห็นแค่ข้อมูลที่ถูกเข้ารหัส

### ทบทวนตัวเอง (ตอบได้ = เข้าใจแล้ว)
1. ทำไม DNS ใช้ UDP แต่เว็บใช้ TCP?
2. Transaction ID มีไว้ทำอะไร และทำไมต้องเป็นเลขสุ่ม?
3. ส่งข้อมูล 100 byte เริ่มที่ Seq=1 อีกฝั่งจะตอบ Ack เท่าไหร่?
4. SYN scan ต่างจาก handshake ปกติตรงไหน และฝั่งป้องกันจะสังเกตได้อย่างไร?
