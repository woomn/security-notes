# TryHackMe – Pre Security › Operating Systems Basics

วันที่ / Date: 4 ธ.ค. 2026
Room ที่ทำ / Rooms: Operating Systems: Introduction, Windows Basics, Linux CLI Basics

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.

---

## Room 1: Operating Systems: Introduction

### Operating System (OS)
- **EN:** The software that sits between the hardware and your programs. It manages the hardware and gives programs a simple way to use it, so every app doesn't have to talk to the CPU, RAM and disk directly.
- **TH:** ซอฟต์แวร์ที่อยู่ตรงกลางระหว่างฮาร์ดแวร์กับโปรแกรม คอยจัดการฮาร์ดแวร์และให้โปรแกรมใช้งานได้ง่ายๆ แอปแต่ละตัวจึงไม่ต้องคุย CPU, RAM, disk เอง

➕ **Layers / ชั้นการทำงาน**
```
User / ผู้ใช้
  ↓
Applications / แอป (browser, game, terminal)
  ↓
Operating System (kernel) / ระบบปฏิบัติการ
  ↓
Hardware / ฮาร์ดแวร์ (CPU, RAM, disk, network card)
```

### Kernel space vs User space
| | Kernel space | User space |
|---|---|---|
| EN | The OS's highly privileged area with direct hardware access. Home of the **kernel**, which directly manages hardware and system resources. | Where regular applications run with **limited permissions**, for safety and system stability. |
| TH | พื้นที่สิทธิ์สูงสุดของ OS เข้าถึงฮาร์ดแวร์ได้ตรงๆ เป็นที่อยู่ของ **kernel** ซึ่งคุมฮาร์ดแวร์และทรัพยากรระบบโดยตรง | พื้นที่ที่แอปทั่วไปรัน **สิทธิ์จำกัด** เพื่อความปลอดภัยและให้ระบบไม่ล่ม |
| Example / ตัวอย่าง | Kernel, drivers | Browser, game, terminal |

- ➕ **EN:** If an app in user space crashes, only that app dies. If something in kernel space crashes, the whole system goes down (blue screen / kernel panic). Apps ask the kernel for help through **system calls**, e.g. to read a file.
- ➕ **TH:** แอปใน user space ล่ม ก็ล่มแค่แอปนั้น แต่ถ้าส่วนใน kernel space ล่ม ทั้งเครื่องล่ม (จอฟ้า / kernel panic) แอปต้องขอ kernel ผ่าน **system call** เช่น ตอนอ่านไฟล์

### Main jobs of an OS / หน้าที่หลักของ OS
| Job | EN | TH |
|---|---|---|
| **Process management** | Starts, stops and schedules programs so many can share the CPU. A running program = a **process**. | เปิด ปิด และจัดคิวโปรแกรมให้ผลัดกันใช้ CPU โปรแกรมที่กำลังรัน = **process** |
| **Memory management** | Gives each process its own RAM space and stops processes reading each other's memory. | แบ่ง RAM ให้แต่ละ process และกันไม่ให้ process อ่าน memory ของกันและกัน |
| **File system** | Organises data on storage into files and folders, and controls who can read/write them. | จัดข้อมูลใน storage เป็นไฟล์และโฟลเดอร์ และคุมว่าใครอ่าน/เขียนได้ |
| **Device management** | Talks to hardware (keyboard, Wi‑Fi, printer) through **drivers**. | ติดต่อฮาร์ดแวร์ผ่าน **driver** |
| **User management & privileges** | Accounts, passwords and **privileges** (what each user is allowed to do); separates normal users from the admin/root user. | จัดการบัญชีผู้ใช้ รหัสผ่าน และ **สิทธิ์ (privilege)** ว่าแต่ละคนทำอะไรได้ แยกผู้ใช้ทั่วไปกับ admin/root |
| **User interface** | Lets you control the computer through a **GUI** (windows, mouse) or **CLI** (typing commands). | ให้ผู้ใช้สั่งงานผ่าน **GUI** (หน้าต่าง เมาส์) หรือ **CLI** (พิมพ์คำสั่ง) |

### GUI vs CLI
- **GUI — EN:** The visual part of the OS (windows, icons, menus); you interact by clicking and tapping. **TH:** ส่วนที่เป็นภาพของ OS (หน้าต่าง ไอคอน เมนู) ใช้งานด้วยการคลิกและแตะ
- **CLI — EN:** A text-based interface; you type commands to control the system with precision and speed. **TH:** หน้าจอแบบตัวอักษร พิมพ์คำสั่งเพื่อสั่งงานได้แม่นยำและเร็ว

| | GUI | CLI |
|---|---|---|
| How / ใช้ยังไง | Click icons and windows / คลิกไอคอน หน้าต่าง | Type commands / พิมพ์คำสั่ง |
| Good for / เหมาะกับ | Beginners, visual work / มือใหม่ งานที่ต้องดูภาพ | Automation, servers, remote work / งานอัตโนมัติ server รีโมต |
| Example / ตัวอย่าง | Windows Explorer, macOS Finder | Linux Terminal (bash), PowerShell, cmd |

- **EN:** Most servers have no GUI, so security work (and Bandit) is mostly CLI.
- **TH:** server ส่วนใหญ่ไม่มี GUI งาน Security (และ Bandit) จึงใช้ CLI เป็นหลัก

## Practical: the mystery computer / แบบฝึก: คอมปริศนาจากเพื่อน
- **EN:** A friend gifted you a computer and you used the OS to peek at its **hardware** and **file systems**, i.e. the things the OS manages for you.
- **TH:** เพื่อนให้คอมมาเครื่องหนึ่ง แล้วเราใช้ OS ส่องดู **ฮาร์ดแวร์** และ **ระบบไฟล์** ของเครื่อง ซึ่งเป็นสิ่งที่ OS จัดการให้

➕ **Ways to check this yourself / ลองเช็กเองได้ด้วยคำสั่งเหล่านี้**
| Want to see / อยากรู้ | Linux | Windows | macOS |
|---|---|---|---|
| CPU | `lscpu` | `systeminfo` / Task Manager | `sysctl -n machdep.cpu.brand_string` |
| RAM | `free -h` | Task Manager › Performance | `top` |
| Disks & file systems / ดิสก์และระบบไฟล์ | `df -h`, `lsblk` | `Get-Volume` (PowerShell) | `df -h` |
| Running processes / process ที่รัน | `ps aux`, `top` | `tasklist` | `ps aux` |
| Who am I / ใช้บัญชีไหนอยู่ | `whoami` | `whoami` | `whoami` |

- **EN:** In a pentest, these are the first commands you run on a new machine: they tell you what you're on and what you can do. **TH:** ตอน pentest พอเข้าเครื่องใหม่ได้ คำสั่งพวกนี้คือสิ่งแรกที่รัน เพื่อดูว่าอยู่บนเครื่องอะไรและทำอะไรได้บ้าง

### Common operating systems / OS ที่เจอบ่อย
| OS | EN | TH |
|---|---|---|
| **Windows** | Most common on desktops and in companies (Active Directory). | ใช้มากสุดบนคอมทั่วไปและในองค์กร (Active Directory) |
| **Linux** | Free, open source; runs most servers, cloud and security tools (Kali). Many versions = **distributions** (Ubuntu, Debian, Kali). | ฟรี โอเพนซอร์ส รันบน server, cloud และเครื่องมือ Security (Kali) มีหลายรุ่นเรียกว่า **distribution** |
| **macOS** | Apple computers; built on Unix, so its Terminal is similar to Linux. | เครื่อง Apple พัฒนาจาก Unix Terminal จึงคล้าย Linux |
| **Android / iOS** | Mobile OSes. Android is based on the Linux kernel. | OS มือถือ Android ใช้ kernel ของ Linux |

> 🔐 Security angle / มุม Security
> - **Privilege escalation — EN:** Attackers usually get in as a normal user first, then try to become **root** (Linux) or **Administrator/SYSTEM** (Windows) to control the whole machine. That's the "PrivEsc" step in Phase 3.
>   **TH:** ผู้โจมตีมักเข้ามาได้ในฐานะผู้ใช้ธรรมดาก่อน แล้วพยายามยกระดับเป็น **root** (Linux) หรือ **Administrator/SYSTEM** (Windows) เพื่อคุมทั้งเครื่อง คือขั้น PrivEsc ใน Phase 3
> - **Updates / patches — EN:** Many attacks use known OS bugs that already have a fix. Unpatched machines are the easiest targets.
>   **TH:** การโจมตีจำนวนมากใช้ช่องโหว่ OS ที่มีแพตช์แก้แล้ว เครื่องที่ไม่อัปเดตจึงโดนง่ายที่สุด
> - ➕ **Least privilege — EN:** Give users and programs only the rights they need. A hacked app running as admin = a hacked machine.
>   **TH:** ให้สิทธิ์ผู้ใช้และโปรแกรมเท่าที่จำเป็น ถ้าแอปที่รันด้วยสิทธิ์ admin โดนเจาะ เท่ากับทั้งเครื่องโดนเจาะ

---

### ➕ Quick recap / สรุปสั้น
- OS = middle layer between hardware and apps. / OS คือชั้นกลางระหว่างฮาร์ดแวร์กับแอป
- Kernel space = full control; user space = limited, apps live here. / kernel space สิทธิ์เต็ม, user space สิทธิ์จำกัด แอปอยู่ตรงนี้
- GUI = click; CLI = type commands. / GUI คลิก, CLI พิมพ์คำสั่ง
- Jobs: processes, memory, files, devices, users, interface. / หน้าที่: process, memory, ไฟล์, อุปกรณ์, ผู้ใช้, หน้าจอ
- Security goal for attackers: get root/admin. / เป้าของผู้โจมตีคือได้สิทธิ์ root/admin

---

## Room 2: Windows Basics

### Desktop & navigation / หน้าจอและการใช้งาน
| Term | EN | TH |
|---|---|---|
| **Desktop** | Main workspace that holds files, folders and shortcuts. | พื้นที่ทำงานหลัก เก็บไฟล์ โฟลเดอร์ และทางลัด (shortcut) |
| **Taskbar** | Bar for quick access to apps, tools, settings and notifications. | แถบด้านล่าง เข้าถึงแอป เครื่องมือ การตั้งค่า และการแจ้งเตือน |
| **Start menu** | Main way to reach apps, settings and power options (Windows logo). | ทางเข้าหลักไปยังแอป การตั้งค่า และปุ่มปิด/รีสตาร์ต (โลโก้ Windows) |
| **Search** | Type to quickly find apps, settings and files. | พิมพ์ค้นหาแอป การตั้งค่า และไฟล์ได้เร็ว |
| **File Explorer** | Built-in tool to browse, manage and organise files and folders. | เครื่องมือในตัวสำหรับเปิดดู จัดการ และจัดระเบียบไฟล์และโฟลเดอร์ |

### System management / การจัดการระบบ
| Term | EN | TH |
|---|---|---|
| **Windows Settings** | Modern hub for system, devices, personalisation and security settings. | ศูนย์รวมการตั้งค่ายุคใหม่ ทั้งระบบ อุปกรณ์ หน้าตา และความปลอดภัย |
| **Control Panel** | Older (legacy) interface for system configuration; some options exist only here. | หน้าตั้งค่าแบบดั้งเดิม ตัวเลือกบางอย่างยังมีแค่ที่นี่ |
| **Task Manager** | Shows what's happening on the system in real time (apps, processes, CPU/RAM use). | ดูว่าระบบกำลังทำอะไรแบบเรียลไทม์ (แอป, process, การใช้ CPU/RAM) |
| **Windows Update** | Keeps the OS, built-in apps and security features up to date. | อัปเดต OS แอปในตัว และระบบความปลอดภัยให้ใหม่อยู่เสมอ |
| **Microsoft Store** | Built-in app store for installing trusted apps. | ร้านแอปในตัว ใช้ติดตั้งแอปที่เชื่อถือได้ |

### Security tools / เครื่องมือความปลอดภัย
| Term | EN | TH |
|---|---|---|
| **Windows Security** | Main dashboard for Windows' built-in security tools. | แดชบอร์ดหลักของเครื่องมือความปลอดภัยในตัว Windows |
| **Microsoft Defender Antivirus** ➕ | Built-in antivirus inside Windows Security; scans for malware. | แอนติไวรัสในตัวที่อยู่ใน Windows Security คอยสแกนมัลแวร์ |
| **Windows Defender Firewall** | Blocks unauthorised network traffic in and out of the machine. | กั้นการรับส่งข้อมูลเครือข่ายที่ไม่ได้รับอนุญาต ทั้งขาเข้าและขาออก |

### ➕ Useful shortcuts / คีย์ลัดที่ใช้บ่อย
| Keys | EN | TH |
|---|---|---|
| `Win` | Open Start menu / search | เปิด Start menu / ค้นหา |
| `Win + E` | Open File Explorer | เปิด File Explorer |
| `Win + I` | Open Settings | เปิด Settings |
| `Ctrl + Shift + Esc` | Open Task Manager directly | เปิด Task Manager ตรงๆ |
| `Win + R` | Run box, e.g. `cmd`, `control` | เปิดกล่อง Run เช่นพิมพ์ `cmd`, `control` |

### ➕ Settings vs Control Panel
- **EN:** Microsoft is slowly moving everything into Settings, but admins and attackers still use Control Panel (and tools like `services.msc`, `compmgmt.msc`) because they show more options.
- **TH:** Microsoft กำลังย้ายทุกอย่างไปไว้ใน Settings แต่ admin และผู้โจมตียังใช้ Control Panel (และเครื่องมืออย่าง `services.msc`, `compmgmt.msc`) เพราะเห็นตัวเลือกได้มากกว่า

> 🔐 Security angle / มุม Security
> - **Task Manager — EN:** First place to look if a machine is slow or acting strange: an unknown process using lots of CPU can be malware (e.g. a crypto miner). **TH:** ที่แรกที่ควรดูถ้าเครื่องช้าหรือทำตัวแปลกๆ process แปลกหน้าที่กิน CPU เยอะอาจเป็นมัลแวร์ (เช่น ตัวขุดคริปโต)
> - **Windows Update — EN:** Unpatched Windows is a top target; WannaCry (2017) spread through a bug that already had a patch. **TH:** Windows ที่ไม่อัปเดตคือเป้าหมายอันดับต้น WannaCry (2017) ระบาดผ่านช่องโหว่ที่มีแพตช์ออกมาแล้ว
> - ➕ **Defender & Firewall — EN:** Attackers often try to turn these off right after getting in. In a SOC, an alert for "Defender disabled" or "firewall rule changed" is a red flag. **TH:** ผู้โจมตีมักพยายามปิดสองตัวนี้ทันทีหลังเจาะเข้ามาได้ ในงาน SOC การแจ้งเตือนว่า "Defender ถูกปิด" หรือ "กฎ firewall ถูกแก้" คือสัญญาณอันตราย
> - ➕ **Microsoft Store — EN:** Installing apps from trusted sources reduces the risk of fake installers carrying malware. **TH:** ติดตั้งแอปจากแหล่งที่เชื่อถือได้ ลดความเสี่ยงโดนตัวติดตั้งปลอมที่แฝงมัลแวร์

### ➕ Quick recap / สรุปสั้น
- Navigate: Desktop, Taskbar, Start, Search, File Explorer. / ใช้งาน: Desktop, Taskbar, Start, Search, File Explorer
- Manage: Settings (new), Control Panel (old), Task Manager, Update, Store. / จัดการ: Settings (ใหม่), Control Panel (เก่า), Task Manager, Update, Store
- Protect: Windows Security, Defender Antivirus, Defender Firewall. / ป้องกัน: Windows Security, Defender Antivirus, Defender Firewall

---

## Room 3: Linux CLI Basics

**What the room covers / ห้องนี้สอนอะไร**
- Navigate the Linux filesystem / เดินไปมาในระบบไฟล์ Linux
- Search for files / ค้นหาไฟล์
- Inspect system information / ดูข้อมูลระบบ
- Read important configuration files / อ่านไฟล์ตั้งค่าสำคัญ
- Follow clues and complete missions / ตามเบาะแสทำภารกิจในเครื่อง Linux

> ➕ คำสั่งด้านล่างเป็นคำสั่งมาตรฐานของแต่ละหัวข้อ ถ้าในห้องใช้คำสั่งอื่น ให้เติมหรือแก้ตามนั้น / Standard commands for each topic; add or fix anything the room used differently.

### 1. Navigate / เดินในระบบไฟล์
| Command | EN | TH |
|---|---|---|
| `pwd` | Print the folder you're in | บอกว่าตอนนี้อยู่โฟลเดอร์ไหน |
| `ls -la` | List all files with details | แสดงไฟล์ทั้งหมดพร้อมรายละเอียด |
| `cd DIR` / `cd ..` / `cd ~` / `cd /` | Go into a folder / up / home / root | เข้าโฟลเดอร์ / ถอยขึ้น / กลับ home / ไปราก |

➕ **Filesystem layout / โครงสร้างโฟลเดอร์สำคัญ**
| Path | EN | TH |
|---|---|---|
| `/` | Root: the top of everything | รากของทุกอย่าง |
| `/home` | Users' personal folders | โฟลเดอร์ส่วนตัวของผู้ใช้ |
| `/root` | Home of the root (admin) user | home ของ root (admin) |
| `/etc` | System configuration files | ไฟล์ตั้งค่าระบบ |
| `/var/log` | Log files | ไฟล์ log |
| `/tmp` | Temporary files; anyone can write here | ไฟล์ชั่วคราว ใครก็เขียนได้ |
| `/bin`, `/usr/bin` | Programs/commands | ตัวโปรแกรมและคำสั่ง |

- ➕ **Absolute vs relative path — EN:** `/etc/passwd` starts from root (absolute); `notes/a.txt` starts from where you are (relative). **TH:** `/etc/passwd` เริ่มจากราก (absolute) ส่วน `notes/a.txt` เริ่มจากที่ที่เราอยู่ (relative)

### 2. Search for files / ค้นหาไฟล์
| Command | EN | TH |
|---|---|---|
| `find / -name "flag.txt" 2>/dev/null` | Search the whole system by name; hide "permission denied" errors | ค้นทั้งเครื่องตามชื่อ และซ่อน error ที่ไม่มีสิทธิ์ |
| `find . -type f -size 1033c` | Find files of exactly 1033 bytes (Bandit 5!) | หาไฟล์ขนาด 1033 byte พอดี (ใช้ใน Bandit 5) |
| `find / -user bandit7 -group bandit6` | Find by owner and group (Bandit 6!) | หาตามเจ้าของและกลุ่ม (ใช้ใน Bandit 6) |
| `grep "word" FILE` / `grep -r "word" DIR` | Search text inside a file / a whole folder | ค้นข้อความในไฟล์ / ทั้งโฟลเดอร์ |
| `file FILE` | Tell what type a file is | บอกว่าไฟล์เป็นชนิดอะไร |

- ➕ **`2>/dev/null` — EN:** sends error messages (stream 2) to the bin so only real results show. **TH:** โยนข้อความ error (ช่อง 2) ทิ้ง ให้เหลือแต่ผลลัพธ์จริง

### 3. System information / ข้อมูลระบบ
| Command | EN | TH |
|---|---|---|
| `whoami` / `id` | Your username / your user, group IDs | ชื่อผู้ใช้ / user และ group ที่อยู่ |
| `hostname` | Machine name | ชื่อเครื่อง |
| `uname -a` | Kernel version and architecture | เวอร์ชัน kernel และสถาปัตยกรรม |
| `cat /etc/os-release` | Linux distribution and version | ดิสโทรและเวอร์ชัน |
| `ps aux` | Running processes | process ที่กำลังรัน |
| `df -h` / `free -h` | Disk / RAM usage | การใช้ดิสก์ / RAM |
| `ip a` | Network interfaces and IP addresses | การ์ดเครือข่ายและ IP |

### 4. Important configuration files / ไฟล์ตั้งค่าสำคัญ
| File | EN | TH |
|---|---|---|
| `/etc/passwd` | List of user accounts (readable by everyone; no passwords inside today) | รายชื่อบัญชีผู้ใช้ ทุกคนอ่านได้ (ปัจจุบันไม่มีรหัสผ่านในนี้) |
| `/etc/shadow` | Password hashes; only root can read | hash ของรหัสผ่าน อ่านได้แค่ root |
| `/etc/group` | Groups and their members | กลุ่มและสมาชิก |
| `/etc/hosts` | Local name → IP mappings | จับคู่ชื่อเครื่องกับ IP ในเครื่อง |
| `/etc/hostname` | The machine's name | ชื่อเครื่อง |
| `/etc/crontab` | Scheduled tasks | งานที่ตั้งเวลาให้รันอัตโนมัติ |

➕ **Reading one line of `/etc/passwd` / อ่าน 1 บรรทัด**
```
bandit0:x:11000:11000:bandit level 0:/home/bandit0:/bin/bash
```
`username : x (password is in /etc/shadow) : UID : GID : description : home : shell`
`ชื่อผู้ใช้ : x (รหัสอยู่ใน shadow) : UID : GID : คำอธิบาย : home : shell`
- **EN:** UID `0` = root. **TH:** UID `0` คือ root

> 🔐 Security angle / มุม Security
> - **EN:** After getting a shell, attackers run `whoami`, `id`, `uname -a`, `cat /etc/passwd` first. This is called **enumeration**. **TH:** พอเข้าเครื่องได้ ผู้โจมตีจะรัน `whoami`, `id`, `uname -a`, `cat /etc/passwd` ก่อนเสมอ เรียกว่า **enumeration**
> - **EN:** If you can read `/etc/shadow` or write to `/etc/passwd` or `/etc/crontab` as a normal user, that's a privilege escalation path. **TH:** ถ้าผู้ใช้ธรรมดาอ่าน `/etc/shadow` ได้ หรือเขียน `/etc/passwd`/`/etc/crontab` ได้ นั่นคือช่องทางยกระดับสิทธิ์
> - **EN:** An old kernel shown by `uname -a` may have a public exploit. **TH:** kernel เก่าที่เห็นจาก `uname -a` อาจมี exploit สาธารณะอยู่แล้ว

### ➕ Quick recap / สรุปสั้น
- Move: `pwd`, `ls -la`, `cd`. / เดิน: `pwd`, `ls -la`, `cd`
- Find: `find`, `grep`, `file`. / ค้น: `find`, `grep`, `file`
- Who/what: `whoami`, `id`, `uname -a`, `/etc/os-release`. / ดูระบบ: `whoami`, `id`, `uname -a`
- Configs live in `/etc`. / ไฟล์ตั้งค่าอยู่ใน `/etc`

### Next / ห้องถัดไป
Windows CLI Basics → Operating System Security → Topic Rewind Recap
