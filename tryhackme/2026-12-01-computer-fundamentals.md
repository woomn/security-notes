# TryHackMe – Pre Security › Computer Fundamentals

วันที่ / Date: 1 ธ.ค. 2026
Room ที่ทำ / Rooms: Inside a Computer System, Computer Types, Client-Server Basics

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps

---

## Room 1: Inside a Computer System

### Main components / ส่วนประกอบหลัก
| Part | EN | TH |
|---|---|---|
| **CPU** | The "brain". Runs instructions one step at a time, very fast. Good at general, sequential work. | สมองของเครื่อง ประมวลผลคำสั่งทีละขั้นอย่างรวดเร็ว เก่งงานทั่วไปที่ต้องทำตามลำดับ |
| **GPU** | Thousands of small cores doing simple maths in parallel. Used for graphics, AI and password cracking. | มีแกนเล็กๆ หลายพันแกนคำนวณง่ายๆ พร้อมกัน ใช้กับกราฟิก, AI และการแคร็กรหัสผ่าน |
| **RAM** | Short-term working memory. Fast, but **volatile**: data is lost when power is off. | หน่วยความจำระยะสั้นที่ใช้ขณะทำงาน เร็วแต่ **volatile** ปิดเครื่องแล้วข้อมูลหาย |
| **Storage (HDD / SSD)** | Long-term, **non-volatile** storage. SSD (flash chips) is much faster than HDD (spinning disk). | ที่เก็บข้อมูลถาวร ปิดเครื่องข้อมูลยังอยู่ SSD (ชิปแฟลช) เร็วกว่า HDD (จานหมุน) มาก |
| ➕ **Motherboard** | The main board that connects every part so they can talk to each other. | แผงวงจรหลักที่เชื่อมทุกชิ้นเข้าด้วยกัน ให้ส่งข้อมูลหากันได้ |
| **PSU (Power Supply)** | Converts wall power into the voltages each part needs. | แปลงไฟบ้านเป็นแรงดันไฟที่อุปกรณ์แต่ละชิ้นต้องใช้ |

➕ **How they work together / ทำงานร่วมกันยังไง**
- **EN:** A program is stored on the SSD → loaded into RAM when opened → the CPU reads and runs it from RAM. RAM sits in the middle because storage is too slow for the CPU.
- **TH:** โปรแกรมเก็บอยู่ใน SSD → ตอนเปิดจะถูกโหลดเข้า RAM → CPU อ่านและรันจาก RAM ที่ต้องมี RAM คั่นกลางเพราะ storage ช้าเกินไปสำหรับ CPU

> 🔐 Security angle / มุม Security
> - **EN:** Running processes, open network connections and sometimes encryption keys exist **only in RAM**. In forensics, capture memory **before** shutting a machine down.
>   **TH:** โปรแกรมที่กำลังรัน, การเชื่อมต่อเครือข่าย และบางครั้งกุญแจเข้ารหัส มีอยู่ **แค่ใน RAM** งาน forensics จึงต้องเก็บ memory **ก่อน**ปิดเครื่อง
> - ➕ **EN:** GPUs can try billions of password guesses per second, which is why short passwords are weak.
>   **TH:** GPU ลองเดารหัสผ่านได้หลายพันล้านครั้งต่อวินาที รหัสผ่านสั้นๆ จึงไม่ปลอดภัย

---

## Room 2: Computer Types

| Type | EN | TH |
|---|---|---|
| **Desktop** | Stays in one place; easy to upgrade. | คอมตั้งโต๊ะ ใช้งานอยู่กับที่ อัปเกรดง่าย |
| **Laptop** | Portable computer with a battery. | คอมพกพา มีแบตเตอรี่ |
| **Smartphone** | Small, always-connected computer focused on communication. | คอมขนาดเล็กที่ต่อเน็ตตลอด เน้นการสื่อสาร |
| **Server** | Runs 24/7 to provide services (web, email, games) to many clients at once. Often has no screen. | เปิดตลอด 24 ชม. ให้บริการ client หลายเครื่องพร้อมกัน (เว็บ อีเมล เกม) ส่วนใหญ่ไม่มีจอ |
| **Embedded / IoT** | A small computer built into a device (cameras, sensors, smart fridges). | คอมเล็กๆ ที่ฝังอยู่ในอุปกรณ์ (กล้อง เซนเซอร์ ตู้เย็นอัจฉริยะ) |

➕ **Key idea / แนวคิดหลัก**
- **EN:** Every type has the same core parts (CPU, memory, storage); they differ in size, power and purpose. Anything with a CPU and a network connection can be attacked.
- **TH:** ทุกประเภทมีส่วนประกอบหลักเหมือนกัน (CPU, memory, storage) ต่างกันแค่ขนาด กำลัง และหน้าที่ อะไรก็ตามที่มี CPU และต่อเน็ตได้ ก็ถูกโจมตีได้

> 🔐 Security angle / มุม Security
> - **EN:** IoT devices often ship with weak default passwords that nobody changes and rarely get updates. The **Mirai botnet** (2016) took over huge numbers of cameras and routers this way and used them for DDoS attacks.
>   **TH:** อุปกรณ์ IoT มักมีรหัสผ่านเริ่มต้นง่ายๆ ที่ไม่มีใครเปลี่ยน และแทบไม่ได้อัปเดต **Mirai botnet** (2016) ยึดกล้องและเราเตอร์จำนวนมากด้วยวิธีนี้แล้วเอาไปยิง DDoS
> - ➕ **EN:** Servers are high-value targets because they hold data for many users and are always online.
>   **TH:** Server เป็นเป้าหมายสำคัญ เพราะเก็บข้อมูลของผู้ใช้จำนวนมากและออนไลน์ตลอด

---

## Room 3: Client-Server Basics

- **Client — EN:** The device or program that **sends a request**, e.g. your browser. **TH:** เครื่องหรือโปรแกรมที่ **ส่ง request** ไปขอ เช่น browser
- **Server — EN:** The machine that **receives the request and sends back a response**. **TH:** เครื่องที่ **รับ request แล้วส่ง response กลับ**
- **Example — EN:** Opening a website: browser → request → web server → response (the page) → browser shows it.
  **TH:** เปิดเว็บ: browser → ส่ง request → web server → ส่ง response (หน้าเว็บ) กลับ → browser แสดงผล

➕ **Extra / เสริม**
- **Protocol — EN:** The agreed rules for how client and server talk, e.g. **HTTP/HTTPS** for websites. **TH:** กติกาที่ตกลงกันว่า client กับ server คุยกันแบบไหน เช่น **HTTP/HTTPS** สำหรับเว็บ
- **IP address & port — EN:** The IP finds the server; the **port** picks the service on it (HTTP 80, HTTPS 443, SSH 22).
  **TH:** IP ใช้หาเครื่อง server ส่วน **port** ใช้เลือกบริการบนเครื่องนั้น (HTTP 80, HTTPS 443, SSH 22)
- **One server, many clients — EN:** A server handles many clients at the same time. **TH:** server หนึ่งเครื่องรองรับ client ได้หลายเครื่องพร้อมกัน

> 🔐 Security angle / มุม Security
> - **EN:** Never trust input from the client: attackers can edit requests (later you'll do this with Burp Suite). The server must check everything.
>   **TH:** อย่าเชื่อข้อมูลที่มาจาก client เพราะผู้โจมตีแก้ request ได้ (เดี๋ยวจะได้ลองด้วย Burp Suite) server ต้องตรวจทุกอย่างเอง
> - **EN:** Each open port on a server is a possible way in. That is why pentesters scan ports first (Nmap).
>   **TH:** ทุก port ที่เปิดอยู่บน server คือทางเข้าที่เป็นไปได้ pentester จึงเริ่มจากการ scan port (Nmap)
