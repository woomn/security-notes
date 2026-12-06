# TryHackMe – Pre Security › Computer Fundamentals

วันที่ / Date: 2 ธ.ค. 2026
Room ที่ทำ / Room: Virtualisation Basics

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps

---

## Room 4: Virtualisation Basics

### Virtualisation
- **EN:** Splitting one physical machine's resources (CPU, RAM, disk) into several isolated virtual machines, each running its own OS.
- **TH:** การแบ่งทรัพยากรของเครื่องจริง (CPU, RAM, disk) ออกเป็นเครื่องเสมือนหลายเครื่องที่แยกขาดจากกัน แต่ละเครื่องรัน OS ของตัวเองได้

### ➕ Host vs Guest
- **Host — EN:** The real computer (and its OS) running the hypervisor, e.g. your MacBook. **TH:** เครื่องจริงที่รัน hypervisor เช่น MacBook ของเรา
- **Guest — EN:** The OS running inside a VM, e.g. Kali Linux. **TH:** OS ที่รันอยู่ใน VM เช่น Kali Linux

### Hypervisor
- **EN:** Software that creates and runs VMs, gives each one a share of resources, and keeps them isolated.
- **TH:** ซอฟต์แวร์ที่สร้างและรัน VM แบ่งทรัพยากรให้แต่ละ VM และกั้นไม่ให้ VM ยุ่งกัน

| | Type 1 (bare-metal) | Type 2 (hosted) |
|---|---|---|
| Runs on / รันบน | Hardware directly / ฮาร์ดแวร์ตรงๆ | An existing OS / OS ที่มีอยู่แล้ว |
| Speed / ความเร็ว | Faster / เร็วกว่า | Slower (extra OS layer) / ช้ากว่า เพราะมี OS คั่น |
| Used for / ใช้กับ | Servers, cloud / server, cloud | Personal labs, testing / home lab, ทดสอบ |
| Example / ตัวอย่าง | VMware ESXi, Hyper-V | VirtualBox, UTM, VMware Workstation |

### Virtual Machine (VM)
- **EN:** A virtual computer with its own virtual hardware and a full OS. VirtualBox = the hypervisor; Kali inside it = the VM.
- **TH:** คอมพิวเตอร์เสมือนที่ hypervisor สร้างขึ้น มี CPU/RAM/disk เสมือนและ OS เต็มตัว (VM ไม่ใช่โปรแกรม โปรแกรมคือ hypervisor)

### ➕ Snapshot
- **EN:** A saved state of a VM at one moment. If something breaks, roll back to it in seconds.
- **TH:** การบันทึกสถานะของ VM ณ เวลาหนึ่ง ถ้าพังก็ย้อนกลับได้ในไม่กี่วินาที
- **EN:** Take one before installing tools, running exploits or opening malware samples.
  **TH:** กดก่อนลงเครื่องมือ, รัน exploit หรือเปิดไฟล์มัลแวร์ทุกครั้ง

### Container
- **EN:** Packages an app with its dependencies and **shares the host's kernel**. Lighter and faster to start than a VM, e.g. Docker. Runs on any machine with a container runtime.
- **TH:** แพ็กแอปกับ library ที่ต้องใช้ไว้ด้วยกัน และ **ใช้ kernel ร่วมกับเครื่องจริง** เลยเบาและเปิดเร็วกว่า VM เช่น Docker รันได้ทุกเครื่องที่มี container runtime
- ➕ **Kernel — EN:** The core of the OS that controls hardware. **TH:** แกนกลางของ OS ที่คุมฮาร์ดแวร์

### VM vs Container
| | VM | Container |
|---|---|---|
| OS | Full OS per VM / OS เต็มตัวต่อ VM | Shares host kernel / ใช้ kernel ร่วม |
| Size & start / ขนาดและการเปิด | Heavy (GBs), minutes / หนัก เปิดเป็นนาที | Light (MBs), seconds / เบา เปิดเป็นวินาที |
| Isolation / การแยก | Strong / แยกขาดดี | Weaker / แยกได้น้อยกว่า |
| Good for / เหมาะกับ | Running a different OS, labs / รัน OS อื่น, home lab | Deploying apps / deploy แอป |

> 🔐 Security angle / มุม Security
> - **Home lab — EN:** Run attack and target machines in VMs so they stay isolated from your real computer; use a **host-only** network so they can't reach the internet or your home network, and snapshots to roll back.
>   **TH:** รันเครื่องโจมตีและเครื่องเป้าหมายใน VM ให้แยกจากเครื่องจริง ตั้ง network แบบ **host-only** ไม่ให้ออกเน็ตหรือเข้าวงแลนบ้าน และใช้ snapshot ย้อนกลับ
> - **Container escape — EN:** Weaker isolation means a compromised container can sometimes break out and reach the host.
>   **TH:** container แยกได้น้อยกว่า ถ้าโดนเจาะแล้วหลุดออกมา (container escape) อาจเข้าถึงเครื่องจริงได้
> - ➕ **VM escape — EN:** Rare but possible: a bug in the hypervisor lets code inside a VM affect the host. Keep the hypervisor updated.
>   **TH:** เกิดน้อยแต่เป็นไปได้ ถ้า hypervisor มีช่องโหว่ โค้ดใน VM อาจหลุดไปกระทบ host ได้ ควรอัปเดต hypervisor เสมอ
