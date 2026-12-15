# TryHackMe – Pre Security › Become a Defender

วันที่ / Date: 15 ธ.ค. 2026
Room ที่ทำ / Room: Become a Defender — Task 1–4 (What Is Defensive Security?, Understanding Your Environment, Defending Your Environment, Where to Go From Here) · ห้องสุดท้ายของ Pre Security path

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [Become a Hacker](2026-12-15-become-a-hacker.md) · [The CIA Triad](2026-12-14-cia-triad.md) · [Extending Your Network](2026-12-09-extending-your-network.md) · [Operating System Security](2026-12-06-operating-system-security.md)

---

## Big idea / ใจความสำคัญ
- **EN:** **Defensive security** (Blue Team) is about protecting an organisation: knowing what you have, preventing attacks, detecting what gets through, and responding to limit the damage.
- **TH:** **Defensive Security (ฝั่ง Blue Team)** คือการปกป้ององค์กร: รู้ว่าเรามีอะไรบ้าง ป้องกันการโจมตี ตรวจจับสิ่งที่หลุดเข้ามา และตอบสนองเพื่อลดความเสียหาย
- **EN:** The **defender mindset** means looking from both sides: *"If I were the attacker, where would I go in? Which control would stop me, and which would see me?"*
- **TH:** **Defender mindset** คือการมองทั้งสองฝั่ง: *"ถ้าเราเป็นคนร้าย จะเข้าทางไหน? control ตัวไหนจะหยุดเราได้ และตัวไหนจะมองเห็นเรา?"*

➕ **Red vs Blue (link to the previous room) / เทียบกับห้องที่แล้ว**
| | Red Team (Become a Hacker) | Blue Team (Become a Defender) |
|---|---|---|
| **Goal / เป้าหมาย** | Find a way in / หาทางเข้า | Stop, see and respond / กัน มองเห็น และรับมือ |
| **Needs to win / ต้องชนะกี่ครั้ง** | Only once / แค่ครั้งเดียว | Every time (so use many layers) / ทุกครั้ง (จึงต้องมีหลายชั้น) |
| **Output / ผลงาน** | Pentest report / รายงานเจาะระบบ | Alerts, investigations, fixes / alert การสืบสวน การแก้ไข |
| ➕ **Purple Team** | Red + Blue work together: attack, check if it was detected, improve. | Red และ Blue ทำงานร่วมกัน: โจมตี → เช็กว่าจับได้ไหม → ปรับปรุง |

---

## Key terms / ศัพท์สำคัญ
| Term | EN | TH |
|---|---|---|
| **Blue Team** | Defenders who protect systems and respond to threats. | ทีมนักป้องกันที่ปกป้องระบบและรับมือภัยคุกคาม |
| **Client Infrastructure** | The organisation's networks, servers, devices and applications that must be protected. | เครือข่าย เซิร์ฟเวอร์ อุปกรณ์ และแอปพลิเคชันขององค์กรที่ต้องป้องกัน |
| **Visibility** | Being able to see what happens in the system (logs, monitoring) so you can spot anything abnormal. | ความสามารถในการมองเห็นกิจกรรมในระบบ (log, monitoring) เพื่อจับความผิดปกติ |
| **Threat** | Something that could harm systems or data (hacker, malware, insider). | ภัยคุกคาม เช่น แฮกเกอร์ มัลแวร์ หรือคนใน |
| **Prevention** | Stopping a threat before it causes damage (block, restrict, reduce the chance). | การป้องกันไม่ให้ภัยคุกคามสร้างความเสียหาย (บล็อก/จำกัด/ลดโอกาส) |
| **Detection** | Finding threats or suspicious activity in the network/system. | การตรวจจับภัยคุกคามหรือกิจกรรมน่าสงสัย |
| **Mitigation** | Reducing or stopping the impact of a threat after it is found. | การลดหรือหยุดผลกระทบหลังตรวจพบแล้ว |
| **Risk** | How likely a threat is to cause damage × how bad the damage would be. | โอกาสที่จะเกิดความเสียหาย × ความรุนแรงของผลกระทบ |
| ➕ **Asset** | Anything valuable to protect: data, servers, laptops, accounts. | ทรัพย์สินที่ต้องปกป้อง: ข้อมูล เซิร์ฟเวอร์ โน้ตบุ๊ก บัญชีผู้ใช้ |
| ➕ **Attack surface** | All the points where an attacker could try to get in. | ทุกจุดที่ผู้โจมตีอาจใช้เข้ามาได้ |
| ➕ **Security control** | A measure that reduces risk (firewall, MFA, backup, training). | มาตรการที่ช่วยลดความเสี่ยง |
| ➕ **Alert / False positive** | Alert = a warning from a tool. False positive = an alert on something harmless. | Alert = คำเตือนจากเครื่องมือ, False positive = แจ้งเตือนผิด (จริงๆ ไม่อันตราย) |

---

## Task 1 – What Is Defensive Security? / Defensive Security คืออะไร
- **EN:** Protecting the organisation's assets and keeping the **CIA Triad** (Confidentiality, Integrity, Availability) safe. Attackers only need one gap, so defenders build **many layers**.
- **TH:** การปกป้องทรัพย์สินขององค์กร และรักษา **CIA Triad** (Confidentiality, Integrity, Availability) ไว้ ผู้โจมตีต้องการแค่ช่องเดียว ฝั่งป้องกันจึงต้องสร้าง **หลายชั้น**

➕ **Typical Blue Team work / งานที่ Blue Team ทำ**
- Monitoring logs & alerts / เฝ้าดู log และ alert
- Patching and hardening systems / อัปเดตแพตช์และตั้งค่าระบบให้ปลอดภัย
- Managing user access / จัดการสิทธิ์ผู้ใช้
- Security awareness training / อบรมพนักงาน (เช่น ไม่คลิกลิงก์ phishing)
- Incident response / รับมือเหตุการณ์เมื่อโดนโจมตี

---

## Task 2 – Understanding Your Environment / เข้าใจสภาพแวดล้อมที่ต้องป้องกัน
- **EN:** *You can't protect what you don't know you have.* The first job is to understand the **client infrastructure**: what exists, how it connects, and what is exposed to the internet.
- **TH:** *เราป้องกันสิ่งที่เราไม่รู้ว่ามีอยู่ไม่ได้* งานแรกคือเข้าใจ **client infrastructure**: มีอะไรบ้าง เชื่อมกันยังไง และอะไรเปิดออกสู่อินเทอร์เน็ต

➕ **Questions to map the environment / คำถามสำหรับสำรวจระบบ**
| Question (EN) | คำถาม (TH) | Example / ตัวอย่าง |
|---|---|---|
| What assets do we have? | มีทรัพย์สินอะไรบ้าง | Web server, database, staff laptops |
| Which ones are most important? | อะไรสำคัญที่สุด | Customer database (personal data) |
| What is exposed to the internet? | อะไรเปิดสู่อินเทอร์เน็ต | Website on port 80/443, VPN |
| Who can access what? | ใครเข้าถึงอะไรได้ | Only admins → `/admin` |
| Where do logs come from? | log มาจากไหน | Web server, firewall, Windows Event Log |

➕ **Simple example network / ตัวอย่างเครือข่าย**
```
Internet ──► Firewall ──► Web server (public, ports 80/443)
                │
                └──► Internal network: Database · Staff PCs · File server
```
- **EN:** The web server is the **attack surface** facing the internet. The database should never be reachable from outside.
- **TH:** Web server คือ **attack surface** ที่หันออกสู่อินเทอร์เน็ต ส่วน database ไม่ควรเข้าถึงได้จากภายนอกเด็ดขาด

➕ **Visibility = logs / การมองเห็นมาจาก log** — no logs, no detection / ไม่มี log ก็จับอะไรไม่ได้
- Web server access logs (who requested which page / ใครขอหน้าไหน)
- Authentication logs (logins, failed logins / การ login สำเร็จและล้มเหลว)
- Firewall logs (allowed/blocked traffic / traffic ที่ผ่านหรือถูกบล็อก)

---

## Task 3 – Defending Your Environment / การป้องกันระบบ
- **EN:** Use **layers of security controls** so that if one fails, the next one still stops or spots the attacker. This is called **Defense in Depth**.
- **TH:** ใช้ **security controls หลายชั้น** ถ้าชั้นหนึ่งพัง ชั้นถัดไปยังหยุดหรือมองเห็นผู้โจมตีได้ เรียกว่า **Defense in Depth**

### Prevent → Detect → Respond (Mitigate) / ป้องกัน → ตรวจจับ → ตอบสนอง
| Stage | Goal (EN) | เป้าหมาย (TH) | ➕ Example controls / ตัวอย่าง |
|---|---|---|---|
| **Prevention** | Stop it happening | ไม่ให้เกิด | Firewall, MFA, strong passwords, patching, least privilege, WAF |
| **Detection** | Notice it quickly | รู้ตัวให้เร็ว | Logs, SIEM, IDS, antivirus/EDR, alerts |
| **Mitigation / Response** | Limit the damage | จำกัดความเสียหาย | Block the IP, disable the account, isolate the PC, restore from backup |

➕ **Applying it to Mike's shop from "Become a Hacker" / ใช้กับร้านของไมค์จากห้องที่แล้ว**
| Attack we did / สิ่งที่เราโจมตี | Prevent / ป้องกัน | Detect / ตรวจจับ | Mitigate / ลดผลกระทบ |
|---|---|---|---|
| Gobuster found `/admin` / Gobuster เจอหน้า admin | Allow `/admin` only from VPN/internal IP | Alert on many 404s from one IP | Block that IP |
| Dictionary attack on login / เดารหัสผ่าน | MFA, rate limiting, account lockout, strong password policy | Alert on many failed logins | Lock the account, force a password reset |

➕ **Key principles / หลักการสำคัญ**
- **Least privilege — EN:** give each user only the access they need. **TH:** ให้สิทธิ์เท่าที่จำเป็นเท่านั้น
- **Patch management — EN:** update software quickly; many attacks use old, known bugs. **TH:** อัปเดตซอฟต์แวร์ให้เร็ว การโจมตีจำนวนมากใช้ช่องโหว่เก่าที่รู้กันอยู่แล้ว
- **Backups (3-2-1) — EN:** 3 copies, 2 types of storage, 1 off-site; protects **Availability** against ransomware. **TH:** 3 ชุด, 2 สื่อ, 1 ชุดเก็บนอกสถานที่ ช่วยรักษา **Availability** เวลาโดน ransomware

---

## Task 4 – Where to Go From Here / ก้าวต่อไป
**Careers / สายอาชีพ**
| Role | EN | TH |
|---|---|---|
| **SOC Analyst** (Security Operations Center) | Monitors networks/systems to detect and investigate suspicious activity and alerts. | เฝ้าระวังเครือข่าย/ระบบ ตรวจจับและสืบสวน alert หรือกิจกรรมน่าสงสัย |
| **Threat Intelligence** | Researches threats, attacker groups and current trends so the organisation can prepare. | วิจัยภัยคุกคาม กลุ่มผู้โจมตี และเทรนด์ปัจจุบัน เพื่อช่วยองค์กรเตรียมรับมือ |
| **DFIR** (Digital Forensics & Incident Response) | Investigates how an incident happened, contains the threat and restores systems. | สืบสวนว่าเหตุเกิดขึ้นอย่างไร ควบคุมภัยคุกคาม และกู้คืนระบบ |
| ➕ **Security Engineer** | Builds and tunes the controls (firewall, SIEM, EDR). | ออกแบบและปรับแต่ง security controls |

➕ **SOC tiers / ระดับใน SOC**
- **Tier 1:** triage alerts (real or false positive?) / คัดกรอง alert ว่าจริงหรือแจ้งเตือนผิด
- **Tier 2:** investigate deeper / สืบสวนเชิงลึก
- **Tier 3:** threat hunting, advanced response / ล่าภัยคุกคามเชิงรุก รับมือเหตุขั้นสูง
- **EN:** Most interns and juniors start at Tier 1. **TH:** นักศึกษาฝึกงานและคนเริ่มต้นส่วนใหญ่เริ่มที่ Tier 1

**Next on TryHackMe / เรียนต่อ:** **SOC Level 1** path (ตรงกับ Phase 3B ของแผน), **Cybersecurity 101**

---

## 🔐 Security angle / มุม Security
> - **Red team / ฝั่งโจมตี — EN:** Every action leaves traces: Gobuster creates thousands of 404s, password guessing creates failed-login logs. A good pentester knows what defenders can see and includes "was this detected?" in the report.
>   **TH:** ทุกการกระทำทิ้งร่องรอย: Gobuster สร้าง 404 เป็นพันรายการ การเดารหัสผ่านสร้าง log login ล้มเหลว pentester ที่ดีรู้ว่าฝั่งป้องกันมองเห็นอะไร และใส่ข้อ "ถูกตรวจจับไหม" ในรายงานด้วย
> - **Blue team / ฝั่งป้องกัน — EN:** Start with an asset inventory, turn on logging for anything exposed to the internet, and make sure every important attack has at least one **prevent** control and one **detect** control.
>   **TH:** เริ่มจากทำรายการทรัพย์สิน เปิด log ทุกอย่างที่เปิดสู่อินเทอร์เน็ต และให้การโจมตีสำคัญทุกแบบมี control ฝั่ง **ป้องกัน** อย่างน้อย 1 ตัว และฝั่ง **ตรวจจับ** อย่างน้อย 1 ตัว

---

## Answers / คำตอบ
- ใส่คำตอบของแต่ละ Task ตรงนี้หลังทำเสร็จ (ไม่ใส่ flag ตามกฎของ repo) / Add task answers here (flags not published per repo rules)

## Key takeaway / สรุป
- **You can't protect what you can't see** / มองไม่เห็นก็ป้องกันไม่ได้ (Visibility)
- **Prevent → Detect → Mitigate** / ป้องกัน → ตรวจจับ → ลดผลกระทบ
- **Defense in Depth: many layers, no single point of failure** / ป้องกันหลายชั้น
- **Attacker needs one gap; defender must cover them all** / คนร้ายต้องการช่องเดียว ฝั่งป้องกันต้องปิดทุกช่อง
- **Blue careers: SOC, Threat Intel, DFIR** / สายอาชีพ Blue Team

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **visibility** | วิ-ซิ-บิล-ลิ-ตี้ | การมองเห็น/ตรวจสอบกิจกรรมในระบบได้ |
| **detection** | ดี-เท็ค-ชั่น | การตรวจจับ |
| **mitigation** | มิ-ทิ-เก-ชั่น | การลดผลกระทบ |
| **infrastructure** | อิน-ฟร้า-สตรัค-เชอร์ | โครงสร้างพื้นฐาน (เครือข่าย เซิร์ฟเวอร์ อุปกรณ์) |
| **incident** | อิน-ซิ-เดนท์ | เหตุการณ์ด้านความปลอดภัย |
| **contain** | คอน-เทน | ควบคุม/กักไม่ให้ลุกลาม |

## Quick self-check / ทบทวนตัวเอง
1. Why is visibility important? / ทำไม visibility สำคัญ → *Without logs/monitoring you can't detect attacks*
2. Prevention vs detection vs mitigation? / ต่างกันอย่างไร → *Stop it / notice it / limit the damage*
3. Give one prevent and one detect control against a dictionary attack. / ยกตัวอย่างอย่างละ 1 → *Prevent: MFA or lockout · Detect: alert on many failed logins*
4. What is Defense in Depth? / คืออะไร → *Many layers of controls so one failure isn't fatal*
5. Which role triages alerts all day? / ตำแหน่งไหนคัดกรอง alert → *SOC Analyst (Tier 1)*
