# TryHackMe – Pre Security › Extending Your Network

วันที่ / Date: 9 ธ.ค. 2026
Room ที่ทำ / Room: Extending Your Network (Network Fundamentals)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.
> Related / เกี่ยวข้อง: [OSI Model](2026-12-09-osi-model.md) · [Packets & Frames](2026-12-09-packets-and-frames.md)

---

## Task 1: Port Forwarding
- **EN:** Port forwarding lets a service running inside the LAN (e.g. a web server at `192.168.1.10:80`) be reached from the Internet through the network's **public IP** (in the room: `82.62.51.70`).
  **TH:** การเปิดให้บริการที่รันอยู่ในวงแลน (เช่น web server `192.168.1.10:80`) เข้าถึงได้จาก Internet ผ่าน **public IP** ของเครือข่าย (ตัวอย่างในห้อง: `82.62.51.70`)
- **EN:** Without port forwarding, the service works only inside the network — an **intranet**.
  **TH:** ถ้าไม่ทำ port forwarding บริการนั้นจะใช้ได้แค่ภายในเครือข่าย เรียกว่า **intranet**
- **Configured on the router / ตั้งค่าที่ router**

```
Internet user ──▶ 82.62.51.70:80 ──[router: forward port 80]──▶ 192.168.1.10:80 (web server)
                  (public IP)                                  (private IP, inside LAN)
```

- **Common confusion / จุดที่มักสับสน — EN:** Port forwarding only **opens a path from outside**. The **firewall decides which traffic is allowed**. If the firewall says no, a forwarded port still can't be reached.
  **TH:** port forwarding แค่ **เปิดทางจากข้างนอกเข้ามา** ส่วน **firewall เป็นตัวตัดสินว่าทราฟฟิกไหนผ่านได้** ถ้า firewall ไม่อนุญาต ต่อให้ forward พอร์ตไว้แล้วก็เข้าไม่ได้
- ➕ **Why it's needed / ทำไมต้องมี — EN:** Devices at home share one public IP through **NAT** (Network Address Translation). Outside users can't see private IPs like `192.168.x.x`, so the router must be told which inside device gets traffic for each port.
  **TH:** เครื่องในบ้านใช้ public IP ร่วมกันผ่าน **NAT** คนข้างนอกมองไม่เห็น IP ภายในอย่าง `192.168.x.x` เลยต้องบอก router ว่า port ไหนให้ส่งต่อไปเครื่องไหน

> 🔐 ➕ Security angle / มุม Security
> - **EN:** Every forwarded port is a door open to the whole Internet. Bots scan the Internet all day; services like RDP (3389) or SMB (445) forwarded by mistake get attacked within hours.
>   **TH:** ทุก port ที่ forward คือประตูที่เปิดให้คนทั้งโลก บอตสแกนเน็ตอยู่ตลอดเวลา ถ้าเผลอ forward RDP (3389) หรือ SMB (445) ออกไป จะโดนโจมตีภายในไม่กี่ชั่วโมง
> - **EN:** Search engines like **Shodan** list devices with open ports — used by attackers *and* defenders.
>   **TH:** เว็บอย่าง **Shodan** รวบรวมอุปกรณ์ที่เปิด port ไว้ ใช้ได้ทั้งฝั่งโจมตีและฝั่งป้องกัน

---

## Task 2: Firewalls 101
- **EN:** A firewall is like **border control** for a network: it decides to **allow or deny** traffic going **in** (inbound) and **out** (outbound).
  **TH:** firewall เปรียบได้กับ **ด่านตรวจคนเข้าเมือง** ของเครือข่าย ตัดสินว่าจะ **allow/deny** ทราฟฟิกขาเข้าและขาออก
- **4 things it checks / เกณฑ์ 4 อย่าง** (found by **packet inspection** / การตรวจ packet):
  1. Where is it from? → **source** / มาจากไหน
  2. Where is it going? → **destination** / ไปที่ไหน
  3. Which **port**? / ใช้พอร์ตอะไร
  4. Which **protocol** (TCP/UDP)? / ใช้โปรโตคอลอะไร

| | **Stateful** | **Stateless** |
|---|---|---|
| How / ทำงานยังไง | Looks at the **whole connection** from start to finish / ดูทั้ง connection ตั้งแต่ต้นจนจบ | Looks at **each packet alone** against fixed rules / ดูทีละ packet ตามกฎตายตัว |
| Pros / ข้อดี | Smarter decisions / ตัดสินใจฉลาดกว่า | Fast and light; good for large traffic (e.g. a DDoS) / เร็ว เบา รับทราฟฟิกปริมาณมากได้ |
| Cons / ข้อเสีย | Uses many resources; if a connection looks bad it may block the **whole device** / กินทรัพยากรมาก ถ้า connection ไหนดูไม่ดีอาจบล็อกทั้งเครื่อง | Only as good as its rules / ป้องกันได้ดีแค่ไหนขึ้นกับกฎที่ตั้งไว้ |

- ➕ **Stateful example / ตัวอย่าง — EN:** A stateful firewall remembers that *you* sent a request to a website, so it allows the reply back in automatically. A stateless firewall needs a separate rule for the reply.
  **TH:** stateful จำได้ว่า *เรา* เป็นคนขอเว็บไปเอง เลยปล่อยคำตอบกลับเข้ามาอัตโนมัติ ส่วน stateless ต้องเขียนกฎแยกให้ขาตอบกลับด้วย
- **Types / รูปแบบ:** hardware firewalls for large organisations, firewalls built into home routers, and software firewalls.
  **TH:** แบบ hardware สำหรับองค์กรใหญ่, แบบที่ติดมากับ router และแบบ software
  - ➕ Software examples / ตัวอย่าง software: Windows Defender Firewall, `iptables`/`nftables` and `ufw` on Linux, `pf` on macOS
  - ➕ **Note / หมายเหตุ:** The room mentions **Snort**, but Snort is really an **IDS/IPS** (detects or blocks attacks by matching patterns), not a classic firewall. It is often used *together* with a firewall.
    Room ยกตัวอย่าง **Snort** แต่จริงๆ Snort คือ **IDS/IPS** (ตรวจจับ/บล็อกการโจมตีจากรูปแบบที่รู้จัก) ไม่ใช่ firewall แบบดั้งเดิม มักใช้คู่กับ firewall

➕ **How rules work / กฎทำงานยังไง**
- **EN:** Rules are usually checked **top to bottom**; the **first match wins**. Good practice is **default deny**: block everything, then allow only what's needed.
  **TH:** กฎมักถูกเช็กจาก **บนลงล่าง** เจอกฎแรกที่ตรงก็ใช้กฎนั้นเลย แนวปฏิบัติที่ดีคือ **default deny** บล็อกทั้งหมดก่อน แล้วค่อยเปิดเฉพาะที่จำเป็น
- **Actions / คำสั่ง:** **ACCEPT** (ให้ผ่าน), **DROP** (ทิ้งเงียบๆ ไม่ตอบ), ➕ **REJECT** (ทิ้งแล้วแจ้งกลับว่าถูกปฏิเสธ)

---

## Task 3: Practical – Firewall
- **EN:** Write a firewall rule to block the malicious traffic described in the task to get the flag.
  **TH:** เขียน firewall rule เพื่อบล็อกทราฟฟิกอันตรายตามที่โจทย์กำหนด แล้วจะได้ flag

![Firewall lab](images/2026-12-09-firewall-lab.png)

**What the picture shows / รูปนี้แสดงอะไร**
- **Network / เครือข่าย — EN:** Two computers on the left send traffic through the **router** (which is also the firewall) to the web server **203.0.110.1** on the right.
  **TH:** คอม 2 เครื่องทางซ้ายส่งทราฟฟิกผ่าน **router** (ซึ่งทำหน้าที่ firewall ด้วย) ไปยัง web server **203.0.110.1** ทางขวา
- **Red dots / จุดแดง — EN:** Malicious packets from **198.51.100.34** (the attacker) heading to port 80.
  **TH:** packet อันตรายจาก **198.51.100.34** (ผู้โจมตี) ที่วิ่งไปหา port 80
- **Green dot / จุดเขียว — EN:** Normal, legitimate traffic from **203.0.113.99**.
  **TH:** ทราฟฟิกปกติจาก **203.0.113.99**
- **The rule added / กฎที่ใส่:**

| Source IP | Destination IP | Port | Action |
|---|---|---|---|
| 198.51.100.34 | 203.0.110.1 | 80 | DROP |

- **Meaning / ความหมาย — EN:** "Any packet **from** 198.51.100.34 **to** 203.0.110.1 on **port 80** → drop it." The red packets pile up and stop at the router, while the green traffic from 203.0.113.99 still passes because no rule matches it.
  **TH:** "packet ไหนมา **จาก** 198.51.100.34 ไป **ที่** 203.0.110.1 **port 80** → ทิ้ง" จุดแดงเลยไปกองหยุดอยู่ที่ router ส่วนจุดเขียวจาก 203.0.113.99 ยังผ่านได้ เพราะไม่ตรงกับกฎนี้
- ➕ **Lesson / บทเรียน — EN:** A precise rule blocks only the attacker, not real users. Blocking all of port 80 would also cut off the good traffic.
  **TH:** กฎที่ระบุชัดจะบล็อกแค่ผู้โจมตีโดยไม่กระทบผู้ใช้จริง ถ้าบล็อก port 80 ทั้งหมด คนปกติก็จะเข้าเว็บไม่ได้ไปด้วย
- ➕ **This is a stateless-style rule / กฎแบบนี้เป็นแนว stateless** (judges each packet by IP + port only) / ตัดสินทีละ packet จาก IP กับ port

---

## Task 4: VPN Basics
- **VPN (Virtual Private Network) — EN:** Creates a **tunnel** across the Internet so devices on different networks can join one private network safely (e.g. linking two company branches).
  **TH:** สร้าง **tunnel** ผ่าน Internet ให้อุปกรณ์ที่อยู่คนละเครือข่ายมาอยู่ใน private network เดียวกันอย่างปลอดภัย (เช่นเชื่อมสองสาขาของบริษัท)

```
Branch A ══╗                               ╔══ Branch B
           ╚═══ encrypted tunnel (Internet) ═══╝
```

**Benefits / ข้อดี**
- **EN:** Connects networks that are far apart. **TH:** เชื่อมเครือข่ายที่อยู่ไกลกันได้
- **EN:** Data is **encrypted**, so it stays private — useful on public Wi-Fi. **TH:** ข้อมูลถูกเข้ารหัส เป็นส่วนตัว เหมาะกับ Wi-Fi สาธารณะ
- **EN:** Some **anonymity** — how much depends on the VPN provider and whether it keeps logs. **TH:** ช่วยเรื่องความเป็นนิรนาม แต่ขึ้นกับผู้ให้บริการและการเก็บ log
- **EN:** TryHackMe uses a VPN so you can reach its lab machines. **TH:** TryHackMe ใช้ VPN ให้เราต่อเข้าเครื่องแล็บ

**VPN technologies in the room / เทคโนโลยี VPN ในห้องนี้**
| Tech | EN | TH | Strength / จุดเด่น–จุดด้อย |
|---|---|---|---|
| **PPP** | Used for authentication and encryption (the room says with private keys and certificates) but **can't route across networks** by itself | ใช้ยืนยันตัวตนและเข้ารหัส แต่ **route ข้ามเครือข่ายเองไม่ได้** | Needs PPTP to travel / ต้องอาศัย PPTP |
| **PPTP** | Lets PPP data travel across networks | ทำให้ PPP ข้ามเครือข่ายได้ | Easy, widely supported, but **weak encryption** / ตั้งง่าย รองรับเยอะ แต่เข้ารหัสอ่อน |
| **IPSec** | Encrypts data using the IP framework | เข้ารหัสด้วย IP framework | Harder to set up, but **strong encryption** and wide support / ตั้งยากกว่า แต่แข็งแรง |
| ➕ **OpenVPN** | Open-source VPN using TLS — the one TryHackMe gives you (`.ovpn` file) | VPN โอเพนซอร์สที่ใช้ TLS ตัวที่ TryHackMe ให้โหลดไฟล์ `.ovpn` | Strong, common |
| ➕ **WireGuard** | Modern, small and fast VPN | VPN รุ่นใหม่ เล็กและเร็ว | Strong, simple |

> 🔐 ➕ Security angle / มุม Security
> - **EN:** PPTP is considered **broken** today — never use it for anything important.
>   **TH:** PPTP ถือว่า **ไม่ปลอดภัยแล้ว** ห้ามใช้กับงานสำคัญ
> - **EN:** A VPN hides traffic from the local network, but the **VPN provider can see it**. It also doesn't protect you from malware or phishing.
>   **TH:** VPN ซ่อนข้อมูลจากคนในเครือข่ายเดียวกัน แต่ **ผู้ให้บริการ VPN มองเห็นได้** และ VPN ไม่ได้ป้องกัน malware หรือ phishing
> - **EN:** Company VPN gateways are a favourite attack target: one stolen VPN password can let an attacker inside the whole network.
>   **TH:** VPN ของบริษัทเป็นเป้าโจมตียอดนิยม รหัส VPN หลุดรหัสเดียว ผู้โจมตีก็เข้ามาในเครือข่ายภายในได้ทั้งหมด

---

## Task 5: LAN Networking Devices

### Router (Layer 3)
- **EN:** Connects **different networks** and passes data between them (**routing**). Picks the best path using: path **length**, **reliability**, and **medium speed** (e.g. fibre vs copper).
  **TH:** เชื่อม **เครือข่ายต่างๆ** เข้าหากันและส่งข้อมูลข้ามเครือข่าย (**routing**) เลือกเส้นทางที่ดีที่สุดจาก ความสั้นของเส้นทาง, ความน่าเชื่อถือ และความเร็วของสื่อ (เช่น ไฟเบอร์ กับ สายทองแดง)

### Switch
- **EN:** Connects many devices together (usually **4–64 ports**). **TH:** เชื่อมอุปกรณ์หลายเครื่องเข้าด้วยกัน (ปกติ 4–64 พอร์ต)

| | **Layer 2 switch** | **Layer 3 switch** |
|---|---|---|
| EN | Sends **frames** to devices using **MAC addresses** | Sends **frames and packets** (uses IP) and can do some **routing** |
| TH | ส่ง frame ไปยังอุปกรณ์ด้วย MAC address | ส่งได้ทั้ง frame และ packet (ใช้ IP) และทำ routing บางส่วนได้ |

### VLAN (Virtual LAN)
- **EN:** Splits one physical network into **virtual** parts. Example: Sales and Accounting can both reach the Internet but **can't talk to each other**. This improves security by enforcing rules between groups.
  **TH:** แบ่งเครือข่ายจริงเป็นส่วนย่อยแบบ **virtual** เช่น ฝ่าย Sales กับ Accounting ใช้ Internet ได้ทั้งคู่แต่ **คุยกันเองไม่ได้** ช่วยเพิ่มความปลอดภัยด้วยการบังคับใช้กฎระหว่างกลุ่ม

```
                 ┌──────────── Router ── Internet
                 │
          ┌── Layer 3 switch ──┐
     VLAN 10 (Sales)      VLAN 20 (Accounting)
       PC  PC  PC            PC  PC
   ✔ Internet   ✘ Sales ↔ Accounting
```

> 🔐 ➕ Security angle / มุม Security
> - **Network segmentation / การแบ่งเครือข่าย — EN:** If one PC in Sales is hacked, VLANs stop the attacker from moving straight into Accounting (**lateral movement**).
>   **TH:** ถ้าเครื่องในฝ่าย Sales โดนแฮก VLAN จะกันไม่ให้ผู้โจมตีเดินต่อไปฝ่ายบัญชีได้ง่ายๆ (เรียกว่า **lateral movement**)
> - **EN:** Pentesters check whether segmentation really works — e.g. can a guest Wi-Fi reach internal servers?
>   **TH:** งาน pentest มักเช็กว่าการแบ่งเครือข่ายใช้ได้จริงไหม เช่น Wi-Fi แขกเข้าถึง server ภายในได้หรือเปล่า

---

## Task 6: Practical – Network Simulator
- **EN:** A simulator that sends packets through a network so you can watch the **TCP handshake (SYN → SYN/ACK → ACK)** and see how routers and switches forward data.
  **TH:** แล็บจำลองการส่ง packet ในเครือข่าย ให้เห็นการทำ **TCP handshake (SYN → SYN/ACK → ACK)** และดูว่า router/switch ส่งต่อข้อมูลอย่างไร
- ➕ **What to notice / สิ่งที่ควรสังเกต — EN:** Before the first packet goes out, the computer sends an **ARP** request ("who has this IP?") to find the MAC address of the next device. Switches deliver it by MAC; routers forward it between networks by IP.
  **TH:** ก่อนส่ง packet แรก เครื่องจะส่ง **ARP** ถามก่อนว่า "IP นี้คือ MAC อะไร" เพื่อหาเครื่องถัดไป switch ส่งต่อด้วย MAC ส่วน router ส่งข้ามเครือข่ายด้วย IP

---

## Key takeaway / สรุป
- **Port forwarding** = opens an inside service to the Internet / เปิดบริการภายในออกสู่ Internet
- **Firewall** = decides which traffic may pass / คุมว่าทราฟฟิกไหนผ่านได้
- **VPN** = connects networks safely through an encrypted tunnel / เชื่อมเครือข่ายอย่างปลอดภัยผ่าน tunnel
- **Router / Switch / VLAN** = decide how data travels inside and between networks / กำหนดว่าข้อมูลเดินทางในเครือข่ายอย่างไร

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **inbound / outbound** | อิน-บาวด์ / เอาท์-บาวด์ | ทราฟฟิกขาเข้า / ขาออก |
| **tunnel** | ทัน-เนิล | ช่องทางเข้ารหัสที่ห่อข้อมูลส่งผ่านเน็ต |
| **segmentation** | เซก-เมน-เท-ชั่น | การแบ่งเครือข่ายเป็นส่วนย่อย |
| ➕ **lateral movement** | แลท-เทอ-รัล มูฟ-เมนท์ | การที่ผู้โจมตีขยับจากเครื่องหนึ่งไปอีกเครื่องในเครือข่าย |
| ➕ **default deny** | ดี-ฟอลท์ ดี-ไน | ปฏิเสธทุกอย่างเป็นค่าเริ่มต้น แล้วค่อยอนุญาตเฉพาะที่จำเป็น |

## Quick self-check / ทบทวนตัวเอง
1. Port forwarding is set up on which device? / ตั้งค่า port forwarding ที่อุปกรณ์ไหน → *router*
2. Firewall that looks at the whole connection? / firewall ที่ดูทั้ง connection → *stateful*
3. Which VPN tech has weak encryption? / VPN แบบไหนเข้ารหัสอ่อน → *PPTP*
4. Layer 2 switch forwards by…? / switch ชั้น 2 ส่งต่อด้วยอะไร → *MAC address*
5. DROP vs REJECT? / ต่างกันยังไง → *DROP ทิ้งเงียบ, REJECT ทิ้งแล้วแจ้งกลับ*
