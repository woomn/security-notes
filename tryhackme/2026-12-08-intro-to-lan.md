# TryHackMe – Pre Security › Intro to LAN

วันที่ / Date: 8 ธ.ค. 2026
Room ที่ทำ / Room: Intro to LAN — Task 1: Introducing LAN Topologies

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.

---

## Main idea / เนื้อหาหลัก
- **LAN (Local Area Network) — EN:** A network covering a small area, such as a home, dorm or office.
  **TH:** เครือข่ายในพื้นที่จำกัด เช่น บ้าน หอพัก หรือออฟฟิศ
- **Topology — EN:** The layout of how devices are connected.
  **TH:** รูปแบบการต่ออุปกรณ์ในเครือข่าย

### ➕ Network sizes / ขนาดของเครือข่าย
| Type | EN | TH / ตัวอย่าง |
|---|---|---|
| **PAN** – Personal Area Network | Around one person | อุปกรณ์รอบตัว เช่น หูฟัง Bluetooth กับมือถือ |
| **LAN** – Local Area Network | One building or site | บ้าน หอ ออฟฟิศ |
| **MAN** – Metropolitan Area Network | A city or campus | เครือข่ายทั้งมหาวิทยาลัยหรือทั้งเมือง |
| **WAN** – Wide Area Network | Across cities/countries | เชื่อมสาขาต่างจังหวัด; อินเทอร์เน็ตคือ WAN ที่ใหญ่ที่สุด |

---

## LAN Topologies / รูปแบบการต่อเครือข่าย

| Type / แบบ | How it connects / ต่อกันยังไง | Pros / ข้อดี | Cons / ข้อเสีย |
|---|---|---|---|
| **Star (ดาว)** | All devices connect to a central **switch** or **hub** / ทุกเครื่องต่อเข้าอุปกรณ์กลาง | Most common, reliable, easy to scale / นิยมสุด เสถียร เพิ่มเครื่องง่าย | Costly (more cable + central device); the centre is a **single point of failure** / แพง ถ้าตัวกลางพัง เครื่องที่ต่ออยู่ใช้ไม่ได้ |
| **Bus** | All devices share one **backbone** cable / ทุกเครื่องใช้สายหลักเส้นเดียว | Cheap, simple to set up / ถูก ติดตั้งง่าย | Bottlenecks when busy, hard to troubleshoot, no backup if the backbone breaks / ช้าเมื่อใช้พร้อมกัน หาจุดเสียยาก สายหลักขาดคือล่ม |
| **Ring (วงแหวน)** | Devices form a loop; data travels **one way** / ต่อกันเป็นวง ข้อมูลส่งต่อกันไปทางเดียว | Little cabling, fewer bottlenecks, fairly easy to troubleshoot / ใช้สายน้อย คอขวดน้อย หาจุดเสียค่อนข้างง่าย | Data may pass many devices; one broken cable or device stops the whole ring / ข้อมูลอาจผ่านหลายเครื่อง สายขาดหรือเครื่องเดียวเสียก็ล่มทั้งวง |

- **Ring rule / กฎของ Ring — EN:** A device sends its **own data first**, then forwards other devices' data.
  **TH:** ในวง Ring เครื่องจะส่งข้อมูลของตัวเองก่อน แล้วค่อยส่งต่อของคนอื่น

```
   Star                 Bus                        Ring
  A   B           A   B   C   D                  A ── B
   \ /            |   |   |   |                  |    |
  [SW]──C       ══╧═══╧═══╧═══╧══ (backbone)      D ── C
   / \
  D   E
```

### ➕ Two more you'll see / อีก 2 แบบที่ควรรู้
| Type | EN | TH |
|---|---|---|
| **Mesh** | Devices connect to many others; several paths between any two. Very reliable but costly. Used in core/ISP networks and mesh Wi-Fi. | แต่ละเครื่องต่อกับหลายเครื่อง มีหลายเส้นทาง ทนมากแต่แพง ใช้ในเครือข่ายแกนหลักและ Wi-Fi แบบ mesh |
| **Hybrid** | A mix of the above, e.g. several stars joined together. Most real company networks look like this. | ผสมหลายแบบ เช่น หลายวง Star ต่อกัน เครือข่ายองค์กรจริงส่วนใหญ่เป็นแบบนี้ |

---

## Devices / อุปกรณ์

| Device | EN | TH | ➕ Uses / ดูจาก | ➕ OSI Layer |
|---|---|---|---|---|
| **Hub** | Repeats data to **every port**, so it wastes bandwidth and others can sniff it | ส่งข้อมูลออกทุกพอร์ต เปลืองแบนด์วิดท์ และเครื่องอื่นดักดูได้ | Nothing, just repeats / ไม่ดูอะไรเลย | 1 – Physical |
| **Switch** | Connects devices **within one network** and sends data only to the right port | เชื่อมหลายอุปกรณ์ในเครือข่ายเดียวกัน จำได้ว่าเครื่องไหนอยู่พอร์ตไหน จึงส่งตรงถึงปลายทาง | **MAC address** | 2 – Data Link |
| **Router** | Connects **different networks** and passes data between them; finding the path is called **routing** | เชื่อมระหว่างเครือข่าย กระบวนการหาเส้นทางส่งข้อมูลเรียกว่า **routing** | **IP address** | 3 – Network |

- ➕ **How a switch remembers / switch จำได้ยังไง — EN:** It keeps a **MAC address table** (also called the CAM table): "MAC `a4:c3:…` is on port 3". It learns this from the source MAC of each frame it receives. (See the What is Networking? note for MAC addresses.)
  **TH:** switch มี **ตาราง MAC** (CAM table) จดว่า "MAC `a4:c3:…` อยู่พอร์ต 3" โดยเรียนรู้จาก MAC ต้นทางของข้อมูลที่วิ่งเข้ามา (เรื่อง MAC ดูโน้ต What is Networking?)
- ➕ **Home "router" = 4 devices in one box / เราเตอร์บ้านคือ 4 อย่างในกล่องเดียว:** modem (ต่อสายจาก ISP) + router (เชื่อมบ้านกับอินเทอร์เน็ต + NAT) + switch (พอร์ต LAN ด้านหลัง) + Wi-Fi access point
- **Redundancy — EN:** Having backup paths keeps the network running if one path fails.
  **TH:** มีหลายเส้นทาง ถ้าเส้นหนึ่งล่มยังใช้อีกเส้นได้

**จำสั้นๆ / Remember:** Switch ใช้ภายในวง (ดู MAC) ส่วน Router ใช้ข้ามวง (ดู IP)
Switch = inside one network (MAC); Router = between networks (IP).

---

## Room questions / คำถามในห้อง
| Question | Answer |
|---|---|
| What does LAN stand for? | Local Area Network |
| What is the verb given to the job that routers perform? | Routing |
| Which device centrally connects multiple devices on the local network and sends data to the correct location? | Switch |
| Which topology is cost-efficient to set up? | Bus |
| Which topology is expensive to set up and maintain? | Star |
| Interactive lab | ลองทำให้แต่ละ topology ล่มเพื่อดูจุดอ่อน / Break each topology to see its weak point (flag not published) |

> คำถามอาจเขียนต่างจากในห้องเล็กน้อย ให้ยึดข้อความในห้องเป็นหลัก / Wording may differ slightly from the room.

---

> 🔐 Security angle / มุม Security
> - **Attacker / ฝั่งโจมตี — EN:** On a **hub**, every device sees everyone's traffic, so sniffing with Wireshark is trivial. A switch prevents that, but attackers can try **MAC flooding**: sending thousands of fake MACs to fill the switch's table so it falls back to sending to every port, like a hub. **ARP spoofing** (later in this room) is another way to redirect traffic on a switched LAN.
>   **TH:** ถ้าใช้ **hub** ทุกเครื่องเห็นข้อมูลของทุกคน ดักด้วย Wireshark ได้ทันที switch ป้องกันเรื่องนี้ได้ แต่ผู้โจมตีอาจทำ **MAC flooding** คือยิง MAC ปลอมเป็นพันๆ ตัวจนตารางของ switch เต็ม แล้ว switch จะส่งข้อมูลออกทุกพอร์ตเหมือน hub ส่วน **ARP spoofing** (เรียนในห้องนี้ต่อ) เป็นอีกวิธีที่ใช้เบี่ยงข้อมูลในวง LAN
> - **Defender / ฝั่งป้องกัน — EN:** A **single point of failure** (the centre of a star, a bus backbone) is an **Availability** risk in the CIA triad; fix it with **redundancy**. Use managed switches with **port security** (limit MACs per port) to stop MAC flooding, and split the network into segments (**VLANs**, subnets behind routers) so one compromised device can't reach everything.
>   **TH:** **จุดที่พังจุดเดียวแล้วล่มทั้งระบบ** (ตัวกลางของ Star, สายหลักของ Bus) คือความเสี่ยงด้าน **Availability** ใน CIA triad แก้ด้วย **redundancy** ใช้ switch ที่ตั้งค่าได้และเปิด **port security** (จำกัดจำนวน MAC ต่อพอร์ต) กัน MAC flooding และแบ่งเครือข่ายเป็นส่วนๆ (**VLAN**, subnet ที่คั่นด้วย router) ถ้ามีเครื่องหนึ่งโดนเจาะ จะได้เข้าถึงทั้งหมดไม่ได้
> - Practise only in labs / ฝึกเฉพาะใน lab ที่ได้รับอนุญาตเท่านั้น

### ➕ Quick recap / สรุปสั้น
- LAN = small area; WAN = across distances; the Internet is the biggest WAN. / LAN พื้นที่เล็ก WAN ข้ามระยะไกล
- Star = central device (common, single point of failure); Bus = one cable (cheap, fragile); Ring = loop, one direction. / Star มีตัวกลาง, Bus สายเส้นเดียว, Ring เป็นวง
- Hub = every port (sniffable); Switch = right port via MAC; Router = between networks via IP. / Hub ส่งทุกพอร์ต, Switch ส่งตรงด้วย MAC, Router ข้ามวงด้วย IP
- Redundancy = backup paths = availability. / มีเส้นทางสำรอง ระบบไม่ล่ม
