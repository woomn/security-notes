# TryHackMe – Pre Security › Python: Simple Demo

วันที่ / Date: 7 ธ.ค. 2026
Room ที่ทำ / Room: Python: Simple Demo (Task 1–5)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.

---

## Overview / ภาพรวม
- **EN:** The room shows what a basic Python program looks like through a **"Guess the Number"** game. The computer picks a secret number from 1 to 20, and the player keeps guessing until it is correct.
- **TH:** ห้องนี้พาดูหน้าตาโปรแกรม Python แบบง่ายๆ ผ่านเกม **"ทายเลข"** คอมพิวเตอร์สุ่มเลข 1–20 แล้วให้ผู้เล่นทายไปเรื่อยๆ จนถูก
- **EN:** It covers the three pillars of **imperative programming**: variables, conditionals and loops.
  **TH:** ครอบคลุม 3 เสาหลักของ **imperative programming** (เขียนเป็นคำสั่งเรียงทีละขั้น) คือ ตัวแปร, เงื่อนไข และการวนซ้ำ

| Concept | TH | EN | Example |
|---|---|---|---|
| **Variables** (Task 2) | ตัวแปร เก็บค่าไว้ใช้ภายหลัง | Named storage for values | `secret = random.randint(1, 20)`, `tries = 0`, `guess = 0` |
| **Conditionals** (Task 3) | ตัดสินใจตามเงื่อนไขด้วย `if` / `elif` / `else` | Make decisions based on conditions | ต่ำไป → "Too low", สูงไป → "Too high", ถูก → "You got it" |
| **Loops / Iterations** (Task 4) | ทำโค้ดซ้ำตราบที่เงื่อนไขยังจริง | Repeat code while a condition is true | `while guess != secret:` |

---

## ➕ The whole program / โค้ดเต็ม
> Rebuilt from the room's ideas and tested, so wording may differ slightly from the room. / เขียนขึ้นใหม่ตามแนวคิดของห้องและทดสอบรันแล้ว ข้อความอาจต่างจากในห้องเล็กน้อย

```python
import random                         # load the random module / โหลดโมดูลสุ่มเลข

secret = random.randint(1, 20)        # secret number 1–20 (both ends included) / เลขลับ 1–20 (รวมหัวท้าย)
tries = 0                             # attempt counter / ตัวนับจำนวนครั้ง
guess = 0                             # starts outside 1–20 so the loop runs / ตั้งไว้นอกช่วงให้ลูปเริ่มได้

print("I'm thinking of a number between 1 and 20.")

while guess != secret:                # repeat until correct / วนจนกว่าจะทายถูก
    text = input("Take a guess: ")    # input() returns a string / ได้ค่าเป็นข้อความ
    guess = int(text)                 # convert to a number / แปลงเป็นตัวเลข
    tries = tries + 1                 # count this attempt / นับครั้งนี้

    if guess < 1 or guess > 20:       # range check first / เช็กช่วงก่อนเสมอ
        print("Please guess between 1 and 20.")
    elif guess < secret:
        print("Too low!")
    elif guess > secret:
        print("Too high!")
    else:
        print(f"You got it in {tries} tries!")
```

**➕ Sample run / ตัวอย่างการรัน (secret = 5)**
```
Take a guess: 25   → Please guess between 1 and 20.
Take a guess: 3    → Too low!
Take a guess: 5    → You got it in 3 tries!
```
- **EN:** In this version an out-of-range guess still counts as a try. **TH:** ในโค้ดนี้ การทายนอกช่วงก็ถูกนับเป็น 1 ครั้งด้วย

---

## Task 2: Variables / ตัวแปร
- **EN:** A variable is a name that points to a value. `=` means **assign** (put the value in), not "equals".
- **TH:** ตัวแปรคือชื่อที่ใช้อ้างถึงค่า เครื่องหมาย `=` แปลว่า **กำหนดค่า** (เอาค่าใส่) ไม่ได้แปลว่า "เท่ากับ"
- `tries = tries + 1` → **EN:** take the old value, add 1, store it back. **TH:** เอาค่าเดิมบวก 1 แล้วเก็บกลับที่เดิม ➕ เขียนย่อได้ว่า `tries += 1`

### ➕ Data types / ชนิดข้อมูล
| Type | Example | TH |
|---|---|---|
| `int` | `20`, `0`, `-3` | จำนวนเต็ม |
| `float` | `3.14` | ทศนิยม |
| `str` | `"Take a guess"`, `"10"` | ข้อความ (`"10"` เป็นข้อความ ไม่ใช่ตัวเลข) |
| `bool` | `True`, `False` | จริง/เท็จ ผลของการเปรียบเทียบ |

- **EN:** Check a type with `type(x)`. `"10" == 10` is **False** because a string is not a number.
  **TH:** ดูชนิดด้วย `type(x)` และ `"10" == 10` ได้ **False** เพราะข้อความกับตัวเลขเป็นคนละชนิดกัน

---

## Task 3: Conditionals / เงื่อนไข
- **EN:** `if` checks first; `elif` (else if) is checked only when everything above was False; `else` catches whatever is left. **Only one branch runs.**
- **TH:** `if` เช็กก่อน, `elif` จะถูกเช็กเฉพาะเมื่อข้อบนทั้งหมดเป็นเท็จ, `else` รับกรณีที่เหลือ **จะรันแค่ทางเดียวเท่านั้น**
- **EN:** Order matters: the range check comes first, so `25` prints "Please guess between 1 and 20" and never reaches "Too high".
  **TH:** ลำดับสำคัญ: เช็กช่วงก่อน เลข `25` จึงขึ้น "Please guess…" ไม่ไปถึง "Too high"

### ➕ Operators / ตัวดำเนินการ
| Operator | Meaning / ความหมาย |
|---|---|
| `==` | equal / เท่ากับ (ต่างจาก `=` ที่ใช้กำหนดค่า) |
| `!=` | not equal / ไม่เท่ากับ |
| `<` `>` `<=` `>=` | less / greater (or equal) / น้อยกว่า มากกว่า (หรือเท่ากับ) |
| `and` | both true / จริงทั้งคู่ |
| `or` | at least one true / จริงอย่างน้อยหนึ่ง เช่น `guess < 1 or guess > 20` |
| `not` | flip True/False / กลับค่าจริงเท็จ |

- ➕ **Indentation — EN:** Python uses indentation (4 spaces) to mark which lines belong to an `if` or `while`. Wrong indentation = `IndentationError` or wrong logic.
  **TH:** Python ใช้การย่อหน้า (4 ช่อง) บอกว่าบรรทัดไหนอยู่ใน `if` หรือ `while` ย่อหน้าผิด = error หรือโปรแกรมทำงานผิด

---

## Task 4: Iterations / การวนซ้ำ
- **EN:** `!=` means "not equal", so `while guess != secret:` keeps looping until the guess is right. Python checks the condition **before every round**: True → run the indented block; False → leave the loop.
- **TH:** `!=` แปลว่า "ไม่เท่ากับ" `while guess != secret:` จึงวนจนกว่าจะทายถูก Python เช็กเงื่อนไข **ก่อนทุกรอบ** ถ้าจริงก็รันบรรทัดที่ย่อหน้าอยู่ ถ้าเท็จก็ออกจากลูป
- **Worked example / ตัวอย่าง (secret = 10):** guess `0` → continue / วนต่อ · guess `5` → continue / วนต่อ · guess `10` → `10 != 10` is False → loop stops / ลูปหยุด

### ➕ `while` vs `for`
| | `while` | `for` |
|---|---|---|
| Use when / ใช้เมื่อ | Don't know how many rounds; stop on a condition / ไม่รู้ว่ากี่รอบ หยุดตามเงื่อนไข | Know the items or count in advance / รู้จำนวนรอบหรือรายการล่วงหน้า |
| Example | `while guess != secret:` | `for port in range(1, 1025):` |

- ➕ **Infinite loop — EN:** If the condition never becomes False, the loop never ends. Stop the program with `Ctrl + C`. **TH:** ถ้าเงื่อนไขไม่เคยเป็นเท็จ ลูปจะไม่จบ กด `Ctrl + C` เพื่อหยุด
- ➕ **`break`** exits a loop immediately; **`continue`** skips to the next round. / `break` ออกจากลูปทันที, `continue` ข้ามไปรอบถัดไป

---

## Key gotchas / ข้อควรจำ
- **`guess` starts at 0 — EN:** The secret is 1–20, so 0 can never match and the loop is guaranteed to start. **TH:** เลขลับอยู่ 1–20 ค่า 0 จึงไม่มีทางตรง ลูปจึงเริ่มทำงานแน่นอน
- **`input()` returns a string — EN:** Convert with `int()` before comparing. **TH:** `input()` ให้ค่าเป็นข้อความ ต้องแปลงด้วย `int()` ก่อนเปรียบเทียบ
- **Range check first — EN:** The range check is the first test in the `if` chain. **TH:** การเช็กช่วงอยู่ข้อแรกของ `if` เสมอ
- ➕ **Crash on bad input — EN:** Typing `abc` makes `int("abc")` raise `ValueError` and the program crashes. Fix with `try/except`:
  **TH:** ถ้าพิมพ์ `abc` คำสั่ง `int("abc")` จะเกิด `ValueError` และโปรแกรมพัง แก้ด้วย `try/except`:
```python
    try:
        guess = int(text)
    except ValueError:
        print("Numbers only, please.")
        continue          # skip to the next guess / ข้ามไปทายใหม่
```

---

## Answers / เฉลย
> ลองตอบเองก่อน แล้วค่อยดูเฉลย / Try first, then check.

| Task | Question | Answer / เฉลย |
|---|---|---|
| 4 | Which type of loop is used? / ใช้ลูปชนิดไหน | **while** |
| 4 | Output when guessed right in 3 tries / ทายถูกในครั้งที่ 3 แสดงอะไร | **You got it in 3 tries!** |
| 5 | (No real question / ไม่มีคำถามจริง) | Just click **Check** / กด Check ได้เลย |

- **Next / ห้องถัดไป:** JavaScript: Simple Demo (coming soon). The room suggests comparing the same program in both languages. / ห้องแนะนำให้เทียบโค้ดเดียวกันในสองภาษา
- Room progress / ความคืบหน้าในห้อง: **87%** (Task 5 left / เหลือ Task 5)

---

> 🔐 Security angle / มุม Security
> - **Never trust input — EN:** The crash on `abc` is a tiny version of the biggest bug class in security. SQL injection, XSS and command injection all happen because a program used user input without checking it. **Validate type, range and format before using input.**
>   **TH:** โปรแกรมพังเมื่อพิมพ์ `abc` คือตัวอย่างเล็กๆ ของปัญหาใหญ่ที่สุดในงาน security เพราะ SQL injection, XSS, command injection ล้วนเกิดจากการเอา input ไปใช้โดยไม่ตรวจ **ต้องตรวจชนิด ช่วง และรูปแบบก่อนใช้เสมอ**
> - **`random` is not secure — EN:** `random` is predictable if someone knows its state. Fine for games; **never** for passwords, tokens or OTPs. Use the `secrets` module: `secrets.randbelow(20) + 1`, `secrets.token_hex(16)`.
>   **TH:** `random` เดาได้ถ้ารู้สถานะภายใน ใช้กับเกมได้ แต่ **ห้าม** ใช้สร้างรหัสผ่าน token หรือ OTP ให้ใช้โมดูล `secrets` แทน
> - **Never use `eval(input())` — EN:** It runs whatever the user types as Python code, e.g. `__import__('os').system('rm -rf ~')`. Always use `int()` / `float()` to convert. **TH:** `eval()` จะรันสิ่งที่ผู้ใช้พิมพ์เป็นโค้ด อันตรายมาก ให้แปลงด้วย `int()` / `float()` เท่านั้น
> - **Brute force = a loop — EN:** This game is a brute-force attack in miniature: guess, get feedback ("too low"), adjust. With that feedback you need at most 5 guesses for 1–20 (binary search). Real login pages avoid giving this kind of hint and add rate limiting / account lockout.
>   **TH:** เกมนี้คือ brute force ย่อส่วน: ทาย ได้ feedback แล้วปรับ ถ้ามีคำใบ้ "ต่ำไป/สูงไป" ทายไม่เกิน 5 ครั้งก็ถูก (binary search) ระบบ login จริงจึงไม่ให้คำใบ้แบบนี้ และจำกัดจำนวนครั้ง (rate limiting / account lockout)
> - **Where this leads (Phase 2) — EN:** The same loop + condition pattern builds a port scanner: `for port in range(1, 1025):` → try to connect → `if` open: print it.
>   **TH:** รูปแบบลูป + เงื่อนไขเดียวกันนี้ใช้เขียน port scanner ใน Phase 2: วนทีละ port → ลองเชื่อมต่อ → ถ้าเปิดอยู่ก็แสดงผล

### ➕ Quick recap / สรุปสั้น
- Variables store values; `=` assigns, `==` compares. / ตัวแปรเก็บค่า `=` กำหนดค่า `==` เปรียบเทียบ
- `if / elif / else`: top to bottom, only one branch runs. / เช็กจากบนลงล่าง รันทางเดียว
- `while` repeats while the condition is True and checks before each round. / วนตราบที่เงื่อนไขจริง เช็กก่อนทุกรอบ
- `input()` gives a string → `int()` it, and handle `ValueError`. / input ได้ข้อความ ต้องแปลงและดัก error
- Games use `random`; security uses `secrets`. / เกมใช้ `random` งาน security ใช้ `secrets`
