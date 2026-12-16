# TryHackMe – Search Skills

วันที่ / Date: 16 ธ.ค. 2026
Room ที่ทำ / Room: Search Skills — Task 5: Technical Documentation (man pages)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [Operating Systems Basics (Linux CLI)](2026-12-04-operating-systems-basics.md) · [Packets & Frames](2026-12-09-packets-and-frames.md) · [Become a Hacker](2026-12-15-become-a-hacker.md)

---

## Big idea / ใจความสำคัญ
- **EN:** When you get stuck with a tool, check its **official documentation first**, not last. It is written by the people who built the tool, so it is more accurate and more up to date than third-party tutorials.
- **TH:** เวลาติดปัญหากับเครื่องมือ ให้เปิด **เอกสารทางการเป็นที่แรก** ไม่ใช่ที่สุดท้าย เพราะเขียนโดยคนที่สร้างเครื่องมือนั้นเอง จึงถูกต้องและอัปเดตกว่าบทความหรือคลิปสอนจากที่อื่น

| Source / แหล่ง | Trust / ความน่าเชื่อถือ | Use it for / ใช้เมื่อ |
|---|---|---|
| **Official docs, man pages** | ⭐⭐⭐ Highest / สูงสุด | Exact options, syntax / option และรูปแบบคำสั่งที่ถูกต้อง |
| ➕ **Tool's own `--help` / `-h`** | ⭐⭐⭐ | Quick reminder of flags / ดู flag แบบเร็ว |
| **Third-party tutorials, blogs, YouTube** | ⭐⭐ Can be outdated / อาจล้าสมัย | Ideas, real-world walkthroughs / ไอเดียและตัวอย่างการใช้งานจริง |
| ➕ **Forums, AI answers** | ⭐ Must verify / ต้องตรวจสอบเสมอ | Hints, then confirm in the docs / ได้ไอเดีย แล้วกลับมายืนยันกับเอกสารทางการ |

---

## Linux man pages / คู่มือ man ของ Linux
- **EN:** `man` = **manual**. It is built into Linux, so it works **offline**. Most commands and many security tools (nmap, nc, curl, ssh…) have one.
- **TH:** `man` ย่อมาจาก **manual (คู่มือ)** ติดมากับ Linux อยู่แล้ว ใช้ได้แม้**ไม่มีอินเทอร์เน็ต** คำสั่งส่วนใหญ่และเครื่องมือ Security จำนวนมาก (nmap, nc, curl, ssh…) มีคู่มือนี้

```bash
man <command>      # e.g. man nc
```

### Sections of a man page / ส่วนต่างๆ ของ man page
| Section | EN | TH |
|---|---|---|
| **NAME** | Command name + one-line summary | ชื่อคำสั่งและหน้าที่แบบสั้นๆ |
| **SYNOPSIS** | How to type it, with all options. `[ ]` = optional | รูปแบบการพิมพ์คำสั่งและ option ทั้งหมด `[ ]` = ใส่หรือไม่ใส่ก็ได้ |
| **DESCRIPTION** | What the command and each option do | อธิบายรายละเอียดคำสั่งและแต่ละ option |
| **EXAMPLES** | Real usage examples, usually near the end | ตัวอย่างการใช้งานจริง มักอยู่ท้ายๆ |
| ➕ **SEE ALSO** | Related commands | คำสั่งที่เกี่ยวข้อง |

### Moving around inside `man` / การใช้งานในหน้า man
| Key | EN | TH |
|---|---|---|
| `Space` / `b` | Next page / previous page | เลื่อนลงทีละหน้า / ย้อนขึ้น |
| `/word` + Enter | Search forward for "word" | ค้นหาคำ |
| `n` / `N` | Next / previous match | ไปที่เจอถัดไป / ก่อนหน้า |
| `G` / `g` | Jump to the end / start | กระโดดไปท้ายสุด / ต้นสุด |
| `q` | Quit | ออก |

➕ **More ways to find help / วิธีหาข้อมูลเพิ่ม**
```bash
man -k keyword     # search all man pages by keyword (same as: apropos keyword)
                   # ค้นหาว่าคำสั่งไหนเกี่ยวกับคำนี้ เช่น man -k network
nc -h              # quick help of a tool / ดู help สั้นๆ ของเครื่องมือ
tldr nc            # short practical examples (needs the tldr package)
                   # ตัวอย่างสั้นๆ ที่ใช้บ่อย (ต้องติดตั้ง tldr ก่อน)
```
- ➕ **Man sections / หมวดของคู่มือ — EN:** The same name can exist in several sections: `1` = user commands, `5` = file formats, `8` = admin commands. `man 5 passwd` shows the `/etc/passwd` file format, not the `passwd` command. **TH:** ชื่อเดียวกันอาจอยู่หลายหมวด: `1` = คำสั่งทั่วไป, `5` = รูปแบบไฟล์, `8` = คำสั่งผู้ดูแลระบบ เช่น `man 5 passwd` จะแสดงรูปแบบไฟล์ `/etc/passwd` ไม่ใช่คำสั่ง `passwd`

---

## Netcat (`nc`) basics / พื้นฐาน netcat ➕
- **EN:** `nc` reads and writes data over **TCP or UDP** connections. It is called the "Swiss army knife" of networking because it can act as a client or a server.
- **TH:** `nc` ใช้รับส่งข้อมูลผ่านการเชื่อมต่อ **TCP หรือ UDP** ได้ฉายาว่า "มีดพับสวิส" ของงานเครือข่าย เพราะเป็นได้ทั้งฝั่งเชื่อมต่อ (client) และฝั่งรอรับ (server)

| Option | EN | TH |
|---|---|---|
| `-l` | Listen for incoming connections (server mode) | รอรับการเชื่อมต่อ (โหมด server) |
| `-p port` | Source port (or listening port on some versions) | พอร์ตต้นทาง (บางเวอร์ชันใช้เป็นพอร์ตที่รอรับ) |
| `-w sec` | Timeout in seconds | เวลารอสูงสุด (วินาที) |
| `-u` | Use UDP instead of TCP | ใช้ UDP แทน TCP |
| `-v` | Verbose (show more info) | แสดงรายละเอียดเพิ่ม |
| `-z` | Scan for open ports without sending data | สแกนพอร์ตที่เปิดอยู่โดยไม่ส่งข้อมูล |

```bash
nc host.example.com 42              # connect to port 42 / เชื่อมต่อไปที่พอร์ต 42
nc -l 4444                          # listen on port 4444 / รอรับที่พอร์ต 4444
nc -zv 10.10.10.10 20-25            # check which ports 20-25 are open / เช็กพอร์ต 20-25 ว่าเปิดไหม
```
- **EN:** Option letters can differ between netcat versions (OpenBSD vs traditional), which is exactly why you should read **`man nc` on the machine you are using**.
- **TH:** ตัวอักษรของ option อาจต่างกันในแต่ละเวอร์ชันของ netcat (OpenBSD กับแบบดั้งเดิม) นี่คือเหตุผลที่ต้องอ่าน **`man nc` บนเครื่องที่ใช้อยู่จริง**

---

## Practical / ภาคปฏิบัติ
1. Click **Show Site** to open the simulated man page. / กด **Show Site** เพื่อเปิดหน้า man จำลอง
2. Search for the man page of **`nc`**. / ค้นหา man page ของ **`nc`**
3. Go to the **EXAMPLES** at the very end and find the command that opens a connection to **host.example.com port 42**. / ไปที่ส่วน **EXAMPLES** ท้ายสุด หาคำสั่งที่เชื่อมต่อไปยัง **host.example.com พอร์ต 42**

---

## 🔐 Security angle / มุม Security
> - **Red team / ฝั่งโจมตี — EN:** In a lab or CTF you often land on a machine with no internet. `man` and `--help` still work there. Netcat is used to grab service banners (`nc target 21`), test ports and catch reverse shells (`nc -lvnp 4444`) in authorised tests.
>   **TH:** ในแล็บหรือ CTF มักได้เครื่องที่ไม่มีอินเทอร์เน็ต แต่ `man` กับ `--help` ยังใช้ได้ Netcat ใช้ดูข้อความต้อนรับของบริการ (`nc target 21`) ทดสอบพอร์ต และรอรับ reverse shell (`nc -lvnp 4444`) ในการทดสอบที่ได้รับอนุญาต
> - **Blue team / ฝั่งป้องกัน — EN:** Netcat on a server that has no reason to run it is a warning sign, especially a process listening on an unusual port. Read the docs of your security tools (firewall, SIEM) so you configure them correctly, since many breaches come from misconfiguration.
>   **TH:** ถ้าเจอ netcat ทำงานบนเซิร์ฟเวอร์ที่ไม่มีเหตุผลต้องใช้ ถือเป็นสัญญาณอันตราย โดยเฉพาะถ้ารอรับที่พอร์ตแปลกๆ และควรอ่านเอกสารของเครื่องมือป้องกัน (firewall, SIEM) เพื่อตั้งค่าให้ถูก เพราะช่องโหว่จำนวนมากเกิดจากการตั้งค่าผิด

---

## Answers / คำตอบ
1. What is the example command? / คำสั่งตัวอย่างคืออะไร → **`nc -p 31337 -w 5 host.example.com 42`**
   - **EN:** Opens a TCP connection to port 42 of host.example.com, using **31337** as the source port (`-p`) and a **5-second timeout** (`-w`).
   - **TH:** เปิดการเชื่อมต่อ TCP ไปที่พอร์ต 42 ของ host.example.com โดยใช้พอร์ตต้นทาง **31337** (`-p`) และรอไม่เกิน **5 วินาที** (`-w`)
   - ถ้าคำตอบในหน้าจำลองต่างจากนี้ ให้ยึดตามที่เห็นในหน้า Show Site / If the simulated page shows something different, use what it shows.

## Key takeaway / สรุป
- **Official docs first, tutorials second** / เปิดเอกสารทางการก่อน แล้วค่อยดูบทความสอน
- **`man <command>` works offline** / ใช้ได้แม้ไม่มีเน็ต
- **`/` to search, `G` to jump to the end, `q` to quit** / ค้นหา กระโดดไปท้าย ออก
- **Examples are usually at the bottom** / ตัวอย่างมักอยู่ท้ายสุด

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **documentation** | ด็อก-คิว-เมน-เท-ชั่น | เอกสารประกอบ/คู่มือการใช้งาน |
| **manual** | แมน-นิว-อัล | คู่มือ |
| **synopsis** | ซิ-นอป-ซิส | บทสรุปย่อ (รูปแบบคำสั่ง) |
| **syntax** | ซิน-แท็กซ์ | รูปแบบการเขียนคำสั่ง |
| **timeout** | ไทม์-เอาท์ | เวลารอสูงสุด |
| **third-party** | เธิร์ด-ปาร์-ตี้ | บุคคลที่สาม (ไม่ใช่ผู้พัฒนาเอง) |

## Quick self-check / ทบทวนตัวเอง
1. Why check official docs first? / ทำไมต้องเปิดเอกสารทางการก่อน → *Written by the developers, most accurate and up to date*
2. How do you search for "example" inside a man page? / ค้นหาคำใน man ยังไง → *Type `/example` then Enter, `n` for next*
3. Which section shows how to type the command? / ส่วนไหนบอกรูปแบบคำสั่ง → *SYNOPSIS*
4. What does `-w 5` do in nc? / `-w 5` ทำอะไร → *Sets a 5-second timeout*
5. How do you find a command when you don't know its name? / ไม่รู้ชื่อคำสั่งหาได้ยังไง → *`man -k keyword` (apropos)*
