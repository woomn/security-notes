# TryHackMe – Pre Security › How Websites Work

วันที่ / Date: 13 ธ.ค. 2026
Room ที่ทำ / Room: How Websites Work (How The Web Works) — ครบ 100% / completed

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [HTTP in Detail](2026-12-10-http-in-detail.md) · [DNS in Detail](2026-12-10-dns-in-detail.md) · [JavaScript: Simple Demo](2026-12-07-javascript-simple-demo.md)

---

## ➕ Task 1: How websites work / เว็บไซต์ทำงานยังไง

| Part | EN | TH |
|---|---|---|
| **Front End (client side)** | What runs in your browser: HTML, CSS and JavaScript. You can see and change all of it. | ส่วนที่รันในเบราว์เซอร์ของเรา: HTML, CSS, JavaScript เราเห็นและแก้ได้ทั้งหมด |
| **Back End (server side)** | Code and databases on the server that handle the request and build the response. You can't see it directly. | โค้ดและฐานข้อมูลบน server ที่รับ request แล้วสร้าง response ตอบกลับ เรามองไม่เห็นโดยตรง |

- **EN:** Browser sends a request → web server processes it (back end) → sends back HTML/CSS/JS → browser renders the page (front end).
- **TH:** เบราว์เซอร์ส่ง request → web server ประมวลผล (back end) → ส่ง HTML/CSS/JS กลับมา → เบราว์เซอร์แสดงผลเป็นหน้าเว็บ (front end)

> 🔐 **EN:** Anything sent to the front end is public. Secrets (passwords, API keys, business logic checks) must stay on the back end.
> **TH:** อะไรที่ส่งมาถึง front end ถือว่าเป็นของสาธารณะ ความลับ (รหัสผ่าน, API key, การตรวจสิทธิ์) ต้องอยู่ฝั่ง back end เท่านั้น

---

## ➕ Task 2: HTML

- **EN:** HTML (HyperText Markup Language) describes the **structure** of a page using **tags**. CSS = how it looks, JavaScript = how it behaves.
- **TH:** HTML คือภาษาที่บอก **โครงสร้าง** ของหน้าเว็บด้วย **tag** ส่วน CSS = หน้าตา, JavaScript = การทำงาน/โต้ตอบ

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Page Title</title>
  </head>
  <body>
    <h1>Example Heading</h1>
    <p>Example paragraph..</p>
    <img src="img/cat.jpg">
  </body>
</html>
```

| Tag | EN | TH |
|---|---|---|
| `<!DOCTYPE html>` | Tells the browser this is HTML5 | บอกเบราว์เซอร์ว่าเป็น HTML5 |
| `<html>` | Root element of the page | element หลักครอบทั้งหน้า |
| `<head>` | Info about the page (title, CSS links) | ข้อมูลของหน้า เช่น title, ลิงก์ CSS |
| `<body>` | What is shown on screen | เนื้อหาที่แสดงบนจอ |
| `<h1>`–`<h6>` | Headings, big → small | หัวข้อ ใหญ่ → เล็ก |
| `<p>` | Paragraph | ย่อหน้า |
| `<img src="...">` | Image; `src` = path to the file | รูปภาพ `src` = ที่อยู่ไฟล์ |
| `<button>` | Clickable button | ปุ่มกด |

**Attributes / แอตทริบิวต์**
- `class` — **EN:** groups elements for styling. **TH:** จัดกลุ่ม element เพื่อแต่ง CSS
- `id` — **EN:** a **unique** name for one element (used by JS). **TH:** ชื่อ **ไม่ซ้ำ** ของ element หนึ่งตัว (JS ใช้อ้างถึง)
- `src` / `href` — **EN:** where a resource or link points. **TH:** ที่อยู่ของไฟล์หรือลิงก์

> 💡 **EN:** A broken image is usually a wrong `src` path — check the file name and folder.
> **TH:** รูปไม่ขึ้นส่วนใหญ่เพราะ `src` ผิด ให้เช็กชื่อไฟล์และโฟลเดอร์

---

## ➕ Task 3: JavaScript

- **EN:** JavaScript makes pages **interactive** — it can change content without reloading. It runs inside `<script>` tags or from a `.js` file (`<script src="/location/of/javascript_file.js"></script>`).
- **TH:** JavaScript ทำให้หน้าเว็บ **โต้ตอบได้** เปลี่ยนเนื้อหาได้โดยไม่ต้องโหลดหน้าใหม่ เขียนใน `<script>` หรือโหลดจากไฟล์ `.js`

```html
<p id="demo">Hi</p>
<button onclick='document.getElementById("demo").innerHTML = "Button Clicked";'>Click Me!</button>
<script>
  document.getElementById("demo").innerHTML = "Hack the Planet";
</script>
```

- `document.getElementById("demo")` — **EN:** finds the element with `id="demo"`. **TH:** หา element ที่มี `id="demo"`
- `.innerHTML = "..."` — **EN:** replaces its content. **TH:** เปลี่ยนเนื้อหาข้างใน
- `onclick` — **EN:** runs code when clicked (an **event**). **TH:** รันโค้ดเมื่อถูกคลิก (เรียกว่า **event**)

> 🔐 **EN:** JS checks in the browser (e.g. "is this field empty?") are for convenience only. An attacker can turn off or edit JS, so the server must check again.
> **TH:** การตรวจด้วย JS ในเบราว์เซอร์ช่วยแค่ความสะดวก ผู้โจมตีปิดหรือแก้ JS ได้ server จึงต้องตรวจซ้ำเสมอ

---

## Task 4: Sensitive Data Exposure

**สรุป / Summary**
- **EN:** Sensitive Data Exposure happens when a website doesn't protect (or forgets to remove) sensitive **clear-text** information that users can see — most often in the **front-end source code**.
- **TH:** Sensitive Data Exposure คือกรณีที่เว็บไซต์ไม่ได้ป้องกัน (หรือลืมเอาออก) ข้อมูลสำคัญที่เป็น **clear-text** ทำให้ผู้ใช้มองเห็นได้ — ส่วนใหญ่เจอใน **source code ฝั่ง frontend**

**ประเด็นหลัก / Key points**
1. **EN:** You can see every HTML element/tag of a site with **View Page Source**.
   **TH:** เราดู HTML elements/tags ทั้งหมดของเว็บได้ผ่าน **View Page Source**
   - ➕ Shortcut: `Ctrl+U` (Windows/Linux) · `Cmd+Option+U` (Mac) · or type `view-source:` before the URL / หรือพิมพ์ `view-source:` หน้า URL
2. **EN:** Developers sometimes forget to remove login credentials, **hidden links** to private pages, or other sensitive data in HTML/JavaScript.
   **TH:** บางครั้งนักพัฒนาลืมลบ login credentials, **hidden link** ไปยังหน้าที่ไม่ควรเข้าถึง หรือข้อมูล sensitive อื่นๆ ที่ซ่อนใน HTML/JavaScript
3. **EN:** Attackers use this leaked data to go further — e.g. a temporary credential in an HTML comment lets them log in to other parts of the system, even the back end.
   **TH:** attacker เอาข้อมูลที่หลุดไปต่อยอดได้ เช่น เจอ credential ชั่วคราวใน comment ของ HTML แล้วเอาไป login เข้าส่วนอื่นของระบบ หรือแม้แต่ backend
4. **EN:** Lesson: one of the first steps in a web app security assessment is to **read the page source** for leaked credentials or hidden links.
   **TH:** บทเรียนสำคัญ: ขั้นแรกๆ ของการทำ security assessment เว็บแอป คือ **อ่าน page source** หา credential หรือ hidden link ที่หลุด

**ตัวอย่างในบทเรียน / Example from the room**
```html
<!-- TODO: remove test credentials admin:password123 -->
```
- **EN:** HTML comments (`<!-- ... -->`) are hidden on the page but still sent to every visitor.
- **TH:** comment ใน HTML (`<!-- ... -->`) ไม่แสดงบนหน้าเว็บ แต่ยังถูกส่งไปให้ทุกคนที่เข้าเว็บ

➕ **What to look for in source code / ควรหาอะไรใน source**
| Look for | EN | TH |
|---|---|---|
| `<!-- comments -->` | TODOs, test accounts, old notes | TODO, บัญชีทดสอบ, โน้ตเก่า |
| Hidden links / paths | `/admin`, `/backup`, `/dev`, `/api/...` | ลิงก์ไปหน้าลับ เช่น `/admin`, `/backup` |
| `.js` files | API keys, tokens, hard-coded passwords, API endpoints | API key, token, รหัสผ่านที่ฝังในโค้ด, endpoint ของ API |
| `<input type="hidden">` | Values the page sends silently (IDs, prices, roles) | ค่าที่ฟอร์มส่งไปแบบไม่แสดง (ID, ราคา, สิทธิ์) |
| Version numbers | e.g. `jquery-1.8.js` → search known CVEs | เวอร์ชันไลบรารี เอาไปค้นช่องโหว่ CVE ได้ |

> 🔐 ➕ Defender side / ฝั่งป้องกัน
> - **EN:** Never put secrets in front-end code. Remove comments and test accounts before release (build tools / minifiers can strip comments). Use secret scanners such as **gitleaks** in Git and CI.
>   **TH:** ห้ามใส่ความลับในโค้ด front end ลบ comment และบัญชีทดสอบก่อนขึ้นจริง (build tool / minifier ตัด comment ให้ได้) ใช้เครื่องมือสแกนความลับอย่าง **gitleaks** ใน Git และ CI
> - **EN:** Hiding a link is not access control — the server must check the user's permission on every page.
>   **TH:** การซ่อนลิงก์ไม่ใช่การป้องกันสิทธิ์ server ต้องตรวจสิทธิ์ผู้ใช้ทุกหน้า
> - **EN:** Reference names: OWASP Top 10 2017 **A3 Sensitive Data Exposure** (in 2021 it became **A02 Cryptographic Failures**); comments with secrets = **CWE-615**.
>   **TH:** ชื่ออ้างอิง: OWASP Top 10 ปี 2017 **A3 Sensitive Data Exposure** (ปี 2021 เปลี่ยนเป็น **A02 Cryptographic Failures**) ส่วนความลับใน comment = **CWE-615**

**คำถามท้ายบท / Task question:** เข้าเว็บไซต์ตัวอย่างแล้วหา password ที่ซ่อนอยู่ใน source code → ตอบผ่านแล้ว ✅ (ไม่ใส่คำตอบตามกฎของ repo / answer not published per repo rules)

---

## ➕ Task 5: HTML Injection

- **EN:** HTML Injection happens when a site shows **user input** on the page **without filtering (sanitising)** it. The attacker types HTML and the browser renders it as part of the page.
- **TH:** HTML Injection คือการที่เว็บเอา **ข้อมูลที่ผู้ใช้กรอก** มาแสดงบนหน้า **โดยไม่กรองก่อน** ผู้โจมตีพิมพ์ HTML เข้าไป แล้วเบราว์เซอร์แสดงผลเป็นส่วนหนึ่งของหน้าเว็บ

```html
<!-- The page does: "Welcome " + name -->
<!-- If name = <a href="http://hacker.com">Click here</a> -->
Welcome <a href="http://hacker.com">Click here</a>
```

- **EN:** Impact: fake links, fake login forms, changed page content. If `<script>` also works, it becomes **XSS** (Cross-Site Scripting), which is much worse.
- **TH:** ผลกระทบ: ลิงก์ปลอม, ฟอร์ม login ปลอม, เปลี่ยนหน้าตาเว็บ ถ้าใส่ `<script>` ได้ด้วยจะกลายเป็น **XSS** ซึ่งร้ายแรงกว่ามาก

> 🔐 Defender side / ฝั่งป้องกัน
> - **EN:** Golden rule: **never trust user input**. Encode output (`<` → `&lt;`, `>` → `&gt;`) and use `textContent` instead of `innerHTML` in JS.
>   **TH:** กฎทอง: **อย่าเชื่อ input จากผู้ใช้** ให้ encode ก่อนแสดง (`<` → `&lt;`) และใช้ `textContent` แทน `innerHTML` ใน JS

---

## Key takeaway / สรุป
- **Front end is public** — anything in HTML/JS/comments can be read by anyone / ทุกอย่างใน front end ใครก็อ่านได้
- **First recon step on a web app: View Page Source** / ขั้นแรกของการสำรวจเว็บ: ดู page source
- **Never trust user input** → HTML Injection / XSS / อย่าเชื่อ input → เกิด HTML Injection, XSS

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **exposure** | เอ็กซ์-โป-เชอร์ | การถูกเปิดเผย/หลุดออกไป |
| **clear-text** | เคลียร์-เท็กซ์ | ข้อความที่ไม่ได้เข้ารหัส อ่านได้ทันที |
| **credential** | คระ-เดน-เชิล | ข้อมูลยืนยันตัวตน เช่น username + password |
| **sanitise / sanitize** | แซ-นิ-ไทซ์ | กรอง/ทำความสะอาด input ก่อนใช้ |
| **inject / injection** | อิน-เจ็ค-ชั่น | การแทรกโค้ดหรือข้อมูลอันตรายเข้าไป |

## Quick self-check / ทบทวนตัวเอง
1. Front end vs back end — which one can the user read? / ฝั่งไหนผู้ใช้อ่านได้ → *front end*
2. Shortcut to view source on Mac? / ปุ่มลัดดู source บน Mac → *Cmd+Option+U*
3. Are HTML comments sent to visitors? / comment ใน HTML ถูกส่งไปให้ผู้ใช้ไหม → *ส่ง แค่ไม่แสดงบนหน้า*
4. Is hiding an `/admin` link enough protection? / ซ่อนลิงก์ `/admin` พอไหม → *ไม่พอ server ต้องตรวจสิทธิ์*
5. What makes HTML Injection possible? / อะไรทำให้เกิด HTML Injection → *แสดง input ผู้ใช้โดยไม่ sanitise*
