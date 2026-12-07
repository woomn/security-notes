# TryHackMe – Pre Security › JavaScript: Simple Demo

วันที่ / Date: 7 ธ.ค. 2026
Room ที่ทำ / Room: JavaScript: Simple Demo (Task 1–6)
คู่กับ / Pairs with: [Python: Simple Demo](2026-12-07-python-simple-demo.md)

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.

---

## Summary / สรุป
- **EN:** The room builds the same **number-guessing game (1–20)** as the Python room, this time in **JavaScript running on Node.js**, step by step. It covers the same three pillars: variables, conditionals and loops.
- **TH:** ห้องนี้สร้าง **เกมทายเลข 1–20** แบบเดียวกับห้อง Python แต่เขียนด้วย **JavaScript ที่รันบน Node.js** ทีละขั้น ได้พื้นฐาน 3 เรื่องเดิม คือ ตัวแปร, เงื่อนไข และลูป
- ➕ **Node.js — EN:** JavaScript was made to run inside web browsers. Node.js lets it run on a computer or server like Python, which is why this game runs in a terminal. **TH:** เดิม JavaScript รันได้แค่ในเว็บเบราว์เซอร์ Node.js ทำให้รันบนเครื่องหรือ server ได้เหมือน Python เกมนี้จึงรันใน terminal ได้ (`node game.mjs`)

| Task | Topic / เรื่อง | Key idea / ใจความ |
|---|---|---|
| 1 | Intro / บทนำ | Overview of the game / ภาพรวมโปรแกรมที่จะสร้าง |
| 2 | Variables / ตัวแปร | `const` = can't be reassigned, `let` = can change; `secret` comes from `Math.random()` / `const` ค่าคงที่, `let` เปลี่ยนค่าได้, `secret` สุ่มด้วย `Math.random()` |
| 3 | User input / รับข้อมูล | `readline/promises` module; `await rl.question(...)` waits for the user; `parseInt(text, 10)` turns text into a number; `try { … } finally { rl.close() }` always cleans up / ใช้โมดูล readline, `await` รอผู้ใช้พิมพ์, `parseInt()` แปลงข้อความเป็นเลข, `finally` ปิดการรับข้อมูลเสมอ |
| 4 | Conditionals / เงื่อนไข | `if / else if / else`: out of range (`guess < 1 \|\| guess > 20`), too low, too high → hint / เช็กนอกช่วง น้อยไป มากไป แล้วให้คำใบ้ |
| 5 | Loops / ลูป | `while (guess !== secret)` repeats the prompt until correct / วนถามจนทายถูก |
| 6 | Wrap-up / สรุป | Three pillars: variables, `if/else`, `while`. Next room: **SQL Basics** / ห้องถัดไปคือ SQL Basics |

---

## ➕ The whole program / โค้ดเต็ม
> Rebuilt from the room's steps and run with Node.js 22, so wording may differ slightly from the room. Save as `game.mjs` and run `node game.mjs`.
> เขียนขึ้นใหม่ตามขั้นตอนของห้องและรันทดสอบด้วย Node.js 22 แล้ว ข้อความอาจต่างจากในห้องเล็กน้อย

```javascript
import * as readline from "node:readline/promises";       // promise version → await works / แบบ promise จึงใช้ await ได้
import { stdin as input, stdout as output } from "node:process"; // keyboard & screen / คีย์บอร์ดกับหน้าจอ

const secret = Math.floor(Math.random() * 20) + 1;  // 1–20, never changes → const / ไม่เปลี่ยน จึงใช้ const
let tries = 0;                                      // changes → let / เปลี่ยนค่าได้ จึงใช้ let
let guess = 0;                                      // starts outside 1–20 so the loop runs / ตั้งนอกช่วงให้ลูปเริ่ม

const rl = readline.createInterface({ input, output });
console.log("I'm thinking of a number between 1 and 20.");

try {
  while (guess !== secret) {
    const text = await rl.question("Take a guess: "); // pause until Enter / หยุดรอจนกด Enter
    guess = parseInt(text, 10);                       // text → number (base 10) / ข้อความ → ตัวเลขฐานสิบ
    tries = tries + 1;

    if (guess < 1 || guess > 20) {
      console.log("Please guess between 1 and 20.");
    } else if (guess < secret) {
      console.log("Too low!");
    } else if (guess > secret) {
      console.log("Too high!");
    } else {
      console.log(`You got it in ${tries} tries!`);
    }
  }
} finally {
  rl.close();                                       // always runs, even after an error / ทำเสมอแม้เกิด error
}
```

---

## Task 2: Variables / ตัวแปร
| Keyword | EN | TH |
|---|---|---|
| `const` | Can't be reassigned. Use by default. | กำหนดค่าใหม่ไม่ได้ ใช้เป็นค่าเริ่มต้น |
| `let` | Can be reassigned (`tries`, `guess`). | เปลี่ยนค่าได้ |
| ➕ `var` | Old style with confusing scope rules. Avoid it. | แบบเก่า ขอบเขตตัวแปรสับสน ไม่ควรใช้ |

### ➕ How `Math.random()` becomes 1–20 / สุ่มเลข 1–20 ยังไง
- **EN:** `Math.random()` gives a decimal from 0 up to (but not including) 1. Build the range step by step:
- **TH:** `Math.random()` ให้ทศนิยมตั้งแต่ 0 ถึงเกือบ 1 (ไม่ถึง 1) แล้วค่อยแปลงเป็นช่วงที่ต้องการ:
```
Math.random()            → 0 … 0.999
× 20                     → 0 … 19.99
Math.floor(…)            → 0 … 19   (round down / ปัดลง)
+ 1                      → 1 … 20
```
- **EN:** Python's `random.randint(1, 20)` does all of this in one call. **TH:** Python ใช้ `random.randint(1, 20)` คำสั่งเดียวจบ

---

## Task 3: User input / รับข้อมูลจากผู้ใช้
- **`stdin` = keyboard (input) / คีย์บอร์ด**, **`stdout` = screen (output) / หน้าจอ**
- **`await` — EN:** Pauses the program until the user presses Enter. It works because we import `readline/**promises**`; the older callback version doesn't support `await`, so the program wouldn't wait.
  **TH:** หยุดรอจนผู้ใช้กด Enter ใช้ได้เพราะ import แบบ `/promises` ถ้าใช้แบบเก่า โปรแกรมจะไม่รอผู้ใช้
- **`parseInt(text, 10)` — EN:** Text → whole number. The `10` is the **radix** (base 10, decimal), the same idea as the bases in the Data Representation note. **TH:** ข้อความ → จำนวนเต็ม เลข `10` คือ **ฐาน** (ฐานสิบ) เรื่องเดียวกับโน้ต Data Representation ➕ เช่น `parseInt("ff", 16)` = 255
- **`try { … } finally { rl.close() }` — EN:** `finally` always runs, even if something throws, so the input stream is always closed and the program can exit. **TH:** `finally` ทำงานเสมอแม้เกิด error จึงปิดการรับข้อมูลได้ทุกกรณี โปรแกรมจะไม่ค้าง

### ➕ `parseInt` quirks / ข้อแปลกของ parseInt
| Input | `parseInt(x, 10)` | `Number(x)` |
|---|---|---|
| `"12"` | `12` | `12` |
| `"12abc"` | `12` (stops at the first non-digit / หยุดที่ตัวแรกที่ไม่ใช่เลข) | `NaN` |
| `"abc"` | `NaN` | `NaN` |

- **NaN = "Not a Number" / ไม่ใช่ตัวเลข.** ➕ Weird but true / แปลกแต่จริง: `NaN === NaN` is **false**. Check with `Number.isNaN(x)`.

---

## Task 4: Conditionals / เงื่อนไข
- **EN:** `if` → `else if` → `else`: checked top to bottom, **only one branch runs**, and the range check comes first. **TH:** เช็กจากบนลงล่าง **รันทางเดียว** และเช็กช่วงก่อนเสมอ

### ➕ Python vs JavaScript syntax / เทียบไวยากรณ์
| | Python | JavaScript |
|---|---|---|
| Block / บล็อก | indentation + `:` | `{ }` (indentation is just for humans / ย่อหน้าแค่ให้อ่านง่าย) |
| else-if | `elif` | `else if` |
| and / or / not | `and` `or` `not` | `&&` `\|\|` `!` |
| not equal | `!=` | `!==` |
| Print | `print()` | `console.log()` |
| Input | `input()` | `await rl.question()` |
| Text → number | `int(text)` | `parseInt(text, 10)` |
| Bad input | raises `ValueError` (crash) | returns `NaN` (no crash) |
| Comment | `# …` | `// …` |
| f-string / template | `f"{tries} tries"` | `` `${tries} tries` `` (backticks / backtick) |

### ➕ `===` vs `==`
- **EN:** `===` / `!==` compare **value and type** (strict). `==` / `!=` convert types first, which gives surprises: `"5" == 5` → `true`, `0 == ""` → `true`. **Always use `===` and `!==`.**
- **TH:** `===` / `!==` เทียบ **ทั้งค่าและชนิด** ส่วน `==` / `!=` แปลงชนิดก่อนเทียบ ผลจึงแปลก เช่น `"5" == 5` ได้ `true` **ให้ใช้ `===` และ `!==` เสมอ**

---

## Task 5: Loops / ลูป
- **EN:** `while (guess !== secret)` checks the condition before each round and repeats the prompt until the guess is correct. Same idea as Python's `while guess != secret:`.
- **TH:** เช็กเงื่อนไขก่อนทุกรอบ แล้ววนถามจนทายถูก เหมือน `while guess != secret:` ของ Python

### ➕ Bug found in testing / บั๊กที่เจอตอนทดสอบ
- **EN:** Typing `abc` gives `guess = NaN`. Every comparison with `NaN` is false, so it skips all three checks and lands in `else`, printing **"You got it in 1 tries!"** even though it's wrong. The loop then keeps going, because `NaN !== secret` is still true.
- **TH:** ถ้าพิมพ์ `abc` จะได้ `guess = NaN` และการเปรียบเทียบกับ `NaN` เป็นเท็จทุกครั้ง โปรแกรมจึงหลุดลงไปที่ `else` แล้วขึ้น **"You got it in 1 tries!"** ทั้งที่ทายผิด จากนั้นลูปยังวนต่อ เพราะ `NaN !== secret` ยังจริงอยู่
- **Fix / วิธีแก้:** check for `NaN` first / เช็ก NaN เป็นข้อแรก
```javascript
    if (Number.isNaN(guess)) {
      console.log("Numbers only, please.");
    } else if (guess < 1 || guess > 20) {
      // … the rest stays the same / ที่เหลือเหมือนเดิม
```
- **Lesson / บทเรียน — EN:** Python crashes loudly on bad input; JavaScript keeps going quietly with a wrong value. Quiet bugs are often worse. **TH:** Python พังให้เห็นทันที แต่ JavaScript ทำงานต่อเงียบๆ ด้วยค่าผิด บั๊กแบบเงียบมักอันตรายกว่า

---

## Answers / เฉลย
> ลองตอบเองก่อน แล้วค่อยดูเฉลย / Try first, then check.

| Task | Answer / เฉลย |
|---|---|
| 3 | **parseInt()** (function that turns text into a number / ฟังก์ชันแปลงข้อความเป็นตัวเลข) |
| 5 | **while** |
| 6 | Optional: "I successfully ran my first JavaScript game" / ไม่บังคับ แค่ยืนยันว่ารันเกมได้ |

> If the room isn't at 100%, check for unanswered questions in Tasks 3–5. / ถ้าห้องยังไม่ถึง 100% ให้เช็กคำถามใน Task 3–5 ที่ยังไม่ได้ตอบ

---

> 🔐 Security angle / มุม Security
> - **Why JavaScript matters in security — EN:** It runs in every browser, so it's the language of **XSS**: an attacker injects `<script>…</script>` into a page and it runs in the victim's browser (Phase 2, PortSwigger). You need to read JS to find and exploit it.
>   **TH:** JavaScript รันในทุกเบราว์เซอร์ จึงเป็นภาษาของ **XSS** คือผู้โจมตีแทรกสคริปต์ลงในหน้าเว็บให้ไปรันในเบราว์เซอร์ของเหยื่อ (เจอใน Phase 2) ต้องอ่าน JS ออกถึงจะหาช่องโหว่นี้ได้
> - **Client-side checks can be bypassed — EN:** A range check like `guess < 1 || guess > 20` written in browser JS can be skipped by editing the page or sending the request directly with **Burp Suite**. Real validation must also happen on the server.
>   **TH:** การตรวจ input ที่เขียนใน JS ฝั่งเบราว์เซอร์ข้ามได้ ด้วยการแก้หน้าเว็บหรือส่ง request ตรงผ่าน **Burp Suite** การตรวจจริงต้องทำที่ server ด้วย
> - **`Math.random()` is not secure — EN:** Predictable; fine for games, never for tokens or passwords. Use `crypto.randomInt(1, 21)` (Node) or `crypto.getRandomValues()` (browser). Same lesson as `random` vs `secrets` in Python.
>   **TH:** เดาได้ ใช้กับเกมได้ แต่ห้ามใช้สร้าง token หรือรหัสผ่าน ให้ใช้ `crypto.randomInt(1, 21)` (Node) หรือ `crypto.getRandomValues()` (เบราว์เซอร์) บทเรียนเดียวกับ `random` vs `secrets` ใน Python
> - **`==` type juggling — EN:** Loose comparison has caused real login bypasses (e.g. a value compared with `==` matching something it shouldn't). Strict `===` avoids it. **TH:** การเทียบแบบหลวม (`==`) เคยทำให้ข้ามการ login ได้จริงในบางระบบ ใช้ `===` จะปลอดภัยกว่า
> - **Never `eval()` user input — EN:** It runs the text as code. In Node.js that means commands on the server. **TH:** `eval()` จะรันข้อความเป็นโค้ด ใน Node.js คือรันคำสั่งบน server ได้เลย

### ➕ Quick recap / สรุปสั้น
- `const` by default, `let` when the value changes, avoid `var`. / ใช้ `const` เป็นหลัก `let` เมื่อค่าเปลี่ยน เลี่ยง `var`
- `Math.floor(Math.random() * 20) + 1` → 1–20. / สูตรสุ่มเลข 1–20
- `await rl.question()` waits for input; `parseInt(text, 10)` converts it; `finally` cleans up. / รอ input, แปลงเป็นเลข, ปิดเสมอ
- Use `===` / `!==`, never `==` / `!=`. / เทียบแบบเข้มเสมอ
- Bad input → `NaN`, not a crash; check `Number.isNaN()`. / input ผิดได้ NaN ไม่พัง ต้องเช็กเอง
- Next room: **SQL Basics**. / ห้องถัดไป SQL Basics
