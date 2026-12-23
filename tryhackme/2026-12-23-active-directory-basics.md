# TryHackMe – Active Directory Basics

วันที่ / Date: 23 ธ.ค. 2026
Room ที่ทำ / Room: Active Directory Basics (Task 1–9)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [Windows Fundamentals Part 1](2026-12-17-windows-fundamentals-1.md) · [Windows Fundamentals Part 2](2026-12-20-windows-fundamentals-2.md) · [Windows Fundamentals Part 3](2026-12-20-windows-fundamentals-3.md) · [Cryptography Concepts](2026-12-15-cryptography-concepts.md)

---

## Big idea / ใจความสำคัญ
- **EN:** Active Directory (AD) is a company's **central directory**. It records which users and computers exist, what they can access, and which rules apply to them. Whoever controls AD controls the network.
- **TH:** Active Directory (AD) คือ **สมุดทะเบียนกลาง** ขององค์กร เก็บว่ามี user และเครื่องไหนบ้าง ใครเข้าถึงอะไรได้ และใช้กฎอะไร ใครคุม AD ได้ ก็คุมทั้งเครือข่ายได้
- **Easy way to remember / จำง่ายๆ:** OU = ใช้กฎ · Group = ให้สิทธิ์ · GPO = ตัวกฎ · DC = เครื่องที่คุมทั้งหมด

---

## Task 1–2: Windows Domains

- **EN:** With 5 computers you can configure each one by hand. With hundreds of computers and users across several offices you can't, so you manage them centrally with a **domain**.
- **TH:** ถ้ามี 5 เครื่องยังตั้งค่าทีละเครื่องไหว แต่ถ้ามีเป็นร้อยเครื่องหลายสาขาทำไม่ไหว จึงต้องจัดการจากส่วนกลางด้วย **domain**

| Term | EN | TH |
|---|---|---|
| **Windows domain** | Users and computers administered by one organisation | กลุ่ม user และเครื่องที่องค์กรเดียวกันดูแล |
| **Active Directory (AD)** | The central repository for the domain | ที่เก็บข้อมูลกลางของ domain |
| **Domain Controller (DC)** | The server that runs AD services | server ที่รันบริการของ AD |

- **Benefits / ข้อดี:** centralised identity management (จัดการบัญชีจากที่เดียว) · centrally managed security policies (จัดการ policy จากที่เดียว)
- **Example — EN:** One university account works on every campus PC, because each PC asks AD to check the credentials.
  **TH:** รหัสนักศึกษาชุดเดียวใช้ล็อกอินได้ทุกเครื่องในมหาลัย เพราะเครื่องส่งไปให้ AD ตรวจ
- **Domain login format / รูปแบบชื่อ:** `DOMAIN\username` เช่น `THM\sophie`

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ Centralised also means a single high-value target: a compromised DC usually means a compromised domain. **TH:** ➕ รวมศูนย์แปลว่ามีเป้าใหญ่จุดเดียว ถ้ายึด DC ได้ มักเท่ากับยึดได้ทั้ง domain
> - **Blue — EN:** ➕ Run at least two DCs, back them up, and tightly limit who can log in to them. **TH:** ➕ ควรมี DC อย่างน้อย 2 ตัว สำรองข้อมูล และจำกัดคนที่ล็อกอินเข้า DC ให้น้อยที่สุด

---

## Task 3: Active Directory

- **EN:** **AD DS (Active Directory Domain Service)** is the catalogue of every object in the network. A **security principal** is an object that can be authenticated and given privileges.
- **TH:** **AD DS** คือแค็ตตาล็อกของ object ทั้งหมดในเครือข่าย ส่วน **security principal** คือ object ที่ยืนยันตัวตนและรับสิทธิ์ได้

### Security principals
| Object | EN | TH |
|---|---|---|
| **User** | A person, or a **service account** (IIS, MSSQL) with only the rights it needs | คนจริง หรือ **บัญชีของ service** ที่มีสิทธิ์เท่าที่จำเป็น |
| **Machine** | Created for each computer that joins; local admin on its own computer | สร้างให้ทุกเครื่องที่ join เป็น local admin ของเครื่องตัวเอง |
| **Security group** | Grants rights to many members at once; can hold users, machines and other groups | ให้สิทธิ์ทีละหลายคน ใส่ user, เครื่อง หรือกลุ่มอื่นได้ |

- **Machine account name / ชื่อบัญชีเครื่อง:** computer name + `$` → `DC01` = `DC01$`
- **Machine password — EN:** About 120 random characters, rotated automatically (➕ every 30 days by default). **TH:** สุ่มราว 120 ตัว เปลี่ยนเองอัตโนมัติ (➕ ค่าเริ่มต้นทุก 30 วัน)

### Important default groups / กลุ่มสำคัญ
| Group | EN | TH |
|---|---|---|
| **Domain Admins** | Administer the whole domain, including DCs | คุมทั้ง domain รวมถึง DC |
| **Server Operators** | Administer DCs, but can't change admin group memberships | ดูแล DC ได้ แต่แก้สมาชิกกลุ่ม admin ไม่ได้ |
| **Backup Operators** | Access any file, ignoring its permissions, to make backups | เข้าถึงทุกไฟล์โดยข้าม permission เพื่อสำรองข้อมูล |
| **Account Operators** | Create or modify other accounts | สร้างและแก้บัญชีอื่น |
| **Domain Users** | All user accounts | user ทั้งหมด |
| **Domain Computers** | All computers | เครื่องทั้งหมด |
| **Domain Controllers** | All DCs | DC ทั้งหมด |

### OU vs Security Group ⭐
| | OU (Organizational Unit) | Security Group |
|---|---|---|
| Purpose / ใช้ทำอะไร | Apply **policies** / ใช้ **กฎ** | Grant **permissions** / ให้ **สิทธิ์** |
| Membership / user อยู่ได้ | **One** OU only / OU เดียว | **Many** groups / หลายกลุ่ม |
| Example / ตัวอย่าง | Block Control Panel for Sales / ห้ามฝ่าย Sales เปิด Control Panel | Access to a shared folder / เข้า shared folder |

- **Tool / เครื่องมือ:** *Active Directory Users and Computers* on the DC (➕ `dsa.msc`)
- **EN:** OUs often mirror the company's departments. **TH:** OU มักจัดตามแผนกของบริษัท

### Default containers / container เริ่มต้น
| Container | EN | TH |
|---|---|---|
| **Builtin** | Default groups for any Windows host | กลุ่มพื้นฐานที่มีในทุกเครื่อง Windows |
| **Computers** | New machines land here | เครื่องที่เพิ่ง join มาอยู่ที่นี่ |
| **Domain Controllers** | The DCs | DC ทั้งหมด |
| **Users** | Default domain-wide users and groups | user และกลุ่มเริ่มต้นของทั้ง domain |
| **Managed Service Accounts** | Accounts used by services | บัญชีที่ service ใช้ |

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ Any domain user can usually list users and groups (`net group "Domain Admins" /domain`). Backup Operators is powerful too: it can lead to reading `NTDS.dit`, the AD database with all hashes. **TH:** ➕ user ธรรมดามักดูรายชื่อ user และกลุ่มได้ กลุ่ม Backup Operators ก็อันตราย เพราะอาจนำไปสู่การอ่าน `NTDS.dit` (ฐานข้อมูล AD ที่มี hash ทุกคน)
> - **Blue — EN:** ➕ Keep privileged groups small and alert on new members (Event ID 4728 for global groups). **TH:** ➕ ให้กลุ่มสิทธิ์สูงมีคนน้อยที่สุด และแจ้งเตือนเมื่อมีสมาชิกใหม่ (Event ID 4728 สำหรับ global group)

---

## Task 4: Managing Users in AD

### Delete a protected OU / ลบ OU ที่ถูกป้องกัน
1. **View → Advanced Features**
2. Right-click the OU → **Properties → Object** / คลิกขวา OU → Properties → แท็บ Object
3. Untick the accidental-deletion protection, then delete / เอาติ๊กป้องกันการลบออก แล้วค่อยลบ

- ⚠️ **EN:** Everything inside the OU is deleted too. **TH:** ทุกอย่างใน OU จะถูกลบไปด้วย

### Delegation / การมอบสิทธิ์
- **EN:** Giving a user **specific rights over an OU** without making them a Domain Admin. A common case is letting IT support reset passwords.
- **TH:** ให้ user มี **สิทธิ์บางอย่างบน OU** โดยไม่ต้องเป็น Domain Admin ที่ใช้บ่อยคือให้ IT support รีเซ็ตรหัสผ่านได้
- **How / วิธีทำ:** right-click the OU → **Delegate Control** → choose the user (**Check Names**) → choose the task
- **Lab — EN:** Phillip (IT support) gets password-reset rights over the Sales OU. He can't open the AD GUI, so he uses PowerShell. **TH:** Phillip (IT support) ได้สิทธิ์รีเซ็ตรหัสของ OU Sales แต่เปิดหน้า GUI ของ AD ไม่ได้ จึงใช้ PowerShell

```powershell
# Reset a password / ตั้งรหัสใหม่
Set-ADAccountPassword sophie -Reset -NewPassword (Read-Host -AsSecureString -Prompt 'New Password') -Verbose

# Force a change at next logon / บังคับเปลี่ยนรหัสตอนล็อกอินครั้งหน้า
Set-ADUser -ChangePasswordAtLogon $true -Identity sophie -Verbose
```

- **Why the second command? / ทำไมต้องมีคำสั่งที่สอง — EN:** So the admin no longer knows the user's password. **TH:** เพื่อไม่ให้ admin รู้รหัสของ user ต่อไป
- ➕ **Reading a DN / อ่าน DN:** `CN=Sophie,OU=Sales,OU=THM,DC=thm,DC=local` = Sophie, in Sales, in THM, in the domain thm.local (อ่านจากเล็กไปใหญ่)

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ Over-generous delegation is a common escalation path: if you control an account that can reset passwords, you can take over other accounts. **BloodHound** maps these paths. **TH:** ➕ การมอบสิทธิ์เกินจำเป็นเป็นทางยกระดับสิทธิ์ที่เจอบ่อย ถ้าได้บัญชีที่รีเซ็ตรหัสได้ ก็ยึดบัญชีอื่นต่อได้ **BloodHound** ช่วยวาดเส้นทางพวกนี้
> - **Blue — EN:** ➕ Follow least privilege, review delegations regularly, and watch password resets (Event ID 4724). **TH:** ➕ ให้สิทธิ์เท่าที่จำเป็น ทบทวนการมอบสิทธิ์เป็นประจำ และเฝ้าดูการรีเซ็ตรหัส (Event ID 4724)

---

## Task 5: Managing Computers in AD

- **EN:** New machines go to **Computers** by default. Sort them into OUs by use, because each type needs different policies.
- **TH:** เครื่องใหม่จะไปอยู่ใน **Computers** ควรแยก OU ตามการใช้งาน เพราะแต่ละแบบใช้ policy ต่างกัน

| Type | EN | TH |
|---|---|---|
| **Workstations** | Daily work devices; privileged users should **never** log in here | เครื่องทำงานทั่วไป **ห้าม** ใช้บัญชีสิทธิ์สูงล็อกอิน |
| **Servers** | Provide services to users or other servers | ให้บริการ user หรือ server อื่น |
| **Domain Controllers** | Most sensitive: hold every account's password hash | อ่อนไหวที่สุด เก็บ password hash ของทุกบัญชี |

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ If an admin logs in to a compromised workstation, their credentials may be stolen from memory (**LSASS**), e.g. with Mimikatz. **TH:** ➕ ถ้า admin ล็อกอินในเครื่องที่โดนยึด credential อาจถูกขโมยจากหน่วยความจำ (**LSASS**) เช่นด้วย Mimikatz
> - **Blue — EN:** ➕ Use separate admin accounts (tiering) and **LAPS** for unique local admin passwords. **TH:** ➕ แยกบัญชี admin ตามระดับ (tiering) และใช้ **LAPS** ให้รหัส local admin ไม่ซ้ำกันในแต่ละเครื่อง

---

## Task 6: Group Policies

- **EN:** A **GPO (Group Policy Object)** is a collection of settings. Create it, then **link** it to a domain or OU.
- **TH:** **GPO** คือชุดการตั้งค่า สร้างแล้วต้อง **link** กับ domain หรือ OU ถึงจะมีผล
- **Tool / เครื่องมือ:** *Group Policy Management* (➕ `gpmc.msc`)

**Key rules / กฎสำคัญ**
- **Inheritance — EN:** Applies to the linked OU **and all its sub-OUs**. **TH:** มีผลกับ OU ที่ link **และ OU ย่อยทั้งหมด**
- **Two parts / 2 ส่วน:** **Computer Configuration** (ใช้กับเครื่อง) · **User Configuration** (ใช้กับ user)
- **Security Filtering — EN:** Limits who gets the GPO; the default is *Authenticated Users*, which covers all users and PCs. **TH:** จำกัดว่าใครได้รับ ค่าเริ่มต้นคือ *Authenticated Users* ซึ่งรวม user และเครื่องทั้งหมด
- ➕ **Order / ลำดับ (LSDOU):** Local → Site → Domain → OU. The last one applied normally wins a conflict / ถ้าขัดกัน ปกติตัวที่ใช้ทีหลังชนะ

### Distribution / การกระจาย GPO
- **SYSVOL — EN:** A network share on every DC (`C:\Windows\SYSVOL\sysvol\`) that domain machines sync GPOs from. **TH:** network share บน DC ทุกตัว ที่เครื่องใน domain มาดึง GPO
- **Timing — EN:** Changes can take up to **2 hours**. **TH:** อาจใช้เวลาถึง **2 ชั่วโมง** (➕ ทุก 90 นาที บวกสุ่มอีก 0–30 นาที)

```powershell
gpupdate /force     # sync now / ดึง GPO ทันที
gpresult /r         # ➕ show applied GPOs / ดูว่า GPO ไหนมีผลอยู่
```

### GPOs in the lab / GPO ในแล็บ
| GPO | Part | Linked to |
|---|---|---|
| **Default Domain Policy** – minimum password length 10 | Computer | Whole domain |
| **Restrict Control Panel Access** – *Prohibit access to Control Panel and PC settings* | User | Marketing, Management, Sales |
| **Auto Lock Screen** – lock after 5 minutes idle | Computer | Root domain |

- **Password path:** Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy
- ➕ **Control Panel path:** User Configuration → Policies → Administrative Templates → Control Panel
- ➕ **Auto lock path:** Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options → *Interactive logon: Machine inactivity limit* (300 seconds)
- **Why link auto lock to the root? — EN:** Every OU inherits it. OUs that hold only users ignore Computer settings, so nothing breaks. **TH:** ทุก OU ได้รับต่อกันไป ส่วน OU ที่มีแต่ user จะไม่สนใจค่าของ Computer จึงไม่มีผลเสีย

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ Every domain user can read SYSVOL. Old Group Policy Preferences files may contain a decryptable password (`cpassword`). Edit rights on a GPO can mean running code on every machine it applies to. **TH:** ➕ user ทุกคนอ่าน SYSVOL ได้ ไฟล์ GPP เก่าๆ อาจมีรหัสที่ถอดได้ (`cpassword`) และถ้ามีสิทธิ์แก้ GPO ก็อาจสั่งรันโค้ดบนทุกเครื่องที่ GPO นั้นมีผล
> - **Blue — EN:** ➕ Never store passwords in SYSVOL, limit who can edit GPOs, and audit GPO changes (Event ID 5136). **TH:** ➕ ห้ามเก็บรหัสใน SYSVOL จำกัดคนแก้ GPO และตรวจการเปลี่ยนแปลง (Event ID 5136)

---

## Task 7: Authentication Methods

- **EN:** Domain credentials are stored on the **DC**, so services ask the DC to verify them.
- **TH:** credential ของ domain อยู่ที่ **DC** service จึงต้องให้ DC ช่วยตรวจ

| | Kerberos | NetNTLM |
|---|---|---|
| Status / สถานะ | **Default** in recent domains / ค่าเริ่มต้น | **Legacy**, kept for compatibility / ของเก่า |
| Works by / หลักการ | **Tickets** / ตั๋ว | **Challenge-response** / โจทย์และคำตอบ |

### Kerberos
**Analogy / เปรียบเทียบ — EN:** A theme park: show ID once to get a wristband (**TGT**), then use it to get a ticket for each ride (**TGS**).
**TH:** สวนสนุก: แสดงบัตรครั้งเดียวได้สายรัดข้อมือ (**TGT**) แล้วใช้แลกตั๋วแต่ละเครื่องเล่น (**TGS**)

| Step | EN | TH |
|---|---|---|
| 1. User → KDC | Username + timestamp encrypted with a key derived from the password | username + timestamp ที่เข้ารหัสด้วย key จากรหัสผ่าน |
| 2. KDC → User | **TGT** + Session Key | ได้ **TGT** + Session Key |
| 3. User → KDC | TGT + username + timestamp encrypted with the Session Key + **SPN** | ส่ง TGT + username + timestamp ที่เข้ารหัสด้วย Session Key + **SPN** |
| 4. KDC → User | **TGS** + Service Session Key | ได้ **TGS** + Service Session Key |
| 5. User → Service | Presents the TGS; the service decrypts and validates it | ยื่น TGS ให้ service ถอดรหัสและตรวจ |

- **KDC (Key Distribution Center):** creates tickets; usually runs on the DC / ตัวออกตั๋ว มักอยู่บน DC
- **SPN (Service Principal Name):** says which service on which server / บอกว่าจะเข้า service ไหนบนเครื่องไหน

**Which key encrypts what? / ตั๋วไหนเข้ารหัสด้วยอะไร** ⭐
| Ticket | Encrypted with | Attack if stolen ➕ |
|---|---|---|
| **TGT** | `krbtgt` account hash | **Golden Ticket** (forge any TGT / ปลอม TGT) |
| **TGS** | Service owner's hash | **Silver Ticket** (forge a TGS / ปลอม TGS) |

### NetNTLM
1. Client asks the server for access / client ขอเข้า server
2. Server sends a random **challenge** / server ส่งเลขสุ่ม
3. Client combines its NTLM hash with the challenge and sends a **response** / client ใช้ hash กับ challenge คำนวณคำตอบส่งกลับ
4. Server forwards both to the DC / server ส่งทั้งคู่ให้ DC
5. DC recalculates and compares / DC คำนวณเทียบ
6. Server tells the client the result / server แจ้งผล

- **EN:** The password and its hash are **never sent** over the network. For a **local account**, the server checks it itself using its **SAM**.
- **TH:** รหัสผ่านและ hash **ไม่ถูกส่ง** ผ่าน network ถ้าเป็น **local account** server ตรวจเองจาก **SAM**

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ **Kerberoasting**: any domain user can request a TGS for a service account and try to crack it offline. ➕ **Pass-the-Hash**: log in over NTLM with only the hash. ➕ A captured NetNTLM response can be cracked offline or relayed. **TH:** ➕ **Kerberoasting**: user คนไหนก็ขอ TGS ของ service account ไป crack แบบ offline ได้ ➕ **Pass-the-Hash**: ใช้แค่ hash ล็อกอินผ่าน NTLM ➕ response ของ NetNTLM ที่ดักได้ เอาไป crack หรือ relay ต่อได้
> - **Blue — EN:** ➕ Use long random passwords (gMSA) for service accounts, reduce NTLM, enable SMB signing, and watch for unusual TGS requests (Event ID 4769). **TH:** ➕ ตั้งรหัส service account ให้ยาวและสุ่ม (gMSA) ลดการใช้ NTLM เปิด SMB signing และเฝ้าดูการขอ TGS ที่ผิดปกติ (Event ID 4769)

---

## Task 8: Trees, Forests and Trusts

| Term | EN | TH |
|---|---|---|
| **Tree** | Domains sharing the **same namespace** | หลาย domain ที่ใช้ **namespace เดียวกัน** |
| **Forest** | Trees with **different namespaces** joined in one network | หลาย tree ที่ **namespace ต่างกัน** มารวมกัน |
| **Trust** | Lets users of one domain be authorised in another | เปิดทางให้ user ของ domain หนึ่งได้รับสิทธิ์ในอีก domain |

```
Forest
├── Tree: thm.local
│   ├── uk.thm.local
│   └── us.thm.local
└── Tree: mht.local        (acquired company / บริษัทที่ซื้อมา)
    ├── asia.mht.local
    └── eu.mht.local
```

- **Why split? / ทำไมต้องแยก — EN:** Countries have different laws and separate IT teams, so each domain gets its own DC and policies. **TH:** แต่ละประเทศกฎหมายต่างกันและมีทีม IT ของตัวเอง แต่ละ domain จึงมี DC และ policy แยกกัน
- **Domain Admins** = one domain / คุม domain เดียว · **Enterprise Admins** = every domain / คุมทุก domain

### Trust direction / ทิศของ trust ⭐
- **One-way — EN:** If **A trusts B**, users from **B** can be authorised to access resources in **A**. Trust and access point in **opposite** directions.
  **TH:** ถ้า **A trust B** แปลว่า user ของ **B** เข้า resource ของ **A** ได้ ทิศ trust กับทิศการเข้าถึง **สวนกัน**

```
Trust:   A ──────▶ B
Access:  A ◀────── B
```

- **จำง่ายๆ:** ฉันเชื่อใจเธอ เธอเลยเข้าบ้านฉันได้ / I trust you, so you may enter my house
- **Two-way — EN:** Both directions; the default inside a tree or forest. **TH:** ได้ทั้งสองทาง เป็นค่าเริ่มต้นใน tree และ forest
- ⚠️ **EN:** A trust **doesn't grant access** by itself; you still choose what to authorise. **TH:** มี trust **ไม่ได้แปลว่าเข้าได้เลย** ยังต้องให้สิทธิ์อีกที

> 🔐 Security angle / มุม Security
> - **Red — EN:** ➕ Trusts can be a path from a weak domain to a stronger one. List them with `nltest /domain_trusts`. **TH:** ➕ trust อาจเป็นทางจาก domain ที่อ่อนไปยัง domain ที่สำคัญกว่า ดูได้ด้วย `nltest /domain_trusts`
> - **Blue — EN:** ➕ Treat the **forest**, not the domain, as the security boundary. Remove unused trusts and keep Enterprise Admins almost empty. **TH:** ➕ ให้ถือว่าขอบเขตความปลอดภัยคือ **forest** ไม่ใช่ domain ลบ trust ที่ไม่ใช้ และให้ Enterprise Admins แทบไม่มีคน

---

## Task 9: Conclusion / สรุป

- **EN:** This room covers the basic AD components. Next: *Active Directory Hardening* (defence) and the *Compromising Active Directory* module (attack).
- **TH:** ห้องนี้ปูพื้นฐานส่วนประกอบของ AD ไปต่อได้ที่ *Active Directory Hardening* (ฝั่งป้องกัน) และโมดูล *Compromising Active Directory* (ฝั่งโจมตี)

---

## Cheat sheet / สรุปคำสั่ง
| Task | Command | ใช้ทำอะไร (สั้นๆ) |
|---|---|---|
| AD Users and Computers | ➕ `dsa.msc` | จัดการ user, group, OU |
| Group Policy Management | ➕ `gpmc.msc` | จัดการ GPO |
| Reset password | `Set-ADAccountPassword <user> -Reset` | รีเซ็ตรหัส |
| Force password change | `Set-ADUser -ChangePasswordAtLogon $true -Identity <user>` | บังคับเปลี่ยนรหัส |
| Update GPOs | `gpupdate /force` | ดึง GPO ทันที |
| Applied GPOs | ➕ `gpresult /r` | ดู GPO ที่มีผล |
| Domain users | ➕ `net user /domain` | ดู user ใน domain |
| Group members | ➕ `net group "Domain Admins" /domain` | ดูสมาชิกกลุ่ม |
| Kerberos tickets | ➕ `klist` | ดูตั๋วที่มีอยู่ |
| Trusts | ➕ `nltest /domain_trusts` | ดู trust |

## Key terms / คำศัพท์สำคัญ
| Term | TH |
|---|---|
| Domain Controller (DC) | server ที่รัน AD |
| AD DS | บริการที่เก็บ object ทั้งหมดของ domain |
| Security principal | object ที่ยืนยันตัวตนและรับสิทธิ์ได้ |
| OU | กล่องจัดกลุ่ม user/เครื่อง เพื่อใช้ policy |
| Delegation | มอบสิทธิ์บางอย่างบน OU ให้คนอื่น |
| GPO | ชุดการตั้งค่าที่ link กับ OU หรือ domain |
| SYSVOL | network share ที่ใช้กระจาย GPO |
| KDC | ตัวออกตั๋ว Kerberos |
| TGT | ตั๋วที่ใช้ขอตั๋วอื่น |
| TGS | ตั๋วเข้า service เฉพาะตัว |
| SPN | ชื่อที่ระบุ service และเครื่อง |
| Tree / Forest | หลาย domain namespace เดียวกัน / หลาย tree ต่าง namespace |
| Trust | ความเชื่อใจระหว่าง domain |

> Answers and credentials from the lab VM are not included here. / คำตอบและรหัสผ่านจากเครื่อง lab ไม่ได้ใส่ไว้ในโน้ตนี้
