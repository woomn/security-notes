# TryHackMe – Pre Security › DNS in Detail

วันที่ / Date: 10 ธ.ค. 2026
Room ที่ทำ / Room: DNS in Detail (Network Fundamentals → How The Web Works) — Task 4: Making A Request

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.
> Related / เกี่ยวข้อง: [OSI Model](2026-12-09-osi-model.md) · [Packets & Frames](2026-12-09-packets-and-frames.md)

---

## Task 4: Making A Request / ขั้นตอนเมื่อเรา request โดเมนเนม

### 1. Local cache / แคชในเครื่อง
- **EN:** Your computer first checks its **local cache**. If you looked up this name recently, the answer is already there and no request leaves your machine.
  **TH:** เครื่องเราเช็ก **local cache** ก่อน ถ้าเพิ่งค้นชื่อนี้ไปไม่นาน จะได้คำตอบจากแคชในเครื่องเลย ไม่ต้องส่ง request ออกไปไหน
- ➕ **EN:** "Local" really means several layers: the **browser cache**, the **OS cache**, and the **hosts file** (`/etc/hosts` on Linux/macOS, `C:\Windows\System32\drivers\etc\hosts` on Windows).
  **TH:** "ในเครื่อง" จริงๆ มีหลายชั้น: **แคชของเบราว์เซอร์**, **แคชของ OS** และไฟล์ **hosts** (`/etc/hosts` บน Linux/macOS, `C:\Windows\System32\drivers\etc\hosts` บน Windows)

### 2. Recursive DNS Server
- **EN:** If it's not cached, the request goes to a **Recursive DNS Server**. Your **ISP** usually provides one, but you can choose your own.
  **TH:** ถ้าไม่เจอในแคช request จะไปที่ **Recursive DNS Server** ปกติ **ISP** เป็นคนจัดให้ แต่เราเลือกเองได้
  - ➕ Public examples / ตัวอย่างที่ใช้กันทั่วไป: Cloudflare `1.1.1.1`, Google `8.8.8.8`, Quad9 `9.9.9.9`
- **EN:** It has its **own cache**. Popular sites (Google, Facebook, Twitter) are usually already cached, so it answers immediately. If not, it starts the search at a **Root DNS Server**.
  **TH:** เซิร์ฟเวอร์นี้มี **แคชของตัวเอง** เว็บดังๆ (Google, Facebook, Twitter) มักอยู่ในแคชแล้วจึงตอบได้ทันที ถ้าไม่เจอจะเริ่มถามจาก **Root DNS Server**
- ➕ **Why "recursive"? / ทำไมเรียก "recursive" — EN:** Your computer asks **one** question and waits for the **final answer**; the recursive server does all the asking for you. The questions it sends to root → TLD → authoritative are **iterative**: each one only replies "I don't know, ask *that* server".
  **TH:** เครื่องเราถาม **ครั้งเดียว** แล้วรอ **คำตอบสุดท้าย** ส่วน recursive server เป็นคนวิ่งถามแทนทั้งหมด การถาม root → TLD → authoritative เป็นแบบ **iterative** คือแต่ละที่ตอบแค่ว่า "ฉันไม่รู้ ไปถาม *ที่นั่น* ต่อ"

### 3. Root DNS Server
- **EN:** The root servers are the **backbone** of DNS. They look at the **Top Level Domain (TLD)** of the request and point to the right TLD server. For `www.tryhackme.com` they see **.com** and refer the request to a .com TLD server.
  **TH:** Root server เป็น **กระดูกสันหลัง** ของระบบ DNS ดูจาก **Top Level Domain (TLD)** แล้วชี้ไปที่ TLD server ที่ถูกต้อง เช่น `www.tryhackme.com` → รู้ว่าเป็น **.com** แล้วส่งต่อไปยัง TLD server ของ .com
- ➕ **EN:** There are **13 root server names** (`a.root-servers.net` to `m.root-servers.net`), but each runs as hundreds of copies around the world (**anycast**).
  **TH:** root server มี **13 ชื่อ** (`a` ถึง `m.root-servers.net`) แต่แต่ละชื่อมีเครื่องจริงหลายร้อยเครื่องกระจายทั่วโลก (เทคนิค **anycast**)

### 4. TLD Server
- **EN:** The TLD server knows where to find the **authoritative server** (also called the **nameserver**) for the domain. For `tryhackme.com` these are `kip.ns.cloudflare.com` and `uma.ns.cloudflare.com`. There are usually several for **backup (redundancy)**.
  **TH:** TLD server เก็บข้อมูลว่า **authoritative server** (หรือ **nameserver**) ของโดเมนอยู่ที่ไหน เช่น `tryhackme.com` ใช้ `kip.ns.cloudflare.com` และ `uma.ns.cloudflare.com` มักมีหลายตัวไว้ **สำรองกัน**

### 5. Authoritative DNS Server (Nameserver)
- **EN:** This server **stores the real DNS records** for the domain. It's also where you **update** them if you want to change a record.
  **TH:** เป็นเซิร์ฟเวอร์ที่ **เก็บ DNS record จริง** ของโดเมนนั้น และเป็นที่ที่ต้องไป **แก้ไข** ถ้าจะเปลี่ยน record

### 6. The answer comes back / ส่งคำตอบกลับ
- **EN:** The record goes back to the **Recursive DNS Server**, which **caches** it for future requests, then passes it back to your computer.
  **TH:** record ถูกส่งกลับไปที่ **Recursive DNS Server** ซึ่งจะ **แคชไว้** ใช้ครั้งหน้า แล้วส่งต่อกลับมาที่เครื่องเรา
- **TTL (Time To Live) — EN:** Every record has a **TTL in seconds** that says how long it may be cached before it must be looked up again.
  **TH:** ทุก record มีค่า **TTL หน่วยเป็นวินาที** บอกว่าแคชไว้ได้นานแค่ไหนก่อนต้องถามใหม่
  - ➕ **EN:** That's why a DNS change can take a while to show everywhere: old copies stay cached until their TTL runs out. Low TTL = changes show fast but more lookups; high TTL = fewer lookups but slow changes.
    **TH:** นี่คือเหตุผลที่เปลี่ยน DNS แล้วบางคนยังเห็นค่าเก่า เพราะแคชเก่ายังไม่หมดอายุ TTL ต่ำ = เปลี่ยนแล้วเห็นผลเร็วแต่ต้องถามบ่อย, TTL สูง = ถามน้อยแต่เปลี่ยนแล้วเห็นผลช้า

```
            ① cache?                ②
 [Your PC] ─────────▶ [Recursive DNS] ──③──▶ [Root]           "ไปถาม .com"
     ▲                     │  ▲      ──④──▶ [TLD .com]        "ไปถาม kip/uma.ns.cloudflare.com"
     │                     │  └──────⑤──▶ [Authoritative]     "IP คือ ..." (+ TTL)
     └────────⑥────────────┘  (cache ตาม TTL แล้วส่งกลับ)
```

---

## ➕ Try it yourself / ลองเองในเครื่อง
```bash
dig www.tryhackme.com          # ดู record และค่า TTL (ตัวเลขคอลัมน์ที่ 2)
dig +trace www.tryhackme.com   # ดูการเดินทาง root → TLD → authoritative ทีละขั้น
dig NS tryhackme.com           # ดู nameserver ของโดเมน
nslookup www.tryhackme.com     # ใช้ได้ทั้ง Windows / macOS / Linux
```
- **EN:** Run `dig` twice: the TTL number goes **down** the second time — you're seeing a cached answer counting down.
  **TH:** ลองรัน `dig` 2 ครั้ง ค่า TTL ครั้งที่สองจะ **ลดลง** แปลว่ากำลังได้คำตอบจากแคชที่นับถอยหลังอยู่

---

> 🔐 ➕ Security angle / มุม Security
> - **DNS cache poisoning / spoofing — EN:** If an attacker slips a fake record into a recursive server's cache, everyone using it is sent to the attacker's IP until the TTL ends. **DNSSEC** adds signatures so fake records can be detected.
>   **TH:** ถ้าผู้โจมตีแทรก record ปลอมเข้าแคชของ recursive server ได้ ทุกคนที่ใช้เซิร์ฟเวอร์นั้นจะถูกพาไป IP ของผู้โจมตีจนกว่า TTL จะหมด **DNSSEC** ช่วยเพิ่มลายเซ็นให้ตรวจจับ record ปลอมได้
> - **Hosts file abuse — EN:** Malware can edit the hosts file to redirect a bank's domain to a fake site, because the hosts file is checked before any DNS server.
>   **TH:** มัลแวร์อาจแก้ไฟล์ hosts ให้โดเมนธนาคารชี้ไปเว็บปลอม เพราะเครื่องเช็กไฟล์ hosts ก่อนถาม DNS server
> - **Recon (Red Team) — EN:** DNS is often the first step of a pentest: finding nameservers, subdomains and mail servers shows what a company has online.
>   **TH:** DNS มักเป็นขั้นแรกของ pentest การหา nameserver, subdomain และ mail server ทำให้เห็นว่าบริษัทมีระบบอะไรออนไลน์อยู่บ้าง
> - **Monitoring (Blue Team) — EN:** Odd DNS traffic — very long random subdomains or huge numbers of lookups — can mean **DNS tunneling** (hiding data inside DNS queries) or malware calling home.
>   **TH:** ทราฟฟิก DNS ที่แปลก เช่น subdomain ยาวสุ่มๆ หรือถามถี่ผิดปกติ อาจเป็น **DNS tunneling** (ซ่อนข้อมูลใน DNS query) หรือมัลแวร์ติดต่อกลับหาผู้สั่งการ

---

## Answers / คำตอบท้าย Task 4
1. What field specifies how long a DNS record should be cached for? / field ที่บอกว่าแคชได้นานแค่ไหน → **TTL**
2. What type of DNS Server is usually provided by your ISP? / DNS server ที่ ISP มักจัดให้ → **Recursive**
3. What type of server holds all the records for a domain? / server ที่เก็บ record ทั้งหมดของโดเมน → **Authoritative**

## Key takeaway / สรุป
- Order / ลำดับ: **local cache → recursive → root → TLD → authoritative → back (cached by TTL)**
- **Recursive** = asks for you and caches / ถามแทนเราและเก็บแคช
- **Root** = points to the TLD / ชี้ไปที่ TLD
- **TLD** = points to the nameserver / ชี้ไปที่ nameserver
- **Authoritative** = holds the real records / เก็บ record จริง

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **recursive** | รี-เคอร์-ซีฟ | ทำแทนจนได้คำตอบสุดท้าย (ในที่นี้คือถามต่อแทนเรา) |
| **authoritative** | ออ-ธอ-ริ-เท-ทีฟ | เป็นต้นทางที่เชื่อถือได้ของข้อมูลนั้น |
| **cache** | แคช | ที่เก็บข้อมูลชั่วคราวเพื่อเรียกใช้ซ้ำได้เร็ว |
| **redundancy** | รี-ดัน-เดิน-ซี | การมีของสำรองเผื่อตัวหลักล่ม |
| ➕ **poisoning** | พอย-เซิน-นิ่ง | การใส่ข้อมูลปลอมเข้าไปในแคช/ระบบ |

## Quick self-check / ทบทวนตัวเอง
1. What does the computer check before asking any server? / เครื่องเช็กอะไรก่อนถาม server → *local cache (browser, OS, hosts file)*
2. Who goes from root → TLD → authoritative for you? / ใครวิ่งถามแทนเรา → *recursive DNS server*
3. Root server sees `.com` and does what? / root เห็น `.com` แล้วทำอะไร → *ส่งต่อไป TLD server ของ .com*
4. Why can a DNS change take hours to show? / ทำไมเปลี่ยน DNS แล้วบางคนยังเห็นค่าเก่า → *แคชเก่ายังไม่หมด TTL*
5. Name one DNS attack. / ยกตัวอย่างการโจมตี DNS 1 อย่าง → *cache poisoning / DNS tunneling*
