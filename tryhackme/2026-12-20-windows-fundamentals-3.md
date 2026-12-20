# TryHackMe – Windows Fundamentals Part 3

วันที่ / Date: 20 ธ.ค. 2026
Room ที่ทำ / Room: Windows Fundamentals 3 (Task 1–10)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [Windows Fundamentals Part 2](2026-12-20-windows-fundamentals-2.md) · [Windows Fundamentals Part 1](2026-12-17-windows-fundamentals-1.md) · [Extending Your Network (firewalls)](2026-12-09-extending-your-network.md) · [Operating System Security](2026-12-06-operating-system-security.md)

---

## Big idea / ใจความสำคัญ
- **EN:** Windows ships with many **built-in security tools**: Windows Update, Windows Security (Defender antivirus, firewall, SmartScreen, device security), BitLocker and Volume Shadow Copy. Knowing them helps you defend a machine, and helps you understand what an attacker will try to turn off.
- **TH:** Windows มี **เครื่องมือความปลอดภัยติดมาในตัว** หลายอย่าง: Windows Update, Windows Security (แอนตี้ไวรัส Defender, ไฟร์วอลล์, SmartScreen, ความปลอดภัยของอุปกรณ์), BitLocker และ Volume Shadow Copy รู้จักพวกนี้แล้วจะป้องกันเครื่องได้ และเข้าใจว่าแฮกเกอร์จะพยายามปิดอะไรก่อน
- **Easy way to remember / จำง่ายๆ:** อัปเดต → สแกน → กันเน็ต → กันเว็บ/แอป → กันฮาร์ดแวร์ → เข้ารหัสดิสก์ → สำรองข้อมูล

---

## Task 1: Introduction / บทนำ

- **EN:** Part 1 = desktop, file system, UAC, Control Panel, Settings, Task Manager. Part 2 = System Configuration, Computer Management, Resource Monitor and other utilities. Part 3 = an overview of **security features** in Windows.
- **TH:** ภาค 1 = desktop, file system, UAC, Control Panel, Settings, Task Manager · ภาค 2 = MSConfig, Computer Management, Resource Monitor ฯลฯ · ภาค 3 (ห้องนี้) = ภาพรวม **ฟีเจอร์ความปลอดภัย** ของ Windows
- **EN:** The lab VM (up to 3 minutes to load) can be used in the browser or via **RDP**. It is **Windows Server 2019**, so it looks a bit different from Windows 10 Home/Pro.
- **TH:** เครื่อง lab (รอได้ถึง 3 นาที) ใช้ผ่านเบราว์เซอร์หรือ **RDP** เป็น **Windows Server 2019** หน้าตาจึงต่างจาก Windows 10 Home/Pro นิดหน่อย

---

## Task 2: Windows Update

- **EN:** A Microsoft service that delivers **security updates, feature updates and patches** for Windows and other Microsoft products (e.g. Microsoft Defender).
- **TH:** บริการของ Microsoft ที่ส่ง **อัปเดตความปลอดภัย, ฟีเจอร์ใหม่ และ patch** ให้ Windows และโปรแกรมอื่นของ Microsoft (เช่น Defender)
- **Patch Tuesday — EN:** Updates usually come out on the **2nd Tuesday of every month**. Urgent fixes are pushed right away without waiting.
  **TH:** อัปเดตปกติออก **วันอังคารที่ 2 ของทุกเดือน** แต่ถ้าเร่งด่วน (ช่องโหว่ร้ายแรง) Microsoft จะส่งทันที ไม่รอ
- **Open / เปิด:** Settings → Windows Update, or Run / cmd: `control /name Microsoft.WindowsUpdate`
- **Lab VM note — EN:** Settings show as **"managed by your organization"** (home users usually don't see this), and there are no updates because the VM has no internet.
  **TH:** ในเครื่อง lab จะเห็นว่าการตั้งค่า **"ถูกจัดการโดยองค์กร"** (เครื่องบ้านทั่วไปจะไม่เห็น) และไม่มีอัปเดตเพราะ VM ต่อเน็ตไม่ได้
- **Windows 10 change — EN:** Users used to skip updates (mostly because of reboots). Since Windows 10 you can only **postpone** them; the update and reboot will happen eventually. You can schedule the restart.
  **TH:** เมื่อก่อนคนชอบไม่อัปเดต (เพราะต้องรีสตาร์ท) ตั้งแต่ Windows 10 ทำได้แค่ **เลื่อน** สุดท้ายเครื่องจะอัปเดตและรีสตาร์ทเอง แต่เลือกเวลารีสตาร์ทได้
- **View history / ดูประวัติ:** Windows Update → **View update history** (definition updates for Defender also show here / อัปเดตฐานข้อมูลไวรัสของ Defender ก็อยู่ในนี้)

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ Unpatched machines are the easiest targets. During enumeration, check the patch level with `systeminfo` or `wmic qfe list` (or PowerShell `Get-HotFix`) and compare against known vulnerabilities. **TH:** ➕ เครื่องที่ไม่ patch คือเป้าที่ง่ายที่สุด ตอนสำรวจเครื่องให้เช็ค patch ด้วย `systeminfo`, `wmic qfe list` (หรือ `Get-HotFix`) แล้วเทียบกับช่องโหว่ที่รู้จัก
> - **Blue — EN:** Patch fast, especially for critical updates. ➕ Organizations manage updates centrally (e.g. WSUS / Intune), which is why the lab VM says "managed". **TH:** อัปเดตให้เร็ว โดยเฉพาะตัวที่ critical ➕ องค์กรจัดการอัปเดตจากส่วนกลาง (เช่น WSUS / Intune) เครื่อง lab เลยขึ้นว่า "managed"

---

## Task 3: Windows Security

- **EN:** Microsoft calls it "your home to manage the tools that protect your device and your data". Find it in **Settings → Windows Security** → *Open Windows Security*.
- **TH:** Microsoft บอกว่าเป็น **ศูนย์รวมการจัดการเครื่องมือที่ปกป้องเครื่องและข้อมูล** อยู่ที่ **Settings → Windows Security** → *Open Windows Security*
- **4 protection areas / 4 ส่วนหลัก** (เรียนต่อใน Task 4–7):
  1. Virus & threat protection
  2. Firewall & network protection
  3. App & browser control
  4. Device security

**Status icons / สีของไอคอนสถานะ**
| Color / สี | EN | TH |
|---|---|---|
| 🟢 Green | Protected, nothing to do | ปลอดภัย ไม่ต้องทำอะไร |
| 🟡 Yellow | A safety recommendation to review | มีคำแนะนำที่ควรเข้าไปดู |
| 🔴 Red | Needs attention **right away** | ต้องแก้ **ทันที** |

---

## Task 4: Virus & Threat Protection

แบ่งเป็น 2 ส่วน / Two parts: **Current threats** and **Virus & threat protection settings**

### 1) Current threats

**Scan options / ชนิดการสแกน**
| Scan | EN | TH |
|---|---|---|
| **Quick scan** | Checks folders where threats are commonly found | สแกนเฉพาะโฟลเดอร์ที่มักเจอภัย (เร็ว) |
| **Full scan** | Checks all files and running programs on the disk; can take over an hour | สแกนทุกไฟล์และโปรแกรมที่รันอยู่ อาจนานเกิน 1 ชั่วโมง |
| **Custom scan** | You choose the files and locations | เลือกไฟล์หรือโฟลเดอร์เอง |
| ➕ **Microsoft Defender Offline scan** | Reboots and scans before Windows loads, for hard-to-remove malware | รีบูตแล้วสแกนก่อน Windows โหลด ใช้กับมัลแวร์ที่ลบยาก |

**Threat history / ประวัติภัยคุกคาม**
- **Last scan — EN:** Defender scans the device automatically. **TH:** Defender สแกนให้อัตโนมัติเป็นระยะ
- **Quarantined threats — EN:** Isolated and blocked from running; removed periodically. **TH:** ภัยที่ถูก **กักไว้** รันไม่ได้ และจะถูกลบเป็นระยะ
- **Allowed threats — EN:** Items flagged as threats that **you chose to allow**. ⚠️ Only if you are 100% sure. **TH:** ของที่ถูกระบุว่าเป็นภัย แต่ **เราอนุญาตให้รัน** ⚠️ ทำเฉพาะตอนมั่นใจ 100%

### 2) Virus & threat protection settings (Manage settings)

| Setting | EN | TH |
|---|---|---|
| **Real-time protection** | Finds and stops malware from installing or running | ตรวจจับและหยุดมัลแวร์ทันทีที่จะติดตั้งหรือรัน **(สำคัญที่สุด)** |
| **Cloud-delivered protection** | Faster protection using the latest data in the cloud | ใช้ข้อมูลภัยล่าสุดจากคลาวด์ ป้องกันได้เร็วขึ้น |
| **Automatic sample submission** | Sends sample files to Microsoft | ส่งไฟล์ตัวอย่างให้ Microsoft วิเคราะห์ |
| **Controlled folder access** | Only trusted apps can change files in protected folders | ให้เฉพาะแอปที่เชื่อถือได้แก้ไฟล์ในโฟลเดอร์ที่ป้องกันไว้ (**กันแรนซัมแวร์**) |
| **Exclusions** | Files/folders the antivirus skips, to reduce false positives | ไฟล์หรือโฟลเดอร์ที่ **ไม่ต้องสแกน** ลด false positive |
| **Notifications** | Alerts about device health and security | แจ้งเตือนสถานะความปลอดภัย |

- ⚠️ **Exclusions — EN:** Excluded items may contain threats. Use only if 100% sure. **TH:** สิ่งที่ถูกยกเว้นอาจมีมัลแวร์ซ่อนอยู่ ใช้เฉพาะตอนมั่นใจ 100%
- **Protection updates — EN:** *Check for updates* manually updates Defender's virus definitions. **TH:** กด *Check for updates* เพื่ออัปเดตฐานข้อมูลไวรัสเอง
- **Ransomware protection — EN:** Needs **Controlled folder access**, which needs **Real-time protection** on. **TH:** ต้องเปิด **Controlled folder access** ซึ่งต้องเปิด **Real-time protection** ด้วย
- **Lab VM note — EN:** Real-time protection is **off** in the VM for performance (no internet, no threats). On your own PC it should **always be on** unless another antivirus does the job. **TH:** ใน VM ปิด Real-time protection ไว้เพื่อความเร็ว แต่เครื่องจริง **ต้องเปิดเสมอ** เว้นแต่มีแอนตี้ไวรัสตัวอื่นทำหน้าที่แทน
- **Tip / ทริค:** right-click a file/folder → **Scan with Microsoft Defender** / คลิกขวาที่ไฟล์หรือโฟลเดอร์ → **Scan with Microsoft Defender**

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ Attackers with admin rights often turn Defender off or add exclusions, e.g. `Set-MpPreference -DisableRealtimeMonitoring $true` or `Add-MpPreference -ExclusionPath C:\Temp`, then drop tools in the excluded folder. **TH:** ➕ แฮกเกอร์ที่ได้สิทธิ์ admin มักปิด Defender หรือเพิ่ม exclusion เช่น `Set-MpPreference -DisableRealtimeMonitoring $true`, `Add-MpPreference -ExclusionPath C:\Temp` แล้ววางเครื่องมือไว้ในโฟลเดอร์ที่ถูกยกเว้น
> - **Blue — EN:** ➕ Review exclusions with `Get-MpPreference`, check status with `Get-MpComputerStatus`, and alert on Defender being disabled (Defender event log, e.g. Event ID 5001). **TH:** ➕ ตรวจ exclusion ด้วย `Get-MpPreference` ดูสถานะด้วย `Get-MpComputerStatus` และตั้งแจ้งเตือนเมื่อ Defender ถูกปิด (log ของ Defender เช่น Event ID 5001)

---

## Task 5: Firewall & Network Protection

- **EN:** Traffic goes in and out of a device through **ports**. A **firewall** decides what is allowed and, more importantly, what is **not** allowed through them — like a **security guard at the door** checking everyone's ID.
- **TH:** ข้อมูลวิ่งเข้าออกเครื่องผ่าน **พอร์ต (port)** **ไฟร์วอลล์** คอยตัดสินว่าอะไรผ่านได้ และที่สำคัญกว่าคืออะไร **ห้ามผ่าน** เหมือน **รปภ. หน้าประตู** ที่ตรวจบัตรทุกคน

**3 firewall profiles / 3 โปรไฟล์**
| Profile | EN | TH |
|---|---|---|
| **Domain** | Networks where the host can authenticate to a **domain controller** | เครือข่ายองค์กรที่เครื่องยืนยันตัวตนกับ Domain Controller ได้ |
| **Private** | User-assigned; for **home** or private networks | ผู้ใช้ตั้งเอง ใช้กับเน็ต **บ้าน** หรือเครือข่ายที่ไว้ใจ |
| **Public** | **Default** profile; for public networks like Wi-Fi in cafés and **airports** | **ค่าเริ่มต้น** ใช้กับเครือข่ายสาธารณะ เช่น Wi-Fi ร้านกาแฟหรือ **สนามบิน** |

- **Inside each profile / ในแต่ละโปรไฟล์:** turn the firewall **on/off**, and **Block all incoming connections** / เปิดปิดไฟร์วอลล์ และ **บล็อกการเชื่อมต่อขาเข้าทั้งหมด**
- ⚠️ **EN:** Keep Windows Defender Firewall **on** unless you are 100% sure. **TH:** ควร **เปิด** ไฟร์วอลล์ไว้ เว้นแต่มั่นใจ 100%
- **Allow an app through firewall — EN:** See which apps can use the Private and/or Public profile; *Details* gives more info. **TH:** ดูว่าแอปไหนผ่านไฟร์วอลล์ได้ในโปรไฟล์ Private หรือ Public กด *Details* ดูข้อมูลเพิ่ม
- **Advanced settings — EN:** For advanced users: create **inbound/outbound rules**. Open with **`WF.msc`**. **TH:** สำหรับผู้ใช้ขั้นสูง สร้าง **กฎขาเข้า/ขาออก** ได้เอง เปิดด้วย **`WF.msc`**
- ➕ **Inbound vs Outbound — EN:** Inbound = traffic coming **into** the machine; outbound = traffic going **out**. By default Windows blocks unsolicited inbound and allows outbound. **TH:** Inbound = ข้อมูลที่ **เข้ามา**, Outbound = ข้อมูลที่ **ออกไป** ค่าเริ่มต้น Windows บล็อกขาเข้าที่ไม่ได้ร้องขอ และปล่อยขาออก

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ After getting admin, attackers may add a rule to open a port (e.g. for RDP or a reverse shell listener) with `netsh advfirewall firewall add rule ...`, or turn the firewall off. Outbound traffic is usually allowed, which is why **reverse shells** work. **TH:** ➕ หลังได้ admin แฮกเกอร์อาจเพิ่มกฎเปิดพอร์ต (เช่น RDP) ด้วย `netsh advfirewall firewall add rule ...` หรือปิดไฟร์วอลล์ไปเลย และเพราะขาออกมักถูกปล่อย **reverse shell** จึงใช้ได้ผล
> - **Blue — EN:** ➕ Check profiles with `netsh advfirewall show allprofiles` (or `Get-NetFirewallProfile`). Watch for new firewall rules and consider filtering outbound traffic too. **TH:** ➕ ดูสถานะด้วย `netsh advfirewall show allprofiles` (หรือ `Get-NetFirewallProfile`) จับตากฎใหม่ที่ถูกเพิ่ม และควรกรองขาออกด้วย

---

## Task 6: App & Browser Control

- **Microsoft Defender SmartScreen — EN:** Protects against **phishing** or malware websites and apps, and against downloading potentially malicious files.
  **TH:** ป้องกันเว็บ **phishing**, เว็บหรือแอปที่มีมัลแวร์ และไฟล์ดาวน์โหลดที่อาจอันตราย
- **Modes / โหมด:** **Warn** (เตือน) · **Block** (บล็อก) · **Off** (ปิด)
- **Check apps and files — EN:** SmartScreen checks unrecognized apps and files from the web. **TH:** ตรวจแอปและไฟล์ที่ไม่รู้จักซึ่งโหลดมาจากเว็บ
- **Exploit protection — EN:** Built into Windows 10 (and Server 2019) to help protect the device against attacks that abuse software bugs. **TH:** มีใน Windows 10 และ Server 2019 ช่วยป้องกันการโจมตีที่อาศัยช่องโหว่ของโปรแกรม
- ➕ **EN:** Exploit protection includes mitigations like **DEP** (stops code running from data memory) and **ASLR** (randomizes memory addresses). **TH:** ➕ ข้างในมีกลไกอย่าง **DEP** (ห้ามรันโค้ดจากหน่วยความจำส่วนข้อมูล) และ **ASLR** (สุ่มตำแหน่งหน่วยความจำ ทำให้เดายาก)
- ⚠️ **EN:** Leave the defaults unless you are 100% sure. **TH:** ถ้าไม่มั่นใจ ให้ใช้ค่าเริ่มต้น

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ Files downloaded from the internet get a **Mark-of-the-Web** tag (stored in an **ADS** called `Zone.Identifier` — see Part 1), which triggers SmartScreen. Attackers try to deliver payloads in ways that drop this tag. **TH:** ➕ ไฟล์ที่โหลดจากเน็ตจะถูกติด **Mark-of-the-Web** (เก็บใน **ADS** ชื่อ `Zone.Identifier` ดูภาค 1) ซึ่งทำให้ SmartScreen ทำงาน แฮกเกอร์จึงพยายามส่งไฟล์แบบที่ป้ายนี้หลุดไป
> - **Blue — EN:** Keep SmartScreen on **Warn** or **Block**; it stops a lot of phishing downloads. **TH:** ตั้ง SmartScreen เป็น **Warn** หรือ **Block** ไว้ ช่วยกันไฟล์จาก phishing ได้เยอะ

---

## Task 7: Device Security

**Core isolation → Memory integrity**
- **EN:** Prevents attacks from inserting malicious code into **high-security processes**. ➕ It uses virtualization (**VBS / HVCI**) to protect the kernel.
- **TH:** ป้องกันการ **แทรกโค้ดอันตราย** เข้าไปใน process ที่มีความปลอดภัยสูง ➕ ใช้ virtualization (**VBS / HVCI**) มาช่วยปกป้อง kernel
- ⚠️ **EN:** Leave the defaults unless you are 100% sure. **TH:** ถ้าไม่มั่นใจ ให้ใช้ค่าเริ่มต้น

**Security processor = TPM (Trusted Platform Module)**
- **EN:** A **hardware chip** for security functions. It is a secure **crypto-processor** with physical **tamper-resistance**, and malicious software cannot change its security functions.
- **TH:** **ชิปฮาร์ดแวร์** สำหรับงานความปลอดภัย เป็น **ตัวประมวลผลการเข้ารหัส** ที่ทนต่อการดัดแปลงทางกายภาพ และมัลแวร์แก้ไขฟังก์ชันความปลอดภัยของมันไม่ได้
- ➕ **Used for / ใช้ทำอะไร:** stores encryption keys (e.g. for BitLocker), **Secure Boot** / measured boot, **Windows Hello**. Windows 11 requires **TPM 2.0**. Check yours with `tpm.msc`.
  **TH:** เก็บกุญแจเข้ารหัส (เช่นของ BitLocker), ช่วยตรวจการบูต (**Secure Boot**), **Windows Hello** · Windows 11 ต้องมี **TPM 2.0** · เช็คด้วย `tpm.msc`

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ Memory integrity blocks loading unsigned or vulnerable kernel drivers, which attackers use to disable security tools ("bring your own vulnerable driver"). **TH:** ➕ Memory integrity กันการโหลด driver ที่ไม่ได้เซ็นหรือมีช่องโหว่ ซึ่งแฮกเกอร์ใช้ปิดเครื่องมือป้องกัน (เทคนิค BYOVD)
> - **Blue — EN:** Turn on Memory integrity and use a TPM where possible. **TH:** เปิด Memory integrity และใช้ TPM ถ้าเครื่องรองรับ

---

## Task 8: BitLocker

- **EN:** **BitLocker Drive Encryption** encrypts whole drives. It protects data if a computer is **lost, stolen, or thrown away** without being wiped properly.
- **TH:** **BitLocker** เข้ารหัส **ทั้งไดรฟ์** ป้องกันข้อมูลรั่วถ้าเครื่อง **หาย ถูกขโมย หรือถูกทิ้ง** โดยไม่ล้างข้อมูลให้ดี
- **Best with TPM — EN:** Strongest with **TPM 1.2 or later**. The TPM helps make sure the computer was **not tampered with while it was off**.
  **TH:** ปลอดภัยที่สุดเมื่อใช้กับ **TPM 1.2 ขึ้นไป** เพราะ TPM ช่วยยืนยันว่าเครื่อง **ไม่ถูกดัดแปลงระหว่างที่ปิดอยู่**
- **Without TPM — EN:** BitLocker can still work, but you need a **removable drive (USB)** that holds a **startup key**, inserted at boot.
  **TH:** ไม่มี TPM ก็ใช้ได้ แต่ต้องมี **USB** ที่เก็บ **startup key** ไว้ เสียบตอนเปิดเครื่อง
- ➕ **Recovery key — EN:** A 48-digit key to unlock the drive if something goes wrong. Keep it somewhere safe (not on the same drive). **TH:** กุญแจ 48 หลักไว้ปลดล็อกไดรฟ์ตอนมีปัญหา ต้องเก็บไว้ที่ปลอดภัย (ไม่ใช่ในไดรฟ์เดียวกัน)
- ➕ **BitLocker To Go — EN:** BitLocker for USB drives. **TH:** BitLocker สำหรับ USB
- ➕ **Check status / ดูสถานะ:** `manage-bde -status`
- **Lab VM note:** BitLocker is not available in the VM / เครื่อง lab ไม่มี BitLocker

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ With physical access to an **unencrypted** laptop, you can boot another OS and read every file. BitLocker stops this. **TH:** ➕ ถ้าได้โน้ตบุ๊กที่ **ไม่เข้ารหัส** มา แค่บูต OS อื่นก็อ่านไฟล์ได้หมด BitLocker กันตรงนี้
> - **Blue — EN:** Encrypt every laptop and back up recovery keys (e.g. to Active Directory / Entra ID). **TH:** เข้ารหัสโน้ตบุ๊กทุกเครื่อง และสำรอง recovery key ไว้ (เช่นใน Active Directory / Entra ID)

---

## Task 9: Volume Shadow Copy Service (VSS)

- **EN:** **VSS** coordinates the actions needed to create a consistent **shadow copy** (also called a **snapshot** or point-in-time copy) of the data being backed up.
- **TH:** **VSS** ประสานงานการสร้าง **shadow copy** (หรือ **snapshot** / สำเนา ณ จุดเวลาหนึ่ง) ของข้อมูล ใช้สำรองและกู้คืน
- **Stored in / เก็บที่:** the **System Volume Information** folder on each protected drive / โฟลเดอร์ **System Volume Information** ในแต่ละไดรฟ์ที่เปิด protection
- **If System Protection is on — EN:** from **Advanced system settings → System Protection** you can: **TH:** ถ้าเปิด **System Protection** ไว้ จะทำสิ่งเหล่านี้ได้ใน **Advanced system settings**:
  - Create a restore point / สร้าง restore point
  - Perform system restore / ย้อนระบบกลับ
  - Configure restore settings / ตั้งค่าการ restore
  - Delete restore points / ลบ restore point
- ➕ **Commands / คำสั่ง:** `vssadmin list shadows` (list copies / ดูสำเนา) · `vssadmin list shadowstorage` (space used / พื้นที่ที่ใช้)
- **Bonus:** hands-on VSS practice in **Advent of Cyber 2, Day 23** / ลองลงมือจริงได้ใน Advent of Cyber 2 วันที่ 23

> 🔐 Security angle / มุม Security
> - **Red — EN:** Malware writers know this feature. ➕ **Ransomware** usually deletes shadow copies first (e.g. `vssadmin delete shadows /all /quiet`) so victims can't restore their files. ➕ Shadow copies can also be used to copy locked files like `NTDS.dit` or the `SAM` hive. **TH:** ผู้เขียนมัลแวร์รู้จักฟีเจอร์นี้ดี ➕ **แรนซัมแวร์** มักลบ shadow copy ก่อน (เช่น `vssadmin delete shadows /all /quiet`) เหยื่อจะได้กู้ไฟล์ไม่ได้ ➕ และยังใช้ shadow copy ก๊อปไฟล์ที่ถูกล็อกอยู่ เช่น `NTDS.dit` หรือ `SAM` ได้ด้วย
> - **Blue — EN:** ➕ Alert on `vssadmin delete shadows` / `wmic shadowcopy delete` — it is a strong ransomware signal. Keep **offline backups** too, because shadow copies live on the same disk. **TH:** ➕ ตั้งแจ้งเตือนเมื่อมีคำสั่ง `vssadmin delete shadows` หรือ `wmic shadowcopy delete` เพราะเป็นสัญญาณแรนซัมแวร์ชัดเจน และต้องมี **backup แบบ offline** ด้วย เพราะ shadow copy อยู่ในดิสก์เดียวกัน

---

## Task 10: Conclusion / สรุป

- **EN:** This room covered the built-in security tools in Windows. There is much more to learn; continue researching on your own.
- **TH:** ห้องนี้พูดถึงเครื่องมือความปลอดภัยในตัวของ Windows ยังมีอีกมากที่ต้องศึกษาต่อเอง
- **Further reading / อ่านเพิ่ม:**
  - **AMSI (Antimalware Scan Interface)** — ➕ lets antivirus scan scripts (PowerShell, VBScript) in memory before they run / ให้แอนตี้ไวรัสสแกนสคริปต์ในหน่วยความจำก่อนรัน
  - **Credential Guard** — ➕ isolates login secrets so tools like Mimikatz can't easily steal them / แยกเก็บข้อมูล login ไม่ให้เครื่องมืออย่าง Mimikatz ขโมยง่ายๆ
  - **Windows Hello** — ➕ sign-in with PIN, face or fingerprint, backed by the TPM / login ด้วย PIN ใบหน้า หรือลายนิ้วมือ โดยมี TPM ช่วย
- **Living Off The Land — EN:** Attackers use **built-in Windows tools and utilities** to stay undetected in the victim's environment. See the **LOLBAS** project for the list of abused Windows binaries.
  **TH:** แฮกเกอร์ใช้ **เครื่องมือที่ Windows มีอยู่แล้ว** เพื่อหลบการตรวจจับ เรียกว่า **Living Off The Land** ดูรายการได้ที่โปรเจกต์ **LOLBAS**

---

## Cheat sheet / สรุปคำสั่ง
| Tool / เครื่องมือ | Command | ใช้ทำอะไร (สั้นๆ) |
|---|---|---|
| Windows Update | `control /name Microsoft.WindowsUpdate` | เปิดหน้าอัปเดต |
| Windows Defender Firewall (Advanced) | `WF.msc` | ตั้งกฎไฟร์วอลล์ |
| Firewall status | ➕ `netsh advfirewall show allprofiles` | ดูสถานะทั้ง 3 โปรไฟล์ |
| Defender status | ➕ `Get-MpComputerStatus` (PowerShell) | ดูสถานะแอนตี้ไวรัส |
| Defender settings / exclusions | ➕ `Get-MpPreference` (PowerShell) | ดูการตั้งค่าและ exclusion |
| Installed patches | ➕ `systeminfo` / `Get-HotFix` | ดู patch ที่ติดตั้ง |
| TPM | ➕ `tpm.msc` | ดูข้อมูล TPM |
| BitLocker status | ➕ `manage-bde -status` | ดูสถานะการเข้ารหัส |
| Shadow copies | ➕ `vssadmin list shadows` | ดู shadow copy |

## Key terms / คำศัพท์สำคัญ
| Term | TH |
|---|---|
| Patch Tuesday | วันอังคารที่ 2 ของเดือน ที่ Microsoft ปล่อยอัปเดต |
| Quarantine | กักไฟล์อันตรายไว้ไม่ให้รัน |
| Real-time protection | ป้องกันแบบทันที ตลอดเวลา |
| Exclusion | รายการที่ไม่ต้องสแกน |
| Firewall profile | ชุดการตั้งค่าไฟร์วอลล์ตามประเภทเครือข่าย |
| SmartScreen | ตัวกรองเว็บและไฟล์อันตรายของ Microsoft |
| TPM | ชิปความปลอดภัยบนเมนบอร์ด |
| Full disk encryption | เข้ารหัสทั้งไดรฟ์ |
| Shadow copy / snapshot | สำเนาข้อมูล ณ จุดเวลาหนึ่ง |
| Living Off The Land | ใช้เครื่องมือที่มีอยู่ในระบบเพื่อโจมตีและหลบการตรวจจับ |

> Answers that come from the lab VM are not included here. / คำตอบที่ต้องดูจากเครื่อง lab ไม่ได้ใส่ไว้ในโน้ตนี้
