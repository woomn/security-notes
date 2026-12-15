# TryHackMe – Pre Security › Become a Hacker

วันที่ / Date: 15 ธ.ค. 2026
Room ที่ทำ / Room: Become a Hacker — Task 1–4 (Proactive Security, Finding Weaknesses, Exploitation, What's Next)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [The CIA Triad](2026-12-14-cia-triad.md) · [HTTP in Detail](2026-12-10-http-in-detail.md) · [How Websites Work](2026-12-13-how-websites-work.md) · [Cryptography Concepts](2026-12-15-cryptography-concepts.md)

---

## Big idea / ใจความสำคัญ
- **EN:** **Proactive security** means testing your own systems by trying to break into them, so you find the weaknesses **before** a real attacker does. In short: *"hack yourself before the bad guys hack you."*
- **TH:** **Proactive Security (ความปลอดภัยเชิงรุก)** คือการทดสอบระบบของเราเองอย่างเป็นระบบด้วยการพยายามเจาะเข้าไป เพื่อหาจุดอ่อน **ก่อน** ที่ผู้โจมตีตัวจริงจะเจอ พูดง่ายๆ คือ *"แฮกตัวเองก่อนที่คนร้ายจะแฮกเรา"*
- **EN:** In this context "hacking" means **penetration testing**: legal, ethical and structured.
- **TH:** "การแฮก" ในบริบทนี้หมายถึง **Penetration Testing** ซึ่งถูกกฎหมาย มีจริยธรรม และมีขั้นตอนชัดเจน

### The attacker's questions / คำถามที่ต้องถามเสมอ
| EN | TH |
|---|---|
| What is exposed? | มีอะไรเปิดเผยสู่ภายนอกบ้าง |
| What can be accessed? | เข้าถึงอะไรได้บ้าง |
| What does the system assume? | ระบบตั้งสมมติฐานอะไรไว้ (เช่น "ไม่มีใครรู้ URL หน้า admin หรอก") |

➕ **Reactive vs Proactive / เชิงรับ vs เชิงรุก**
- **EN:** Reactive = respond after an attack happens (incident response). Proactive = look for holes before an attack (pentest, vulnerability scanning, red teaming). A good organisation needs both.
- **TH:** เชิงรับ = ตอบสนองหลังโดนโจมตีแล้ว (Incident Response) เชิงรุก = หาช่องโหว่ก่อนโดนโจมตี (Pentest, สแกนช่องโหว่, Red Team) องค์กรที่ดีต้องมีทั้งสองแบบ

---

## Key terms / ศัพท์สำคัญ
| Term | EN | TH |
|---|---|---|
| **Penetration Testing (Pentest)** | An authorised, structured test that tries to break into a system to find weaknesses. | การทดสอบเจาะระบบที่ได้รับอนุญาตและมีขั้นตอน เพื่อหาจุดอ่อน |
| **Red Teaming** | A structured, authorised attack simulation that tests real-world risk (people, process and technology). | การจำลองการโจมตีแบบมีโครงสร้างและได้รับอนุญาต เพื่อทดสอบความเสี่ยงในโลกจริง |
| **Vulnerability** | A weakness or flaw an attacker can take advantage of. | ช่องโหว่ จุดอ่อน/ข้อบกพร่องในระบบที่ผู้โจมตีใช้ประโยชน์ได้ |
| **Exploit** | The technique or code used to take advantage of a vulnerability to get a result (e.g. access restricted data). | เทคนิคหรือโค้ดที่ใช้ "เจาะ" ช่องโหว่ให้ได้ผลลัพธ์ที่ต้องการ |
| **Scope** | What you are allowed to test. Anything outside it is off-limits. | ขอบเขตที่ได้รับอนุญาตให้ทดสอบ นอกขอบเขตห้ามแตะ |
| ➕ **Rules of Engagement (RoE)** | The written agreement: scope, allowed techniques, test dates/times, contacts. | ข้อตกลงเป็นลายลักษณ์อักษร: ขอบเขต วิธีที่อนุญาต วันเวลาทดสอบ และผู้ติดต่อ |
| ➕ **Threat / Risk** | Threat = something that could cause harm. Risk = how likely × how bad. | Threat = สิ่งที่อาจทำให้เกิดความเสียหาย, Risk = โอกาสเกิด × ความรุนแรง |
| ➕ **Credentials** | Login details: username + password (or key/token). | ข้อมูลเข้าสู่ระบบ เช่น username + password |
| ➕ **Authentication** | Proving who you are (logging in). | การยืนยันตัวตน (เช่น การ login) |
| ➕ **Dictionary attack** | Trying passwords from a list of common/leaked passwords. | การเดารหัสผ่านจากรายการรหัสที่คนใช้บ่อยหรือเคยหลุด |
| ➕ **Brute force** | Trying every possible combination. | การลองทุกความเป็นไปได้ |

> ⭐ **Golden rule / กฎทอง — EN:** Always get **written permission** first. Permission is the only thing that separates an ethical hacker from a cybercriminal. **TH:** ต้องได้รับ **อนุญาตเป็นลายลักษณ์อักษร** ก่อนเสมอ นี่คือสิ่งเดียวที่แยก Ethical Hacker ออกจากอาชญากรไซเบอร์ (ในไทยการเข้าถึงระบบโดยไม่ได้รับอนุญาตผิด พ.ร.บ.คอมพิวเตอร์ฯ)

➕ **Pentest vs Vulnerability Assessment vs Red Team**
| | Vulnerability Assessment | Penetration Test | Red Team |
|---|---|---|---|
| **Goal / เป้าหมาย** | List as many weaknesses as possible / หาช่องโหว่ให้ได้มากที่สุด | Prove weaknesses can be exploited / พิสูจน์ว่าเจาะได้จริง | Test if the defenders detect & respond / ทดสอบว่าทีมป้องกันจับได้ไหม |
| **How / วิธี** | Mostly automated scanners / ใช้สแกนเนอร์เป็นหลัก | Manual + tools, in a defined scope / ทำมือ + เครื่องมือ ในขอบเขตที่กำหนด | Stealthy, real-attacker style, often long / แอบเนียนแบบคนร้ายจริง ใช้เวลานาน |
| **Defenders know? / ทีมป้องกันรู้ไหม** | Yes / รู้ | Usually yes / ส่วนใหญ่รู้ | Usually no / ส่วนใหญ่ไม่รู้ |

➕ **Pentest phases / ขั้นตอนของ Pentest**
1. **Planning & scoping** – agree scope & RoE / ตกลงขอบเขต
2. **Reconnaissance** – gather info / เก็บข้อมูลเป้าหมาย
3. **Enumeration & scanning** – find pages, ports, services (← Task 2) / หาหน้าเว็บ พอร์ต บริการ
4. **Exploitation** – use the weakness (← Task 3) / ใช้ประโยชน์จากช่องโหว่
5. **Post-exploitation** – what else can be reached? / เข้าถึงอะไรต่อได้อีก
6. **Reporting** – explain findings, impact (CIA) and fixes / เขียนรายงาน ผลกระทบ และวิธีแก้

---

## Task 2 – Finding Weaknesses / การค้นหาจุดอ่อน
**Scenario / สถานการณ์:** Mike is about to launch `onlineshop.thm` and asks us to check it for weaknesses before it goes live (he gave permission = in scope).
**TH:** ไมค์กำลังจะเปิดเว็บ `onlineshop.thm` และขอให้เราช่วยหาช่องโหว่ก่อนเปิดจริง (เจ้าของอนุญาตแล้ว = อยู่ใน scope)

### 1) Manual / วิธีทำมือ
- **EN:** Guess common page names and add them to the URL, looking for pages that should not be public.
- **TH:** เดาชื่อหน้าที่พบบ่อยแล้วพิมพ์ต่อท้าย URL เพื่อหาหน้าที่ไม่ควรเปิดเผยสู่สาธารณะ
```
http://www.onlineshop.thm/sitemap
http://www.onlineshop.thm/mail
http://www.onlineshop.thm/register
http://www.onlineshop.thm/login
http://www.onlineshop.thm/admin
```
- ➕ Also worth checking / ควรลองด้วย: `/robots.txt` (often lists paths the owner wants hidden / มักบอก path ที่เจ้าของไม่อยากให้ค้นเจอ), `/backup`, `/.git/`, `/dev`, `/test`

### 2) Automated / วิธีอัตโนมัติ – Gobuster
- **EN:** Gobuster takes every word in a wordlist, adds it to the URL, sends a request, and reports which ones exist. Fast and covers far more than guessing by hand.
- **TH:** Gobuster เอาทุกคำใน wordlist มาต่อท้าย URL ส่ง request ไป แล้วรายงานว่าหน้าไหนมีอยู่จริง เร็วและครอบคลุมกว่าเดาเองมาก
```bash
gobuster dir --url http://www.onlineshop.thm/ -w /usr/share/wordlists/dirbuster/directory-list.txt
```
| Part | EN | TH |
|---|---|---|
| `dir` | Directory/file enumeration mode | โหมดไล่หาไดเรกทอรี/ไฟล์ |
| `--url` (`-u`) | Target to scan | เป้าหมายที่จะสแกน |
| `-w` | Wordlist used to guess names | wordlist ที่ใช้เดาชื่อไฟล์/โฟลเดอร์ |
| ➕ `-x php,txt,html` | Also try these file extensions | ลองนามสกุลไฟล์เหล่านี้ด้วย |
| ➕ `-t 50` | Number of threads (speed) | จำนวน thread (ความเร็ว) |

➕ **Reading the results / อ่านผลลัพธ์** (HTTP status codes, see [HTTP in Detail](2026-12-10-http-in-detail.md))
| Code | Meaning (EN) | ความหมาย (TH) |
|---|---|---|
| **200** | Page exists and is readable | มีหน้านี้และเปิดอ่านได้ |
| **301 / 302** | Redirect (often to a login page) | ถูกส่งต่อ (มักไปหน้า login) |
| **401 / 403** | Exists but access denied → interesting! | มีอยู่จริงแต่ห้ามเข้า → น่าสนใจ! |
| **404** | Not found (Gobuster hides these) | ไม่มี (Gobuster ไม่แสดง) |

➕ **Note / หมายเหตุ:** Wordlist paths differ per machine. On Kali, try `ls /usr/share/wordlists/` (e.g. `dirb/common.txt` is small and fast). / path ของ wordlist แต่ละเครื่องไม่เหมือนกัน บน Kali ลอง `ls /usr/share/wordlists/`

---

## Task 3 – Exploiting Weaknesses / การใช้ประโยชน์จากจุดอ่อน
- **EN:** Finding a hidden page (e.g. `/login` or `/admin`) is not the end. Next, try to actually get in, for example by guessing the password or using a flaw you found.
- **TH:** การเจอหน้าที่ซ่อนอยู่ (เช่น `/login`, `/admin`) ยังไม่จบ ขั้นต่อไปคือลองเข้าไปให้ได้จริง เช่น เดารหัสผ่าน หรือใช้ช่องโหว่ที่เจอ

➕ **How a dictionary attack on a login page works / Dictionary attack ทำงานอย่างไร**
```
username: admin   (common default / ชื่อที่ใช้บ่อย)
password: try each word in the list →  123456, password, admin, qwerty, ...
         → wrong, wrong, wrong ... ✅ login success
```
- **EN:** It works because people pick weak or common passwords, and the site does not limit how many times you can try.
- **TH:** ได้ผลเพราะคนชอบตั้งรหัสง่ายหรือซ้ำกับคนอื่น และเว็บไม่จำกัดจำนวนครั้งที่ลอง
- ➕ Common wordlist / wordlist ที่นิยม: `rockyou.txt` (millions of real leaked passwords / รหัสที่หลุดจริงหลายล้านรายการ)
- ➕ Tools you'll meet later / เครื่องมือที่จะเจอต่อไป: **Hydra**, **Burp Suite Intruder** (Phase 2–3 ของแผน)

➕ **Dictionary vs Brute force**
| | Dictionary | Brute force |
|---|---|---|
| **Tries / ลองอะไร** | Words from a list / คำจากรายการ | Every combination / ทุกการผสม |
| **Speed / ความเร็ว** | Fast / เร็ว | Very slow for long passwords / ช้ามากถ้ารหัสยาว |
| **Beats / ชนะรหัสแบบไหน** | Common passwords / รหัสยอดนิยม | Short passwords / รหัสสั้น |

➕ **Link to the CIA Triad / เชื่อมกับ CIA Triad:** Getting into `/admin` with a guessed password breaks **Confidentiality** (see private data) and possibly **Integrity** (change products/prices). This is how you explain impact in a pentest report. / เข้า `/admin` ได้ด้วยรหัสที่เดา = ทำลาย Confidentiality และอาจทำลาย Integrity (แก้สินค้า/ราคาได้) ใช้อธิบายผลกระทบในรายงาน

---

## Task 4 – What's Next / ไปต่ออย่างไร
**Careers / เส้นทางอาชีพ**
| Role | EN | TH |
|---|---|---|
| **Penetration Tester / Ethical Hacker** | Tests systems within a scope and writes reports. | ทดสอบเจาะระบบตามขอบเขตและเขียนรายงาน |
| **Vulnerability Researcher** | Finds new, unknown bugs in software. | ค้นหาช่องโหว่ใหม่ที่ยังไม่มีใครรู้ในซอฟต์แวร์ |
| **Red Team Operator** | Simulates real attackers to test the whole organisation. | จำลองคนร้ายจริงเพื่อทดสอบทั้งองค์กร |
| ➕ **Bug Bounty Hunter** | Finds bugs in public programs (HackerOne, Bugcrowd) for rewards. | ล่าบั๊กในโปรแกรมที่เปิดรับ เพื่อรับเงินรางวัล |

**Recommended next / แนะนำเรียนต่อ**
- Room: **Become a Defender** (Blue Team side / ฝั่ง Blue Team)
- Paths: **Cybersecurity 101**, **Junior Penetration Tester**, **SOC Level 1**

---

## 🔐 Security angle / มุม Security
> - **Red team / ฝั่งโจมตี — EN:** Enumeration is where most findings start: run Gobuster (or ffuf) on every web target, check `robots.txt`, and pay attention to 401/403 results. Always confirm the target is **in scope** first.
>   **TH:** ช่องโหว่ส่วนใหญ่เริ่มจากการ enumerate: รัน Gobuster (หรือ ffuf) กับทุกเว็บเป้าหมาย ดู `robots.txt` และสนใจผล 401/403 แต่ต้องเช็กก่อนเสมอว่าเป้าหมายอยู่ใน **scope**
> - **Blue team / ฝั่งป้องกัน — EN:** A hidden URL is not security (security through obscurity). Protect admin pages with strong authentication + **MFA**, limit login attempts (**rate limiting / account lockout**), restrict `/admin` to internal IPs or VPN, and alert on many 404s or failed logins from one IP, which is what Gobuster and dictionary attacks look like in logs.
>   **TH:** การซ่อน URL ไม่ใช่ความปลอดภัย ให้ป้องกันหน้า admin ด้วยรหัสที่แข็งแรง + **MFA**, จำกัดจำนวนครั้ง login (**rate limiting / account lockout**), ให้เข้า `/admin` ได้เฉพาะ IP ภายในหรือ VPN และตั้งแจ้งเตือนเมื่อมี 404 หรือ login ผิดจำนวนมากจาก IP เดียว เพราะนั่นคือหน้าตาของ Gobuster และ dictionary attack ใน log

---

## Answers / คำตอบ
- ใส่คำตอบของแต่ละ Task ตรงนี้หลังทำเสร็จ (ไม่ใส่ flag ตามกฎของ repo) / Add task answers here (flags not published per repo rules)

## Key takeaway / สรุป
- **Proactive = find holes before attackers do** / เชิงรุก = หาช่องโหว่ก่อนคนร้าย
- **No permission = crime. Stay in scope.** / ไม่ได้รับอนุญาต = ผิดกฎหมาย อยู่ใน scope เสมอ
- **Vulnerability = the weakness; Exploit = how you use it** / Vulnerability คือจุดอ่อน Exploit คือวิธีใช้มัน
- **Enumerate (Gobuster) → Exploit (e.g. dictionary attack) → Report** / หา → เจาะ → รายงาน
- **Hiding a page is not protecting it** / ซ่อนหน้าไม่ได้แปลว่าปลอดภัย

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **proactive** | โปร-แอค-ทีฟ | เชิงรุก ลงมือก่อนเกิดปัญหา |
| **vulnerability** | วัล-เนอ-ระ-บิล-ลิ-ตี้ | ช่องโหว่ จุดอ่อน |
| **exploit** | เอ็กซ์-ปลอยต์ | ใช้ประโยชน์จากช่องโหว่ / โค้ดที่ใช้เจาะ |
| **scope** | สโคป | ขอบเขตที่ได้รับอนุญาต |
| **enumeration** | อี-นิว-เมอ-เร-ชั่น | การไล่สำรวจหาข้อมูลทีละรายการ |
| **authorised** | ออ-เธอ-ไรซด์ | ได้รับอนุญาต |

## Quick self-check / ทบทวนตัวเอง
1. What separates an ethical hacker from a criminal? / อะไรแยก Ethical Hacker กับอาชญากร → *Permission (written authorisation) and staying in scope*
2. Vulnerability vs exploit? / ต่างกันอย่างไร → *Vulnerability = the weakness; exploit = the technique that uses it*
3. What does `-w` do in Gobuster? / `-w` ทำอะไร → *Sets the wordlist*
4. Gobuster shows `/admin (Status: 403)`. Is that useful? / มีประโยชน์ไหม → *Yes: the page exists but is protected, worth investigating*
5. Name 2 defences against dictionary attacks. / การป้องกัน 2 อย่าง → *MFA, rate limiting / account lockout (also strong passwords)*
