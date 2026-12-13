# TryHackMe – Pre Security › Putting It All Together

วันที่ / Date: 13 ธ.ค. 2026
Room ที่ทำ / Room: Putting It All Together (บทสรุปของโมดูล How The Web Works / module wrap-up)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [DNS in Detail](2026-12-10-dns-in-detail.md) · [HTTP in Detail](2026-12-10-http-in-detail.md) · [How Websites Work](2026-12-13-how-websites-work.md) · [Packets & Frames](2026-12-09-packets-and-frames.md)

---

## Big idea / ใจความสำคัญ
- **EN:** A website doesn't just "appear". Loading one page is teamwork between the **browser ↔ DNS ↔ (WAF, load balancer) ↔ web server ↔ database**, in a fixed order.
- **TH:** เว็บไซต์ไม่ได้ขึ้นมาลอยๆ แต่เป็นผลจากการทำงานร่วมกันของ **เบราว์เซอร์ ↔ DNS ↔ (WAF, load balancer) ↔ เซิร์ฟเวอร์ ↔ ฐานข้อมูล** ตามลำดับขั้นตอน

---

## What happens when you type a URL and press Enter / พิมพ์ URL แล้วกด Enter เกิดอะไรขึ้น

| # | Step | EN | TH |
|---|---|---|---|
| 1 | **Type the URL** | User types `www.example.com` in the browser. | ผู้ใช้พิมพ์ URL เช่น `www.example.com` |
| 2 | **DNS lookup** | Browser turns the domain name into the server's IP address. | เบราว์เซอร์แปลงชื่อโดเมนเป็น IP ของเซิร์ฟเวอร์ |
| 3 | **Connect** | Browser connects to that IP with TCP (3-way handshake), plus a **TLS handshake** if HTTPS. | เชื่อมต่อไปยัง IP นั้นด้วย TCP (3-way handshake) และ **TLS handshake** ถ้าเป็น HTTPS |
| 4 | **HTTP request** | Browser sends a request, e.g. `GET / HTTP/1.1`. | ส่ง HTTP request เช่น `GET` เพื่อขอหน้าเว็บ |
| 5 | **Server processes** | Web server runs back-end code (PHP, Node.js…) and may query a database. | เซิร์ฟเวอร์ประมวลผลด้วยภาษาฝั่ง server และอาจดึงข้อมูลจากฐานข้อมูล |
| 6 | **HTTP response** | Server sends HTML/CSS/JS back with a status code, e.g. `200 OK`. | ส่งไฟล์ HTML/CSS/JS กลับมาพร้อมสถานะ เช่น `200 OK` |
| 7 | **Render** | Browser turns the files into the page you see (and requests images/CSS/JS it still needs). | เบราว์เซอร์แสดงผลเป็นหน้าเว็บ (และขอไฟล์รูป/CSS/JS ที่ยังขาดเพิ่ม) |

### ➕ Step 2 in detail: DNS lookup / ขยายขั้น DNS
1. **Local cache — EN:** browser & OS check if they already know the IP. **TH:** เบราว์เซอร์และ OS เช็ก cache ว่าเคยรู้ IP แล้วหรือยัง
2. **Recursive DNS server — EN:** usually your ISP's; checks its own cache. **TH:** มักเป็นของ ISP เช็ก cache ของตัวเองก่อน
3. **Root server — EN:** points to the right **TLD** server (`.com`). **TH:** ชี้ไปหา **TLD** server ที่ถูกต้อง (`.com`)
4. **TLD server — EN:** points to the domain's **authoritative** server. **TH:** ชี้ไปหา **authoritative** server ของโดเมนนั้น
5. **Authoritative server — EN:** gives the real IP; the answer is cached for its **TTL**. **TH:** ตอบ IP จริง แล้วคำตอบถูกเก็บ cache ตามค่า **TTL**

### ➕ Order used in the room's drag-and-drop task / ลำดับในโจทย์ลากวาง (Task 3)
1. Request website in browser / ขอเว็บผ่านเบราว์เซอร์
2. Check local cache for IP address / เช็ก cache ในเครื่องหา IP
3. Check your recursive DNS server for address / ถาม recursive DNS server
4. Query root server to find authoritative DNS server / ถาม root server เพื่อหา authoritative server
5. Authoritative DNS server advises IP address for the website / authoritative server ตอบ IP ของเว็บ
6. Request passes through a **Web Application Firewall** / request ผ่าน **WAF**
7. Request passes through a **load balancer** / request ผ่าน **load balancer**
8. Connect to web server on port 80 or 443 / เชื่อมต่อ web server ที่พอร์ต 80 หรือ 443
9. Web server receives the GET request / web server ได้รับ GET request
10. Web application talks to the database / web application คุยกับฐานข้อมูล
11. Browser renders the HTML into a viewable website / เบราว์เซอร์แสดง HTML เป็นหน้าเว็บ

> ตรวจกับหน้า Room อีกครั้งถ้าลำดับไม่ตรง / double-check against the room if the tiles differ. ไม่ใส่ flag ตามกฎของ repo / flag not published per repo rules.

---

## ➕ Other components / ส่วนประกอบอื่นที่ request ต้องผ่าน (Task 2)

| Component | EN | TH |
|---|---|---|
| **Load balancer** | Spreads traffic over several servers so no single one is overloaded, and keeps the site up if one fails. Uses algorithms like **round-robin** (take turns) or **weighted** (send to the least busy). Runs **health checks** and stops sending traffic to a server that doesn't respond. | กระจาย request ไปหลายเซิร์ฟเวอร์ ไม่ให้เครื่องไหนรับหนักเกิน และเว็บยังทำงานได้ถ้ามีเครื่องล่ม ใช้วิธี **round-robin** (เวียนกันรับ) หรือ **weighted** (ส่งให้เครื่องที่ว่างที่สุด) มี **health check** ถ้าเครื่องไหนไม่ตอบก็หยุดส่งไปหา |
| **CDN (Content Delivery Network)** | Copies **static files** (images, CSS, JS, video) to servers around the world and serves each user from the nearest one → faster sites, less load on the main server. | เก็บสำเนา **ไฟล์ static** ไว้ที่เซิร์ฟเวอร์ทั่วโลก ส่งให้ผู้ใช้จากเครื่องที่ใกล้ที่สุด → เว็บเร็วขึ้น เซิร์ฟเวอร์หลักเบาลง |
| **Database** | Stores data such as users, posts and orders. Examples: **MySQL, MSSQL, MongoDB, PostgreSQL**. | เก็บข้อมูล เช่น ผู้ใช้ โพสต์ คำสั่งซื้อ ตัวอย่าง: **MySQL, MSSQL, MongoDB, PostgreSQL** |
| **WAF (Web Application Firewall)** | Sits between the user and the web server. Blocks requests that look like attacks (SQLi, XSS), bots and too many requests (**rate limiting**). | อยู่ระหว่างผู้ใช้กับ web server กรอง request ที่ดูเป็นการโจมตี (SQLi, XSS), บอท และ request ถี่เกินไป (**rate limiting**) |

---

## ➕ How web servers work / เว็บเซิร์ฟเวอร์ทำงานยังไง (Task 4)

**Web server software / ซอฟต์แวร์ web server**
- **EN:** Software that listens for connections and serves files. Common ones: **Apache, Nginx, IIS, Node.js**. Default web root: `/var/www/html` (Linux), `C:\inetpub\wwwroot` (Windows IIS).
- **TH:** ซอฟต์แวร์ที่รอรับการเชื่อมต่อแล้วส่งไฟล์ให้ ที่นิยม: **Apache, Nginx, IIS, Node.js** โฟลเดอร์เว็บเริ่มต้น: `/var/www/html` (Linux), `C:\inetpub\wwwroot` (Windows IIS)

**Virtual hosts / โฮสต์เสมือน**
- **EN:** One server can host **many websites**. It reads the **Host** header in the request and serves the matching site's folder (e.g. `one.com` → `/var/www/website_one`).
- **TH:** เซิร์ฟเวอร์เดียวมีได้ **หลายเว็บ** โดยดู **Host** header ใน request แล้วส่งโฟลเดอร์ของเว็บนั้นให้ (เช่น `one.com` → `/var/www/website_one`)

**Static vs Dynamic content**
| Type | EN | TH |
|---|---|---|
| **Static** | Never changes: images, CSS, JS, plain HTML. Served as-is. | ไม่เปลี่ยน: รูป, CSS, JS, HTML ธรรมดา ส่งไปตามที่เป็น |
| **Dynamic** | Built per request by the **back end** (e.g. search results, a blog's latest posts). | ถูกสร้างใหม่ทุก request โดย **back end** (เช่น ผลการค้นหา, โพสต์ล่าสุด) |

**Scripting & back-end languages / ภาษาฝั่ง back end**
- **EN:** PHP, Python, Ruby, Node.js, Perl, etc. The **client never sees back-end code**, only its output (HTML).
- **TH:** PHP, Python, Ruby, Node.js, Perl ฯลฯ **ฝั่ง client ไม่เห็นโค้ด back end** เห็นแค่ผลลัพธ์ (HTML)

```php
<html><body>Hello <?php echo $_GET["name"]; ?></body></html>
```
- **EN:** Visiting `?name=adam` returns `Hello adam`. The PHP code itself stays on the server.
- **TH:** เข้า `?name=adam` จะได้ `Hello adam` ส่วนโค้ด PHP อยู่บน server ไม่ถูกส่งมา
- 🔐 ➕ **EN:** This example prints user input directly — that's exactly how **HTML Injection / XSS** happens (see [How Websites Work](2026-12-13-how-websites-work.md)). **TH:** ตัวอย่างนี้เอา input ผู้ใช้มาแสดงตรงๆ ซึ่งคือต้นเหตุของ **HTML Injection / XSS**

---

## 🔐 ➕ Security angle: an attack can happen at every step / มุม Security: ทุกขั้นถูกโจมตีได้

| Step | Attack (EN) | การโจมตี (TH) | Defence / การป้องกัน |
|---|---|---|---|
| DNS | DNS spoofing / cache poisoning sends you to a fake site | ปลอมคำตอบ DNS พาไปเว็บปลอม | DNSSEC, DNS over HTTPS |
| Connection | Man-in-the-middle reads plain HTTP | ดักอ่าน HTTP ธรรมดากลางทาง | HTTPS/TLS, HSTS |
| Load balancer / server | DDoS floods it with traffic | ยิง traffic ถล่มให้ล่ม | CDN, rate limiting, load balancing |
| Request | Attacker edits requests (Burp Suite): SQLi, XSS, IDOR | แก้ request ส่งค่าอันตราย | WAF + validate input on the server |
| Web server | Version disclosure, misconfiguration, directory listing | เวอร์ชันหลุด, ตั้งค่าผิด, เปิด list ไฟล์ | Hide version, patch, harden config |
| Database | SQL injection steals data | SQLi ขโมยข้อมูล | Prepared statements, least privilege |
| Browser | Sensitive data in source, malicious JS | ความลับหลุดใน source, JS อันตราย | No secrets in front end, CSP |

> **EN:** As a pentester, knowing this flow tells you *where* to look. As a defender, it tells you *where* to put protection.
> **TH:** ฝั่ง pentest รู้ flow นี้แล้วจะรู้ว่าต้องหาช่องโหว่ *ตรงไหน* ฝั่งป้องกันจะรู้ว่าต้องวางระบบป้องกัน *ตรงไหน*

---

## ➕ Answers / คำตอบ (concepts)
1. What can host static files and speed up a client's visit? / อะไรเก็บไฟล์ static และทำให้เว็บเร็วขึ้น → **CDN**
2. What does web server software use to host multiple sites? / web server ใช้อะไรให้มีหลายเว็บ → **Virtual Hosts**
3. Content that changes = static or dynamic? / เนื้อหาที่เปลี่ยนได้คืออะไร → **Dynamic**
4. Does the client see back-end code? / client เห็นโค้ด back end ไหม → **No (Nay)**

## Key takeaway / สรุป
- **URL → DNS → TCP/TLS → WAF → Load balancer → Web server → Database → Response → Render**
- **Static = served as-is, Dynamic = built by the back end** / static ส่งตามที่มี, dynamic ถูกสร้างโดย back end
- **One server, many sites = virtual hosts (Host header)** / เซิร์ฟเวอร์เดียวหลายเว็บ = virtual host
- **Every step is an attack surface** / ทุกขั้นคือจุดที่ถูกโจมตีได้

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **render** | เรน-เดอร์ | แปลงโค้ดเป็นภาพที่แสดงบนจอ |
| **load balancer** | โหลด แบ-ลัน-เซอร์ | ตัวกระจาย traffic ไปหลายเซิร์ฟเวอร์ |
| **latency** | เล-เทิน-ซี | ความหน่วง/เวลาที่ข้อมูลใช้เดินทาง |
| **redundancy** | ริ-ดัน-ดัน-ซี | การมีสำรอง เครื่องหนึ่งล่มยังมีอีกเครื่อง |
| **attack surface** | อะ-แทค เซอร์-ฟิส | จุดทั้งหมดที่ระบบอาจถูกโจมตีได้ |

## Quick self-check / ทบทวนตัวเอง
1. What comes first: WAF or web server? / อะไรมาก่อน WAF หรือ web server → *WAF*
2. What does a load balancer do when a server fails a health check? / server ไม่ผ่าน health check แล้ว load balancer ทำอะไร → *หยุดส่ง traffic ไปเครื่องนั้น*
3. Which header makes virtual hosts work? / header ไหนทำให้ virtual host ทำงาน → *Host*
4. Which DNS server gives the final IP? / DNS server ตัวไหนตอบ IP สุดท้าย → *Authoritative*
5. Name one attack at the DNS step. / ยกตัวอย่างการโจมตีที่ขั้น DNS → *DNS spoofing / cache poisoning*
