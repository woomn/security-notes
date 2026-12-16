# TryHackMe – Linux Fundamentals Part 2

วันที่ / Date: 16 ธ.ค. 2026
Room ที่ทำ / Room: Linux Fundamentals Part 2 — Task 1–7 (ทำครบ 100%)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ✏️ = แก้จากสรุปเดิมให้ถูกต้อง / corrected from the original summary
> Related / เกี่ยวข้อง: [Linux Fundamentals Part 1](2026-12-16-linux-fundamentals-1.md) · [Operating System Security](2026-12-06-operating-system-security.md) · [Search Skills (man pages)](2026-12-16-search-skills.md)

---

## Big idea / ใจความสำคัญ
- **EN:** Part 2 builds on Part 1 with four skills: logging in remotely with **SSH**, extending commands with **flags**, **managing files**, and understanding **users, groups and permissions**.
- **TH:** Part 2 ต่อยอดจาก Part 1 ด้วย 4 ทักษะ: เข้าเครื่องระยะไกลด้วย **SSH**, ขยายความสามารถคำสั่งด้วย **flag**, **จัดการไฟล์** และเข้าใจ **user, group และสิทธิ์ (permission)**

---

## Task 3 – Accessing Linux remotely (SSH) / เข้าเครื่องระยะไกล
- ✏️ **EN:** **SSH = Secure Shell**. It lets you control another machine over the network, and everything sent is **encrypted**.
- ✏️ **TH:** **SSH ย่อมาจาก Secure Shell** ใช้ควบคุมเครื่องอื่นผ่านเครือข่าย ข้อมูลที่รับส่ง**ถูกเข้ารหัส**ทั้งหมด

```bash
ssh <username>@<IP>
ssh tryhackme@10.8.133.23
```
- **EN:** After you log in, **every command runs on the remote machine**, not on yours.
- **TH:** พอเข้าไปแล้ว **ทุกคำสั่งรันบนเครื่องปลายทาง** ไม่ใช่เครื่องเรา
- **EN:** When you type the password, **nothing appears**, not even `*`. Type it and press Enter.
- **TH:** ตอนพิมพ์รหัสผ่าน **จะไม่เห็นอะไรขึ้นเลย** แม้แต่ `*` พิมพ์ให้ครบแล้วกด Enter
- ➕ **EN:** The first time you connect, SSH asks *"Are you sure you want to continue connecting?"* — type `yes`. It saves the server's fingerprint so it can warn you if the server changes later. SSH uses **port 22** by default.
- ➕ **TH:** ครั้งแรกที่เชื่อมต่อ SSH จะถามว่า *"Are you sure you want to continue connecting?"* ให้พิมพ์ `yes` เครื่องจะจำ fingerprint ของเซิร์ฟเวอร์ไว้ เพื่อเตือนถ้าเซิร์ฟเวอร์เปลี่ยนไป SSH ใช้**พอร์ต 22** เป็นค่าเริ่มต้น
- ➕ `exit` → log out and return to your own machine / ออกจากเครื่องปลายทาง

---

## Task 4 – Introduction to flags and switches / การใช้ flag
- **EN:** Most commands take extra options called **flags** (or switches), written with `-`.
- **TH:** คำสั่งส่วนใหญ่รับตัวเลือกเพิ่มที่เรียกว่า **flag** (หรือ switch) ขึ้นต้นด้วย `-`

```bash
ls          # normal list, hides files starting with "." / ไม่แสดงไฟล์ซ่อน
ls -a       # all, including hidden files / แสดงไฟล์ซ่อนด้วย
ls -l       # long format: permissions, owner, size, date / แสดงแบบละเอียด
ls -lh      # sizes in human-readable form (K, M, G) / ขนาดไฟล์อ่านง่าย
ls -la      # flags can be combined / รวม flag ได้
```
➕ **Short vs long flags / flag แบบสั้นกับแบบยาว:** `-a` = `--all`. Single dash + one letter, or double dash + a word. / ขีดเดียวตามด้วยตัวอักษร หรือขีดคู่ตามด้วยคำเต็ม

**Finding the flags / ดูว่ามี flag อะไรบ้าง**
```bash
ls --help   # quick help / ดูแบบสั้น
man ls      # full manual / ดูคู่มือเต็ม
```
- ✏️ **EN:** To leave a man page press **`q`** (Ctrl+C does not close it). Use the arrow keys to scroll.
- ✏️ **TH:** ออกจากหน้า man ให้กด **`q`** (Ctrl+C ไม่ได้ปิดหน้า man) ใช้ลูกศรขึ้น/ลงเพื่อเลื่อน

---

## Task 5 – Filesystem interaction / การจัดการไฟล์
| Command | Full name | EN | TH |
|---|---|---|---|
| `touch` | touch | Create an empty file | สร้างไฟล์เปล่า |
| `mkdir` | make directory | Create a folder | สร้างโฟลเดอร์ |
| `cp` | copy | Copy a file/folder | คัดลอก |
| `mv` | move | Move **or rename** | ย้าย **หรือเปลี่ยนชื่อ** |
| `rm` | remove | Delete | ลบ |
| ➕ `file` | file | Tell what type a file is | บอกว่าไฟล์เป็นชนิดอะไร |

```bash
touch recipe                 # empty file / ไฟล์เปล่า (ใส่เนื้อหาด้วย echo "..." > recipe)
mkdir mydirectory            # new folder / โฟลเดอร์ใหม่
mkdir -p Documents/Homework/Assignment1   # nested folders in one go / สร้างซ้อนหลายชั้น
cp recipe recipe2            # copy → now 2 files / ได้ 2 ไฟล์
mv recipe recipe2            # rename → still 1 file / เปลี่ยนชื่อ เหลือไฟล์เดียว
mv myfile myfolder           # move into a folder / ย้ายเข้าโฟลเดอร์
rm recipe                    # delete a file / ลบไฟล์
rm -R mydirectory            # delete a folder and everything inside / ลบโฟลเดอร์และของข้างใน
file unknown1                # e.g. "ASCII text" / ดูชนิดไฟล์
```
- ✏️ **EN:** `mkdir` creates nested folders in one command **only with `-p`**. Without it, `mkdir Documents/Homework/Assignment1` fails if `Documents/Homework` doesn't exist yet.
- ✏️ **TH:** `mkdir` สร้างโฟลเดอร์ซ้อนหลายชั้นในคำสั่งเดียวได้ **ต้องใส่ `-p`** ถ้าไม่ใส่และยังไม่มี `Documents/Homework` คำสั่งจะ error
- **EN:** `rm` on a folder needs **`-R` (recursive)**: delete the folder and everything inside it.
- **TH:** ลบโฟลเดอร์ด้วย `rm` ต้องใส่ **`-R` (recursive)** คือลบโฟลเดอร์และทุกอย่างข้างใน
- ➕ ⚠️ **EN:** Linux has **no recycle bin** for `rm`. What you delete is gone. **TH:** `rm` **ไม่มีถังขยะ** ลบแล้วหายเลย ระวังเป็นพิเศษกับ `rm -R`
- **EN:** You can use full paths: `cp note directory1/directory2/note`. **TH:** ระบุ path เต็มได้

| `cp` vs `mv` | After / หลังทำ |
|---|---|
| `cp recipe recipe2` | `recipe` + `recipe2` (2 files / 2 ไฟล์) |
| `mv recipe recipe2` | `recipe2` only (1 file / ไฟล์เดียว) |

---

## Task 6 – Permissions 101 / สิทธิ์ ผู้ใช้ และกลุ่ม
- **EN:** Every file has an **owner** (a user) and a **group**. Permissions are set separately for the owner, the group, and everyone else.
- **TH:** ทุกไฟล์มี **เจ้าของ (owner)** และ **กลุ่ม (group)** และกำหนดสิทธิ์แยกกันสำหรับเจ้าของ กลุ่ม และคนอื่นทั้งหมด

➕ **Reading `ls -l` / อ่านผลของ ls -l**
```
-rw-r--r--  1  user2  user2  14  Dec 16 12:00  important
│└┬┘└┬┘└┬┘     └─┬─┘  └─┬─┘
│ │  │  │        │      └── group / กลุ่ม
│ │  │  │        └───────── owner / เจ้าของ
│ │  │  └── others: r-- / คนอื่น: อ่านได้อย่างเดียว
│ │  └───── group:  r-- / กลุ่ม: อ่านได้อย่างเดียว
│ └──────── owner:  rw- / เจ้าของ: อ่านและเขียนได้
└────────── type: - = file, d = directory / ชนิด: ไฟล์ หรือโฟลเดอร์
```
| Letter | EN | TH |
|---|---|---|
| `r` | read | อ่าน |
| `w` | write | เขียน/แก้ไข |
| `x` | execute (run a file / enter a folder) | รันไฟล์ / เข้าโฟลเดอร์ |
| `-` | no permission | ไม่มีสิทธิ์ |

**Room example / ตัวอย่างในห้อง**
- IT Staff → full access / สิทธิ์เต็ม
- Teacher → can manage Students, not IT Staff / จัดการนักเรียนได้ แต่แตะ IT Staff ไม่ได้
- Student → normal account, can't touch others / บัญชีธรรมดา แตะคนอื่นไม่ได้

**Switching users / สลับ user**
```bash
su user2        # switch to user2 (asks for user2's password) / สลับเป็น user2
su -l user2     # -l = full login: user2's home folder and environment / เหมือนล็อกอินใหม่
cat important   # now we can read the file only user2 can read / อ่านไฟล์ที่เฉพาะ user2 อ่านได้
exit            # go back to the previous user / กลับไปเป็น user เดิม
```
➕ **`su` vs `sudo`**
| | EN | TH |
|---|---|---|
| `su user2` | Become another user. Needs **that user's** password. | สลับเป็น user อื่น ใช้**รหัสของ user นั้น** |
| `sudo command` | Run **one command** as root. Needs **your own** password, and you must be allowed in sudoers. | รัน**คำสั่งเดียว**ด้วยสิทธิ์ root ใช้**รหัสของตัวเอง** และต้องได้รับอนุญาตใน sudoers |

➕ **Changing permissions (comes later) / เปลี่ยนสิทธิ์**
```bash
chmod u+x script.sh   # give the owner execute permission / ให้เจ้าของรันไฟล์ได้
chmod 644 file        # rw-r--r--  (r=4, w=2, x=1)
```

---

## Task 7 – Common directories / โฟลเดอร์สำคัญในระบบ
| Directory | EN | TH |
|---|---|---|
| **`/etc`** | System and program **configuration** files, e.g. `/etc/passwd` (user list), `/etc/shadow` (password hashes), `/etc/sudoers` (who can use sudo) | ไฟล์**ตั้งค่า**ของระบบและโปรแกรม |
| **`/var`** | Data that changes often (**var**iable): **logs in `/var/log`**, backups, web files | ข้อมูลที่เปลี่ยนบ่อย เช่น **log ใน `/var/log`** |
| **`/root`** | Home folder of the **root** user — **not `/home/root`** | โฮมของ **root** — **ไม่ใช่ `/home/root`** |
| **`/tmp`** | **Temporary** files, cleared on reboot (like RAM). **Anyone can write here.** | ไฟล์**ชั่วคราว** ถูกล้างเมื่อรีบูต (คล้าย RAM) **ใครก็เขียนได้** |
| ➕ `/home` | Home folders of normal users (`/home/tryhackme`) | โฮมของผู้ใช้ทั่วไป |
| ➕ `/bin`, `/usr/bin` | Programs/commands (`ls`, `cp`…) | โปรแกรมและคำสั่งต่างๆ |

---

## 🔐 Security angle / มุม Security
> - **Red team / ฝั่งโจมตี — EN:** After getting in, check `ls -la` for **hidden files** (`.bash_history`, `.ssh/`), read `/etc/passwd` for users, try `sudo -l` to see what you can run as root, and use `/tmp` to drop tools because any user can write there. Weak SSH passwords are a common way in.
>   **TH:** หลังเข้าเครื่องได้ ให้ดู**ไฟล์ซ่อน**ด้วย `ls -la` (เช่น `.bash_history`, `.ssh/`) อ่าน `/etc/passwd` เพื่อดูรายชื่อ user ลอง `sudo -l` ดูว่ารันอะไรเป็น root ได้บ้าง และใช้ `/tmp` วางเครื่องมือเพราะใครก็เขียนได้ ส่วนรหัส SSH ที่อ่อนแอเป็นช่องทางเข้าที่พบบ่อย
> - **Blue team / ฝั่งป้องกัน — EN:** Use **SSH keys** instead of passwords and disable root login over SSH. Keep `/etc/shadow` readable by root only. Watch `/var/log/auth.log` for failed SSH logins and `su`/`sudo` use, and treat unknown programs in `/tmp` as suspicious.
>   **TH:** ใช้ **SSH key** แทนรหัสผ่าน และปิดการล็อกอิน root ผ่าน SSH ให้ `/etc/shadow` อ่านได้เฉพาะ root เฝ้าดู `/var/log/auth.log` เพื่อจับการล็อกอิน SSH ที่ล้มเหลวและการใช้ `su`/`sudo` และถือว่าโปรแกรมแปลกๆ ใน `/tmp` น่าสงสัย

---

## Answers / คำตอบ
- **Task 4:** scroll down a man page → **down** arrow key · human-readable flag → **`-h`**
- **Task 5:** create `newnote` → **`touch newnote`** · type of `unknown1` → **ASCII text** · move `myfile` into `myfolder` → **`mv myfile myfolder`** · contents of the file → flag (ตอบผ่านแล้ว ✅ ไม่ใส่ flag ตามกฎของ repo)
- **Task 6:** owner of `important` → **user2** · switch to user2 → **`su user2`** · contents of `important` → flag (ตอบผ่านแล้ว ✅ ไม่ใส่ flag)
- **Task 7:** logs → **`/var/log`** · works like RAM → **`/tmp`** · root's home → **`/root`**
- ถ้าคำถามในห้องต่างจากนี้ ให้ยึดตามหน้าเว็บ / If the room's questions differ, go by the room.

## Key takeaway / สรุป
- **`ssh user@IP` → commands now run on the remote machine** / คำสั่งรันบนเครื่องปลายทาง
- **Flags change what a command does; `--help` and `man` list them** / ดู flag ด้วย --help หรือ man
- **`cp` = 2 files, `mv` = 1 file (move or rename); `rm -R` for folders, no undo** / ลบแล้วกู้ไม่ได้
- **`ls -l` → `rwx` for owner / group / others** / อ่านสิทธิ์ 3 ชุด
- **`/etc` config · `/var/log` logs · `/root` root's home · `/tmp` temporary** / โฟลเดอร์สำคัญ

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **remote** | รี-โมท | ระยะไกล/เครื่องปลายทาง |
| **argument / flag** | อาร์-กิว-เมนท์ / แฟล็ก | ค่าหรือตัวเลือกที่ใส่เพิ่มให้คำสั่ง |
| **recursive** | รี-เคอร์-ซีฟ | ทำซ้ำลงไปทุกชั้น |
| **directory** | ได-เร็ก-ทอ-รี่ | โฟลเดอร์ |
| **configuration** | คอน-ฟิก-กิว-เร-ชั่น | การตั้งค่า |
| **execute** | เอ็ก-ซิ-คิวท์ | รัน/สั่งให้ทำงาน |

## Quick self-check / ทบทวนตัวเอง
1. What does SSH stand for, and which port does it use? / SSH ย่อมาจาก และใช้พอร์ตอะไร → *Secure Shell, port 22*
2. Which flag shows hidden files? / flag ไหนแสดงไฟล์ซ่อน → *`-a`*
3. `cp a b` vs `mv a b`: how many files are left? / เหลือกี่ไฟล์ → *cp: 2, mv: 1*
4. In `-rwxr-x---`, can the group write? / กลุ่มเขียนได้ไหม → *No (group = r-x)*
5. Where is root's home folder? / โฮมของ root อยู่ไหน → *`/root`*
6. Where do you look for SSH login attempts? / ดูการล็อกอิน SSH ที่ไหน → *`/var/log/auth.log`*
