# TryHackMe – Windows Fundamentals Part 2

วันที่ / Date: 20 ธ.ค. 2026
Room ที่ทำ / Room: Windows Fundamentals 2 (Task 1–9)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [Windows Fundamentals Part 1](2026-12-17-windows-fundamentals-1.md) · [Windows CLI Basics](2026-12-05-operating-systems-basics.md) · [Linux Fundamentals Part 3 (processes, cron, logs)](2026-12-16-linux-fundamentals-3.md)

---

## Big idea / ใจความสำคัญ
- **EN:** Windows has many built-in admin tools. You can open almost all of them from **MSConfig → Tools**, but each one also has its **own short command** that you can type in Run (`Win + R`), cmd, or the Start Menu.
- **TH:** Windows มีเครื่องมือจัดการระบบติดมาเยอะมาก เปิดได้เกือบทั้งหมดจาก **MSConfig → Tools** แต่ทุกตัวก็มี **คำสั่งสั้นๆ ของมันเอง** พิมพ์ใน Run (`Win + R`), cmd หรือ Start Menu ได้เลย
- **Easy way to remember / จำง่ายๆ:** ห้องนี้ = "รู้จักเครื่องมือ + จำคำสั่งเปิด" → ดู [Cheat sheet](#cheat-sheet--สรุปคำสั่งเปิดเครื่องมือ) ท้ายโน้ต

---

## Task 1: Introduction / เปิดเครื่อง lab

- **EN:** Part 1 covered the desktop, file system, UAC, Control Panel, Settings and Task Manager. Part 2 shows other utilities and different ways to open them.
- **TH:** ภาค 1 เรียน desktop, file system, UAC, Control Panel, Settings, Task Manager ไปแล้ว ภาค 2 นี้จะพาดูเครื่องมืออื่นๆ และวิธีเปิดแต่ละตัว
- **EN:** Start the lab VM (up to 3 minutes) and use it in the browser or via **RDP**. The VM is a **Windows Server**, so some things look different from Windows 10/11.
- **TH:** เปิดเครื่อง lab (รอได้ถึง 3 นาที) ใช้ผ่านเบราว์เซอร์หรือ **RDP** เครื่องนี้เป็น **Windows Server** บางอย่างจึงต่างจาก Windows 10/11 ทั่วไป

---

## Task 2: System Configuration (`msconfig`) + Advanced System Settings

### 1) System Configuration / MSConfig
- **EN:** A tool for **advanced troubleshooting**, mainly to find out **why Windows has startup problems**. You need **local admin** rights to open it.
- **TH:** เครื่องมือ **แก้ปัญหาขั้นสูง** ใช้หลักๆ เพื่อหาว่า **ทำไมเครื่องบูตแล้วมีปัญหา** ต้องเป็น **admin ของเครื่อง** ถึงจะเปิดได้

| Tab / แท็บ | EN | TH (แบบง่าย) |
|---|---|---|
| **General** | Choose what loads at boot: **Normal**, **Diagnostic**, or **Selective** | เลือกว่าตอนเปิดเครื่องจะโหลดอะไร: **Normal** = โหลดหมด, **Diagnostic** = โหลดแค่ของจำเป็น, **Selective** = เลือกเอง |
| **Boot** | Boot options for the OS (e.g. Safe Mode) | ตั้งค่าการบูต เช่น เข้า Safe Mode |
| **Services** | Lists **all** services, running or stopped | รายชื่อ service **ทั้งหมด** ทั้งที่รันอยู่และหยุดอยู่ |
| **Startup** | Startup programs — Microsoft says manage them in **Task Manager** instead | โปรแกรมที่รันตอนเปิดเครื่อง แต่ Microsoft ให้ไปจัดการใน **Task Manager** แทน |
| **Tools** | List of tools with a short description and the **Selected command** used to launch each one | รวมเครื่องมือต่างๆ พร้อมคำอธิบาย และช่อง **Selected command** บอกคำสั่งเปิดของแต่ละตัว |

- **Service — EN:** A special type of program that runs **in the background** (no window). **TH:** โปรแกรมชนิดพิเศษที่รัน **อยู่เบื้องหลัง** ไม่มีหน้าต่างให้เห็น
- **Windows Server note — EN:** On Windows Server, Task Manager and msconfig show **no startup programs**. To see a user's startup items, press `Win + R` → type **`shell:startup`** → Enter.
  **TH:** บน Windows Server ทั้ง Task Manager และ msconfig จะ **ไม่โชว์โปรแกรม startup** ถ้าอยากดู ให้กด `Win + R` → พิมพ์ **`shell:startup`** → Enter จะเปิดโฟลเดอร์ Startup ขึ้นมา

### 2) Advanced System Settings
- **How to open / วิธีเปิด:** search "View advanced system settings" → **System Properties** → tab **Advanced** / ค้นหา "View advanced system settings" → หน้าต่าง **System Properties** → แท็บ **Advanced**

**Page file (virtual memory) / ไฟล์หน่วยความจำสำรอง**
- **EN:** When RAM is full, Windows uses a file on the disk as extra memory, so apps don't crash or freeze.
- **TH:** ถ้า RAM เต็ม Windows จะใช้ไฟล์บนดิสก์เป็น "RAM สำรอง" กันโปรแกรมค้างหรือแครช
- **Where / ดูที่:** Performance → Settings → Advanced
- **Shows / บอกอะไร:** which drive / ขนาดเริ่มต้น (Initial size) / ขนาดสูงสุด (Maximum size) / Windows จัดการขนาดให้อัตโนมัติไหม

**Startup and Recovery (crash dump) / ไฟล์บันทึกตอนเครื่องพัง**
- **EN:** When Windows hits a critical error (e.g. **Blue Screen of Death / BSOD**), it can save a **crash dump** so admins can see what went wrong.
- **TH:** ตอน Windows พังหนัก (เช่น **จอฟ้า / BSOD**) มันจะบันทึก **crash dump** ไว้ให้ admin มาดูทีหลังว่าเกิดอะไรขึ้น
- **Where / ดูที่:** Startup and Recovery → Settings → **Write debugging information**

| Dump type | TH (เก็บข้อมูลมาก → น้อย) |
|---|---|
| **Complete memory dump** | เก็บ RAM ทั้งหมด (ไฟล์ใหญ่สุด) |
| **Kernel memory dump** | เก็บเฉพาะหน่วยความจำส่วน kernel |
| **Automatic memory dump** | ➕ คล้าย kernel dump แต่ Windows ปรับขนาด page file ให้เอง |
| **Small memory dump (256 KB)** | เก็บข้อมูลแค่นิดเดียว |
| **None** | ไม่เก็บเลย |

> 🔐 Security angle / มุม Security
> - **Red — EN:** The Startup folder is a classic **persistence** spot: put a file there and it runs every time the user logs in. **TH:** โฟลเดอร์ Startup เป็นจุด **ฝังตัว (persistence)** ยอดนิยม วางไฟล์ไว้แล้วมันจะรันทุกครั้งที่ user login
> - ➕ **EN:** Memory dumps can contain **passwords and secrets** from RAM, so attackers like to steal them. **TH:** memory dump อาจมี **รหัสผ่านหรือข้อมูลลับ** ติดมาจาก RAM แฮกเกอร์จึงชอบขโมยไปแกะ
> - **Blue — EN:** Check `shell:startup` and MSConfig Services for unknown items; forensics teams use crash/memory dumps as evidence. **TH:** ตรวจ `shell:startup` และแท็บ Services หาของแปลกๆ ทีม forensics ใช้ dump เป็นหลักฐานได้

---

## Task 3: Change UAC Settings (`UserAccountControlSettings.exe`)

- **EN:** **UAC (User Account Control)** is the pop-up that asks "Do you want to allow this app to make changes?". You can change how often it warns you with a **slider of 4 levels**.
- **TH:** **UAC** คือหน้าต่างที่เด้งถามว่า "อนุญาตให้แอปนี้เปลี่ยนแปลงเครื่องไหม?" ปรับได้ด้วย **slider 4 ระดับ**

| Level / ระดับ | EN | TH |
|---|---|---|
| **Always notify** 🔒 | Highest. Warns for apps **and** you; screen dims (**Secure Desktop**) | ปลอดภัยสุด เตือนทุกครั้ง ทั้งแอปและตัวเราเอง จอมืดลง |
| **Notify for apps** (default) | Warns only when **apps** make changes | **ค่าเริ่มต้น** เตือนเฉพาะตอน **แอป** จะเปลี่ยนระบบ |
| **Notify without dimming** | Same as above, but no dimming | เหมือนข้างบน แต่จอไม่มืด |
| **Never notify** ⚠️ | No warnings at all (not recommended) | ไม่เตือนเลย (ไม่แนะนำ) |

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ The lower the UAC level, the easier **UAC bypass** and privilege escalation become. **TH:** ยิ่งตั้ง UAC ต่ำ ยิ่ง **bypass UAC** และยกระดับสิทธิ์ได้ง่าย
> - **Blue — EN:** Keep at least the default; use *Always notify* on sensitive machines. **TH:** อย่าต่ำกว่าค่าเริ่มต้น เครื่องสำคัญควรตั้ง *Always notify*

---

## Task 4: Computer Management (`compmgmt.msc`)

- **EN:** One window that combines many admin tools, in **3 sections**: System Tools, Storage, Services and Applications.
- **TH:** หน้าต่างเดียวที่รวมเครื่องมือจัดการหลายตัว แบ่ง **3 ส่วน**: System Tools, Storage, Services and Applications

### 1) System Tools

**Task Scheduler — ตั้งเวลาให้เครื่องทำงานเอง**
- **EN:** Runs a program or script **automatically**: at log in, at log off, on a schedule (e.g. every 5 minutes), or **just once** at a set time.
- **TH:** สั่งให้โปรแกรมหรือสคริปต์รัน **อัตโนมัติ**: ตอน login, ตอน logoff, ตามเวลา (เช่น ทุก 5 นาที) หรือ **ครั้งเดียว** ตามวันเวลาที่กำหนด
- **See tasks / ดูงาน:** **Task Scheduler Library** → click a task → see its **Trigger** (when) and **Action** (what runs)
- **Create / สร้าง:** **Create Basic Task** (Actions pane on the right)
- ➕ **Linux equivalent / เทียบ Linux:** like **cron** / เหมือน **cron**

**Event Viewer — บันทึกเหตุการณ์ของเครื่อง**
- **EN:** Shows events that happened on the computer — an **audit trail** used to fix problems and investigate actions.
- **TH:** แสดงเหตุการณ์ที่เกิดในเครื่อง เหมือน **กล้องวงจรปิด** ใช้หาสาเหตุปัญหาและสืบว่าใครทำอะไร
- **3 panes / 3 ช่อง:** ซ้าย = รายการแหล่ง log (log providers) · กลาง = สรุป event · ขวา = Actions
- **5 event types / 5 ประเภท:** Error · Warning · Information · Success Audit · Failure Audit
- **Standard logs / log หลัก** (under *Windows Logs*): ➕ **Application** (แอป) · **Security** (login, สิทธิ์) · **System** (ระบบ/driver) · Setup · Forwarded Events

**Shared Folders — โฟลเดอร์ที่แชร์ในเครือข่าย**
- **Shares:** all shared folders, including Windows defaults like **`C$`** and **`ADMIN$`** / แชร์ทั้งหมด รวมถึงที่ Windows สร้างเองอย่าง `C$`, `ADMIN$`
- ➕ **EN:** A share name ending with **`$`** is **hidden** (not shown when browsing the network). **TH:** แชร์ที่ชื่อลงท้ายด้วย **`$`** จะ **ถูกซ่อน** ไม่โชว์ตอนคนอื่นเปิดดูในเครือข่าย
- **Sessions:** who is connected now / ใครกำลังเชื่อมต่ออยู่
- **Open Files:** files those users are using / ไฟล์ที่เขากำลังเปิดอยู่
- **Permissions:** right-click → Properties → who can access / คลิกขวา → Properties ดูว่าใครเข้าได้บ้าง

**Other tools / เครื่องมืออื่นใน System Tools**
- **Local Users and Groups** = `lusrmgr.msc` (from Part 1 / เรียนในภาค 1)
- **Performance Monitor (`perfmon`):** performance data, live or from a log file, local or remote / ดูประสิทธิภาพแบบ real-time หรือจาก log ได้ทั้งเครื่องตัวเองและเครื่องอื่น
- **Device Manager:** view/configure hardware, e.g. disable a device / ดูและตั้งค่าฮาร์ดแวร์ เช่น ปิดอุปกรณ์

### 2) Storage → Disk Management
- **EN:** Advanced disk tasks: set up a new drive, **extend** or **shrink** a partition, assign/change a **drive letter** (e.g. `E:`).
- **TH:** จัดการดิสก์: เพิ่มไดรฟ์ใหม่, **ขยาย** หรือ **ย่อ** partition, ตั้ง/เปลี่ยน **ตัวอักษรไดรฟ์** (เช่น `E:`)
- **Note — EN:** *Windows Server Backup* also appears here because the VM is a Server. **TH:** มี *Windows Server Backup* ด้วย เพราะเครื่อง lab เป็น Server

### 3) Services and Applications

**Services**
- **EN:** Right-click a service → Properties shows the **Service name** (different from the Display name), the **path to the executable**, and the **Startup type**.
- **TH:** คลิกขวาที่ service → Properties จะเห็น **Service name** (ชื่อจริง ไม่เหมือนชื่อที่แสดง), **path ของไฟล์ .exe** และ **Startup type**

| Startup type | EN | TH |
|---|---|---|
| **Automatic** | Starts every boot | เริ่มเองทุกครั้งที่เปิดเครื่อง |
| **Manual** | Starts only when a user/process triggers it | เริ่มเมื่อมีคนหรือโปรแกรมอื่นสั่ง |
| **Disabled** | Never runs | ห้ามรัน |

**WMI Control**
- **EN:** Controls the **WMI (Windows Management Instrumentation)** service, which lets scripts (VBScript, PowerShell) **manage Windows locally and remotely**. **WMIC** (its command-line tool) is **deprecated** since Windows 10 21H1 → use **PowerShell**.
- **TH:** ควบคุม service **WMI** ที่ให้สคริปต์ (VBScript, PowerShell) **จัดการ Windows ได้ทั้งในเครื่องและจากระยะไกล** ส่วน **WMIC** (เวอร์ชันคำสั่ง) **เลิกใช้แล้ว** ตั้งแต่ Windows 10 21H1 → ให้ใช้ **PowerShell** แทน

> 🔐 Security angle / มุม Security
> - **Red — EN:** Scheduled tasks and services are favourite **persistence** methods. ➕ Weak service permissions or **unquoted service paths** lead to **privilege escalation**. Shares with loose permissions often leak files. ➕ WMI is used for **remote execution / lateral movement**.
>   **TH:** Scheduled task และ service เป็นวิธี **ฝังตัว** ยอดฮิต ➕ service ที่ตั้งสิทธิ์หลวม หรือ path ไม่มีเครื่องหมายคำพูด (**unquoted service path**) ใช้ **ยกระดับสิทธิ์** ได้ แชร์ที่ permission หลวมมักทำไฟล์หลุด ➕ WMI ใช้ **สั่งรันคำสั่งข้ามเครื่อง (lateral movement)** ได้
> - **Blue — EN:** Event Viewer (especially the **Security** log) is a SOC analyst's daily tool. Regularly review new scheduled tasks, new services and open shares.
>   **TH:** Event Viewer (โดยเฉพาะ log **Security**) คือเครื่องมือประจำของ SOC ควรตรวจ task ใหม่, service ใหม่ และแชร์ที่เปิดอยู่เป็นประจำ

---

## Task 5: System Information (`msinfo32.exe`)

- **EN:** Shows a **full view** of the computer — hardware, components and software — in one place, to help diagnose issues.
- **TH:** แสดง **ข้อมูลเครื่องทั้งหมด** ในที่เดียว ทั้งฮาร์ดแวร์ อุปกรณ์ และซอฟต์แวร์ ใช้ช่วยหาสาเหตุปัญหา

| Section / ส่วน | TH |
|---|---|
| **System Summary** | สเปกทั่วไป: OS, ชื่อเครื่อง (System Name), CPU ฯลฯ |
| **Hardware Resources** | ข้อมูลฮาร์ดแวร์เชิงลึก (สำหรับคนเก่งๆ) |
| **Components** | อุปกรณ์ที่ติดตั้ง เช่น Display, Input, Network |
| **Software Environment** | ซอฟต์แวร์ในระบบ, **Environment Variables**, Network Connections |

- **Search bar / ช่องค้นหา:** at the bottom — e.g. select *Components* and search "IP address" / อยู่ล่างสุด เช่น เลือก *Components* แล้วค้น "IP address"

**Environment Variables / ตัวแปรสภาพแวดล้อม**
- **EN:** Values that store information about the OS environment, used by Windows and other programs.
- **TH:** ค่าที่เก็บข้อมูลของระบบไว้ ให้ Windows และโปรแกรมอื่นอ่านไปใช้

| Variable | TH |
|---|---|
| `WINDIR` | ตำแหน่งที่ติดตั้ง Windows (ปกติ `C:\Windows`) |
| ➕ `PATH` | รายการโฟลเดอร์ที่ระบบจะไปหาคำสั่ง เวลาเราพิมพ์ชื่อคำสั่ง |
| ➕ `TEMP` | โฟลเดอร์ไฟล์ชั่วคราว |
| ➕ `ComSpec` | path ของโปรแกรม command prompt |

- **Other way / วิธีเปิดอีกทาง:** Control Panel → System and Security → System → Advanced system settings → **Environment Variables**
- ➕ **In cmd:** `set` (show all / ดูทั้งหมด) · `echo %WINDIR%` (show one / ดูตัวเดียว)

> 🔐 Security angle / มุม Security
> - **Red — EN:** `msinfo32` / ➕ `systeminfo` quickly reveal OS version, patches and network info during enumeration. ➕ A badly ordered `PATH` allows **PATH hijacking** (a fake program with the same name runs first).
>   **TH:** `msinfo32` / ➕ `systeminfo` บอกเวอร์ชัน OS, patch และข้อมูลเครือข่ายได้เร็ว ใช้ตอนสำรวจเครื่อง ➕ ถ้า `PATH` เรียงผิด อาจโดน **PATH hijacking** (โปรแกรมปลอมชื่อเดียวกันถูกรันก่อน)
> - **Blue — EN:** Watch for unexpected changes to `PATH` and other system variables. **TH:** คอยดูว่า `PATH` หรือตัวแปรระบบถูกแก้ผิดปกติไหม

---

## Task 6: Resource Monitor (`resmon.exe`)

- **EN:** Shows **CPU, memory, disk and network** usage **per process** — more detail than Task Manager. Made for advanced troubleshooting.
- **TH:** ดูการใช้ **CPU, RAM, ดิสก์, เครือข่าย** แบบ **แยกทีละโปรเซส** ละเอียดกว่า Task Manager เหมาะกับการแก้ปัญหาขั้นสูง
- **4 sections + 4 tabs / 4 ส่วน + 4 แท็บ:** CPU · Memory · Disk · Network (มีกราฟ real-time ด้านขวา)
- **What you can do / ทำอะไรได้:**
  - **EN:** filter by process; start/stop/pause/resume services; close frozen apps; see which process uses which **file handle** or **module**; find **deadlocked** processes and file-locking conflicts.
  - **TH:** กรองดูทีละโปรเซส; สั่ง start/stop/pause/resume service; ปิดแอปที่ค้าง; ดูว่าโปรเซสไหนใช้ไฟล์ไหนอยู่; หาโปรเซสที่ **ค้างเพราะรอกันเอง (deadlock)** หรือแย่งไฟล์กัน

> 🔐 Security angle / มุม Security
> - **Blue — EN:** The **Network** tab shows which process talks to which IP — useful to spot malware calling home. **TH:** แท็บ **Network** บอกว่าโปรเซสไหนคุยกับ IP ไหน ช่วยจับ malware ที่แอบส่งข้อมูลออก
> - **Red — EN:** ➕ A process using lots of CPU/network can give you away; defenders look here. **TH:** ➕ โปรเซสที่กิน CPU/เน็ตผิดปกติจะถูกจับได้ง่าย เพราะฝั่งป้องกันดูตรงนี้

---

## Task 7: Command Prompt (`cmd`)

- **EN:** Before the GUI, typing commands was the only way to use a computer. The GUI is the main way now, but the command line is still very useful — especially in security.
- **TH:** ก่อนมี GUI การพิมพ์คำสั่งคือวิธีเดียวที่ใช้คอมได้ ตอนนี้ใช้ GUI เป็นหลัก แต่ command line ยังสำคัญมาก โดยเฉพาะสาย security

| Command | EN | TH |
|---|---|---|
| `hostname` | Computer name | ชื่อเครื่อง |
| `whoami` | Logged-in user | user ที่ login อยู่ |
| `ipconfig` | Network address settings | ค่าเครือข่าย (IP, subnet, gateway) |
| `ipconfig /all` | Detailed network info | ข้อมูลเครือข่ายแบบละเอียด (➕ MAC, DNS, DHCP) |
| `<command> /?` | Help manual for a command | ดูคู่มือของคำสั่ง เช่น `ipconfig /?` |
| `cls` | Clear the screen | ล้างหน้าจอ |
| `netstat` | Protocol stats + current TCP/IP connections (options: `-a`, `-b`, `-e`, ➕ `-n`, `-o`) | การเชื่อมต่อเครือข่ายตอนนี้ + สถิติ |
| `net` | Manage network resources (has sub-commands) | จัดการทรัพยากรเครือข่าย มีคำสั่งย่อย |

**`net` sub-commands / คำสั่งย่อยของ `net`**
| Command | TH |
|---|---|
| `net user` | ดู/จัดการบัญชีผู้ใช้ |
| `net localgroup` | ดูกลุ่มในเครื่อง (เช่น Administrators) |
| `net share` | ดูแชร์ที่เปิดอยู่ |
| `net use` | เชื่อมต่อไดรฟ์ที่แชร์ในเครือข่าย |
| `net session` | ดูว่าใครเชื่อมต่อเข้ามา |

- ⚠️ **EN:** `net /?` does **not** work → use **`net help`**, e.g. `net help user`. **TH:** `net` ใช้ `/?` **ไม่ได้** → ต้องใช้ **`net help`** เช่น `net help user`
- ➕ **Linux equivalent / เทียบ Linux:** `ipconfig` ≈ `ip a` · `netstat` ≈ `ss` / `netstat` · `cls` ≈ `clear` · `/?` ≈ `--help` / `man`

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ First commands after getting a shell: `whoami`, `hostname`, `ipconfig /all`, `net user`, `net localgroup administrators`, `netstat -ano`. **TH:** ➕ คำสั่งแรกๆ หลังได้ shell: `whoami`, `hostname`, `ipconfig /all`, `net user`, `net localgroup administrators`, `netstat -ano`
> - **Blue — EN:** ➕ `netstat -ano` + Task Manager PID = find which program owns a strange connection. **TH:** ➕ `netstat -ano` แล้วเอาเลข PID ไปดูใน Task Manager = รู้ว่าโปรแกรมไหนเปิดการเชื่อมต่อแปลกๆ

---

## Task 8: Registry Editor (`regedit.exe`)

- **EN:** The **Windows Registry** is a **central hierarchical database** that stores settings for users, apps and hardware. Windows reads it all the time.
- **TH:** **Windows Registry** คือ **ฐานข้อมูลกลางแบบโฟลเดอร์ซ้อนกัน** ที่เก็บการตั้งค่าของ user, แอป และฮาร์ดแวร์ Windows อ่านค่าจากที่นี่ตลอดเวลา
- **Stores / เก็บอะไร:** user profiles · installed apps and which file types they open · folder/icon settings · hardware on the system · ports in use / โปรไฟล์ user · แอปที่ติดตั้งและไฟล์ไหนเปิดด้วยแอปอะไร · การตั้งค่าโฟลเดอร์/ไอคอน · ฮาร์ดแวร์ · พอร์ตที่ใช้
- ⚠️ **EN:** Wrong changes can break Windows. **TH:** แก้ผิดอาจทำให้ Windows พังได้

➕ **5 main hives / 5 กลุ่มหลักของ Registry**
| Hive | TH |
|---|---|
| `HKEY_LOCAL_MACHINE` (HKLM) | ค่าของ **ทั้งเครื่อง** |
| `HKEY_CURRENT_USER` (HKCU) | ค่าของ **user ที่ login อยู่** |
| `HKEY_USERS` (HKU) | ค่าของ user ทุกคน |
| `HKEY_CLASSES_ROOT` (HKCR) | นามสกุลไฟล์ไหนเปิดด้วยโปรแกรมอะไร |
| `HKEY_CURRENT_CONFIG` (HKCC) | โปรไฟล์ฮาร์ดแวร์ที่ใช้ตอนนี้ |

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` (and the HKLM one) = programs that run at login → classic **persistence**. **TH:** ➕ key `...\CurrentVersion\Run` = โปรแกรมที่รันตอน login → จุด **ฝังตัว** คลาสสิก
> - **Blue — EN:** ➕ Registry is full of forensic evidence (recent files, USB devices, run keys). **TH:** ➕ Registry มีหลักฐานเยอะมาก (ไฟล์ที่เปิดล่าสุด, USB ที่เคยเสียบ, Run keys)

---

## Task 9: Conclusion / สรุป

- **EN:** All tools in this room can be opened from **MSConfig**, but you don't need it — use the commands/shortcuts or the Start Menu. Tools not covered here were in Part 1 or are for you to explore.
- **TH:** เครื่องมือทั้งหมดในห้องนี้เปิดจาก **MSConfig** ได้ แต่ไม่จำเป็น ใช้คำสั่งลัดหรือ Start Menu ก็ได้ ตัวที่ไม่ได้พูดถึงอยู่ในภาค 1 หรือให้ลองเล่นเอง

---

## Cheat sheet / สรุปคำสั่งเปิดเครื่องมือ
> กด `Win + R` แล้วพิมพ์ / Press `Win + R` and type:

| Tool / เครื่องมือ | Command | ใช้ทำอะไร (สั้นๆ) |
|---|---|---|
| System Configuration | `msconfig` | แก้ปัญหาตอนบูต |
| UAC Settings | `UserAccountControlSettings.exe` | ปรับระดับการเตือน UAC |
| Computer Management | `compmgmt.msc` | รวมเครื่องมือจัดการ |
| Task Scheduler | ➕ `taskschd.msc` | ตั้งงานอัตโนมัติ |
| Event Viewer | ➕ `eventvwr.msc` | ดู log |
| Local Users and Groups | `lusrmgr.msc` | จัดการ user/group |
| Performance Monitor | `perfmon` | ดูประสิทธิภาพ |
| Services | ➕ `services.msc` | จัดการ service |
| System Information | `msinfo32.exe` | ข้อมูลเครื่องทั้งหมด |
| Resource Monitor | `resmon.exe` | ดูทรัพยากรทีละโปรเซส |
| Command Prompt | `cmd` | พิมพ์คำสั่ง |
| Registry Editor | `regedit.exe` | แก้ registry |
| Control Panel | `control.exe` | แผงควบคุม |
| Startup folder | `shell:startup` | ดูโปรแกรม startup ของ user |

> Answers that come from the lab VM are not included here. / คำตอบที่ต้องดูจากเครื่อง lab ไม่ได้ใส่ไว้ในโน้ตนี้
