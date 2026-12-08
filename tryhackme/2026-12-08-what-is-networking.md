# TryHackMe – Pre Security › What is Networking?

วันที่ / Date: 8 ธ.ค. 2026
Room ที่ทำ / Room: What is Networking? — Task 3: Identifying Devices on a Network

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.

---

## Main idea / เนื้อหาหลัก
- **EN:** To talk to each other, devices need a way to identify themselves. Every device has two identifiers: an **IP address** (can change, like a name) and a **MAC address** (set at the factory, like a fingerprint).
- **TH:** อุปกรณ์จะคุยกันได้ต้องระบุตัวตนได้ก่อน อุปกรณ์มีตัวระบุ 2 อย่าง คือ **IP address** (เปลี่ยนได้ เหมือนชื่อคน) และ **MAC address** (ติดมาจากโรงงาน เหมือนลายนิ้วมือ)

| | IP address | MAC address |
|---|---|---|
| **Analogy / เปรียบเหมือน** | Name / ชื่อ | Fingerprint / ลายนิ้วมือ |
| **Can change? / เปลี่ยนได้ไหม** | Yes, changes when you join another network / เปลี่ยนเมื่อย้ายเครือข่าย | Fixed by the manufacturer, but can be faked / ติดมากับฮาร์ดแวร์ แต่ปลอมได้ |
| ➕ **Used where / ใช้ที่ไหน** | Across networks and the Internet / ข้ามเครือข่ายและบนอินเทอร์เน็ต | Only inside the local network / ใช้แค่ในวง LAN เดียวกัน |
| ➕ **Layer (OSI)** | Layer 3 – Network | Layer 2 – Data Link |

---

## 1. IP Address (Internet Protocol)
- **EN:** An IPv4 address has **4 sections** called **octets**, each from **0 to 255**, e.g. `192.168.1.77`.
  **TH:** IPv4 มี **4 ชุด** เรียกว่า **octet** แต่ละชุดมีค่า **0–255** เช่น `192.168.1.77`
- ➕ **Why 0–255? / ทำไมถึง 0–255 — EN:** IPv4 is **32 bits**; each octet is **8 bits**, and 8 bits can hold 2⁸ = 256 values (0–255). **TH:** IPv4 ยาว **32 บิต** แบ่งเป็น 4 ชุด ชุดละ **8 บิต** ซึ่งเก็บได้ 2⁸ = 256 ค่า คือ 0–255 (ดูโน้ต Data Representation เรื่องเลขฐานสอง)
  ```
  192      .168      .1        .77
  11000000 .10101000 .00000001 .01001101
  ```
- **EN:** Two devices on the same network **can't use the same IP at the same time**. ➕ If they do, it's an **IP conflict** and one of them loses connection.
  **TH:** ในเครือข่ายเดียวกัน **ห้ามใช้ IP ซ้ำพร้อมกัน** ➕ ถ้าซ้ำจะเกิด **IP conflict** และเครื่องใดเครื่องหนึ่งจะใช้เน็ตไม่ได้

### Private vs Public / IP ภายใน vs IP สาธารณะ
| Type | EN | TH |
|---|---|---|
| **Private** | Used inside a local network (LAN) | ใช้คุยกันในวง LAN |
| **Public** | Identifies you on the Internet, given by your **ISP** | ใช้ระบุตัวบนอินเทอร์เน็ต ได้มาจาก **ISP** (ผู้ให้บริการเน็ต) |

➕ **Private ranges / ช่วง IP ภายใน (จำไว้ใช้บ่อยมาก):**
| Range | ตัวอย่าง / Example |
|---|---|
| `10.0.0.0` – `10.255.255.255` | เครือข่ายองค์กรใหญ่ / large company networks |
| `172.16.0.0` – `172.31.255.255` | ⚠️ แค่ 172.**16** ถึง 172.**31** เท่านั้น (`172.32.x.x` เป็น public) |
| `192.168.0.0` – `192.168.255.255` | เราเตอร์บ้าน / home routers |

- **EN:** Devices at home have **different private IPs** but usually **share one public IP**.
  **TH:** เครื่องในบ้านมี **private IP ต่างกัน** แต่ปกติออกเน็ตด้วย **public IP เดียวกัน**
- ➕ **How sharing works: NAT / แชร์ IP ได้ยังไง — EN:** The router uses **NAT** (Network Address Translation) to swap each device's private IP for the shared public IP on the way out, and back on the way in. Private IPs are never routed on the Internet.
  **TH:** เราเตอร์ใช้ **NAT** แปลง private IP ของแต่ละเครื่องเป็น public IP ตอนส่งออก และแปลงกลับตอนข้อมูลตอบกลับมา private IP จึงไม่ถูกส่งออกไปบนอินเทอร์เน็ตตรงๆ
- ➕ **Who gives you an IP? / ใครแจก IP — EN:** Usually **DHCP** on the router hands out IPs automatically (**dynamic IP**). Servers often use a fixed **static IP**.
  **TH:** ส่วนใหญ่เราเตอร์ใช้ **DHCP** แจก IP ให้อัตโนมัติ (**dynamic IP**) ส่วนเซิร์ฟเวอร์มักตั้ง **static IP** ไว้ตายตัว
- ➕ **Special addresses / IP พิเศษที่ควรรู้:** `127.0.0.1` = **localhost** (the machine itself / เครื่องตัวเอง), `169.254.x.x` = **APIPA** (no DHCP answer, so the device gave itself an address / ไม่ได้ IP จาก DHCP เครื่องเลยตั้งเอง มักแปลว่าเน็ตมีปัญหา)
- ➕ **Check your own / ดู IP ของตัวเอง:** macOS/Linux `ifconfig` หรือ `ip a`; Windows `ipconfig`. Public IP: เปิดเว็บอย่าง ifconfig.me

---

## 2. IPv4 vs IPv6
| | IPv4 | IPv6 |
|---|---|---|
| **Length / ความยาว** | 32 bits | 128 bits |
| **Addresses / จำนวน** | 2³² ≈ 4.3 พันล้าน (4.3 billion) | 2¹²⁸ ≈ 3.4 × 10³⁸ |
| **Why / เหตุผล** | เริ่มไม่พอ (running out) | สร้างมาแก้ปัญหานี้ (solves the shortage) + ➕ more efficient / ทำงานได้มีประสิทธิภาพกว่า |
| ➕ **Looks like / หน้าตา** | `192.168.1.77` (ทศนิยม 4 ชุด, คั่นด้วย `.`) | `2001:0db8:85a3:0000:0000:8a2e:0370:7334` (ฐานสิบหก 8 ชุด, คั่นด้วย `:`) |

- **Note / หมายเหตุ — EN:** The room says IPv6 has "340 trillion-plus" addresses, which is far too small. The real number is about **340 undecillion** (3.4 × 10³⁸).
  **TH:** หน้าเว็บเขียนว่า IPv6 มี "340 trillion-plus" ซึ่งน้อยกว่าจริงมาก ค่าที่ถูกคือประมาณ **340 ล้านล้านล้านล้านล้านล้าน** (3.4 × 10³⁸)
- ➕ **Shortening IPv6 / ย่อ IPv6:** drop leading zeros and replace one run of all-zero groups with `::` / ตัด 0 นำหน้าออก และแทนกลุ่มที่เป็น 0 ติดกัน 1 ช่วงด้วย `::` → `2001:db8:85a3::8a2e:370:7334`

---

## 3. MAC Address (Media Access Control)
- **EN:** **12 hexadecimal characters** (48 bits), usually split into pairs, e.g. `a4:c3:f0:85:ac:2d`.
  **TH:** เป็น **เลขฐานสิบหก 12 ตัว** (48 บิต) มักเขียนเป็นคู่ เช่น `a4:c3:f0:85:ac:2d`
- **EN:** First 6 characters = the **manufacturer** (➕ called the **OUI**, Organizationally Unique Identifier). Last 6 = a **unique number** for that piece of hardware.
  **TH:** 6 ตัวแรก = **ผู้ผลิต** (➕ เรียกว่า **OUI**) 6 ตัวหลัง = **เลขเฉพาะ** ของชิ้นนั้น
  ```
  a4:c3:f0 : 85:ac:2d
  └ OUI ┘    └ unique ┘
  (ผู้ผลิต)     (เลขเฉพาะเครื่อง)
  ```
- ➕ **One MAC per network card, not per device / MAC ผูกกับการ์ดเครือข่าย ไม่ใช่ตัวเครื่อง — EN:** A laptop with Wi-Fi and Ethernet has **two** MAC addresses.
  **TH:** โน้ตบุ๊กที่มีทั้ง Wi-Fi และสาย LAN จะมี MAC **2 ตัว**
- ➕ **Random MAC / MAC สุ่ม — EN:** Modern phones and laptops (iOS, Android, Windows, macOS) can use a **private/random MAC** per Wi-Fi network for privacy, so "MAC never changes" isn't always true anymore.
  **TH:** มือถือและคอมรุ่นใหม่ใช้ **MAC สุ่ม** แยกตาม Wi-Fi แต่ละวงได้ เพื่อความเป็นส่วนตัว คำว่า "MAC ไม่เปลี่ยน" จึงไม่จริงเสมอไป
- ➕ **Check yours / ดู MAC ของตัวเอง:** macOS `ifconfig en0 | grep ether`; Linux `ip link`; Windows `getmac` หรือ `ipconfig /all`
- ➕ **Broadcast MAC:** `ff:ff:ff:ff:ff:ff` = send to everyone on the LAN / ส่งหาทุกเครื่องในวง LAN

---

## 4. MAC Spoofing
- **EN:** Pretending to be another device by **copying its MAC address**. If a system trusts the MAC alone, it can be fooled.
  **TH:** การ **ปลอม MAC** ให้เหมือนเครื่องอื่น ถ้าระบบเชื่อ MAC อย่างเดียวก็จะถูกหลอกได้
- **Room's example / ตัวอย่างในห้อง — EN:** A firewall allows traffic only from the admin's MAC address. An attacker who spoofs that MAC gets through.
  **TH:** Firewall อนุญาตเฉพาะ MAC ของแอดมิน ผู้โจมตีที่ปลอม MAC เป็นของแอดมินก็ผ่านได้
- ➕ **Real-world example / ตัวอย่างจริง — EN:** Paid hotel/café Wi-Fi often remembers paid devices by MAC. Copying a paid device's MAC can skip the payment page.
  **TH:** Wi-Fi โรงแรมหรือร้านกาแฟที่ต้องจ่ายเงิน มักจำเครื่องที่จ่ายแล้วด้วย MAC การก๊อปปี้ MAC ของเครื่องที่จ่ายแล้วจึงข้ามหน้าจ่ายเงินได้

**จำไว้ / Remember:** MAC **ไม่ใช่หลักฐานยืนยันตัวตน** และให้ลองเฉพาะในแล็บหรือเครือข่ายที่ได้รับอนุญาต
MAC is **not proof of identity**. Only try spoofing in labs or networks you're allowed to test.

---

## Room questions / คำถามในห้อง
| Question | Answer |
|---|---|
| What does the term "IP" stand for? | Internet Protocol |
| What is each section of an IP address called? | Octet |
| How many sections (in digits) does an IPv4 address have? | 4 |
| What does the term "IPv6" stand for? | Internet Protocol version 6 |
| What is the acronym for "Media Access Control"? / MAC stands for? | Media Access Control |
| Interactive lab: bypass the firewall | ปลอม MAC เป็นของเครื่องที่ firewall อนุญาต / Spoof the allowed device's MAC (flag not published) |

> คำถามอาจเขียนต่างจากในห้องเล็กน้อย ให้ยึดข้อความในห้องเป็นหลัก / Wording may differ slightly from the room.

---

> 🔐 Security angle / มุม Security
> - **Attacker / ฝั่งโจมตี — EN:** During recon, the first thing to learn is **which IP range you're in** (e.g. `10.10.x.x` on TryHackMe) and which hosts are alive. The **OUI** in a MAC can reveal the vendor (Apple, Cisco, VMware…), which hints at what the device is. Systems that trust MAC addresses (MAC filtering on Wi-Fi, captive portals) can be bypassed by spoofing.
>   **TH:** ตอนเก็บข้อมูล (recon) สิ่งแรกที่ต้องรู้คือ **อยู่ในวง IP ไหน** (เช่น `10.10.x.x` บน TryHackMe) และมีเครื่องไหนเปิดอยู่บ้าง ส่วน **OUI** ใน MAC บอกยี่ห้อได้ (Apple, Cisco, VMware…) ทำให้เดาได้ว่าเป็นอุปกรณ์อะไร ระบบที่เชื่อ MAC (MAC filtering ของ Wi-Fi, หน้า login ของ Wi-Fi สาธารณะ) ข้ามได้ด้วยการปลอม MAC
> - **Defender / ฝั่งป้องกัน — EN:** Never use MAC (or IP) alone as authentication. Use real authentication such as **WPA2/WPA3-Enterprise (802.1X)** with usernames/certificates. Watch for **two devices with the same MAC** at once, which is a sign of spoofing.
>   **TH:** อย่าใช้ MAC (หรือ IP) อย่างเดียวในการยืนยันตัวตน ให้ใช้การยืนยันจริงอย่าง **WPA2/WPA3-Enterprise (802.1X)** ที่ใช้ username หรือ certificate และคอยดูว่ามี **MAC ซ้ำกัน 2 เครื่องพร้อมกัน** หรือไม่ ซึ่งเป็นสัญญาณของการปลอม MAC
> - **Where this leads / ต่อไป:** Nmap host discovery and ARP (which links IP ↔ MAC) in later Network Fundamentals rooms and Phase 3. / ต่อยอดไป Nmap และ ARP (ตัวจับคู่ IP ↔ MAC) ในห้องถัดๆ ไปและ Phase 3

### ➕ Quick recap / สรุปสั้น
- IP = name (changes), MAC = fingerprint (built in, but fakeable). / IP เหมือนชื่อ เปลี่ยนได้ MAC เหมือนลายนิ้วมือ แต่ปลอมได้
- IPv4 = 4 octets × 8 bits = 32 bits, each 0–255. / IPv4 มี 4 octet ชุดละ 0–255
- Private: `10.x`, `172.16–31.x`, `192.168.x`; NAT shares one public IP. / IP ภายในมี 3 ช่วง และใช้ NAT แชร์ public IP
- IPv6 = 128 bits ≈ 3.4 × 10³⁸ addresses, written in hex with `:`. / IPv6 ยาว 128 บิต เขียนเป็นฐานสิบหกคั่นด้วย `:`
- MAC = 12 hex chars; first half = vendor (OUI). / MAC มี 12 ตัว ครึ่งแรกบอกผู้ผลิต
- MAC spoofing beats MAC-only security, so never trust MAC alone. / อย่าเชื่อ MAC อย่างเดียว
