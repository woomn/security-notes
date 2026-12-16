# TryHackMe – Linux Fundamentals Part 1

วันที่ / Date: 16 ธ.ค. 2026
Room ที่ทำ / Room: Linux Fundamentals Part 1 — Task 2: Talking to Linux

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [Operating Systems Basics (Linux CLI)](2026-12-04-operating-systems-basics.md) · [Operating System Security](2026-12-06-operating-system-security.md) · [Search Skills (man pages)](2026-12-16-search-skills.md)

---

## Big idea / ใจความสำคัญ
- **EN:** Linux runs most servers and most machines you will meet in cybersecurity. You "talk" to it through the **terminal**: you type a **command**, it runs, and it prints **output** back.
- **TH:** Linux อยู่บนเซิร์ฟเวอร์ส่วนใหญ่และเครื่องที่จะเจอในงาน Cyber Security เราคุยกับมันผ่าน **terminal**: พิมพ์ **คำสั่ง (command)** → เครื่องทำงาน → แสดง **ผลลัพธ์ (output)** กลับมา

➕ **Terminal vs Shell**
| Term | EN | TH |
|---|---|---|
| **Terminal** | The window where you type. | หน้าต่างที่ใช้พิมพ์คำสั่ง |
| **Shell** | The program that reads and runs your commands (most often **bash**). | โปรแกรมที่อ่านและรันคำสั่ง (ส่วนใหญ่คือ **bash**) |
| **Command** | An instruction you type. | คำสั่งที่พิมพ์ |
| **Output** | What the command prints back. | ผลลัพธ์ที่แสดงออกมา |

➕ **Reading the prompt / อ่านบรรทัดรอคำสั่ง**
```
tryhackme@linux1:~$
   │         │    │ └─ $ = normal user / ผู้ใช้ทั่วไป   (# = root / ผู้ดูแลระบบสูงสุด)
   │         │    └─── ~ = current folder (home) / โฟลเดอร์ปัจจุบัน (โฮม)
   │         └──────── hostname / ชื่อเครื่อง
   └────────────────── username / ชื่อผู้ใช้
```

---

## Command 1: `whoami` / ฉันคือใคร
```bash
$ whoami
tryhackme
```
- **EN:** Shows **which user you are logged in as**. In security work you often switch users, and **each user's permissions decide what you can and cannot do** on the machine.
- **TH:** บอกว่าตอนนี้เรา**ล็อกอินเป็น user คนไหน** ในงาน Security เรามักต้องสลับ user ไปมา และ**สิทธิ์ (permission) ของแต่ละ user กำหนดว่าทำอะไรได้หรือไม่ได้**บนเครื่องนั้น

➕ **Go further / ดูข้อมูลเพิ่ม**
```bash
id          # user ID, group ID and all groups / แสดง uid, gid และกลุ่มทั้งหมด
hostname    # machine name / ชื่อเครื่อง
```
- **EN:** If `id` shows the group **sudo** (or `uid=0`, which is root), the user has admin power.
- **TH:** ถ้า `id` แสดงกลุ่ม **sudo** (หรือ `uid=0` คือ root) แปลว่า user นี้มีสิทธิ์ระดับผู้ดูแลระบบ

---

## Command 2: `echo` / แสดงข้อความ
```bash
$ echo TryHackMe
TryHackMe
$ echo "Hello World"
Hello World
```
- **EN:** Prints the text you give it. Use **quotes** when the text has spaces.
- **TH:** แสดงข้อความที่เราระบุออกทางหน้าจอ ถ้ามีหลายคำ (มีช่องว่าง) ให้ใส่**เครื่องหมายคำพูด**ครอบ
- **EN:** It looks simple, but it is the base for **sending and saving data** in Linux (e.g. redirecting output into a file in later tasks).
- **TH:** ดูง่าย แต่เป็นพื้นฐานของ**การส่งและเก็บข้อมูล**ใน Linux (เช่น redirect ผลลัพธ์ไปเก็บในไฟล์ ใน Task ถัดไป)

➕ **Single vs double quotes / เครื่องหมายคำพูดเดี่ยวกับคู่**
```bash
$ echo "I am $USER"     # double quotes: variables are filled in / แทนค่าตัวแปร
I am tryhackme
$ echo 'I am $USER'     # single quotes: printed exactly as typed / แสดงตามที่พิมพ์ทุกตัว
I am $USER
```

➕ **Preview of what's coming / ตัวอย่างสิ่งที่จะได้ใช้ต่อ**
```bash
echo "hello" > note.txt     # write to a file (overwrites) / เขียนลงไฟล์ (ทับของเดิม)
echo "world" >> note.txt    # append to the end / ต่อท้ายไฟล์
cat note.txt                # show the file / แสดงเนื้อหาไฟล์
```

---

## ➕ Terminal shortcuts / ปุ่มลัดที่ช่วยประหยัดเวลา
| Key | EN | TH |
|---|---|---|
| `↑` / `↓` | Previous / next command from history | เลื่อนดูคำสั่งที่เคยพิมพ์ |
| `Tab` | Auto-complete commands and file names | เติมชื่อคำสั่งหรือไฟล์อัตโนมัติ |
| `Ctrl + C` | Stop the running command | หยุดคำสั่งที่กำลังทำงาน |
| `Ctrl + L` or `clear` | Clear the screen | ล้างหน้าจอ |
| `history` | List past commands | แสดงคำสั่งที่เคยพิมพ์ทั้งหมด |

---

## 🔐 Security angle / มุม Security
> - **Red team / ฝั่งโจมตี — EN:** `whoami` and `id` are usually the **first commands after getting a shell** on a target: they tell you how much access you have and whether you need privilege escalation. In CTFs, `echo` is also used to write test files or simple payloads.
>   **TH:** `whoami` กับ `id` มักเป็น**คำสั่งแรกหลังเข้าเครื่องเป้าหมายได้** เพื่อดูว่าได้สิทธิ์แค่ไหน และต้องยกระดับสิทธิ์ (privilege escalation) ต่อไหม ใน CTF ยังใช้ `echo` เขียนไฟล์ทดสอบหรือ payload ง่ายๆ ด้วย
> - **Blue team / ฝั่งป้องกัน — EN:** Commands like `whoami` and `id` run by a **web server account** (e.g. `www-data`) are a classic sign that an attacker got in through a web app. Watch for them in logs. Also remember `history` can reveal passwords typed by mistake (see [Operating System Security](2026-12-06-operating-system-security.md)).
>   **TH:** ถ้าเห็นคำสั่ง `whoami` หรือ `id` ถูกรันโดย**บัญชีของเว็บเซิร์ฟเวอร์** (เช่น `www-data`) เป็นสัญญาณคลาสสิกว่าคนร้ายเข้ามาทางเว็บแอป ควรเฝ้าดูใน log และระวังว่า `history` อาจเก็บรหัสผ่านที่เผลอพิมพ์ไว้

---

## Answers / คำตอบ
1. What command would we use to find out who we are on the system? / คำสั่งดูว่าเราคือใคร → **`whoami`**
2. What command would we use to output some text? / คำสั่งแสดงข้อความ → **`echo`**

## Key takeaway / สรุป
- **Terminal = where you type; shell (bash) = what runs it** / terminal คือที่พิมพ์ shell คือตัวรันคำสั่ง
- **`whoami` → who am I; permissions depend on the user** / สิทธิ์ขึ้นกับว่าเป็น user ไหน
- **`echo` → print text; quotes for spaces** / มีช่องว่างต้องใส่เครื่องหมายคำพูด
- **`$` = normal user, `#` = root** / ดูสิทธิ์จากท้าย prompt

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **terminal** | เทอร์-มิ-นอล | หน้าต่างพิมพ์คำสั่ง |
| **prompt** | พรอมท์ | บรรทัดที่รอให้พิมพ์คำสั่ง |
| **output** | เอาท์-พุท | ผลลัพธ์ |
| **permission** | เพอร์-มิช-ชั่น | สิทธิ์ |
| **privilege escalation** | พริ-วิ-เลจ เอส-คะ-เล-ชั่น | การยกระดับสิทธิ์ |
| **redirect** | รี-ได-เร็กท์ | เปลี่ยนทิศทาง (ส่งผลลัพธ์ไปที่อื่น) |

## Quick self-check / ทบทวนตัวเอง
1. What's the difference between the terminal and the shell? / ต่างกันยังไง → *Terminal = window, shell = program that runs commands*
2. The prompt ends with `#`. What does that mean? / ท้าย prompt เป็น `#` หมายถึง → *You are root*
3. What prints `I am $USER` exactly as typed? / แบบไหนแสดงตามที่พิมพ์ → *Single quotes: `echo 'I am $USER'`*
4. Which command shows your groups? / ดูกลุ่มของตัวเอง → *`id`*
5. Why run `whoami` first after getting a shell? / ทำไมรัน whoami ก่อน → *To know your access level and if you need privilege escalation*
