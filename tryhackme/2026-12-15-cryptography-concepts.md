# TryHackMe – Pre Security › Cryptography Concepts

วันที่ / Date: 15 ธ.ค. 2026
Room ที่ทำ / Room: Cryptography Concepts — Task 2: Symmetric Encryption

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> Related / เกี่ยวข้อง: [The CIA Triad](2026-12-14-cia-triad.md) · [HTTP in Detail](2026-12-10-http-in-detail.md) · [Data Encoding](2026-12-07-data-encoding.md)

---

## Big idea / ใจความสำคัญ
- **EN:** Encryption turns readable data into unreadable data so only someone with the **key** can read it. It protects **Confidentiality** in the CIA Triad.
- **TH:** การเข้ารหัสเปลี่ยนข้อมูลที่อ่านได้ให้กลายเป็นข้อมูลที่อ่านไม่ออก คนที่มี **key** เท่านั้นถึงจะอ่านได้ ช่วยปกป้อง **Confidentiality** ใน CIA Triad

---

## Basic terms / ศัพท์พื้นฐาน
| Term | EN | TH | Example / ตัวอย่าง |
|---|---|---|---|
| **Plaintext** | The original, readable message. | ข้อความต้นฉบับที่อ่านรู้เรื่อง | `HELLO` |
| **Ciphertext** | The encrypted, unreadable message. | ข้อความที่เข้ารหัสแล้ว อ่านไม่รู้เรื่อง | `KHOOR` |
| **Key** | The secret value that controls encryption and decryption. | กุญแจลับที่ใช้ควบคุมการเข้ารหัสและถอดรหัส | shift = `3` |
| **Algorithm (cipher)** | The public method/formula. Anyone may know it. | สูตรหรือวิธีการที่เปิดเผยได้ ใครรู้ก็ได้ | Caesar, AES |
| ➕ **Encrypt / Decrypt** | Plaintext → ciphertext / ciphertext → plaintext. | เข้ารหัส / ถอดรหัส | |

### Lockbox analogy / เปรียบเทียบกับกล่องล็อก
- **EN:** Everyone can see how the lockbox works (public algorithm), but only someone with the real key can open it. **Security comes from keeping the key secret, not from hiding the algorithm.**
- **TH:** ทุกคนรู้ได้ว่ากล่องล็อกทำงานยังไง (อัลกอริทึมเปิดเผย) แต่ต้องมีกุญแจดอกจริงถึงจะเปิดได้ **ความปลอดภัยอยู่ที่การเก็บ key เป็นความลับ ไม่ใช่การซ่อนอัลกอริทึม**
- ➕ **EN:** This idea is called **Kerckhoffs's principle**. The opposite, "security through obscurity" (hiding how it works), is considered weak: once the secret method leaks, everything breaks.
- ➕ **TH:** แนวคิดนี้เรียกว่า **Kerckhoffs's principle** ส่วนแนวทางตรงข้ามคือ "security through obscurity" (พึ่งการซ่อนวิธีการ) ถือว่าอ่อนแอ เพราะพอวิธีหลุดออกไปก็พังทั้งระบบ

---

## Caesar Cipher / รหัสซีซาร์
- **EN:** Shift each letter forward by a fixed number (the **key**). Decrypt by shifting back with the **same key** → it is a **symmetric** cipher.
- **TH:** เลื่อนตัวอักษรแต่ละตัวไปข้างหน้าตามจำนวนที่กำหนด (**key**) ถอดรหัสโดยเลื่อนย้อนกลับด้วย **key เดียวกัน** จึงเป็นการเข้ารหัสแบบ **symmetric**

**Example / ตัวอย่าง (key = 3)**
```
Plaintext : H E L L O
            ↓ ↓ ↓ ↓ ↓   +3
Ciphertext: K H O O R
```

➕ **Wrap-around / วนกลับต้นตัวอักษร**
- **EN:** After Z, go back to A. With key 3: X→A, Y→B, Z→C.
- **TH:** เลยตัว Z แล้วให้วนกลับไปที่ A เช่น key 3: X→A, Y→B, Z→C

➕ **As a formula / เขียนเป็นสูตร** (A=0, B=1, …, Z=25)
```
Encrypt: C = (P + k) mod 26
Decrypt: P = (C − k) mod 26
```

➕ **Try it in a Linux terminal / ลองใน Terminal**
```bash
echo HELLO | tr 'A-Z' 'D-ZA-C'     # key 3  → KHOOR
echo KHOOR | tr 'A-Z' 'X-ZA-W'     # key 3 back → HELLO
echo HELLO | tr 'A-Z' 'N-ZA-M'     # key 13 (ROT13) → URYYB
```
- **EN:** `tr` maps each letter in the first set to the letter at the same position in the second set.
- **TH:** `tr` แทนตัวอักษรในชุดแรกด้วยตัวที่อยู่ตำแหน่งเดียวกันในชุดที่สอง

### Why Caesar is not secure / ทำไม Caesar ไม่ปลอดภัย
- **Brute force — EN:** There are only **25 useful keys**. A computer (or a patient person) can try them all in seconds. **TH:** มี key ที่ใช้ได้แค่ **25 แบบ** ลองครบทุกแบบได้ในไม่กี่วินาที
- ➕ **Frequency analysis — EN:** Each letter always becomes the same letter, so patterns survive. In English, `E` is the most common letter; the most common ciphertext letter is probably `E`. **TH:** ตัวอักษรเดิมกลายเป็นตัวเดิมเสมอ รูปแบบจึงยังอยู่ ในภาษาอังกฤษตัว `E` เจอบ่อยสุด ตัวที่เจอบ่อยสุดใน ciphertext จึงน่าจะเป็น `E`
- ➕ **Tell-tale signs / จุดสังเกต — EN:** Double letters (`OO` in KHOOR) and word lengths stay the same. **TH:** ตัวอักษรซ้ำติดกัน (`OO`) และความยาวคำยังเหมือนเดิม
- **EN:** It is only used to teach the idea. Real systems use **AES**. **TH:** ใช้สอนแนวคิดเท่านั้น ระบบจริงใช้ **AES**

➕ **ROT13**
- **EN:** A Caesar cipher with key 13. Because 13 + 13 = 26, running ROT13 twice gives back the original. Often used to hide spoilers, **not** for security. You'll see it in CTFs.
- **TH:** Caesar ที่ key = 13 เพราะ 13 + 13 = 26 ทำ ROT13 ซ้ำสองรอบจะได้ข้อความเดิม ใช้ซ่อนสปอยล์ **ไม่ใช่**เพื่อความปลอดภัย เจอบ่อยในโจทย์ CTF

---

## Symmetric Encryption / การเข้ารหัสแบบสมมาตร
- **EN:** The **same key** is used to encrypt and decrypt.
- **TH:** ใช้ **key เดียวกัน** ทั้งเข้ารหัสและถอดรหัส

```
Alice ──[plaintext + KEY]──► ciphertext ──► Bob ──[ciphertext + same KEY]──► plaintext
```

| | EN | TH |
|---|---|---|
| ✅ **Pros / ข้อดี** | Fast and efficient. Good for large data: files, whole hard disks, network traffic. | เร็ว ประสิทธิภาพสูง เหมาะกับข้อมูลจำนวนมาก เช่น ไฟล์ ทั้งฮาร์ดดิสก์ ข้อมูลบนเครือข่าย |
| ❌ **Cons / ข้อเสีย** | **Key Distribution Problem**: how do you get the key to the other person safely? If you send it openly, an attacker can intercept it and read everything. | **ปัญหาการแจกจ่าย key**: จะส่ง key ให้อีกฝ่ายอย่างปลอดภัยได้ยังไง ถ้าส่งแบบเปิดเผย ผู้โจมตีก็ดักจับแล้วอ่านทุกอย่างได้ |

- **EN:** The fix is **asymmetric encryption** (next task).
- **TH:** วิธีแก้คือ **asymmetric encryption** (บทต่อไป)

➕ **Real symmetric algorithms / อัลกอริทึมที่ใช้จริง**
| Algorithm | Status / สถานะ | Note |
|---|---|---|
| **AES** (128 / 256-bit key) | ✅ Standard today / มาตรฐานปัจจุบัน | Used in HTTPS, Wi-Fi WPA2/WPA3, BitLocker, FileVault |
| **ChaCha20** | ✅ Modern / ทันสมัย | Fast on phones without AES hardware; used in TLS and WireGuard VPN |
| **DES** (56-bit key) | ❌ Broken / ไม่ปลอดภัยแล้ว | Key too short; brute-forced in the 1990s |
| **3DES** | ⚠️ Retired / เลิกใช้ | Slow and replaced by AES |

➕ **Key size matters / ขนาด key สำคัญ**
- **EN:** Caesar has 25 keys. AES-128 has 2¹²⁸ keys (about 3.4 × 10³⁸). Even trying billions per second would take far longer than the age of the universe.
- **TH:** Caesar มี key แค่ 25 แบบ AES-128 มี 2¹²⁸ แบบ (ประมาณ 3.4 × 10³⁸) ต่อให้ลองได้หลายพันล้านครั้งต่อวินาที ก็ใช้เวลานานกว่าอายุจักรวาลหลายเท่า

➕ **In real life: symmetric + asymmetric together / ใช้จริงคู่กัน**
- **EN:** HTTPS uses asymmetric crypto only at the start, to safely agree on a shared key. Then all the page data is encrypted with fast symmetric AES or ChaCha20.
- **TH:** HTTPS ใช้ asymmetric แค่ตอนเริ่ม เพื่อตกลง key ร่วมกันอย่างปลอดภัย จากนั้นข้อมูลทั้งหมดเข้ารหัสด้วย symmetric (AES หรือ ChaCha20) ที่เร็วกว่า

➕ **Encryption ≠ Encoding / การเข้ารหัส ไม่ใช่ การเข้ารหัสอักขระ**
- **EN:** **Base64** (from Bandit) is *encoding*: no key, anyone can reverse it. **Encryption** needs a key. Never use Base64 to "hide" passwords.
- **TH:** **Base64** (ที่เจอใน Bandit) คือ *encoding* ไม่มี key ใครก็ถอดกลับได้ ส่วน **encryption** ต้องใช้ key ห้ามใช้ Base64 "ซ่อน" รหัสผ่านเด็ดขาด

---

## 🔐 Security angle / มุม Security
> - **Red team / ฝั่งโจมตี — EN:** In CTFs, text that looks like scrambled English with normal word lengths is often Caesar/ROT13. Try all 25 shifts (e.g. CyberChef "ROT13 Brute Force"). In real tests, look for **hard-coded keys** in source code or config files: the strongest algorithm is useless if the key leaks.
>   **TH:** ในโจทย์ CTF ข้อความที่ดูเหมือนภาษาอังกฤษสลับตัวแต่ความยาวคำปกติ มักเป็น Caesar/ROT13 ให้ลองครบ 25 แบบ (เช่น CyberChef "ROT13 Brute Force") ส่วนงานจริงให้หา **key ที่ฝังอยู่ในโค้ด** หรือไฟล์ config อัลกอริทึมแข็งแรงแค่ไหนก็ไร้ประโยชน์ถ้า key หลุด
> - **Blue team / ฝั่งป้องกัน — EN:** Use standard algorithms (AES-256, ChaCha20), never "home-made" crypto. Store keys in a secret manager, not in code or Git. Rotate keys if a leak is suspected.
>   **TH:** ใช้อัลกอริทึมมาตรฐาน (AES-256, ChaCha20) ห้ามคิดวิธีเข้ารหัสเอง เก็บ key ใน secret manager ไม่ใช่ในโค้ดหรือ Git และเปลี่ยน key ทันทีถ้าสงสัยว่าหลุด

---

## Answers / คำตอบ
1. Flag after finishing every level of "Secret Message Rescue" / Flag จากการเล่นเกมจนจบ → ตอบผ่านแล้ว ✅ (ไม่ใส่ flag ตามกฎของ repo / flag not published per repo rules)
2. Encrypt `CYBER` with Caesar key = 5 / เข้ารหัส CYBER ด้วย key 5 → **`HDGJW`**
   - C→H, Y→D (วนกลับ / wraps: Y, Z, A, B, C, D), B→G, E→J, R→W
3. Find the key and decrypt `FVZCYR PNRFNE PVCURE` / หา key แล้วถอดรหัส → key = **13 (ROT13)** → **`SIMPLE CAESAR CIPHER`**
   - **EN:** Hint: the 3-letter word pattern and trying shifts until real English appears. F−13 = S, V−13 = I …
   - **TH:** วิธีคิด: ลองเลื่อนย้อนทีละ key จนได้คำภาษาอังกฤษจริง F ถอย 13 = S, V ถอย 13 = I …

## Key takeaway / สรุป
- **Algorithm public, key secret** / อัลกอริทึมเปิดเผยได้ key ต้องเป็นความลับ
- **Symmetric = one shared key: fast, but sharing the key is the hard part** / symmetric ใช้ key เดียว เร็ว แต่ส่ง key ยาก
- **Caesar = 25 keys → brute-forceable; AES = 2¹²⁸+ keys → safe** / Caesar ถูกเดาครบได้ ส่วน AES ปลอดภัย
- **Encoding (Base64) is not encryption** / Base64 ไม่ใช่การเข้ารหัส

## English vocabulary / ศัพท์อังกฤษที่ควรจำ
| Word | คำอ่าน | ความหมาย |
|---|---|---|
| **cipher** | ไซ-เฟอร์ | วิธี/อัลกอริทึมการเข้ารหัส |
| **symmetric** | ซิม-เม-ทริก | สมมาตร (ใช้ key เดียวกันทั้งสองฝั่ง) |
| **decrypt** | ดี-คริปต์ | ถอดรหัส |
| **brute force** | บรูท ฟอร์ส | ลองทุกความเป็นไปได้จนเจอ |
| **intercept** | อิน-เทอร์-เซ็ปต์ | ดักจับระหว่างทาง |
| **key distribution** | คีย์ ดิส-ทริ-บิว-ชั่น | การแจกจ่าย/ส่งต่อกุญแจ |

## Quick self-check / ทบทวนตัวเอง
1. Encrypt `ABC` with key 2. / เข้ารหัส ABC ด้วย key 2 → *CDE*
2. Why is Caesar easy to break? Give 2 reasons. / ทำไม Caesar แตกง่าย 2 เหตุผล → *มีแค่ 25 key, และใช้ frequency analysis ได้*
3. What is the main problem with symmetric encryption? / ปัญหาหลักของ symmetric → *Key distribution*
4. Is Base64 encryption? / Base64 คือ encryption ไหม → *No, it's encoding (no key)*
5. Which CIA pillar does encryption mainly protect? / การเข้ารหัสปกป้องเสาไหนเป็นหลัก → *Confidentiality*
