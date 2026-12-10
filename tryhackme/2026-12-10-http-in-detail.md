# TryHackMe – Pre Security › HTTP in Detail

วันที่ / Date: 10 ธ.ค. 2026
Room ที่ทำ / Room: HTTP in Detail (How The Web Works) — Task 2: Requests And Responses

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.
> Related / เกี่ยวข้อง: [DNS in Detail](2026-12-10-dns-in-detail.md) · [Packets & Frames](2026-12-09-packets-and-frames.md)

---

## Task 2: Requests And Responses

### URL (Uniform Resource Locator) / ส่วนประกอบของ URL
- **EN:** A URL tells the browser **how** and **where** to get a resource.
  **TH:** URL บอกเบราว์เซอร์ว่าจะไปเอาข้อมูล **ด้วยวิธีไหน** และ **จากที่ไหน**

```
http://user:password@tryhackme.com:80/view-room?id=1#task3
└┬─┘   └─────┬─────┘ └─────┬─────┘ └┬┘└───┬───┘└─┬─┘└─┬─┘
Scheme      User          Host    Port  Path  Query Fragment
                                             String
```

| Part / ส่วน | EN | TH |
|---|---|---|
| **Scheme** | Protocol to use: HTTP, HTTPS, FTP | โปรโตคอลที่ใช้ |
| **User** | Username/password for services that need login | username/password สำหรับบาง service ที่ต้องล็อกอิน |
| **Host** | Domain name or IP of the server | โดเมนหรือ IP ของ server |
| **Port** | Port to connect to (default: 80 = HTTP, 443 = HTTPS) | พอร์ตที่เชื่อมต่อ |
| **Path** | File name or location of the resource | ตำแหน่ง/ชื่อไฟล์ของ resource |
| **Query String** | Extra data sent with the path, e.g. `/blog?id=1` | ข้อมูลเสริมที่ส่งไปกับ path |
| **Fragment** | Points to a spot on the page (anchor link) | อ้างอิงตำแหน่งในหน้าเดียวกัน |

- ➕ **EN:** If the port is left out, the browser uses the **default** for the scheme (80 for HTTP, 443 for HTTPS). Several query parameters are joined with `&`: `?id=1&sort=new`.
  **TH:** ถ้าไม่ใส่พอร์ต เบราว์เซอร์จะใช้ **ค่าเริ่มต้น** ตาม scheme ถ้ามีหลายพารามิเตอร์ใน query string จะคั่นด้วย `&`
- ➕ **EN:** The **fragment is never sent to the server**; only the browser uses it to scroll the page.
  **TH:** **Fragment ไม่ถูกส่งไปที่ server** เบราว์เซอร์ใช้เองเพื่อเลื่อนไปยังส่วนนั้นของหน้า

---

### HTTP Request / คำขอ
```
GET / HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: https://tryhackme.com/

```
| Line / บรรทัด | EN | TH |
|---|---|---|
| `GET / HTTP/1.1` | **Method** + **path** + **HTTP version** | method + path + เวอร์ชัน HTTP |
| `Host` | Which website we want from this server | บอกว่าต้องการเว็บไซต์ไหน |
| `User-Agent` | Browser software and version | บอก browser และเวอร์ชันที่ใช้ |
| `Referer` | The page that linked to this one | หน้าที่ลิงก์มาหน้านี้ |
| *(blank line)* | A request **always ends with a blank line** | จบ request ด้วยบรรทัดว่างเสมอ |

- ➕ **Why `Host` matters / ทำไม Host สำคัญ — EN:** One server (one IP) can host many websites (**virtual hosting**). The `Host` header tells it which site to serve.
  **TH:** server เครื่องเดียว (IP เดียว) อาจมีหลายเว็บ (**virtual hosting**) header `Host` จึงบอกว่าเราต้องการเว็บไหน
- ➕ **EN:** "Referer" is a famous **misspelling** of "referrer" that stayed in the HTTP standard.
  **TH:** "Referer" สะกดผิดจาก "referrer" มาตั้งแต่แรก แต่ใช้ต่อในมาตรฐานจนถึงทุกวันนี้

### HTTP Response / คำตอบ
```
HTTP/1.1 200 OK
Server: nginx/1.15.8
Date: Fri, 09 Apr 2021 13:34:03 GMT
Content-Type: text/html
Content-Length: 98

<html> ... </html>
```
| Line / บรรทัด | EN | TH |
|---|---|---|
| `HTTP/1.1 200 OK` | HTTP version + **status code** (200 = success) | เวอร์ชัน HTTP + status code (200 = สำเร็จ) |
| `Server` | Web server software and version | ซอฟต์แวร์และเวอร์ชันของ server |
| `Date` | Server's current date/time | วันเวลาของ server |
| `Content-Type` | Type of data sent (HTML, image, video, PDF…) | ประเภทข้อมูลที่ส่งมา |
| `Content-Length` | Size of the body, so the client knows if it got everything | ขนาดข้อมูล ใช้เช็กว่าได้รับครบไหม |
| *(blank line)* | Then comes the **body** (the real content) | ตามด้วยบรรทัดว่าง แล้วจึงเป็นเนื้อหาจริง (body) |

- ➕ **Status code groups / กลุ่มของ status code** (รายละเอียดอยู่ใน Task ถัดไปของ Room):
  `1xx` info / แจ้งข้อมูล · `2xx` success / สำเร็จ · `3xx` redirect / ส่งต่อ · `4xx` client error / ฝั่งผู้ใช้ผิด (เช่น 404) · `5xx` server error / ฝั่ง server ผิด (เช่น 500)
- ➕ **EN:** `Content-Type` often also carries the charset: `text/html; charset=utf-8`.
  **TH:** `Content-Type` มักบอก charset ด้วย เช่น `text/html; charset=utf-8` (เชื่อมกับเรื่อง [Data Encoding](2026-12-07-data-encoding.md))

---

## ➕ Try it yourself / ลองเองในเครื่อง
```bash
curl -v https://tryhackme.com/     # บรรทัด ">" = request ที่ส่งไป, "<" = response header ที่ได้กลับมา
curl -I https://tryhackme.com/     # ดูเฉพาะ response header
```
- **EN:** Or open the browser's **DevTools → Network** tab, click a request and look at its headers.
  **TH:** หรือเปิด **DevTools → แท็บ Network** ในเบราว์เซอร์ แล้วคลิก request ใดก็ได้เพื่อดู header

---

> 🔐 ➕ Security angle / มุม Security
> - **Version disclosure — EN:** `Server: nginx/1.15.8` tells an attacker the exact software version, so they can search for known vulnerabilities (CVEs). Defenders often hide or shorten this header.
>   **TH:** `Server: nginx/1.15.8` บอกเวอร์ชันซอฟต์แวร์ชัดๆ ผู้โจมตีเอาไปค้นช่องโหว่ที่รู้จักแล้ว (CVE) ได้ ฝั่งป้องกันจึงมักซ่อนหรือย่อ header นี้
> - **Passwords in URLs — EN:** The `user:password@` part is visible in browser history, server logs and the Referer header. Never put credentials in a URL.
>   **TH:** ส่วน `user:password@` จะไปโผล่ในประวัติเบราว์เซอร์, log ของ server และ Referer ห้ามใส่รหัสผ่านใน URL
> - **Query strings are user input — EN:** Values like `?id=1` can be changed by anyone. Trying `?id=2` (someone else's data) is how **IDOR** bugs are found; injecting code into them leads to **SQL injection** and **XSS** (Phase 2 of my plan, PortSwigger).
>   **TH:** ค่าอย่าง `?id=1` ใครก็แก้ได้ ลองเปลี่ยนเป็น `?id=2` แล้วเห็นข้อมูลคนอื่น = ช่องโหว่ **IDOR** ส่วนการแทรกโค้ดลงไปนำไปสู่ **SQL injection** และ **XSS**
> - **Headers can be faked — EN:** `User-Agent`, `Referer` and `Host` are written by the client, so a server must never trust them blindly. Tools like **Burp Suite** let you edit any header before it's sent.
>   **TH:** `User-Agent`, `Referer` และ `Host` ฝั่ง client เป็นคนเขียน server จึงไม่ควรเชื่อโดยไม่ตรวจ เครื่องมืออย่าง **Burp Suite** แก้ header ได้ทุกตัวก่อนส่ง
> - **Plain HTTP (port 80) — EN:** Everything, including passwords, is sent as readable text. Anyone on the same network can read it with Wireshark. HTTPS encrypts it.
>   **TH:** HTTP ธรรมดาส่งทุกอย่างเป็นข้อความอ่านได้ รวมถึงรหัสผ่าน คนในเครือข่ายเดียวกันดักอ่านด้วย Wireshark ได้ HTTPS จึงเข้ารหัสไว้

---

## Answers / คำตอบท้าย Task 2
> ตรวจกับโจทย์ในหน้า Room อีกครั้ง / double-check against the room's questions
1. What HTTP protocol is being used in the above example? → **HTTP/1.1**
2. What response header tells the browser how much data to expect? → **Content-Length**

## Key takeaway / สรุป
- **URL** = scheme + user + host + port + path + query + fragment
- **Request** = method + path + version → headers → **blank line**
- **Response** = version + status code → headers → **blank line** → body
- **Headers come from whoever sends them**, so never trust them blindly / header ใครส่งก็เขียนเองได้ อย่าเชื่อโดยไม่ตรวจ

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **header** | เฮด-เดอร์ | ส่วนหัวของ request/response ที่บอกข้อมูลประกอบ |
| **body** | บอ-ดี้ | เนื้อหาจริงที่ส่งมา |
| **status code** | สเต-ทัส โค้ด | รหัสตัวเลขบอกผลของ request |
| **resource** | รี-ซอร์ส | สิ่งที่ขอจาก server เช่น หน้าเว็บ รูป ไฟล์ |
| ➕ **disclosure** | ดิส-โคล-เชอร์ | การเปิดเผยข้อมูล (มักใช้กับข้อมูลที่ไม่ควรหลุด) |

## Quick self-check / ทบทวนตัวเอง
1. Which URL part is never sent to the server? / ส่วนไหนของ URL ไม่ถูกส่งไป server → *fragment*
2. Default port for HTTPS? / พอร์ตเริ่มต้นของ HTTPS → *443*
3. Which header lets one IP host many websites? / header ไหนทำให้ IP เดียวมีหลายเว็บได้ → *Host*
4. What separates headers from the body? / อะไรคั่นระหว่าง header กับ body → *blank line*
5. Why is `Server: nginx/1.15.8` a risk? / ทำไม header นี้เสี่ยง → *บอกเวอร์ชัน ผู้โจมตีค้นช่องโหว่ได้*
