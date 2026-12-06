# TryHackMe – Pre Security › Computer Fundamentals

วันที่ / Date: 3 ธ.ค. 2026
Room ที่ทำ / Room: Cloud Computing Fundamentals

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps

---

## Room 5: Cloud Computing Fundamentals

### Cloud Computing
- **EN:** On-demand access to computing resources (servers, storage, databases, software) over the internet, paid for as you use them, instead of buying and running your own hardware.
- **TH:** การเช่าใช้ทรัพยากรคอมพิวเตอร์ (server, storage, database, software) ผ่านอินเทอร์เน็ตเท่าที่ต้องการ จ่ายตามที่ใช้ ไม่ต้องซื้อและดูแลเครื่องเอง
- **EN:** Under the hood, cloud is built on **virtualisation** (Room 4): providers split huge data centres into VMs and rent them out.
  **TH:** เบื้องหลัง cloud คือ **virtualisation** (Room 4) ผู้ให้บริการแบ่งศูนย์ข้อมูลขนาดใหญ่เป็น VM แล้วปล่อยเช่า

### ➕ Why companies use cloud / ทำไมบริษัทใช้ cloud
- **Pay-as-you-go — EN:** No big upfront cost. **TH:** ไม่ต้องลงทุนก้อนใหญ่ จ่ายตามใช้
- **Scalability — EN:** Add or remove servers in minutes when traffic changes. **TH:** เพิ่ม/ลด server ได้ในไม่กี่นาทีตามปริมาณผู้ใช้
- **Availability — EN:** Data centres in many regions keep services running if one fails. **TH:** มีศูนย์ข้อมูลหลายภูมิภาค ถ้าที่หนึ่งล่ม บริการยังไปต่อได้
- **Big providers / ผู้ให้บริการหลัก:** AWS, Microsoft Azure, Google Cloud

### Service models
| | We manage / เราดูแล | Provider manages / ผู้ให้บริการดูแล | Example |
|---|---|---|---|
| **IaaS** | OS, apps, data | Hardware, network, virtualisation | AWS EC2, Azure VMs |
| **PaaS** | Apps, data | Everything below the app (OS, runtime, servers) | Heroku, Google App Engine |
| **SaaS** | Only our data & accounts | The whole app | Gmail, Google Docs |

- **IaaS — EN:** Rent virtual machines, storage and networks; you install and manage the OS and everything on it.
  **TH:** เช่าเครื่องเสมือน, storage และ network แล้วลง OS กับระบบต่างๆ เอง
- **PaaS — EN:** The provider runs the servers and OS; you just deploy your code.
  **TH:** ผู้ให้บริการดูแล server และ OS ให้ เราโฟกัสแค่เขียนและ deploy แอป
- **SaaS — EN:** Ready-made software used through a browser or app; you are only a user.
  **TH:** ซอฟต์แวร์สำเร็จรูปที่ใช้ผ่าน browser หรือแอป เราเป็นแค่ผู้ใช้
- **Memory trick — EN:** IaaS → PaaS → SaaS: the further right, the more the provider manages. **TH:** ยิ่งไปทางขวา ผู้ให้บริการยิ่งดูแลมาก เราดูแลน้อยลง

### ➕ Deployment models / รูปแบบการใช้ cloud
- **Public cloud — EN:** Shared provider infrastructure (AWS, Azure). **TH:** ใช้โครงสร้างของผู้ให้บริการร่วมกับลูกค้ารายอื่น
- **Private cloud — EN:** Cloud used by one organisation only, often in its own data centre. **TH:** cloud ที่องค์กรเดียวใช้ มักอยู่ในศูนย์ข้อมูลของตัวเอง
- **Hybrid cloud — EN:** A mix of both, e.g. sensitive data private, website public. **TH:** ผสมทั้งสองแบบ เช่น ข้อมูลอ่อนไหวไว้ private ส่วนเว็บไว้ public

> 🔐 Security angle / มุม Security — Shared Responsibility Model
> - **EN:** The provider secures **the cloud itself** (data centres, hardware, hypervisor). The customer secures **what they put in it**: data, accounts, passwords, permissions and configuration. The less you manage (IaaS → SaaS), the less you are responsible for, but data and accounts are always yours.
>   **TH:** ผู้ให้บริการรับผิดชอบความปลอดภัย **ของตัว cloud** (ศูนย์ข้อมูล, ฮาร์ดแวร์, hypervisor) ส่วนลูกค้ารับผิดชอบ **สิ่งที่เอาไปไว้ใน cloud** คือข้อมูล, บัญชี, รหัสผ่าน, สิทธิ์ และการตั้งค่า ยิ่งเป็น SaaS เรายิ่งรับผิดชอบน้อยลง แต่ข้อมูลกับบัญชียังเป็นของเราเสมอ
> - **EN:** Many cloud breaches come from customer **misconfiguration**, e.g. a storage bucket accidentally left public.
>   **TH:** ข้อมูลรั่วบน cloud จำนวนมากเกิดจากลูกค้า **ตั้งค่าผิด** เอง เช่น เปิด storage bucket เป็น public ทิ้งไว้
> - ➕ **EN:** Turn on MFA for cloud accounts and give each user only the permissions they need (**least privilege**).
>   **TH:** เปิด MFA ให้บัญชี cloud และให้สิทธิ์แต่ละคนเท่าที่จำเป็นเท่านั้น (**least privilege**)
