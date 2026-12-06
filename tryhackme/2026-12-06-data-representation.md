# TryHackMe – Pre Security › Data Representation

วันที่ / Date: 6 ธ.ค. 2026
Room ที่ทำ / Room: Data Representation – Task 3: Numbers: From Decimal to Hexadecimal

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.

---

## Core idea / แนวคิดหลัก
- **EN:** Computers only understand two states, low and high (0 and 1), so everything must become binary. In every number system, **a digit's position decides its value**. Only the multiplier between positions changes: ×10 (decimal), ×2 (binary), ×16 (hex).
- **TH:** คอมพิวเตอร์เข้าใจแค่ 2 สถานะ คือ low/high (0 กับ 1) ทุกอย่างจึงต้องแปลงเป็นเลขฐานสอง หัวใจของทุกฐานคือ **ตำแหน่งของหลักเป็นตัวกำหนดค่า** ต่างกันแค่ตัวคูณระหว่างตำแหน่ง: ฐาน 10 คูณ 10, ฐาน 2 คูณ 2, ฐาน 16 คูณ 16

➕ **Same idea in decimal / ลองดูกับฐานสิบที่คุ้นเคย:** `352 = 3×100 + 5×10 + 2×1`

| Base / ฐาน | Digits / ตัวเลขที่ใช้ | Place values / ค่าประจำหลัก (ขวา → ซ้าย) | ➕ Prefix in code |
|---|---|---|---|
| 10 Decimal | 0–9 | 1, 10, 100, 1000 … | (none) |
| 2 Binary | 0–1 | 1, 2, 4, 8, 16, 32, 64, 128 … | `0b` → `0b1010` |
| 16 Hexadecimal | 0–9, A–F | 1, 16, 256, 4096 … | `0x` → `0x3C` |
| 8 Octal | 0–7 | 1, 8, 64, 512 … | `0o` → `0o357` (Python) |

### ➕ Units / หน่วยข้อมูล
| Term | EN | TH |
|---|---|---|
| **bit** | One 0 or 1 | หลักเดียว 0 หรือ 1 |
| **nibble** | 4 bits = exactly 1 hex digit | 4 บิต = เลข hex 1 หลักพอดี |
| **byte** | 8 bits = 2 hex digits, value 0–255 (`00`–`FF`) | 8 บิต = hex 2 หลัก มีค่า 0–255 |
- **EN:** *n* bits can hold 2ⁿ values (0 to 2ⁿ − 1). 8 bits → 256 values (0–255). **TH:** *n* บิตเก็บค่าได้ 2ⁿ แบบ (0 ถึง 2ⁿ − 1) เช่น 8 บิต → 256 แบบ (0–255)

---

## Binary → Decimal / ฐาน 2 → ฐาน 10
- **EN:** Multiply each bit by its power of 2, then add. **TH:** คูณแต่ละบิตด้วยกำลังของ 2 แล้วบวกกัน
  `1001 = 1×8 + 0×4 + 0×2 + 1×1 = 9`
- **Shortcut / ทางลัด — EN:** Write the place values above the bits and add only the ones above a 1. **TH:** เขียนค่าประจำหลักไว้เหนือบิต แล้วบวกเฉพาะหลักที่เป็น 1
```
128  64  32  16   8   4   2   1
  0   0   0   0   1   0   1   0   →  8 + 2 = 10
```

## ➕ Decimal → Binary / ฐาน 10 → ฐาน 2 (ทางกลับ)
- **EN:** Go from the largest place value down: if it fits, write 1 and subtract; if not, write 0. **TH:** ไล่จากค่าประจำหลักที่ใหญ่สุดลงมา ถ้าลบได้ให้เขียน 1 แล้วลบ ถ้าลบไม่ได้เขียน 0
```
45:  32 fits → 1 (45−32=13) | 16 no → 0 | 8 fits → 1 (13−8=5) | 4 fits → 1 (5−4=1) | 2 no → 0 | 1 fits → 1
45 = 101101
```
- **Alternative / อีกวิธี:** divide by 2 repeatedly and read the remainders **bottom-up**. / หารด้วย 2 ไปเรื่อยๆ แล้วอ่านเศษ**จากล่างขึ้นบน**

---

## Hexadecimal / ฐาน 16
- **EN:** Digits 0–9 and A–F. 1 hex digit = 4 bits. Multiply each digit by its power of 16. **TH:** ใช้ 0–9 และ A–F โดย 1 หลัก hex = 4 บิต แปลงโดยคูณแต่ละหลักด้วยกำลังของ 16

| Hex | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| Decimal | 10 | 11 | 12 | 13 | 14 | 15 |

- `3C = 3×16 + 12 = 60`
- `9BDF = 9×16³ + 11×16² + 13×16 + 15 = 36,864 + 2,816 + 208 + 15 = 39,903`
- **Note / หมายเหตุ — EN:** `9BDF` is one 4-digit number. A hex **colour** like `#FF5733` is different: it is split per byte (R=`FF`=255, G=`57`=87, B=`33`=51).
  **TH:** `9BDF` คือเลขตัวเดียว 4 หลัก ไม่เหมือนรหัส**สี** เช่น `#FF5733` ที่แยกอ่านทีละ byte (R=255, G=87, B=51)

### ➕ Hex ↔ Binary: the fast way / วิธีลัดแปลง hex กับ binary
- **EN:** Because 1 hex digit = 4 bits, convert **each digit separately** to 4 bits. No maths on the whole number needed. Going back, group bits into 4s **from the right**.
  **TH:** เพราะ 1 หลัก hex = 4 บิตพอดี ให้แปลง**ทีละหลัก**เป็น 4 บิตได้เลย ไม่ต้องคิดทั้งก้อน ถ้าแปลงกลับให้แบ่งบิตเป็นกลุ่มละ 4 **จากขวา**
```
5A  →  5 = 0101,  A = 1010  →  0101 1010
1101 0011  →  D 3  →  D3
```
| Hex | Binary | Hex | Binary | Hex | Binary | Hex | Binary |
|---|---|---|---|---|---|---|---|
| 0 | 0000 | 4 | 0100 | 8 | 1000 | C | 1100 |
| 1 | 0001 | 5 | 0101 | 9 | 1001 | D | 1101 |
| 2 | 0010 | 6 | 0110 | A | 1010 | E | 1110 |
| 3 | 0011 | 7 | 0111 | B | 1011 | F | 1111 |

---

## Octal / ฐาน 8 (optional / ไม่บังคับ)
- **EN:** Digits 0–7; 1 octal digit = 3 bits. **TH:** ใช้ 0–7 และ 1 หลัก = 3 บิต
- `357 = 3×64 + 5×8 + 7 = 239`
- ➕ **EN:** You already met octal: `chmod 644` and `chmod 755` are octal. Each digit is 3 bits = `rwx` (see the OS Security note). **TH:** เคยเจอแล้วใน `chmod 644`, `chmod 755` ตัวเลขพวกนี้เป็นฐาน 8 แต่ละหลักคือ 3 บิต = `rwx` (ดูโน้ต OS Security)
  `7 = 111 = rwx`, `5 = 101 = r-x`, `4 = 100 = r--` → `755 = rwxr-xr-x`

---

## Practice in the room / แบบฝึกหัดในห้อง
> ลองทำเองก่อน แล้วค่อยเลื่อนดูเฉลย / Try first, then check.

**Try It Yourself**
| Question | Answer / เฉลย | How / วิธีคิด |
|---|---|---|
| `1011` → decimal | **11** | 8 + 2 + 1 |
| `5A` → binary | **0101 1010** (`1011010`) | 5 = 0101, A = 1010 |
| `7E` → decimal | **126** | 7×16 + 14 = 112 + 14 |

**End-of-task questions / คำถามท้าย Task**
| # | Question | Answer / เฉลย | How / วิธีคิด |
|---|---|---|---|
| 1 | `FF` → binary | **11111111** | F = 1111 สองหลัก |
| 2 | `AB` → decimal | **171** | 10×16 + 11 = 160 + 11 |
| 3 | `FFFFFF` → decimal, nearest million | **17** (million) | = 16,777,215 = 16⁶ − 1 |

> ➕ **Pattern / สังเกต:** a number made of all `F`s (or all `1`s in binary) is always "next power − 1": `FF` = 16² − 1 = 255, `FFFFFF` = 16⁶ − 1. / เลขที่เป็น F ทั้งหมด (หรือ 1 ทั้งหมดในฐานสอง) จะเท่ากับ "กำลังถัดไป − 1" เสมอ

---

> 🔐 Security angle / มุม Security
> - **EN:** Hex is everywhere in security: hashes (`5f4dcc3b…` = MD5 of "password"), MAC addresses (`00:1A:2B:…`), IPv6, memory addresses (`0x7ffd…`), and the raw-bytes pane in **Wireshark**.
>   **TH:** hex อยู่ทุกที่ในงาน security: ค่า hash, MAC address, IPv6, ที่อยู่ในหน่วยความจำ และหน้าต่าง raw bytes ใน **Wireshark**
> - **EN:** **URL encoding** uses hex: `%20` = byte 0x20 = 32 = space, `%27` = `'` (seen in SQL injection payloads). Web attacks and WAF bypasses rely on reading these.
>   **TH:** **URL encoding** ใช้ hex: `%20` = ช่องว่าง, `%27` = `'` (เจอบ่อยใน payload SQL injection) จะอ่าน payload เว็บได้ต้องอ่าน hex คล่อง
> - **EN:** IPv4 addresses are 4 bytes (each 0–255). Subnet masks like `255.255.255.0` = `11111111.11111111.11111111.00000000` = `/24`.
>   **TH:** IPv4 คือ 4 byte (แต่ละช่อง 0–255) เช่น subnet mask `255.255.255.0` คือ 1 ติดกัน 24 ตัว = `/24` (เชื่อมกับ CCNA)
> - ➕ Tools / เครื่องมือ: `xxd file` (Linux, ดูไฟล์เป็น hex), CyberChef ("From Hex", "To Binary"), Python: `hex(60)`, `int('3C', 16)`, `bin(9)`

### ➕ Quick recap / สรุปสั้น
- Position decides value; only the multiplier changes (×2, ×8, ×10, ×16). / ตำแหน่งกำหนดค่า ต่างกันแค่ตัวคูณ
- Binary → decimal: add the place values above the 1s. / บวกค่าประจำหลักที่อยู่เหนือเลข 1
- 1 hex digit = 4 bits, 1 byte = 2 hex digits = 0–255. / hex 1 หลัก = 4 บิต, 1 byte = hex 2 หลัก
- Hex ↔ binary: convert digit by digit. / แปลงทีละหลัก
- Octal digit = 3 bits = `rwx` in `chmod`. / ฐาน 8 หนึ่งหลัก = 3 บิต = `rwx`
