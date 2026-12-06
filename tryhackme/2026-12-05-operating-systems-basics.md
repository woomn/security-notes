# TryHackMe – Pre Security › Operating Systems Basics (ต่อ / cont.)

วันที่ / Date: 5 ธ.ค. 2026
Room ที่ทำ / Rooms: Windows CLI Basics

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.

---

## Room 4: Windows CLI Basics

**What the room covers / ห้องนี้สอนอะไร**
- Navigate files and folders without clicking / เดินในไฟล์และโฟลเดอร์โดยไม่ต้องคลิก
- Locate a file when you only know its name / หาไฟล์ทั้งที่รู้แค่ชื่อ ไม่รู้ว่าอยู่ไหน
- Reveal hidden files and folders / ดูไฟล์และโฟลเดอร์ที่ถูกซ่อน
- Read file contents in the terminal / อ่านเนื้อหาไฟล์ใน terminal
- Gather basic system and network information / ดูข้อมูลระบบและเครือข่ายเบื้องต้น

➕ **Terminal ที่ใช้ / The terminal used:** Command Prompt (`cmd`) เปิดด้วย `Win + R` → พิมพ์ `cmd` / Open with `Win + R` → type `cmd`

---

## Part 1: Find a file you can't see / ภารกิจ: หาไฟล์ที่ไม่รู้ว่าอยู่ไหน

Mission / โจทย์: find and read `task_brief.txt` / หาและอ่านไฟล์ `task_brief.txt`

### Step 1: Where am I? / ตอนนี้อยู่ที่ไหน
```cmd
cd
```
- **EN:** `cd` with nothing after it prints the full path of the current folder (usually your user folder, e.g. `C:\Users\<name>`). The same command also changes folders (Step 4).
- **TH:** พิมพ์ `cd` เปล่าๆ จะแสดง path เต็มของโฟลเดอร์ที่อยู่ตอนนี้ (ปกติคือโฟลเดอร์ผู้ใช้ เช่น `C:\Users\<ชื่อ>`) คำสั่งเดียวกันนี้ใช้เปลี่ยนโฟลเดอร์ได้ด้วย (ขั้นที่ 4)
- ➕ Linux = `pwd`

### Step 2: What's around me? / มีอะไรอยู่รอบๆ
```cmd
dir
```
- **EN:** Lists the files and folders in the current folder that are visible by default. In the room it showed 16 directories.
- **TH:** แสดงไฟล์และโฟลเดอร์ที่มองเห็นตามปกติในโฟลเดอร์นี้ ในห้องเจอ 16 โฟลเดอร์
- ➕ Linux = `ls`

### Step 3: Are there hidden files? / มีไฟล์ซ่อนไหม
```cmd
dir /a
```
- **EN:** `/a` = show **all** items, including hidden ones. The room found more than 12 hidden folders. **Hidden ≠ secret**: Windows just doesn't show them by default.
- **TH:** `/a` = แสดง **ทั้งหมด** รวมไฟล์ซ่อน ในห้องเจอโฟลเดอร์ซ่อนมากกว่า 12 อัน **ซ่อน ≠ ความลับ** แค่ Windows ไม่แสดงให้เห็นตามค่าเริ่มต้น
- ➕ Linux = `ls -la` (Bandit level 3!) · Windows marks hidden with a file **attribute**; Linux hides names starting with `.` / Windows ซ่อนด้วยการตั้ง **attribute** ส่วน Linux ซ่อนไฟล์ที่ชื่อขึ้นต้นด้วย `.`

### Step 4: Move around / เดินไปมา
```cmd
cd Documents
cd ..
```
- **EN:** `cd folder_name` goes into a folder; `cd ..` goes up one level. Use `dir` / `dir /a` in each folder to look around.
- **TH:** `cd ชื่อโฟลเดอร์` = เข้าโฟลเดอร์, `cd ..` = ถอยขึ้นหนึ่งชั้น เข้าแต่ละโฟลเดอร์แล้วใช้ `dir` / `dir /a` ดูของข้างใน
- ➕ **EN:** Folder names with spaces need quotes: `cd "My Folder"`. Switch drive by typing just the letter: `D:`. **TH:** ชื่อที่มีช่องว่างต้องใส่ `" "` เช่น `cd "My Folder"` เปลี่ยนไดรฟ์ให้พิมพ์แค่ตัวอักษร เช่น `D:`

### Step 5: Let Windows search / ให้ Windows ค้นให้
```cmd
dir /s task_brief.txt
```
- **EN:** `/s` = search the current folder **and all sub-folders**, and show the full path where the file is. Much faster than guessing.
- **TH:** `/s` = ค้นในโฟลเดอร์นี้ **และทุกโฟลเดอร์ย่อย** แล้วบอก path เต็มของไฟล์ เร็วกว่าเดาไล่ทีละโฟลเดอร์มาก
- ➕ Linux = `find . -name task_brief.txt` (Bandit level 5!)
- ➕ **EN:** To search the whole drive, go to the top first: `cd \` then `dir /s /a task_brief.txt` (`/a` also finds it if it's hidden). Wildcards work too: `dir /s *.txt`.
  **TH:** ถ้าจะค้นทั้งไดรฟ์ ให้ไปบนสุดก่อน `cd \` แล้ว `dir /s /a task_brief.txt` (ใส่ `/a` เผื่อไฟล์ถูกซ่อน) ใช้ wildcard ได้ด้วย เช่น `dir /s *.txt`

### Step 6: Go to that folder / เข้าโฟลเดอร์ที่เจอ
```cmd
cd "<folder_path>"
dir
```
- **EN:** Paste the folder path from Step 5 inside quotes, then `dir` to check the file is there.
- **TH:** เอา path ของโฟลเดอร์จากขั้นที่ 5 มาใส่ใน `" "` แล้ว `dir` เช็กว่ามีไฟล์อยู่จริง

### Step 7: Read the file / อ่านไฟล์
```cmd
type task_brief.txt
```
- **EN:** Prints the file's contents in the terminal.
- **TH:** แสดงเนื้อหาไฟล์ใน terminal
- ➕ Linux = `cat` · **EN:** Long file? `more task_brief.txt` shows one page at a time. **TH:** ไฟล์ยาว ใช้ `more task_brief.txt` ดูทีละหน้า

---

## Part 2: Learn about the machine / ภารกิจ: ดูข้อมูลเครื่อง

| Command | EN | TH | ➕ Linux |
|---|---|---|---|
| `whoami` | Which user account you're logged in as. Different users = different permissions. | ใช้บัญชีไหนอยู่ ผู้ใช้ต่างกัน = สิทธิ์ต่างกัน | `whoami` |
| `hostname` | The computer's name, used to identify machines on a network. | ชื่อเครื่อง ใช้ระบุเครื่องในเครือข่าย | `hostname` |
| `systeminfo` | Lots of OS details. Focus on **OS Name**, **OS Version**, **System Type** (32-bit or 64-bit). | ข้อมูล OS ละเอียดมาก ดูแค่ **OS Name**, **OS Version**, **System Type** (32 หรือ 64 บิต) | `uname -a`, `cat /etc/os-release` |
| `ipconfig` | Network settings. Look for the **IPv4 Address** and **Default Gateway**. | การตั้งค่าเครือข่าย ดู **IPv4 Address** กับ **Default Gateway** | `ip a`, `ip route` |

➕ **Network terms / ศัพท์เครือข่าย**
- **IPv4 Address — EN:** this machine's address on the network, e.g. `192.168.1.25`. **TH:** ที่อยู่ของเครื่องนี้ในเครือข่าย
- **Default Gateway — EN:** the router this machine sends traffic to when the destination is outside its own network (e.g. the internet). **TH:** เราเตอร์ที่เครื่องส่งข้อมูลไปหา เมื่อปลายทางอยู่นอกเครือข่ายตัวเอง (เช่น อินเทอร์เน็ต)
- ➕ `ipconfig /all` **EN:** adds MAC address and DNS servers. **TH:** แสดงเพิ่ม MAC address และ DNS server

➕ `whoami /priv` / `whoami /groups` **EN:** show your privileges and groups. **TH:** ดูสิทธิ์ (privilege) และกลุ่มที่บัญชีนี้อยู่

---

## ➕ Windows ↔ Linux cheat sheet / เทียบคำสั่ง
| Task / งาน | Windows (cmd) | Linux |
|---|---|---|
| Where am I / อยู่ไหน | `cd` | `pwd` |
| List files / ดูไฟล์ | `dir` | `ls` |
| Include hidden / รวมไฟล์ซ่อน | `dir /a` | `ls -la` |
| Change folder / เปลี่ยนโฟลเดอร์ | `cd NAME`, `cd ..` | `cd NAME`, `cd ..` |
| Search by name / ค้นตามชื่อ | `dir /s NAME` | `find . -name NAME` |
| Read a file / อ่านไฟล์ | `type FILE` | `cat FILE` |
| Find text in a file / หาคำในไฟล์ | `findstr WORD FILE` | `grep WORD FILE` |
| Who am I / ใช้บัญชีไหน | `whoami` | `whoami` |
| Machine name / ชื่อเครื่อง | `hostname` | `hostname` |
| OS info / ข้อมูล OS | `systeminfo` | `uname -a` |
| Network / เครือข่าย | `ipconfig` | `ip a` |
| Running processes / process | `tasklist` | `ps aux` |
| Clear screen / ล้างจอ | `cls` | `clear` |
| Help / วิธีใช้คำสั่ง | `dir /?` | `man ls`, `ls --help` |

- ➕ **EN:** Windows paths use `\` and drive letters (`C:\Users\...`); Linux uses `/` from root. Windows commands are not case-sensitive; Linux commands are. **TH:** Windows ใช้ `\` และอักษรไดรฟ์ (`C:\Users\...`) Linux ใช้ `/` เริ่มจากราก คำสั่ง Windows ไม่สนตัวพิมพ์เล็กใหญ่ แต่ Linux สน

---

> 🔐 Security angle / มุม Security
> - **EN:** `whoami`, `hostname`, `systeminfo`, `ipconfig` are exactly what a pentester runs first after landing on a Windows machine (**enumeration**): who am I, which machine, which Windows version, which network.
>   **TH:** 4 คำสั่งนี้คือสิ่งแรกที่ pentester รันเมื่อเข้าเครื่อง Windows ได้ (**enumeration**): ฉันเป็นใคร, เครื่องไหน, Windows เวอร์ชันอะไร, อยู่เครือข่ายไหน
> - ➕ **EN:** `systeminfo` also lists installed patches (Hotfixes). Missing patches = possible known exploits. **TH:** `systeminfo` แสดงแพตช์ที่ติดตั้ง (Hotfix) ด้วย ถ้าขาดแพตช์ = อาจมีช่องโหว่ที่รู้จักแล้ว
> - ➕ **EN:** `dir /s /a` is how attackers hunt for loot like `passwords.txt`, `*.config` or backups. In a SOC, analysts use the same commands to find what an attacker left behind.
>   **TH:** `dir /s /a` คือวิธีที่ผู้โจมตีใช้หาของ เช่น `passwords.txt`, `*.config` หรือไฟล์ backup ส่วนฝั่ง SOC ก็ใช้คำสั่งเดียวกันหาสิ่งที่ผู้โจมตีทิ้งไว้
> - **EN:** The command line is faster, more precise, works when there's no GUI (remote shells), and is easy to automate. **TH:** command line เร็วกว่า แม่นกว่า ใช้ได้แม้ไม่มี GUI (เช่นตอนได้ shell จากระยะไกล) และเขียนให้ทำงานอัตโนมัติได้ง่าย

### ➕ Quick recap / สรุปสั้น
- Navigate: `cd`, `dir`, `dir /a`, `cd ..`. / เดิน: `cd`, `dir`, `dir /a`, `cd ..`
- Find + read: `dir /s NAME` → `cd "path"` → `type FILE`. / หาแล้วอ่าน: `dir /s` → `cd` → `type`
- Machine info: `whoami`, `hostname`, `systeminfo`, `ipconfig`. / ข้อมูลเครื่อง: `whoami`, `hostname`, `systeminfo`, `ipconfig`
- Almost every Windows command has a Linux twin. / เกือบทุกคำสั่ง Windows มีคู่ใน Linux

### Next / ห้องถัดไป
Operating System Security → Topic Rewind Recap
