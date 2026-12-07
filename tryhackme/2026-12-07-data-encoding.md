# TryHackMe – Pre Security › Data Encoding

วันที่ / Date: 7 ธ.ค. 2026
Room ที่ทำ / Room: Data Encoding – Task 3: Unicode

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.

---

## ➕ Big picture / ภาพรวม
- **EN:** Computers only store numbers (bytes). A **character encoding** is the agreed table that says which number means which character. If the writer and the reader use different tables, the text comes out wrong.
- **TH:** คอมพิวเตอร์เก็บได้แค่ตัวเลข (byte) **character encoding** คือตารางที่ตกลงกันว่าเลขไหนแทนตัวอักษรอะไร ถ้าฝั่งเขียนกับฝั่งอ่านใช้ตารางคนละอัน ตัวอักษรจะเพี้ยน

| Term | EN | TH |
|---|---|---|
| **Character** | An abstract letter/symbol, e.g. `A`, `ก`, `🔥` | ตัวอักษรหรือสัญลักษณ์ |
| **Code point** | The unique number Unicode gives a character, written `U+XXXX` | หมายเลขประจำตัวอักษรใน Unicode |
| **Encoding** | The rule that turns a code point into bytes (UTF-8, UTF-16, UTF-32) | วิธีแปลงหมายเลขเป็น byte เพื่อเก็บหรือส่ง |
| **Decoding** | Bytes → characters again | แปลง byte กลับเป็นตัวอักษร |

---

## The problem with ASCII / ปัญหาของ ASCII
- **EN:** ASCII uses **7 bits → 128 characters**: English letters, digits, basic punctuation and control characters. No `ñ`, `€`, `あ`, `ب` or Thai.
- **TH:** ASCII ใช้ **7 บิต จึงมีได้แค่ 128 ตัว** คือภาษาอังกฤษ ตัวเลข เครื่องหมายพื้นฐาน และตัวควบคุม ไม่มี `ñ`, `€`, `あ`, `ب` และไม่มีภาษาไทย
- **Extended ASCII — EN:** Uses the 8th bit for 128 more characters, but every region made its own version (ISO-8859-1, ISO-8859-2, Windows-1252 …), so the same byte means different things.
  **TH:** ใช้บิตที่ 8 เพิ่มอีก 128 ตัว แต่แต่ละภูมิภาคทำชุดของตัวเอง byte เดียวกันจึงแปลได้ต่างกัน
- **Example / ตัวอย่าง:** `Ø` saved as ISO-8859-1 is byte `0xD8`; opened as ISO-8859-2, byte `0xD8` = `Ř`.
  **Rule / กฎ:** open a file with the **same encoding it was saved with**. / ต้องเปิดไฟล์ด้วย encoding เดียวกับตอนบันทึก
- ➕ **Thai example / ตัวอย่างภาษาไทย — EN:** Thai had its own 8-bit encoding, **TIS-620** (Windows-874). `ก` = `0xA1` there. Old Thai files or websites opened with the wrong encoding show garbage.
  **TH:** ภาษาไทยเคยมี encoding 8 บิตของตัวเองคือ **TIS-620** (Windows-874) ในชุดนี้ `ก` = `0xA1` ไฟล์หรือเว็บไทยเก่าๆ ถ้าเปิดผิด encoding จะเป็นภาษาต่างดาว
- **EN:** Other languages need far more characters: about 2,136 Jōyō Kanji in common Japanese use, and the Chinese standard GB 18030-2022 defines 87,887 characters, before even counting emoji.
  **TH:** ภาษาอื่นมีตัวอักษรมากกว่าอังกฤษมาก เช่น Kanji ที่ใช้ทั่วไปในญี่ปุ่น 2,136 ตัว, มาตรฐานจีน GB 18030-2022 กำหนดไว้ 87,887 ตัว ยังไม่นับ emoji

### ➕ Mojibake / ตัวอักษรเพี้ยน
- **EN:** *Mojibake* (文字化け) = garbled text from decoding with the wrong encoding. Thai UTF-8 text read as Latin-1:
  **TH:** *Mojibake* คือข้อความเพี้ยนจากการ decode ผิด encoding เช่นข้อความไทยแบบ UTF-8 แต่อ่านเป็น Latin-1:
```
สวัสดี  →  à¸ªà¸§à¸±à¸ªà¸à¸µ
```
- **EN:** Seeing lots of `à¸` = Thai UTF-8 read as Latin-1. Seeing `�` = bytes that are invalid in the chosen encoding.
  **TH:** ถ้าเห็น `à¸` เยอะๆ คือภาษาไทย UTF-8 ที่ถูกอ่านเป็น Latin-1 ถ้าเห็น `�` คือ byte ที่ไม่ถูกต้องใน encoding ที่เลือก

---

## Unicode
- **EN:** One universal standard that gives **every character in every language, modern and historic, a unique code point**. No more choosing an encoding per language, and many languages can sit in one file.
- **TH:** มาตรฐานสากลที่ให้ **หมายเลขเฉพาะ (code point) กับทุกตัวอักษรในทุกภาษา ทั้งปัจจุบันและอดีต** ไม่ต้องเลือก encoding ตามภาษาอีก และใส่หลายภาษาในไฟล์เดียวได้
- Examples / ตัวอย่าง: `U+0041 = A`, `U+03A9 = Ω`, `U+3042 = あ`, ➕ `U+0E01 = ก`
- ➕ **EN:** The first 128 code points (`U+0000`–`U+007F`) are exactly ASCII. Thai lives in the block `U+0E00`–`U+0E7F`.
  **TH:** 128 ตัวแรกของ Unicode คือ ASCII เป๊ะๆ ส่วนภาษาไทยอยู่ช่วง `U+0E00`–`U+0E7F`
- **EN:** Unicode 17.0 (Sept 2025) is the current version, with roughly 160,000 characters (the room rounds it to about 157,000), plus close to 4,000 emoji including emoji sequences.
  **TH:** Unicode 17.0 (ก.ย. 2025) เป็นเวอร์ชันล่าสุด มีราว 160,000 ตัว (ใน Room ปัดไว้ราว 157,000) และ emoji รวม sequence เกือบ 4,000 ตัว
- ➕ **Emoji sequence — EN:** Some emoji are several code points joined by an invisible **Zero Width Joiner** (`U+200D`), e.g. 👨‍💻 = 👨 + ZWJ + 💻. One "character" on screen can be many code points.
  **TH:** emoji บางตัวคือหลาย code point ต่อกันด้วย **Zero Width Joiner** (`U+200D`) ที่มองไม่เห็น เช่น 👨‍💻 = 👨 + ZWJ + 💻 ตัวเดียวบนจอจึงอาจเป็นหลาย code point

---

## UTF-8 / UTF-16 / UTF-32
- **EN:** Unicode only gives numbers. UTF-8/16/32 are the ways to **store those numbers as bytes**.
- **TH:** Unicode แค่ให้หมายเลข ส่วน UTF-8/16/32 คือวิธี **เก็บหมายเลขนั้นเป็น byte**

| Encoding | Size per character / ขนาดต่อตัว | Key point / จุดเด่น |
|---|---|---|
| **UTF-8** | 1–4 bytes (variable / ผันแปร) | Most used on the web (~98% of sites). ASCII stays 1 byte, so it is ASCII-compatible. / นิยมที่สุดบนเว็บ ตัว ASCII ยังใช้ 1 byte เท่าเดิม |
| **UTF-16** | 2 or 4 bytes | Common characters use 2 bytes; rare ones like emoji use a **surrogate pair** (2 units × 2 bytes). Used inside Windows, Java, JavaScript. / ตัวทั่วไป 2 byte ตัวหายากใช้ surrogate pair ➕ ใช้ภายใน Windows, Java, JavaScript |
| **UTF-32** | 4 bytes (fixed / คงที่) | Simplest but most wasteful; pads with zeros to 32 bits. / ง่ายสุดแต่เปลืองสุด เติม 0 ข้างหน้าให้ครบ 32 บิต |

### Byte examples / ตัวอย่าง byte จริง
| Char | Code point | UTF-8 | UTF-16 (BE) | UTF-32 (BE) |
|---|---|---|---|---|
| `A` | U+0041 | `41` (1 byte) | `0041` | `00000041` |
| `Ω` | U+03A9 | `CE A9` (2) | `03A9` | `000003A9` |
| ➕ `ก` | U+0E01 | `E0 B8 81` (3) | `0E01` | `00000E01` |
| `あ` | U+3042 | `E3 81 82` (3) | `3042` | `00003042` |
| `🔥` | U+1F525 | `F0 9F 94 A5` (4) | `D83D DD25` (surrogate pair) | `0001F525` |

- ➕ **EN:** Thai is **3 bytes per character in UTF-8** but 1 byte in TIS-620, so Thai UTF-8 files are about 3× bigger. That is the price of supporting every language.
  **TH:** ภาษาไทยใช้ **3 byte ต่อตัวใน UTF-8** แต่ใช้แค่ 1 byte ใน TIS-620 ไฟล์ไทยแบบ UTF-8 จึงใหญ่กว่าราว 3 เท่า แลกกับการรองรับทุกภาษา

### ➕ How UTF-8 packs bits / UTF-8 แบ่งบิตยังไง
| Code point range | Bytes | Bit pattern (`x` = bits of the code point) | Usable bits |
|---|---|---|---|
| U+0000 – U+007F | 1 | `0xxxxxxx` | 7 |
| U+0080 – U+07FF | 2 | `110xxxxx 10xxxxxx` | 11 |
| U+0800 – U+FFFF | 3 | `1110xxxx 10xxxxxx 10xxxxxx` | 16 |
| U+10000 – U+10FFFF | 4 | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` | 21 |

- **EN:** The leading `110` / `1110` / `11110` says how many bytes follow; every continuation byte starts with `10`. These marker bits are the "cost" that makes UTF-8 self-describing.
  **TH:** บิตนำหน้า `110` / `1110` / `11110` บอกว่าตัวนี้ยาวกี่ byte ส่วน byte ที่ต่อท้ายขึ้นต้นด้วย `10` เสมอ บิตบอกโครงสร้างพวกนี้คือส่วนที่ "เสียไป" ในแต่ละ byte

### Why does 🔥 need 4 bytes? / ทำไม 🔥 ต้องใช้ 4 byte
- **EN:** `U+1F525` = `1 1111 0101 0010 0101` = **17 bits**.
  - **UTF-16:** one 16-bit unit holds at most `U+FFFF`, so it is stored as a surrogate pair `D83D DD25` (4 bytes).
  - **UTF-8:** 3 bytes carry only 16 usable bits (table above), so 17 bits need the 4-byte form (21 usable bits).
- **TH:** `U+1F525` มี **17 บิต**
  - **UTF-16:** 1 หน่วย (16 บิต) เก็บได้สูงสุด `U+FFFF` จึงต้องใช้ 2 หน่วยต่อกัน `D83D DD25` = 4 byte
  - **UTF-8:** 3 byte เก็บข้อมูลได้แค่ 16 บิต (ดูตารางด้านบน) 17 บิตจึงต้องใช้แบบ 4 byte

### ➕ Endianness & BOM
- **EN:** UTF-16/32 units are more than 1 byte, so byte order matters: **Big Endian** (`30 42`) vs **Little Endian** (`42 30`, what Windows uses). A **BOM** (Byte Order Mark, `U+FEFF`) at the start of a file tells which: `FE FF` = UTF-16 BE, `FF FE` = UTF-16 LE, `EF BB BF` = UTF-8 with BOM.
- **TH:** UTF-16/32 มีหน่วยละหลาย byte จึงต้องรู้ลำดับ byte: **Big Endian** (`30 42`) หรือ **Little Endian** (`42 30` ที่ Windows ใช้) **BOM** (`U+FEFF`) ที่ต้นไฟล์บอกว่าเป็นแบบไหน: `FE FF` = UTF-16 BE, `FF FE` = UTF-16 LE, `EF BB BF` = UTF-8 แบบมี BOM
- **EN:** Seeing `ï»¿` at the start of a text = a UTF-8 BOM read as Latin-1. It can break scripts (`#!/bin/bash` fails) and CSV headers.
  **TH:** ถ้าเห็น `ï»¿` ต้นข้อความ คือ UTF-8 BOM ที่ถูกอ่านเป็น Latin-1 ทำให้ script (`#!/bin/bash`) หรือหัวคอลัมน์ CSV พังได้

---

## Practice in the room / แบบฝึกหัดท้าย Task
> ลองทำเองในเว็บของ Room ก่อน แล้วค่อยเลื่อนดูเฉลย / Try it on the room's site first, then check.
> **How / วิธี:** click **View Site**, then copy and paste the character or code. If copy/paste fails, use the system character picker (Windows: `Win + .` / Mac: `Ctrl + Cmd + Space`).

| # | Question | Answer / เฉลย | Note |
|---|---|---|---|
| 1 | UTF-32 of 😌 | **`0001F60C`** | U+1F60C padded to 32 bits / เติม 0 ให้ครบ 32 บิต |
| 2 | UTF-16 of シ (shi) | **`30B7`** | ⚠️ ツ (tsu) = `30C4`, a different character / คนละตัวกัน |
| 3 | Character for `U+2615` | **☕** | HOT BEVERAGE |
| 4 | Character for `U+2658` | **♘** | WHITE CHESS KNIGHT |

> The site may show the answer with spaces or a different letter case. Type it exactly the way the room's site shows it.
> ถ้าเว็บแสดงแบบมีช่องว่างหรือตัวพิมพ์เล็ก/ใหญ่ต่างไป ให้ตอบตามรูปแบบที่เว็บแสดง

---

> 🔐 Security angle / มุม Security
> - **Homoglyph / IDN phishing — EN:** Different code points can look identical: Latin `a` (U+0061) vs Cyrillic `а` (U+0430). Attackers register `аpple.com` with the Cyrillic letter; browsers show it as **punycode** `xn--pple-43d.com` to expose it.
>   **TH:** ตัวอักษรต่าง code point แต่หน้าตาเหมือนกัน เช่น `a` ละติน กับ `а` ซีริลลิก ผู้โจมตีจดโดเมนหลอกแบบนี้ browser จึงแสดงเป็น **punycode** (`xn--…`) ให้รู้ตัว
> - **RTLO filename spoofing — EN:** The invisible Right-to-Left Override (`U+202E`) flips text after it: `invoice‮fdp.exe` displays as `invoiceexe.pdf`. A classic malware trick in email attachments.
>   **TH:** ตัวกลับทิศ `U+202E` ที่มองไม่เห็น ทำให้ไฟล์ `.exe` ดูเหมือน `.pdf` เป็นเทคนิคมัลแวร์ในไฟล์แนบอีเมล
> - **Filter bypass — EN:** A web filter that checks for `'` or `../` in one form may miss another form: URL-encoded UTF-8 (`%E0%B8%81` = `ก`), full-width characters (`＜` U+FF1C) that get **normalised** to `<` later, or old "overlong" UTF-8 (`%C0%AF` for `/`). Rule for defenders: **decode and normalise first, then validate**.
>   **TH:** ตัวกรองที่เช็ก `'` หรือ `../` แบบเดียวอาจหลุดแบบอื่น เช่น URL-encoded UTF-8, ตัวอักษรแบบเต็มความกว้าง (`＜`) ที่ระบบแปลงกลับเป็น `<` ทีหลัง หรือ overlong UTF-8 แบบเก่า (`%C0%AF` = `/`) ฝั่งป้องกันต้อง **decode และ normalise ก่อน แล้วค่อยตรวจ**
> - **Encoding ≠ encryption — EN:** Anyone can decode UTF-8, Base64 or hex. They hide nothing. **TH:** encoding ไม่ใช่การเข้ารหัส ใครก็ decode ได้ ไม่ได้ปกป้องข้อมูล
> - ➕ Tools / เครื่องมือ:
>   - Python: `ord('ก')` → `3585` (`hex` → `0xe01`), `chr(0x2615)` → `☕`, `'ก'.encode('utf-8')` → `b'\xe0\xb8\x81'`, `b'\xe0\xb8\x81'.decode('utf-8')`
>   - Linux: `echo -n 'ก' | xxd`, `file -i notes.txt` (shows the encoding / ดู encoding), `iconv -f TIS-620 -t UTF-8 old.txt`
>   - CyberChef: "To Hex", "Encode text", "Escape Unicode Characters"

### ➕ Quick recap / สรุปสั้น
- ASCII = 7 bits, 128 characters. Extended ASCII = regional 8-bit sets that clash (`Ø` → `Ř`). / ASCII มี 128 ตัว ชุด 8 บิตแต่ละภูมิภาคชนกัน
- Unicode = one code point for every character (`U+0041 = A`, `U+0E01 = ก`). / ทุกตัวอักษรมีหมายเลขเดียว
- UTF-8 = 1–4 bytes, ASCII-compatible, the web standard; Thai = 3 bytes. / มาตรฐานเว็บ ภาษาไทยใช้ 3 byte
- UTF-16 = 2 or 4 bytes (surrogate pairs). UTF-32 = always 4 bytes. / UTF-16 ใช้ 2 หรือ 4 byte, UTF-32 ใช้ 4 byte เสมอ
- 🔥 (17 bits) needs 4 bytes in both UTF-8 and UTF-16. / 🔥 มี 17 บิต จึงใช้ 4 byte ทั้งสองแบบ
- Wrong encoding = mojibake; same-looking characters = phishing risk. / encoding ผิดทำให้ตัวอักษรเพี้ยน ตัวที่หน้าตาเหมือนกันเสี่ยง phishing
