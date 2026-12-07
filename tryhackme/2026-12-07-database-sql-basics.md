# TryHackMe – Pre Security › Database SQL Basics

วันที่ / Date: 7 ธ.ค. 2026
Room ที่ทำ / Room: Database SQL Basics

> หัวข้อที่มี ➕ คือเนื้อหาเสริมที่เติมเข้ามา / ➕ = extra content added to fill gaps
> ส่วนที่ไม่มี ➕ ตรงกับหัวข้อและคำศัพท์ใน Room / Parts without ➕ follow the room's topics and key terms.
> ตารางร้านกาแฟและผลลัพธ์ในโน้ตนี้เป็นตัวอย่างที่สร้างขึ้นเองและรันทดสอบด้วย SQLite แล้ว ไม่ใช่ข้อมูลหรือโจทย์จริงในห้อง / The coffee-shop table and results below are a made-up example, tested in SQLite, not the room's real data or questions.

---

## Main idea / เนื้อหาหลัก
- **EN:** The room explains how computers store data in a **database** and how **SQL** (Structured Query Language) asks clear questions about that data, using a coffee shop as the example.
- **TH:** ห้องนี้สอนว่าคอมพิวเตอร์เก็บข้อมูลใน **ฐานข้อมูล** อย่างไร และใช้ **SQL** ถามคำถามกับข้อมูลนั้นอย่างไร โดยใช้ร้านกาแฟเป็นตัวอย่าง
- **EN:** Data lives in **tables** made of **rows** and **columns**. In an orders table, one row = one order.
  **TH:** ข้อมูลถูกจัดเป็น **ตาราง** ที่มี **แถว** และ **คอลัมน์** เช่นในตารางคำสั่งซื้อ 1 แถว = 1 ออเดอร์

| Term | EN | TH |
|---|---|---|
| **Database** | An organised collection of data | ที่เก็บข้อมูลอย่างเป็นระบบ |
| **Table** | One kind of thing, e.g. `orders`, `customers` | ข้อมูลเรื่องหนึ่ง เช่น ตารางออเดอร์ |
| **Row** (record) | One item, e.g. one order | ข้อมูล 1 รายการ เช่น 1 ออเดอร์ |
| **Column** (field) | One attribute, e.g. `price`, `status` | คุณสมบัติหนึ่ง เช่น ราคา, สถานะ |
| ➕ **DBMS** | The software that manages the database: MySQL, PostgreSQL, SQLite, Microsoft SQL Server | ซอฟต์แวร์จัดการฐานข้อมูล |
| ➕ **Primary key** | A column that uniquely identifies each row, usually `id` | คอลัมน์ที่ไม่ซ้ำกัน ใช้ระบุแต่ละแถว มักเป็น `id` |
| ➕ **Query** | A question/command sent to the database | คำสั่งหรือคำถามที่ส่งให้ฐานข้อมูล |

### ➕ Example table: `orders` / ตารางตัวอย่าง
| id | customer | drink | price | status |
|---|---|---|---|---|
| 1 | Mint | Latte | 55 | paid |
| 2 | Beam | Espresso | 45 | pending |
| 3 | Mint | Mocha | 60 | paid |
| 4 | Fah | Latte | 55 | cancelled |
| 5 | Beam | Americano | 50 | paid |

- ➕ **Relational vs NoSQL — EN:** Table-based databases are *relational* (SQL). Some apps use *NoSQL* databases (e.g. MongoDB) that store documents instead of rows. **TH:** ฐานข้อมูลแบบตารางเรียกว่า *relational* (ใช้ SQL) ส่วนบางแอปใช้ *NoSQL* เช่น MongoDB ที่เก็บเป็นเอกสารแทนแถว

---

## Commands learned / คำสั่งที่ได้เรียน
| Command | TH | EN |
|---|---|---|
| `SELECT` | เลือกคอลัมน์ที่จะแสดง (`*` = ทุกคอลัมน์) | Choose which columns to show (`*` = all) |
| `FROM` | เลือกตารางที่จะอ่าน | Choose which table to read |
| `WHERE` | กรองแถวตามเงื่อนไข | Filter rows by a condition |
| `ORDER BY` | เรียงผลลัพธ์ (`ASC` น้อย→มาก ค่าเริ่มต้น, `DESC` มาก→น้อย) | Sort results (`ASC` default, `DESC` reverse) |

**Pattern / รูปแบบ:**
```sql
SELECT * FROM orders WHERE status = 'paid' ORDER BY id;
```
```
1 | Mint | Latte     | 55 | paid
3 | Mint | Mocha     | 60 | paid
5 | Beam | Americano | 50 | paid
```
- **Read it like English / อ่านเหมือนประโยค:** "Show everything **from** orders **where** status is paid, **sorted by** id." / "แสดงทุกคอลัมน์ **จาก** ตาราง orders **เฉพาะ** ที่จ่ายแล้ว **เรียงตาม** id"

### ➕ Choose columns / เลือกเฉพาะบางคอลัมน์
```sql
SELECT customer, drink FROM orders WHERE price > 50;
```
```
Mint | Latte
Mint | Mocha
Fah  | Latte
```

### ➕ Rules that trip beginners / กฎที่มือใหม่พลาดบ่อย
- **Text needs single quotes / ข้อความต้องอยู่ใน `' '`:** `status = 'paid'` ✅, `status = paid` ❌. Numbers don't / ตัวเลขไม่ต้อง: `price > 50`
- **`=` compares** in SQL (one `=`, unlike `==` in Python/JS). / ใน SQL ใช้ `=` ตัวเดียวในการเปรียบเทียบ
- **Keywords aren't case-sensitive** (`select` = `SELECT`), but writing them in CAPS is the convention. / คำสั่งตัวเล็กตัวใหญ่ได้เหมือนกัน แต่นิยมเขียนตัวใหญ่
- **End with `;`** / ปิดท้ายด้วย `;`
- **Clause order / ลำดับคำสั่ง:** `SELECT` → `FROM` → `WHERE` → `ORDER BY` → `LIMIT`. Swapping them = syntax error. / สลับลำดับ = error

---

## ➕ WHERE operators / ตัวดำเนินการใน WHERE
| Operator | Example | Meaning / ความหมาย |
|---|---|---|
| `=` `<>` (or `!=`) | `status <> 'paid'` | equal / not equal · เท่ากับ / ไม่เท่ากับ |
| `>` `<` `>=` `<=` | `price >= 55` | compare numbers · เปรียบเทียบตัวเลข |
| `AND` | `status = 'paid' AND price >= 55` | both true · จริงทั้งคู่ → rows 1, 3 |
| `OR` | `drink = 'Latte' OR drink = 'Mocha'` | either true · จริงอย่างน้อยหนึ่ง |
| `IN` | `drink IN ('Latte', 'Mocha')` | in a list · อยู่ในรายการ (same as the OR above) |
| `BETWEEN` | `price BETWEEN 50 AND 55` | in a range, ends included · ในช่วง รวมหัวท้าย |
| `LIKE` | `drink LIKE 'M%'` | pattern: `%` = any text, `_` = one character · ค้นแบบมีรูปแบบ → Mocha |
| `IS NULL` | `customer IS NULL` | empty value · ค่าว่าง (ใช้ `= NULL` ไม่ได้) |

## ➕ More useful queries / คำสั่งที่ใช้บ่อยเพิ่มเติม
| Query | Result / ผลลัพธ์ | TH |
|---|---|---|
| `SELECT * FROM orders ORDER BY price DESC LIMIT 1;` | `3 \| Mint \| Mocha \| 60 \| paid` | ออเดอร์ที่แพงที่สุด (`LIMIT` จำกัดจำนวนแถว) |
| `SELECT COUNT(*), SUM(price) FROM orders WHERE status = 'paid';` | `3 \| 165` | จำนวนออเดอร์ที่จ่ายแล้ว และยอดรวม |
| `SELECT drink, COUNT(*) FROM orders GROUP BY drink;` | `Latte 2`, `Mocha 1`, … | นับแยกตามเมนู |
- Other aggregates / ฟังก์ชันสรุปอื่น: `AVG()`, `MIN()`, `MAX()`

## ➕ Changing data (CRUD) / การแก้ไขข้อมูล
| CRUD | SQL | Example |
|---|---|---|
| **C**reate / เพิ่ม | `INSERT` | `INSERT INTO orders (customer, drink, price, status) VALUES ('Nok', 'Latte', 55, 'pending');` |
| **R**ead / อ่าน | `SELECT` | (everything above / ทุกอย่างด้านบน) |
| **U**pdate / แก้ | `UPDATE` | `UPDATE orders SET status = 'paid' WHERE id = 2;` |
| **D**elete / ลบ | `DELETE` | `DELETE FROM orders WHERE id = 4;` |

- ⚠️ **EN:** `UPDATE` or `DELETE` **without `WHERE`** changes **every row**: `DELETE FROM orders;` wipes the whole table. **TH:** `UPDATE` หรือ `DELETE` ที่ **ลืมใส่ `WHERE`** จะแก้หรือลบ **ทุกแถว** เช่น `DELETE FROM orders;` = ลบออเดอร์ทั้งหมด

---

## Skills gained / ทักษะที่ได้
- Understand what a database is / เข้าใจว่าฐานข้อมูลคืออะไร
- Know tables, rows and columns / รู้จักตาราง แถว คอลัมน์
- Write simple SQL queries / เขียนคำถามง่ายๆ ด้วย SQL
- Read query results / อ่านผลลัพธ์จากฐานข้อมูล

---

## Thinking question / คำถามชวนคิดท้ายห้อง
- **EN:** What if someone could change or delete orders without permission? That is where **data security** begins, and it leads to **SQL injection** later.
- **TH:** ถ้ามีคนแก้ไขหรือลบคำสั่งซื้อโดยไม่ได้รับอนุญาตจะเกิดอะไรขึ้น? นี่คือจุดเริ่มของ **ความปลอดภัยของข้อมูล** และเชื่อมไปสู่ **SQL Injection**
- ➕ **Answer in CIA terms / ตอบด้วยหลัก CIA:** changing an order breaks **Integrity** (ข้อมูลถูกต้อง), deleting it breaks **Availability** (ข้อมูลพร้อมใช้), and reading other customers' orders breaks **Confidentiality** (ข้อมูลเป็นความลับ).

---

> 🔐 Security angle / มุม Security — ➕ SQL injection preview / ตัวอย่าง SQL injection
> - **EN:** Web apps often build a query by pasting user input into text. Suppose a search box builds:
>   **TH:** เว็บมักสร้างคำสั่ง SQL ด้วยการเอา input ของผู้ใช้ไปต่อเป็นข้อความ เช่นช่องค้นหาสร้างคำสั่งแบบนี้:
>   ```sql
>   SELECT * FROM orders WHERE customer = '<input>';
>   ```
>   If the attacker types / ถ้าผู้โจมตีพิมพ์ `x' OR '1'='1`, the query becomes / คำสั่งจะกลายเป็น:
>   ```sql
>   SELECT * FROM orders WHERE customer = 'x' OR '1'='1';
>   ```
>   **EN:** `'1'='1'` is always true, so **every order of every customer** comes back (tested: all 5 rows). **TH:** `'1'='1'` จริงเสมอ จึงได้ **ออเดอร์ของทุกคน** ออกมา (ทดสอบแล้วได้ครบ 5 แถว)
> - **Why it works / ทำไมได้ผล — EN:** The `'` closes the text early, so the rest of the input becomes SQL code. That's why a lone `'` (URL-encoded `%27`, see the Data Representation note) is the first thing testers try. `--` (comment) can cut off the rest of the query.
>   **TH:** เครื่องหมาย `'` ปิดข้อความก่อนกำหนด ส่วนที่เหลือของ input จึงกลายเป็นโค้ด SQL ผู้ทดสอบจึงลองใส่ `'` (`%27` ใน URL) เป็นอย่างแรก และใช้ `--` (comment) ตัดส่วนที่เหลือของคำสั่งทิ้ง
> - **Defence / วิธีป้องกัน — EN:** Use **parameterised queries** (prepared statements) so input is always treated as data, never code. Give the app's database account **least privilege** (e.g. no `DELETE`/`DROP` if it doesn't need them).
>   **TH:** ใช้ **parameterised query** ให้ input เป็นข้อมูลเสมอ ไม่ถูกรันเป็นโค้ด และให้บัญชีฐานข้อมูลของแอปมี **สิทธิ์เท่าที่จำเป็น** (เช่น ไม่ให้สิทธิ์ `DELETE`/`DROP` ถ้าไม่ต้องใช้)
>   ```python
>   # ❌ vulnerable / มีช่องโหว่
>   cur.execute(f"SELECT * FROM orders WHERE customer = '{name}'")
>   # ✅ safe / ปลอดภัย
>   cur.execute("SELECT * FROM orders WHERE customer = ?", (name,))
>   ```
> - **Where this leads / ต่อไป:** PortSwigger SQL injection labs in Phase 2, and only on platforms that allow it. / ฝึกจริงใน lab SQL injection ของ PortSwigger ช่วง Phase 2 และทำเฉพาะบนแพลตฟอร์มที่อนุญาตเท่านั้น

### ➕ Quick recap / สรุปสั้น
- Database → tables → rows (items) and columns (attributes). / ฐานข้อมูล → ตาราง → แถวและคอลัมน์
- `SELECT` what · `FROM` where · `WHERE` which rows · `ORDER BY` sorted how. / เลือกอะไร จากไหน แถวไหน เรียงยังไง
- Text in `'single quotes'`; `=` compares; end with `;`. / ข้อความใส่ `' '` ใช้ `=` เปรียบเทียบ ปิดด้วย `;`
- `UPDATE`/`DELETE` without `WHERE` hits every row. / ลืม `WHERE` = โดนทุกแถว
- Pasting input into SQL = SQL injection; use parameterised queries. / เอา input ไปต่อเป็น SQL = ช่องโหว่ ให้ใช้ parameterised query
