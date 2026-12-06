# TryHackMe – Pre Security › Operating Systems Basics (ต่อ / cont.)

วันที่ / Date: 6 ธ.ค. 2026
Room ที่ทำ / Room: Operating System Security

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.

---

## Room 5: Operating System Security

### Hardware vs OS
- **Hardware — EN:** The physical parts of a computer (CPU, RAM, motherboard, HDD/SSD). **TH:** ชิ้นส่วนที่จับต้องได้ เช่น CPU, RAM, เมนบอร์ด, HDD/SSD
- **Operating System — EN:** The layer between hardware and applications. It controls which program may use which hardware and data. Examples: Windows, macOS, Linux, Android, iOS.
  **TH:** ชั้นกลางระหว่างฮาร์ดแวร์กับโปรแกรม คอยควบคุมว่าโปรแกรมไหนใช้ฮาร์ดแวร์และข้อมูลอะไรได้บ้าง เช่น Windows, macOS, Linux, Android, iOS
- ➕ **EN:** Because the OS is the "gatekeeper" for every file, user and program, an attacker who controls the OS controls everything on the machine. That is why OS security matters.
  **TH:** OS เป็น "คนเฝ้าประตู" ของทุกไฟล์ ทุกผู้ใช้ และทุกโปรแกรม ถ้าผู้โจมตีคุม OS ได้ ก็คุมทุกอย่างในเครื่องได้ จึงต้องดูแลความปลอดภัยของ OS

### CIA Triad: what we protect / สิ่งที่ต้องปกป้อง
| Principle / หลัก | EN | TH | ➕ Example of an attack / ตัวอย่างการโจมตี |
|---|---|---|---|
| **Confidentiality** (การรักษาความลับ) | Only authorized people can read the data. | เฉพาะคนที่มีสิทธิ์เท่านั้นที่เห็นข้อมูล | Someone reads your private files or stolen password / มีคนแอบอ่านไฟล์ส่วนตัว |
| **Integrity** (ความสมบูรณ์) | Data is not changed without permission. | ข้อมูลไม่ถูกแก้ไขโดยไม่ได้รับอนุญาต | Someone edits your grades or a bank transfer amount / มีคนแก้เกรดหรือยอดโอนเงิน |
| **Availability** (ความพร้อมใช้งาน) | Systems and data are usable when needed. | ระบบและข้อมูลใช้งานได้เมื่อต้องการ | Ransomware locks your files; a DoS attack takes a site down / ransomware ล็อกไฟล์, DoS ทำเว็บล่ม |

> ➕ **EN:** Every attack in security can be described as breaking one or more of C, I or A. Use this to explain impact in reports and interviews.
> **TH:** ทุกการโจมตีอธิบายได้ว่าทำลาย C, I หรือ A ข้อใดข้อหนึ่งขึ้นไป ใช้กรอบนี้อธิบายผลกระทบเวลาเขียนรายงานหรือตอบสัมภาษณ์

---

## Three common weaknesses / จุดอ่อนที่พบบ่อย 3 อย่าง

### 1) Weak passwords / รหัสผ่านอ่อน

**Authentication / การยืนยันตัวตน** ทำได้ 3 แบบ:
| Factor | EN | TH | Example / ตัวอย่าง |
|---|---|---|---|
| Something you **know** | A secret you remember | สิ่งที่รู้ | Password, PIN / รหัสผ่าน, PIN |
| Something you **are** | Part of your body | สิ่งที่เป็น | Fingerprint, face / ลายนิ้วมือ, ใบหน้า |
| Something you **have** | An object you own | สิ่งที่มี | Phone receiving SMS/OTP, security key / โทรศัพท์รับ SMS/OTP |

- ➕ **MFA (Multi-Factor Authentication) — EN:** Using **two or more different** factors (e.g. password + OTP on your phone). A stolen password alone is no longer enough. Two passwords are *not* MFA because they are the same factor.
  **TH:** ใช้ปัจจัย **ต่างประเภทกัน 2 อย่างขึ้นไป** (เช่น รหัสผ่าน + OTP ในมือถือ) ขโมยรหัสผ่านอย่างเดียวจึงเข้าไม่ได้ ส่วนการใช้รหัสผ่าน 2 ชั้นไม่นับเป็น MFA เพราะเป็นปัจจัยประเภทเดียวกัน
- **Common guessable passwords / รหัสที่เดาง่าย:** `123456`, `password`, `iloveyou`, `qwerty`, `1q2w3e4r5t` (keyboard walk / ไล่ตามแป้นพิมพ์)
- **EN:** Swapping letters for numbers (`o → 0`, `a → @`) does not help. Cracking tools try these swaps automatically.
  **TH:** การแทนตัวอักษรด้วยเลขหรือสัญลักษณ์ (`o → 0`, `a → @`) ไม่ช่วย เพราะเครื่องมือแคร็กลองแบบนี้ให้อัตโนมัติ
- ➕ **Why weak passwords fall / ทำไมรหัสอ่อนถึงโดนเจาะ:**
  - **Wordlist / dictionary attack — EN:** Trying a list of leaked common passwords (e.g. `rockyou.txt`). **TH:** ไล่ลองรหัสจากลิสต์รหัสยอดนิยมที่เคยรั่ว
  - **Brute force — EN:** Trying every combination; short passwords fall fast. **TH:** ลองทุกแบบที่เป็นไปได้ รหัสสั้นจะโดนเร็วมาก
  - **Credential stuffing — EN:** Reusing a password leaked from one site on other sites. **TH:** เอารหัสที่รั่วจากเว็บหนึ่งไปลองกับเว็บอื่น เพราะคนชอบใช้รหัสซ้ำ
- **Good passwords / รหัสที่ดี:** long (a passphrase of 4+ random words), **unique** for every site, stored in a **password manager**, with **MFA** turned on.
  **TH:** ยาว (เช่น ประโยคจากคำสุ่ม 4 คำขึ้นไป), **ไม่ซ้ำกัน**ในแต่ละเว็บ, เก็บใน **password manager** และเปิด **MFA**

### 2) Weak file permissions / สิทธิ์ไฟล์ไม่ปลอดภัย
- **Principle of Least Privilege — EN:** Give each user or program only the access it needs, nothing more. **TH:** ให้สิทธิ์แต่ละผู้ใช้หรือโปรแกรมเท่าที่จำเป็นเท่านั้น
- **EN:** Loose permissions break **Confidentiality** (wrong people can read) and **Integrity** (wrong people can change).
  **TH:** ตั้งสิทธิ์หลวมจะกระทบ **Confidentiality** (คนที่ไม่ควรเห็นก็อ่านได้) และ **Integrity** (คนที่ไม่ควรแก้ก็แก้ได้)

➕ **Reading Linux permissions with `ls -l` / อ่านสิทธิ์ไฟล์ใน Linux**
```
-rw-r----- 1 alice staff 120 Dec 6 notes.txt
│└┬┘└┬┘└┬┘   owner group
│ │  │  └── others (everyone else) / คนอื่นทั้งหมด
│ │  └───── group / กลุ่ม
│ └──────── owner (user) / เจ้าของ
└────────── type: - = file, d = directory
```
| Letter | Number | EN | TH |
|---|---|---|---|
| `r` | 4 | read | อ่าน |
| `w` | 2 | write (change) | เขียน/แก้ไข |
| `x` | 1 | execute (run) / enter a directory | รันไฟล์ / เข้าโฟลเดอร์ |

- `chmod 600 secret.txt` → `rw-------` only the owner can read/write. / เจ้าของอ่าน-เขียนได้คนเดียว
- `chmod 644 page.html` → `rw-r--r--` owner edits, everyone reads. / เจ้าของแก้ได้ คนอื่นอ่านได้อย่างเดียว
- `chmod 777 file` → **everyone can do everything. Almost always a mistake.** / ทุกคนทำได้ทุกอย่าง แทบทุกครั้งคือการตั้งผิด

### 3) Malicious programs / โปรแกรมอันตราย (malware)
| Type | EN | TH | CIA hit |
|---|---|---|---|
| **Trojan horse** | Looks like a normal program but secretly gives the attacker access to your system, so they can read or change files. | หน้าตาเหมือนโปรแกรมปกติ แต่แอบเปิดทางให้ผู้โจมตีเข้าเครื่อง อ่านหรือแก้ไฟล์ได้ | C + I |
| **Ransomware** | Encrypts your files and demands payment for the key. | เข้ารหัสไฟล์แล้วเรียกค่าไถ่เพื่อแลกกุญแจ | A |
| ➕ **Virus / Worm** | A virus attaches to files and spreads when they run; a worm spreads over the network by itself. | virus ติดไปกับไฟล์และแพร่เมื่อไฟล์ถูกเปิด ส่วน worm แพร่ผ่านเครือข่ายได้เอง | A (+ C/I) |
| ➕ **Spyware / Keylogger** | Secretly records what you do or type, e.g. passwords. | แอบบันทึกสิ่งที่ทำหรือพิมพ์ เช่น รหัสผ่าน | C |

- ➕ **Defense / ป้องกัน:** keep the OS and apps updated, install software only from trusted sources, use antivirus/EDR, and keep **offline backups** (the best answer to ransomware).
  **TH:** อัปเดต OS และแอปเสมอ, ติดตั้งโปรแกรมจากแหล่งที่เชื่อถือได้เท่านั้น, ใช้ antivirus/EDR และมี **backup แบบ offline** (ทางแก้ ransomware ที่ดีที่สุด)

---

## Practical: Linux + SSH / ภาคปฏิบัติ

| Command | What it does | ใช้ทำอะไร |
|---|---|---|
| `ssh user@IP` | Log in to a remote machine | ล็อกอินเครื่องระยะไกล |
| `whoami` | Show the current user | ดูว่าตอนนี้เป็นผู้ใช้คนไหน |
| `ls` | List files (hides hidden files) | แสดงไฟล์ (ไม่รวมไฟล์ซ่อน) |
| ➕ `ls -a` | Also show hidden files (names starting with `.`) | แสดงไฟล์ซ่อนด้วย (ชื่อขึ้นต้นด้วย `.`) |
| ➕ `ls -l` | Show permissions, owner, size | ดูสิทธิ์ เจ้าของ และขนาดไฟล์ |
| `cat file` | Show a file's contents | อ่านเนื้อหาไฟล์ |
| `history` | Show previously typed commands | ดูคำสั่งที่เคยพิมพ์ |
| `su - user` | Switch to another user (asks for **that user's** password) | สลับเป็นผู้ใช้อื่น (ต้องใช้รหัสของ**ผู้ใช้คนนั้น**) |
| ➕ `sudo command` | Run one command as root (asks for **your own** password, only if you're allowed) | รันคำสั่งเดียวด้วยสิทธิ์ root (ใช้รหัส**ของตัวเอง** ถ้าได้รับอนุญาต) |
| ➕ `exit` | Leave the current user/SSH session | ออกจากผู้ใช้หรือ SSH ปัจจุบัน |

- **EN:** When typing a password in SSH, the screen shows nothing (not even `*`). This is normal. Just type and press Enter.
  **TH:** ตอนพิมพ์รหัสผ่านใน SSH หน้าจอจะไม่ขึ้นอะไรเลย (แม้แต่ `*`) เป็นเรื่องปกติ พิมพ์แล้วกด Enter ได้เลย
- **root** = the highest admin account on Linux (➕ user ID 0). On Windows the equivalent is **Administrator** (➕ and the even higher **SYSTEM** account).
  **TH:** **root** คือผู้ดูแลสูงสุดของ Linux (➕ มี user ID เป็น 0) ใน Windows คือ **Administrator** (➕ และมีบัญชี **SYSTEM** ที่สูงกว่าอีกขั้น)
- ➕ **EN:** `history` reads from the file `~/.bash_history`, so commands (and any password typed into them) stay on disk after logout.
  **TH:** `history` อ่านจากไฟล์ `~/.bash_history` คำสั่งที่พิมพ์ (รวมรหัสที่เผลอพิมพ์) จึงยังอยู่ในเครื่องแม้ล็อกเอาต์ไปแล้ว

### Attack flow in the lab / ลำดับการโจมตีในแล็บ
| Step | EN | TH | ➕ Weakness used / จุดอ่อนที่ใช้ | ➕ Pentest phase |
|---|---|---|---|---|
| 1 | Found a username and hints on a sticky note on the screen | ได้ชื่อผู้ใช้และเบาะแสจากกระดาษโน้ตที่แปะหน้าจอ | Poor security habits / นิสัยไม่ปลอดภัย | Recon |
| 2 | Tried popular passwords and logged in via SSH | ลองรหัสยอดนิยมจนล็อกอินผ่าน SSH ได้ | Weak password | Initial access |
| 3 | Ran `history` and found root's password typed as a command | ใช้ `history` เจอรหัส root ที่ผู้ใช้เผลอพิมพ์เป็นคำสั่ง | Secret left in history / ข้อมูลลับค้างใน history | Enumeration |
| 4 | Ran `su - root` and became root | ใช้ `su - root` ยกระดับเป็น root | Password reuse / เก็บรหัสไม่ดี | **Privilege escalation** |

> ➕ **EN:** One small mistake alone wasn't fatal; **chaining** them gave full control. Real attacks look exactly like this.
> **TH:** จุดอ่อนแต่ละข้อดูเล็ก แต่พอ**ต่อกันเป็นลูกโซ่**ก็ได้สิทธิ์เต็มเครื่อง การโจมตีจริงก็เป็นแบบนี้

---

> 🔐 Security angle / มุม Security
> - **EN (Red):** After getting a shell, always check `whoami`, `ls -la` in home folders, and `history` / `.bash_history`. They often leak passwords, SSH keys or server names.
>   **TH (Red):** ได้ shell แล้วให้เช็ก `whoami`, `ls -la` ในโฟลเดอร์ home และ `history` / `.bash_history` เสมอ มักเจอรหัสผ่าน, SSH key หรือชื่อ server หลุดอยู่
> - ➕ **EN (Blue):** Defense: turn on **MFA**, use **SSH keys** instead of passwords, **disable root login over SSH** (`PermitRootLogin no` in `/etc/ssh/sshd_config`), **limit failed logins** (e.g. fail2ban), and never type passwords as commands.
>   **TH (Blue):** ป้องกัน: เปิด **MFA**, ใช้ **SSH key** แทนรหัสผ่าน, **ปิดการล็อกอิน root ผ่าน SSH** (`PermitRootLogin no` ใน `/etc/ssh/sshd_config`), **จำกัดจำนวนครั้งที่ล็อกอินผิด** (เช่น fail2ban) และห้ามพิมพ์รหัสผ่านเป็นคำสั่ง
> - ➕ **EN:** Many failed SSH logins in a row in `/var/log/auth.log` is a classic sign of password guessing that a SOC analyst looks for.
>   **TH:** ถ้าเห็นล็อกอิน SSH ล้มเหลวติดกันหลายครั้งใน `/var/log/auth.log` คือสัญญาณการเดารหัสผ่านที่ SOC มักตามหา
> - ⚠️ **EN:** Use these techniques only in labs or on systems you have permission to test. **TH:** ใช้เทคนิคเหล่านี้เฉพาะในแล็บหรือระบบที่ได้รับอนุญาตเท่านั้น (พ.ร.บ.คอมพิวเตอร์)

### ➕ Quick recap / สรุปสั้น
- CIA = Confidentiality, Integrity, Availability: what every attack breaks. / ทุกการโจมตีทำลายข้อใดข้อหนึ่ง
- Weak passwords → MFA + long unique passphrases + password manager. / แก้รหัสอ่อนด้วย MFA + รหัสยาวไม่ซ้ำ
- Weak permissions → Least Privilege, read with `ls -l`, fix with `chmod`. / แก้สิทธิ์หลวมด้วยหลักให้สิทธิ์เท่าที่จำเป็น
- Malware: Trojan (access), Ransomware (encrypts, hits Availability). / Trojan เปิดทาง, Ransomware เข้ารหัสเรียกค่าไถ่
- Lab chain: sticky note → weak password → `history` leak → `su - root`. / โน้ตแปะจอ → รหัสอ่อน → history รั่ว → ได้ root

### Next / ห้องถัดไป
Topic Rewind Recap (Operating Systems Basics) → Software Basics
