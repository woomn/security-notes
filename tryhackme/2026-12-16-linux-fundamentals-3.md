# TryHackMe – Linux Fundamentals Part 3

วันที่ / Date: 16 ธ.ค. 2026
Room ที่ทำ / Room: Linux Fundamentals Part 3 — Task 1–9 (ทำครบ)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ✏️ = แก้หรือขยายจากสรุปเดิมให้ถูกต้อง / corrected or clarified from the original summary
> Related / เกี่ยวข้อง: [Linux Fundamentals Part 1](2026-12-16-linux-fundamentals-1.md) · [Part 2](2026-12-16-linux-fundamentals-2.md) · [Become a Defender (logs)](2026-12-15-become-a-defender.md)

---

## Big idea / ใจความสำคัญ
- **EN:** The last part of the series moves from "using" Linux to **running** it: editing files in the terminal, moving files between machines, controlling processes and services, scheduling jobs, installing software and reading logs.
- **TH:** ตอนสุดท้ายของซีรีส์ ขยับจาก "ใช้งาน" Linux ไปเป็น **"ดูแล"** Linux: แก้ไฟล์ในเทอร์มินัล ย้ายไฟล์ระหว่างเครื่อง ควบคุม process และ service ตั้งเวลางานอัตโนมัติ ติดตั้งโปรแกรม และอ่าน log
- **Task 1–2:** Intro + deploy the machine and log in with `ssh tryhackme@<IP>` / บทนำ และ SSH เข้าเครื่อง Lab

---

## Task 3 – Terminal text editors / โปรแกรมแก้ไขข้อความ
- **EN:** `echo` + `>` works for one line, but it's slow for files with many lines. Use a text editor instead.
- **TH:** `echo` + `>` เหมาะกับบรรทัดเดียว ถ้าไฟล์หลายบรรทัดควรใช้ text editor

### Nano (easy / ใช้ง่าย)
```bash
nano filename
```
| Shortcut | EN | TH |
|---|---|---|
| ➕ `Ctrl + O` | Save (write out) | บันทึก |
| `Ctrl + X` | Exit | ออก |
| ➕ `Ctrl + W` | Search | ค้นหา |
| ➕ `Ctrl + K` / `Ctrl + U` | Cut line / paste | ตัดบรรทัด / วาง |
| ➕ `Ctrl + _` | Go to line number | ไปที่บรรทัด |
| ➕ `Ctrl + C` | Show current line number | ดูเลขบรรทัดปัจจุบัน |
> `^` in nano's menu means `Ctrl` / ในเมนูของ nano เครื่องหมาย `^` คือปุ่ม Ctrl

### VIM (advanced / ขั้นสูง)
- **EN:** Customisable keys, syntax highlighting for code, available on almost every Linux machine even when nano is missing. Cheat sheet: vim.rtorr.com
- **TH:** ปรับปุ่มลัดได้ มี syntax highlighting เวลาเขียนโค้ด และมีแทบทุกเครื่องแม้ไม่มี nano

➕ **Survival kit / สิ่งที่ต้องรู้ไว้ก่อน** — vim has **modes** / vim มี **โหมด**
| Key | EN | TH |
|---|---|---|
| `i` | Insert mode: start typing | เข้าโหมดพิมพ์ |
| `Esc` | Back to normal mode | กลับโหมดปกติ |
| `:w` | Save | บันทึก |
| `:q` | Quit | ออก |
| `:wq` | Save and quit | บันทึกแล้วออก |
| `:q!` | Quit **without** saving | ออก**โดยไม่บันทึก** |
| `/word` | Search | ค้นหา |

---

## Task 4 – General/useful utilities / เครื่องมือถ่ายโอนไฟล์
### `wget` — download over HTTP/HTTPS / ดาวน์โหลดไฟล์
```bash
wget https://example.com/file.txt
wget -O new-name.txt https://example.com/file.txt   # ➕ save under another name / บันทึกด้วยชื่ออื่น
```

### `scp` — Secure Copy over SSH / คัดลอกไฟล์ผ่าน SSH
```bash
scp <source> <destination>
scp important.txt ubuntu@192.168.1.30:/home/ubuntu/transferred.txt   # send: mine → remote / ส่งออก
scp ubuntu@192.168.1.30:/home/ubuntu/documents.txt notes.txt         # pull: remote → mine / ดึงเข้า
scp -r myfolder ubuntu@192.168.1.30:/home/ubuntu/                     # ➕ a whole folder / ทั้งโฟลเดอร์
```
- ➕ **EN:** Easy rule: the side with `user@IP:` is the remote machine. **TH:** จำง่ายๆ ฝั่งที่มี `user@IP:` คือเครื่องปลายทาง

### Serving files with Python / แชร์ไฟล์ด้วย Python
```bash
# Terminal 1 (the machine that has the files) / เครื่องที่มีไฟล์
python3 -m http.server            # serves the current folder on port 8000 / เปิดโฟลเดอร์ปัจจุบันที่พอร์ต 8000
python3 -m http.server 9000       # ➕ pick another port / เปลี่ยนพอร์ต

# Terminal 2 (another machine) / อีกเครื่อง
wget http://<IP>:8000/<filename>
```
- **EN:** The server keeps running and holds the terminal, so use a **second terminal**. Stop it with `Ctrl + C`.
- **TH:** server จะค้างรออยู่ในเทอร์มินัลนั้น ต้องใช้**เทอร์มินัลที่สอง** หยุดด้วย `Ctrl + C`
- ✏️ **EN:** With `wget` you must know the exact file name (no file listing in the terminal). **Updog** is a third-party alternative with a nicer web page and uploads.
- ✏️ **TH:** ตอนใช้ `wget` ต้องรู้ชื่อไฟล์แน่ชัด **Updog** เป็นเครื่องมือภายนอกที่มีหน้าเว็บสวยกว่าและอัปโหลดได้

---

## Task 5 – Processes 101 / กระบวนการ
- **EN:** A **process** is a running program. Each has a **PID** (Process ID), handed out in increasing order: if the last one was 300, the next is 301.
- **TH:** **Process** คือโปรแกรมที่กำลังทำงาน แต่ละตัวมี **PID** (Process ID) เรียงเพิ่มขึ้นเรื่อยๆ เช่น ตัวล่าสุดคือ 300 ตัวถัดไปจะเป็น 301

### Viewing / ดู process
| Command | EN | TH |
|---|---|---|
| `ps` | Processes of the current user in this session | process ของ user ปัจจุบัน |
| `ps aux` | **All** processes, every user and the system | process **ทั้งหมด** ทุก user รวมระบบ |
| `top` | Live, updating view (CPU, RAM); `q` to quit | ดูแบบเรียลไทม์ ออกด้วย `q` |
| ➕ `ps aux \| grep apache` | Find one process by name | หา process จากชื่อ |

### Stopping / หยุด process
```bash
kill <PID>          # default = SIGTERM
kill -9 <PID>       # ➕ SIGKILL (number 9)
```
| Signal | EN | TH |
|---|---|---|
| **SIGTERM** (15) | Ask nicely: let it clean up, then stop | ขอให้หยุดแบบสะอาด ให้เก็บกวาดก่อน |
| **SIGKILL** (9) | Stop now, no clean-up | หยุดทันที ไม่เก็บกวาด |
| **SIGSTOP** | Pause (can be resumed later) | พักไว้ชั่วคราว (สั่งให้ทำต่อได้) |

### How processes start / process เริ่มจากไหน
- **EN:** The OS uses **namespaces** to split resources (CPU, RAM) and isolate processes from each other, which improves security.
- **TH:** ระบบใช้ **namespace** แบ่งทรัพยากรและแยก process ออกจากกัน เพื่อความปลอดภัย
- ✏️ **EN:** The first process at boot is **systemd** (on a real Linux system it has **PID 1**). Most other processes are its children.
- ✏️ **TH:** process แรกตอนบูตคือ **systemd** (บน Linux จริงมี **PID 1**) process อื่นส่วนใหญ่เป็น "ลูก" ของมัน

### Services with `systemctl` / ควบคุม service
```bash
systemctl start apache2     # start now / เริ่มตอนนี้
systemctl stop apache2      # stop now / หยุดตอนนี้
systemctl enable apache2    # start automatically at boot / เริ่มเองทุกครั้งที่บูต
systemctl disable apache2   # don't start at boot / ไม่เริ่มเองตอนบูต
systemctl status apache2    # ➕ is it running? / ดูสถานะ
```
- ➕ **EN:** `start` ≠ `enable`. `start` = now only. `enable` = every boot. Often you want both.
- ➕ **TH:** `start` ไม่เท่ากับ `enable`: start = ตอนนี้เท่านั้น ส่วน enable = ทุกครั้งที่บูต หลายครั้งต้องใช้ทั้งคู่
- ➕ A **daemon** = a background service (names often end in `d`: `sshd`, `systemd`). / daemon คือ service ที่ทำงานเบื้องหลัง

### Background and foreground / เบื้องหลังและเบื้องหน้า
| Action | EN | TH |
|---|---|---|
| `command &` | Start in the background | รันเบื้องหลังตั้งแต่เริ่ม |
| `Ctrl + Z` | Pause and send to background | พักไว้เบื้องหลัง |
| ➕ `jobs` | List background jobs | ดูงานเบื้องหลัง |
| `fg` | Bring back to the foreground | ดึงกลับมาเบื้องหน้า |

---

## Task 6 – Automation with cron / ตั้งเวลางานอัตโนมัติ
- **EN:** The **cron** process starts at boot and runs jobs listed in a **crontab** at the times you set.
- **TH:** process **cron** เริ่มตอนบูต และรันงานที่เขียนไว้ใน **crontab** ตามเวลาที่ตั้ง

✏️ **Format: 5 time fields + the command (6 values) / 5 ช่องเวลา + คำสั่ง**
```
MIN  HOUR  DOM  MON  DOW  CMD
 │    │     │    │    │    └─ command to run / คำสั่ง
 │    │     │    │    └────── day of week 0–6 (0 = Sunday) / วันในสัปดาห์
 │    │     │    └─────────── month 1–12 / เดือน
 │    │     └──────────────── day of month 1–31 / วันที่
 │    └────────────────────── hour 0–23 / ชั่วโมง
 └─────────────────────────── minute 0–59 / นาที
```
```bash
0 */12 * * * cp -R /home/cmnatic/Documents /var/backups/   # every 12 hours / ทุก 12 ชั่วโมง
```
- **EN:** `*` = any value (don't care). `*/12` = every 12.
- **TH:** `*` = ค่าไหนก็ได้ `*/12` = ทุกๆ 12

➕ **More examples / ตัวอย่างเพิ่ม**
| Line | EN | TH |
|---|---|---|
| `30 2 * * *` | Every day at 02:30 | ทุกวันเวลา 02:30 |
| `0 9 * * 1` | Every Monday at 09:00 | ทุกวันจันทร์ 09:00 |
| `@reboot` | Once, at every boot | ทุกครั้งที่บูตเครื่อง |
| `@daily` | Once a day (midnight) | วันละครั้ง (เที่ยงคืน) |

```bash
crontab -e    # edit your crontab (choose nano the first time) / แก้ไข
crontab -l    # ➕ list your crontab / ดูรายการ
```
Helpers / เว็บช่วยสร้าง: crontab-generator.org, crontab.guru

---

## Task 7 – Package management / การจัดการแพ็กเกจ
- **EN:** Software on Ubuntu/Debian comes from **repositories** managed with **`apt`**. The list of repositories is in `/etc/apt/sources.list` and `/etc/apt/sources.list.d/`.
- **TH:** โปรแกรมบน Ubuntu/Debian มาจาก **repository** และจัดการด้วย **`apt`** รายชื่อ repo อยู่ที่ `/etc/apt/sources.list` และ `/etc/apt/sources.list.d/`

| Command | EN | TH |
|---|---|---|
| `apt update` | Refresh the list of available packages | อัปเดตรายชื่อแพ็กเกจ (ยังไม่ได้ติดตั้งอะไร) |
| ➕ `apt upgrade` | Install newer versions of what you have | อัปเกรดโปรแกรมที่มีอยู่ |
| `apt install <name>` | Install | ติดตั้ง |
| `apt remove <name>` | Remove | ถอนการติดตั้ง |
| ➕ `apt search <word>` | Find a package | ค้นหาแพ็กเกจ |
| `add-apt-repository` | Add a repository | เพิ่ม repo |

**Adding a third-party repo / เพิ่ม repo ภายนอก (workflow)**
1. Add the developer's **GPG key** / เพิ่ม GPG key ของผู้พัฒนา
2. Create a `.list` file in `/etc/apt/sources.list.d/` / สร้างไฟล์ .list
3. `apt update`
4. `apt install <name>`
- ➕ **EN:** The **GPG key** proves packages really come from that developer and weren't tampered with.
- ➕ **TH:** **GPG key** ใช้ยืนยันว่าแพ็กเกจมาจากผู้พัฒนาจริงและไม่ถูกแก้ไขระหว่างทาง

---

## Task 8 – Logs / บันทึกระบบ
- **EN:** Logs live mostly in **`/var/log`**. **Log rotation** archives and deletes old logs automatically so the disk doesn't fill up.
- **TH:** log ส่วนใหญ่อยู่ใน **`/var/log`** และมี **log rotation** คอยเก็บและลบ log เก่าอัตโนมัติ กันดิสก์เต็ม

| Service | EN | TH |
|---|---|---|
| **Apache2** | Web server | เว็บเซิร์ฟเวอร์ |
| **fail2ban** | Watches for brute-force attacks and bans IPs | ตรวจจับ brute-force แล้วแบน IP |
| **UFW** | Firewall | ไฟร์วอลล์ |

**Web server logs / log ของเว็บเซิร์ฟเวอร์**
| Log | EN | TH |
|---|---|---|
| **access log** | Who requested what (IP, time, page, status code) | ใครเข้าถึงอะไร |
| **error log** | Errors and problems | ข้อผิดพลาด |

➕ **Useful paths and commands / path และคำสั่งที่ใช้บ่อย**
```bash
/var/log/apache2/access.log     # web requests / คำขอเข้าเว็บ
/var/log/auth.log               # logins, su, sudo, SSH / การล็อกอิน
/var/log/syslog                 # general system messages / ข้อความทั่วไปของระบบ

tail -f /var/log/apache2/access.log     # watch new lines live / ดูแบบสด
grep "404" /var/log/apache2/access.log  # find lines with 404 / หาบรรทัดที่มี 404
journalctl -u ssh                       # logs of one systemd service / log ของ service
```
➕ **Reading one access-log line / อ่าน log 1 บรรทัด**
```
10.9.232.111 - - [16/Dec/2026:14:00:00 +0700] "GET /catsanddogs.jpg HTTP/1.1" 200 1234
└── visitor IP              └── time                 └── what they asked for   └── status
```

---

## Task 9 – Conclusion / สรุปและห้องต่อยอด
- Next rooms / ห้องที่แนะนำต่อ: **Bash Scripting**, **Regular Expressions**

---

## 🔐 Security angle / มุม Security
> - **Red team / ฝั่งโจมตี — EN:** `python3 -m http.server` + `wget` is the classic way to **move tools onto a target** in labs. **Cron** is a common **persistence** trick (a job that reconnects every minute), and a **root cron job running a file you can edit** is a classic privilege-escalation path: check `cat /etc/crontab`.
>   **TH:** `python3 -m http.server` คู่กับ `wget` เป็นวิธีคลาสสิกในการ**ส่งเครื่องมือเข้าเครื่องเป้าหมาย**ในแล็บ ส่วน **cron** ใช้ฝังตัว (persistence) เช่นตั้งงานให้เชื่อมกลับทุกนาที และ **cron ของ root ที่รันไฟล์ที่เราแก้ได้** คือช่องทางยกระดับสิทธิ์ที่พบบ่อย ให้ดูที่ `cat /etc/crontab`
> - **Blue team / ฝั่งป้องกัน — EN:** Review crontabs and `systemctl list-units` for jobs or services you don't recognise. Read `access.log` and `auth.log` during investigations, keep **fail2ban** and **UFW** on, and only add repos with a trusted GPG key. Never kill a suspicious process before saving evidence (`ps aux`, network connections).
>   **TH:** ตรวจ crontab และ `systemctl list-units` หางานหรือ service ที่ไม่รู้จัก ใช้ `access.log` กับ `auth.log` ตอนสืบสวน เปิด **fail2ban** และ **UFW** ไว้ และเพิ่ม repo เฉพาะที่มี GPG key ที่เชื่อถือได้ อย่าเพิ่ง kill process น่าสงสัยก่อนเก็บหลักฐาน

---

## Answers / คำตอบ
- **Task 3–4:** flags from the files (ตอบผ่านแล้ว ✅ ไม่ใส่ flag ตามกฎของ repo)
- **Task 5:** next PID after 300 → **301** · clean kill signal → **SIGTERM** · stop `myservice` → **`systemctl stop myservice`** · start it at boot → **`systemctl enable myservice`** · bring a background process back → **`fg`** · process flag → ไม่ใส่ flag
- **Task 6:** when does the crontab on the VM run → **`@reboot`**
- **Task 8:** visitor IP → **10.9.232.111** · file accessed → **catsanddogs.jpg**
- ถ้าคำถามหรือคำตอบในห้องต่างจากนี้ ให้ยึดตามหน้าเว็บ / If the room differs, go by the room.

## Key takeaway / สรุป
- **nano = easy (`Ctrl+X` exit); vim = powerful (`:wq` save & quit, `:q!` quit without saving)**
- **`wget` download · `scp` copy over SSH · `python3 -m http.server` share a folder**
- **`ps aux` / `top` view · `kill` (SIGTERM) / `kill -9` (SIGKILL) stop · `systemctl start` ≠ `enable`**
- **cron: `MIN HOUR DOM MON DOW CMD`, edit with `crontab -e`**
- **`apt update` then `apt install` · logs in `/var/log`**

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **process** | โพร-เซส | โปรแกรมที่กำลังทำงาน |
| **daemon** | ดี-มอน | service ที่ทำงานเบื้องหลัง |
| **signal** | ซิก-นอล | สัญญาณที่ส่งให้ process |
| **schedule** | สเก็ด-จูล | ตั้งเวลา |
| **repository** | รี-พอ-สิ-ทอ-รี่ | แหล่งเก็บแพ็กเกจ |
| **persistence** | เพอร์-ซิส-เทนซ์ | การฝังตัวให้อยู่ในระบบต่อไป |

## Quick self-check / ทบทวนตัวเอง
1. How do you quit vim without saving? / ออกจาก vim โดยไม่บันทึก → *`:q!`*
2. Pull `report.txt` from 10.0.0.5 (user `bob`) to your machine? / ดึงไฟล์จากเครื่องอื่น → *`scp bob@10.0.0.5:/home/bob/report.txt .`*
3. SIGTERM vs SIGKILL? / ต่างกันยังไง → *TERM lets it clean up; KILL stops at once*
4. Write a cron line for every day at 03:00. / ทุกวัน 03:00 → *`0 3 * * * <command>`*
5. `apt update` vs `apt upgrade`? / ต่างกันยังไง → *update refreshes the list; upgrade installs newer versions*
6. Which log shows who visited a website? / log ไหนบอกใครเข้าเว็บ → *Apache `access.log`*
