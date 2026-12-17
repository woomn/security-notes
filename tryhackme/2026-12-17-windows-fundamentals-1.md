# TryHackMe – Windows Fundamentals Part 1

วันที่ / Date: 17 ธ.ค. 2026
Room ที่ทำ / Room: Windows Fundamentals 1 (Task 1–10)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [Operating Systems Basics (Windows Basics)](2026-12-04-operating-systems-basics.md) · [Windows CLI Basics](2026-12-05-operating-systems-basics.md) · [Operating System Security](2026-12-06-operating-system-security.md) · [Linux Fundamentals Part 2 (permissions)](2026-12-16-linux-fundamentals-2.md)

---

## Big idea / ใจความสำคัญ
- **EN:** Windows is the most used OS at home and in companies, so it is also the biggest target for attackers and malware. Knowing where things live (files, users, permissions, processes) is the base for both attacking and defending Windows.
- **TH:** Windows เป็น OS ที่คนใช้มากที่สุดทั้งที่บ้านและในองค์กร เลยเป็นเป้าหลักของแฮกเกอร์และ malware ด้วย การรู้ว่าไฟล์, user, สิทธิ์ และ process อยู่ตรงไหน คือพื้นฐานของทั้งฝั่งโจมตีและฝั่งป้องกัน

---

## Task 1: Windows Editions / รุ่นของ Windows

- **EN:** Windows started in 1985. Rough timeline: XP (used for many years) → Vista (many problems, dropped quickly) → 7 → 8.x (short-lived) → 10 → 11.
- **TH:** Windows เริ่มปี 1985 ลำดับคร่าวๆ: XP (ใช้กันนาน) → Vista (ปัญหาเยอะ เลิกเร็ว) → 7 → 8.x (อายุสั้น) → 10 → 11
- **EN:** When XP reached **End-of-Life**, organisations like hospitals had to rush to Windows 7, because every device and app had to be tested again.
  **TH:** ตอน XP **หมดอายุ (End-of-Life)** องค์กรอย่างโรงพยาบาลต้องรีบย้ายไป Windows 7 เพราะต้องทดสอบอุปกรณ์และซอฟต์แวร์ใหม่ทั้งหมด
- **Desktop — EN:** Windows 11 comes in **Home** and **Pro**. **TH:** Windows 11 มีรุ่น **Home** และ **Pro**
- **Server — EN:** Latest is **Windows Server 2025**. The room's lab VM runs **Windows Server 2019 Standard** (see *System Information*).
  **TH:** รุ่นล่าสุดคือ **Windows Server 2025** ส่วนเครื่อง lab ของห้องเป็น **Windows Server 2019 Standard** (ดูใน *System Information*)
- **Home vs Pro — EN:** Pro adds business features such as **BitLocker** (full-drive encryption), joining a domain, Group Policy and Remote Desktop host.
  **TH:** Pro มีฟีเจอร์สำหรับองค์กรเพิ่ม เช่น **BitLocker** (เข้ารหัสทั้งไดรฟ์), เข้า domain ได้, Group Policy และเปิดให้คนอื่น Remote Desktop เข้ามาได้

➕ **More editions / รุ่นอื่นที่ควรรู้**
- **Enterprise / Education — EN:** For large organisations and schools; more security and management features. **TH:** สำหรับองค์กรใหญ่และสถานศึกษา มีฟีเจอร์ความปลอดภัยและการจัดการมากกว่า
- **LTSC — EN:** Long-Term Servicing Channel: few feature updates, very long support; used in machines that must not change (ATMs, medical devices). **TH:** รุ่นที่แทบไม่อัปเดตฟีเจอร์แต่ support นาน ใช้ในเครื่องที่ห้ามเปลี่ยนบ่อย เช่น ตู้ ATM, เครื่องมือแพทย์

➕ **Check the version / เช็กเวอร์ชัน**
- `winver` → small window with version and build / หน้าต่างบอกเวอร์ชันและ build
- `msinfo32` → full *System Information* / ข้อมูลระบบแบบเต็ม
- `systeminfo` (in cmd) → OS, build, installed patches (hotfixes) / OS, build และ patch ที่ลงไว้

> 🔐 Security angle / มุม Security
> - **EN:** Many organisations still run Windows versions that are out of support. They get **no more security patches**, so known exploits keep working (e.g. **EternalBlue / MS17-010**, used by the WannaCry ransomware in 2017).
>   **TH:** หลายองค์กรยังใช้ Windows รุ่นที่หมด support แล้ว ซึ่ง **ไม่ได้รับ patch ความปลอดภัยอีก** ช่องโหว่ที่รู้กันอยู่แล้วจึงยังใช้ได้ (เช่น ➕ **EternalBlue / MS17-010** ที่ ransomware WannaCry ใช้ในปี 2017)
> - **Red — EN:** In a pentest, always check the OS version and patch level first; `systeminfo` shows both. **TH:** ตอน pentest ให้เช็กเวอร์ชัน OS และ patch ก่อนเสมอ `systeminfo` บอกได้ทั้งคู่
> - **Blue — EN:** Keep an inventory of OS versions and plan upgrades before End-of-Life. **TH:** ทำรายการว่าเครื่องไหนใช้ OS อะไร และวางแผนอัปเกรดก่อนหมดอายุ

---

## Task 2: Introduction to Windows / เปิดเครื่อง lab

- **EN:** Start the lab VM (about 3 minutes). Use it in the browser, or connect with **Remote Desktop (RDP)** using the IP, username and password from the room.
- **TH:** เปิดเครื่อง lab (ใช้เวลาประมาณ 3 นาที) ใช้ผ่านเบราว์เซอร์ หรือเชื่อมด้วย **Remote Desktop (RDP)** โดยใช้ IP, username และ password ที่ห้องให้มา

➕ **RDP**
- **EN:** Microsoft's protocol for controlling a Windows machine remotely. Default port **TCP 3389**. On Mac use *Windows App* (formerly Microsoft Remote Desktop); on Kali use `xfreerdp` or `remmina`.
- **TH:** โปรโตคอลของ Microsoft สำหรับควบคุมเครื่อง Windows จากระยะไกล พอร์ตเริ่มต้น **TCP 3389** บน Mac ใช้แอป *Windows App* (ชื่อเดิม Microsoft Remote Desktop) บน Kali ใช้ `xfreerdp` หรือ `remmina`

> 🔐 Security angle / มุม Security
> - **EN:** RDP open to the internet is one of the most common ways ransomware gangs get in (brute-forcing or reusing leaked passwords). Put it behind a VPN, use strong passwords and MFA.
>   **TH:** RDP ที่เปิดออกอินเทอร์เน็ตเป็นทางเข้ายอดนิยมของแก๊ง ransomware (เดารหัสหรือใช้รหัสที่หลุดมา) ควรให้เข้าผ่าน VPN เท่านั้น ใช้รหัสผ่านที่แข็งแรงและเปิด MFA

---

## Task 3: The Desktop (GUI) / หน้าจอหลัก

- **GUI — EN:** Graphical User Interface: the screen you see after logging in, either with a **local account** or a **domain account** from **Active Directory**.
- **TH:** ส่วนติดต่อผู้ใช้แบบกราฟิก คือหน้าจอที่เห็นหลัง login ด้วย **บัญชีในเครื่อง** หรือ **บัญชีใน domain** ของ **Active Directory**

| Part / ส่วน | EN | TH |
|---|---|---|
| **Desktop** | Shortcuts, files and folders. Right-click for view/sort/new, *Display settings* (resolution, multiple screens, some options are disabled over RDP) and *Personalize* (wallpaper, theme, fonts, colours). | ที่วาง shortcut, ไฟล์, โฟลเดอร์ คลิกขวาเพื่อเปลี่ยนมุมมอง/จัดเรียง/สร้างใหม่ เข้า *Display settings* (ความละเอียด, หลายจอ, บางตัวเลือกใช้ไม่ได้ผ่าน RDP) และ *Personalize* (wallpaper, ธีม, ฟอนต์, สี) |
| **Start Menu** | Windows logo, bottom-left. ① Left bar: account, Documents, Pictures, Settings, Power. ② Recently added apps + all apps A–Z (click a letter to jump). ③ **Tiles**: right-click to resize or unpin; right-click an app → *Pin to Start* to add. | โลโก้ Windows มุมซ้ายล่าง ① แถบซ้าย: บัญชี, Documents, Pictures, Settings, Power ② แอปที่เพิ่งติดตั้ง + แอปทั้งหมด A–Z (คลิกตัวอักษรเพื่อกระโดด) ③ **Tiles** คลิกขวาเพื่อปรับขนาด/เอาออก คลิกขวาที่แอป → *Pin to Start* เพื่อเพิ่ม |
| **Search box** | Search apps, files and settings (Cortana). | ค้นหาแอป ไฟล์ และการตั้งค่า (Cortana) |
| **Task View** | See all open windows; manage virtual desktops. | ดูหน้าต่างที่เปิดทั้งหมด และจัดการ virtual desktop |
| **Taskbar** | Open and pinned apps; hover to see a thumbnail. Right-click it to show/hide parts. | แสดงแอปที่เปิดอยู่และที่ pin ไว้ ชี้เมาส์เพื่อดูภาพตัวอย่าง คลิกขวาเพื่อซ่อน/แสดงส่วนต่างๆ |
| **Toolbars** | Extra bars on the Taskbar; off by default. | แถบเครื่องมือเสริมบน Taskbar ปกติปิดไว้ |
| **Notification Area** | Bottom-right: date/time, volume, network, more icons. Change it in *Taskbar settings*. | มุมขวาล่าง: วันเวลา เสียง เครือข่าย และไอคอนอื่นๆ ปรับได้ใน *Taskbar settings* |

- **Tip — EN:** Right-click almost anything in Windows to see what you can do with it. **TH:** คลิกขวาได้แทบทุกอย่างใน Windows เพื่อดูว่าทำอะไรได้บ้าง

➕ **Useful shortcuts / คีย์ลัดที่ใช้บ่อย**
| Keys | Does / ทำอะไร |
|---|---|
| `Win` | Open Start / เปิด Start |
| `Win + R` | Run box (type `cmd`, `lusrmgr.msc`, …) / เปิดช่อง Run |
| `Win + E` | File Explorer |
| `Win + Tab` | Task View |
| `Win + L` | Lock the screen / ล็อกจอ |
| `Ctrl + Shift + Esc` | Task Manager |

> 🔐 Security angle / มุม Security
> - ➕ **EN:** Lock your screen (`Win + L`) every time you walk away. An unlocked, logged-in PC lets anyone act as you. **TH:** ล็อกจอทุกครั้งที่ลุกจากเครื่อง เครื่องที่ login ค้างไว้ใครก็ใช้แทนเราได้

---

## Task 4: The File System / ระบบไฟล์ ⭐

### NTFS vs FAT
- **EN:** Modern Windows uses **NTFS** (New Technology File System). Older ones: **FAT16/FAT32** (File Allocation Table) and **HPFS** (High Performance File System). FAT is still common on USB drives and microSD cards.
- **TH:** Windows รุ่นใหม่ใช้ **NTFS** รุ่นเก่าใช้ **FAT16/FAT32** และ **HPFS** ทุกวันนี้ FAT ยังเจอใน USB และ microSD

| | NTFS | FAT32 |
|---|---|---|
| Journaling | ✅ | ❌ |
| Files over 4 GB / ไฟล์ใหญ่เกิน 4 GB | ✅ | ❌ |
| Permissions / สิทธิ์ไฟล์ | ✅ | ❌ |
| Compression / บีบอัด | ✅ | ❌ |
| Encryption (EFS) / เข้ารหัส | ✅ | ❌ |

- **Journaling — EN:** Changes are written to a log first, so the file system can repair itself after a crash or power cut. **TH:** จดการเปลี่ยนแปลงลง log ก่อน ถ้าเครื่องดับกลางคันก็ซ่อมตัวเองได้
- **EFS — EN:** Encrypting File System: encrypts individual files/folders for one user. (BitLocker encrypts the whole drive.) **TH:** เข้ารหัสไฟล์/โฟลเดอร์ทีละอันให้ user คนเดียว (ส่วน BitLocker เข้ารหัสทั้งไดรฟ์)
- **Check / ดูว่าใช้ระบบไฟล์อะไร:** right-click drive C: → *Properties*
- ➕ **exFAT — EN:** Newer FAT for USB drives; supports big files and works on Windows and Mac, but has no permissions. **TH:** FAT รุ่นใหม่สำหรับ USB รองรับไฟล์ใหญ่และใช้ได้ทั้ง Windows กับ Mac แต่ไม่มีระบบสิทธิ์

### NTFS Permissions / สิทธิ์ของไฟล์

| Permission | EN | TH |
|---|---|---|
| **Full control** | Everything, including changing permissions and taking ownership | ทำได้ทุกอย่าง รวมถึงเปลี่ยนสิทธิ์ของคนอื่น |
| **Modify** | Read, write, change and delete | อ่าน เขียน แก้ และลบ |
| **Read & Execute** | Read and run programs | อ่านและรันโปรแกรม |
| **List folder contents** | See the files inside a folder | ดูรายชื่อไฟล์ในโฟลเดอร์ |
| **Read** | View only | อ่านอย่างเดียว |
| **Write** | Create files and write data | สร้างไฟล์และเขียนข้อมูล |

- **View / ดูสิทธิ์:** right-click → *Properties* → **Security** tab → pick a user or group
- ➕ **Inheritance — EN:** A file normally takes the permissions of its parent folder. **TH:** ไฟล์จะได้สิทธิ์ตามโฟลเดอร์แม่โดยอัตโนมัติ (inherit)
- ➕ **Deny wins — EN:** If a user is both allowed and denied, **Deny** wins. **TH:** ถ้า user ได้ทั้ง Allow และ Deny ฝั่ง **Deny** ชนะ
- ➕ **Command line — EN/TH:** `icacls C:\path\file.txt` shows permissions / แสดงสิทธิ์ของไฟล์ · Compare with Linux `rwx` from Linux Fundamentals 2: same idea, more detailed / แนวคิดเดียวกับ `rwx` ของ Linux แต่ละเอียดกว่า

### Alternate Data Streams (ADS) 🔴
- **EN:** Every NTFS file has at least one data stream, `$DATA` (the normal content). **ADS** lets one file hold extra, hidden streams. **File Explorer does not show them** and the file size doesn't change.
- **TH:** ไฟล์ NTFS ทุกไฟล์มี data stream หลักอย่างน้อย 1 ตัวคือ `$DATA` (เนื้อหาปกติ) **ADS** ทำให้ไฟล์เดียวซ่อนข้อมูลเพิ่มได้อีกหลาย stream โดย **File Explorer ไม่แสดง** และขนาดไฟล์ก็ไม่เปลี่ยน
- **Normal use — EN:** Files downloaded from the internet get a `Zone.Identifier` stream ("Mark of the Web"), so Windows warns before opening them.
  **TH:** ไฟล์ที่ดาวน์โหลดจากเน็ตจะมี stream ชื่อ `Zone.Identifier` (เรียกว่า Mark of the Web) Windows เลยขึ้นคำเตือนก่อนเปิด
- **Bad use — EN:** Malware hides data or code inside ADS. **TH:** malware ใช้ ADS ซ่อนข้อมูลหรือโค้ด

➕ **Try it (PowerShell) / ลองเอง**
```powershell
Set-Content -Path note.txt -Value "normal text"            # create a file / สร้างไฟล์ปกติ
Set-Content -Path note.txt -Stream secret -Value "hidden"   # add a hidden stream / ซ่อน stream ชื่อ secret
Get-Item note.txt -Stream *                                 # list all streams / ดู stream ทั้งหมด
Get-Content note.txt -Stream secret                         # read the hidden one / อ่าน stream ที่ซ่อนไว้
```
- In cmd: `dir /r` also shows streams / ใน cmd ใช้ `dir /r` ดู stream ได้เหมือนกัน
- More practice: Advent of Cyber 2, Day 21 / ฝึกต่อได้ที่ Advent of Cyber 2 วันที่ 21

> 🔐 Security angle / มุม Security
> - **Red — EN:** Weak permissions (e.g. "Everyone: Modify" on a program folder) let a normal user replace a program that runs as admin → **privilege escalation**. **TH:** สิทธิ์ที่ตั้งหลวม (เช่น Everyone แก้ไขโฟลเดอร์โปรแกรมได้) ทำให้ user ธรรมดาแทนที่โปรแกรมที่รันด้วยสิทธิ์ admin ได้ → **ยกระดับสิทธิ์**
> - **Blue — EN:** Check ADS with `dir /r` or `Get-Item -Stream *` when hunting malware. Attackers also remove `Zone.Identifier` so the warning never appears. **TH:** ตอนตามล่า malware ให้เช็ก ADS ด้วย `dir /r` หรือ `Get-Item -Stream *` และระวังว่าคนร้ายลบ `Zone.Identifier` ทิ้งเพื่อไม่ให้มีคำเตือน

---

## Task 5: The Windows\System32 Folder

- **EN:** `C:\Windows` holds the OS, but Windows is not always on drive C. So Windows uses **environment variables** to point to it: the Windows folder is **`%windir%`**.
- **TH:** `C:\Windows` เก็บระบบปฏิบัติการ แต่ Windows ไม่จำเป็นต้องอยู่ไดรฟ์ C เสมอ เลยใช้ **environment variable** ชี้ตำแหน่ง ตัวแปรของโฟลเดอร์ Windows คือ **`%windir%`**
- **Environment variable — EN:** Stores info about the system, e.g. OS path, number of CPUs, temp folder. **TH:** ตัวแปรที่เก็บข้อมูลของระบบ เช่น path ของ OS, จำนวน CPU, โฟลเดอร์ temp
- **System32 — EN:** Critical OS files. Deleting the wrong file can break Windows. Many tools in this series live here: `cmd.exe`, `taskmgr.exe`, `lusrmgr.msc`.
  **TH:** เก็บไฟล์ที่ OS ขาดไม่ได้ ลบผิดไฟล์ Windows อาจพัง เครื่องมือหลายตัวในซีรีส์นี้อยู่ที่นี่ เช่น `cmd.exe`, `taskmgr.exe`, `lusrmgr.msc`

➕ **Common variables / ตัวแปรที่เจอบ่อย**
| Variable | Usually / ปกติชี้ไปที่ |
|---|---|
| `%windir%`, `%SystemRoot%` | `C:\Windows` |
| `%USERPROFILE%` | `C:\Users\<name>` |
| `%TEMP%` | `C:\Users\<name>\AppData\Local\Temp` |
| `%APPDATA%` | `C:\Users\<name>\AppData\Roaming` |
| `%ProgramFiles%` | `C:\Program Files` |

- **Show / ดูค่า:** cmd `echo %windir%` · all variables `set` · PowerShell `$env:windir`, `Get-ChildItem env:`
- ➕ **SysWOW64 — EN:** On 64-bit Windows, `System32` holds **64-bit** files and `SysWOW64` holds **32-bit** files (the names are confusing on purpose for backward compatibility). **TH:** บน Windows 64-bit โฟลเดอร์ `System32` เก็บไฟล์ **64-bit** ส่วน `SysWOW64` เก็บไฟล์ **32-bit** (ชื่อสับสนเพราะต้องเข้ากันได้กับของเก่า)

> 🔐 Security angle / มุม Security
> - **Red — EN:** On a shell, use `%windir%` / `%SystemRoot%` instead of typing `C:\Windows`, so commands still work if Windows is installed elsewhere. **TH:** ตอนได้ shell ให้ใช้ `%windir%` แทนการพิมพ์ path ตรงๆ จะได้ไม่พังถ้า Windows ติดตั้งไว้ที่อื่น
> - ➕ **Blue — EN:** Malware likes `%TEMP%` and `%APPDATA%` because normal users can write there. A program running from those folders is suspicious. **TH:** malware ชอบอยู่ใน `%TEMP%` และ `%APPDATA%` เพราะ user ธรรมดาเขียนได้ โปรแกรมที่รันจากโฟลเดอร์พวกนี้ควรสงสัยไว้ก่อน
> - ➕ **Blue — EN:** A file like `svchost.exe` that is **not** in `System32` is a red flag. **TH:** ไฟล์ชื่ออย่าง `svchost.exe` ที่**ไม่ได้**อยู่ใน `System32` คือสัญญาณอันตราย

---

## Task 6: User Accounts, Profiles & Permissions

| Account type | EN | TH |
|---|---|---|
| **Administrator** | Can change the whole system: add/remove users, change groups, settings | แก้ระบบได้ทุกอย่าง: เพิ่ม/ลบ user, แก้ group, เปลี่ยนการตั้งค่า |
| **Standard User** | Can only change their own files; can't install programs or change system settings | แก้ได้แค่ไฟล์ของตัวเอง ลงโปรแกรมหรือแก้ระบบไม่ได้ |

- **See accounts / ดูบัญชี — EN:** Start → type *Other users*. Admins see *Add someone else to this PC*, *Change account type* and *Remove*. **TH:** Start → พิมพ์ *Other users* Admin จะเห็นปุ่มเพิ่มบัญชี เปลี่ยนประเภทบัญชี และลบบัญชี
- **User profile — EN:** Created at first login ("User Profile Service" message). Lives in `C:\Users\<name>` with Desktop, Documents, Downloads, Music, Pictures.
  **TH:** สร้างตอน login ครั้งแรก (เห็นข้อความ "User Profile Service") อยู่ที่ `C:\Users\<ชื่อ>` มีโฟลเดอร์ Desktop, Documents, Downloads, Music, Pictures
- **lusrmgr.msc — EN:** *Local Users and Groups*. Open with `Win + R` → `lusrmgr.msc`.
  **TH:** เครื่องมือจัดการ user และ group เปิดด้วย `Win + R` → พิมพ์ `lusrmgr.msc`
  - **Users:** all accounts, including built-in ones like **Guest** / บัญชีทั้งหมด รวมถึงบัญชี built-in อย่าง **Guest**
  - **Groups:** each group has its own permissions; members **inherit** them, and one user can be in many groups / แต่ละกลุ่มมีสิทธิ์ของตัวเอง สมาชิกได้สิทธิ์ตามกลุ่ม (inherit) และ 1 user อยู่ได้หลายกลุ่ม

➕ **Command line / ดูจาก command line**
```cmd
whoami                        :: who am I / ฉันคือใคร
whoami /groups                :: my groups / ฉันอยู่กลุ่มไหน
whoami /priv                  :: my privileges / ฉันมีสิทธิ์พิเศษอะไร
net user                      :: all local users / user ทั้งหมดในเครื่อง
net user <name>               :: details of one user / ข้อมูลของ user คนนั้น
net localgroup administrators :: who is an admin / ใครเป็น admin
```
- ➕ **Built-in accounts — EN:** **Guest** and the built-in **Administrator** are disabled by default on modern desktop Windows. **TH:** บัญชี **Guest** และ **Administrator** ตัว built-in ปิดไว้เป็นค่าเริ่มต้นใน Windows รุ่นใหม่ฝั่ง desktop
- ➕ **SID — EN:** Windows identifies users by a **Security Identifier**, not by name. The built-in Administrator's SID always ends in **-500**. **TH:** Windows จำ user ด้วย **SID** ไม่ใช่ชื่อ บัญชี Administrator ตัว built-in มี SID ลงท้ายด้วย **-500** เสมอ (เปลี่ยนชื่อบัญชีก็ยังรู้ได้)

> 🔐 Security angle / มุม Security
> - **Red — EN:** After getting in, enumerate first: who am I, what users exist, who is in Administrators. **TH:** เจาะเข้าได้แล้ว ให้ทำ enumeration ก่อน: เราเป็นใคร มี user อะไรบ้าง ใครอยู่กลุ่ม Administrators
> - **Blue — EN:** **Least privilege**: daily work on a Standard User account, admin only when needed. A new account suddenly added to Administrators is a classic sign of compromise. **TH:** ใช้หลัก **least privilege** ทำงานประจำด้วยบัญชี Standard User ใช้ admin เฉพาะตอนจำเป็น ถ้าจู่ๆ มีบัญชีใหม่เข้ากลุ่ม Administrators คือสัญญาณว่าโดนเจาะ

---

## Task 7: User Account Control (UAC)

- **Problem — EN:** Most home users log in as admin. If they catch malware from a website, the malware runs with admin rights too.
  **TH:** คนส่วนใหญ่ login เป็น admin ตลอด ถ้าเปิดเว็บแล้วติด malware ตัว malware ก็ได้สิทธิ์ admin ไปด้วย
- **Fix — EN:** **UAC** (since Vista). Even an admin's session runs with **normal rights**; when something needs admin rights, Windows shows a prompt to approve it.
  **TH:** Microsoft ทำ **UAC** (เริ่มตั้งแต่ Vista) แม้ login เป็น admin แต่ session ปกติจะ**รันด้วยสิทธิ์ธรรมดา** พอต้องใช้สิทธิ์สูงจะเด้ง prompt ให้ยืนยันก่อน
- **Shield icon 🛡️ — EN:** marks actions/files that will trigger UAC. **TH:** ไอคอนโล่บอกว่าสิ่งนั้นต้องใช้สิทธิ์ admin
- **Standard User — EN:** must type an **admin's password**; if nobody does, the prompt times out and nothing is installed.
  **TH:** ต้องใส่**รหัสผ่านของ admin** ถ้าไม่ใส่สักพัก prompt จะหายไปและไม่มีอะไรถูกติดตั้ง
- ⚠️ **EN:** By default UAC does **not** apply to the built-in **Administrator** account. **TH:** ค่าเริ่มต้นของ UAC **ไม่ครอบคลุม** บัญชี **Administrator** ตัว built-in

➕ **More detail / รายละเอียดเพิ่ม**
- **UAC levels — EN:** Start → type *UAC* → slider with 4 levels, from "Always notify" to "Never notify". The default is the second level. **TH:** พิมพ์ *UAC* ใน Start จะเห็นแถบเลื่อน 4 ระดับ ตั้งแต่ "แจ้งทุกครั้ง" ถึง "ไม่แจ้งเลย" ค่าเริ่มต้นคือระดับที่ 2
- **Secure Desktop — EN:** The screen dims during a UAC prompt so other programs can't click "Yes" for you. **TH:** ตอน UAC เด้ง จอจะมืดลง เพื่อไม่ให้โปรแกรมอื่นแอบกด "Yes" แทนเรา
- **Integrity levels — EN:** Processes run at Low / Medium / High / System. A normal admin session is Medium; "Run as administrator" makes it High. **TH:** process มีระดับ Low / Medium / High / System session ของ admin ปกติอยู่ที่ Medium พอกด "Run as administrator" จะเป็น High
- **UAC is not a security boundary — EN:** Microsoft says UAC is a convenience feature, not a hard wall. **TH:** Microsoft บอกเองว่า UAC เป็นแค่ด่านกันพลาด ไม่ใช่กำแพงความปลอดภัยที่แท้จริง

> 🔐 Security angle / มุม Security
> - **Red — EN:** "**UAC bypass**" techniques let malware go from Medium to High integrity without a prompt. You'll meet them often in Windows privilege escalation. **TH:** เทคนิค "**UAC bypass**" ทำให้ malware ยกจาก Medium เป็น High โดยไม่มี prompt จะเจอบ่อยมากใน Windows privilege escalation
> - **Blue — EN:** Never set UAC to "Never notify", and don't use the built-in Administrator account for daily work. **TH:** อย่าตั้ง UAC เป็น "ไม่แจ้งเลย" และอย่าใช้บัญชี Administrator ตัว built-in ทำงานประจำ

---

## Task 8: Settings & Control Panel

- **Control Panel — EN:** The classic place for complex settings, e.g. adding a printer or uninstalling programs. **TH:** ที่ตั้งค่าแบบดั้งเดิม ใช้กับการตั้งค่าที่ซับซ้อน เช่น เพิ่มเครื่องพิมพ์ ถอนโปรแกรม
- **Settings — EN:** Added in Windows 8 (built for touch screens); now the main place for everyday changes. **TH:** มีตั้งแต่ Windows 8 (ทำมาสำหรับจอสัมผัส) ตอนนี้เป็นที่หลักสำหรับผู้ใช้ทั่วไป
- **EN:** Some paths start in Settings and jump to Control Panel, e.g. *Network & Internet → Change adapter options*. **TH:** บางเมนูเริ่มที่ Settings แล้วเด้งไป Control Panel เช่น *Network & Internet → Change adapter options*
- **Programs and Features — EN:** Control Panel → Programs: name, publisher and version of every installed program. Good for spotting software that shouldn't be there.
  **TH:** Control Panel → Programs: เห็นชื่อ ผู้ผลิต และเวอร์ชันของโปรแกรมทั้งหมด ใช้ตรวจหาโปรแกรมแปลกปลอมได้
- **View by — EN:** Control Panel can show *Category*, *Large icons* or *Small icons* (a flat list of every item). **TH:** เปลี่ยนมุมมองเป็น *Category*, *Large icons* หรือ *Small icons* (แสดงทุกรายการเรียงกัน)
- **Tip — EN:** Don't know where a setting is? Type it in Start (e.g. "wallpaper"). **TH:** ไม่รู้ว่าอยู่ไหน พิมพ์ค้นใน Start ได้เลย เช่น "wallpaper"

➕ **Open fast from Run (`Win + R`) / เปิดเร็วจากช่อง Run**
| Type | Opens / เปิด |
|---|---|
| `control` | Control Panel |
| `appwiz.cpl` | Programs and Features |
| `ncpa.cpl` | Network adapters / การ์ดเครือข่าย |
| `firewall.cpl` | Windows Defender Firewall |
| `ms-settings:` | Settings |

> 🔐 Security angle / มุม Security
> - **EN:** Check *Programs and Features* for remote-access tools nobody installed on purpose (e.g. AnyDesk, TeamViewer); scammers and attackers use them to keep access. **TH:** เช็ก *Programs and Features* หาโปรแกรมควบคุมเครื่องระยะไกลที่ไม่มีใครตั้งใจลง (เช่น AnyDesk, TeamViewer) มิจฉาชีพและแฮกเกอร์ใช้โปรแกรมพวกนี้เข้าเครื่องซ้ำ

---

## Task 9: Task Manager

- **EN:** Shows running apps and **processes**, plus CPU and RAM use. Open with right-click on the Taskbar or **`Ctrl + Shift + Esc`**. It starts in a simple view; click **More details** for everything.
- **TH:** แสดงแอปและ **process** ที่รันอยู่ พร้อมการใช้ CPU และ RAM เปิดได้โดยคลิกขวาที่ Taskbar หรือกด **`Ctrl + Shift + Esc`** ตอนแรกเป็นแบบย่อ กด **More details** เพื่อดูทั้งหมด

➕ **Tabs / แท็บต่างๆ**
| Tab | EN | TH |
|---|---|---|
| **Processes** | Running apps and background processes | แอปและ process เบื้องหลังที่รันอยู่ |
| **Performance** | CPU, memory, disk, network graphs | กราฟ CPU, RAM, disk, network |
| **App history** | Resource use per app over time | การใช้ทรัพยากรของแต่ละแอปย้อนหลัง |
| **Startup** | Programs that run at login | โปรแกรมที่รันเองตอน login |
| **Users** | Who is logged in and what they run | ใคร login อยู่และรันอะไร |
| **Details** | Every process with its **PID** and user | ทุก process พร้อม **PID** และ user ที่รัน |
| **Services** | Background services and their status | service เบื้องหลังและสถานะ |

- ➕ **Command line — EN/TH:** `tasklist` lists processes / แสดง process · `taskkill /PID 1234 /F` kills one / ปิด process · PowerShell: `Get-Process`
- **Next room — EN:** *Core Windows Processes* explains what each normal Windows process does; very important for Blue Team. **TH:** ห้อง *Core Windows Processes* อธิบายว่า process ปกติของ Windows แต่ละตัวทำอะไร สำคัญมากสำหรับ Blue Team

> 🔐 Security angle / มุม Security
> - **Blue — EN:** Know what normal looks like, then fakes stand out: `svch0st.exe` (zero, not o), `svchost.exe` running from the wrong folder, or under the wrong user. Right-click → *Open file location* to check. **TH:** รู้ว่าปกติหน้าตาเป็นยังไง ของปลอมจะโดดออกมา เช่น `svch0st.exe` (เลขศูนย์แทนตัว o), `svchost.exe` ที่รันจากโฟลเดอร์ผิด หรือรันด้วย user ผิด คลิกขวา → *Open file location* เพื่อเช็ก
> - ➕ **Blue — EN:** The **Startup** tab is a common **persistence** spot: malware adds itself so it runs every login. **TH:** แท็บ **Startup** เป็นจุดที่ malware ชอบใช้ฝังตัว (**persistence**) ให้รันเองทุกครั้งที่ login
> - ➕ **Red — EN:** Attackers often kill or hide from monitoring; defenders use better tools like **Process Explorer** and **Sysmon** (Sysinternals). **TH:** คนร้ายมักพยายามปิดหรือหลบเครื่องมือตรวจจับ ฝั่งป้องกันจึงใช้เครื่องมือที่ละเอียดกว่า เช่น **Process Explorer** และ **Sysmon** (ชุด Sysinternals)

---

## Task 10: Conclusion / สรุป

- **EN:** This room is an overview. Part 2 covers the Windows folder in depth, **MMC** (Microsoft Management Console) and security tools such as **Windows Defender** and **Windows Firewall**. Remember to **terminate the lab VM** when you finish.
- **TH:** ห้องนี้เป็นแค่ภาพรวม Part 2 จะลงลึกเรื่องโฟลเดอร์ Windows, **MMC** และเครื่องมือ security อย่าง **Windows Defender** กับ **Windows Firewall** เรียนจบแล้วอย่าลืม**กด Terminate เครื่อง lab**

---

## 📌 Key terms / คำศัพท์ที่ควรจำ

| Term | EN | TH |
|---|---|---|
| GUI | Graphical User Interface | ส่วนติดต่อผู้ใช้แบบกราฟิก |
| End-of-Life (EOL) | No more updates or patches | หมดอายุ ไม่มีอัปเดต/patch อีก |
| NTFS | Main Windows file system | ระบบไฟล์หลักของ Windows |
| Journaling | Logging changes to recover after a crash | จด log ไว้กู้ระบบไฟล์เมื่อเครื่องล่ม |
| EFS / BitLocker | File encryption / full-drive encryption | เข้ารหัสรายไฟล์ / เข้ารหัสทั้งไดรฟ์ |
| ADS | Hidden extra data stream in an NTFS file | data stream ที่ซ่อนอยู่ในไฟล์ NTFS |
| `%windir%` | Variable pointing to the Windows folder | ตัวแปรที่ชี้ไปโฟลเดอร์ Windows |
| lusrmgr.msc | Local Users and Groups tool | เครื่องมือจัดการ user และ group |
| SID ➕ | Unique ID of a user or group | รหัสประจำตัวของ user หรือ group |
| UAC | Asks before using admin rights | ระบบขอยืนยันก่อนใช้สิทธิ์ admin |
| Privilege escalation | Getting higher rights than you were given | การยกระดับสิทธิ์ให้สูงกว่าที่ได้รับ |
| Persistence ➕ | Staying on a machine after reboot/login | การฝังตัวให้อยู่ในเครื่องต่อไปหลังรีสตาร์ต |
| PID | Process ID | หมายเลขประจำ process |
